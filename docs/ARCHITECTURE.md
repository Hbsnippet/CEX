# CEX architecture

A toy centralized exchange: an HTTP API (`backend/`) pushes orders onto a Redis
list; a single-threaded matching engine (`engine/`) pops them, matches them
against an in-memory order book, and replies on a per-backend-instance Redis list.

## Components

```mermaid
flowchart LR
  C[Client] -->|POST /order| B[backend/index.ts<br/>Express :3000]
  B -->|LPUSH incoming-orders| R[(Redis)]
  R -->|BRPOP incoming-orders| E[engine/index.ts<br/>single loop, in-memory state]
  E -->|LPUSH response-queue+queue_id| R
  R -->|BRPOP response-queue+queue_id| P[backend/poller_queue.ts]
  P -->|resolve promise by identifier| B
  B -->|JSON filledQty| C
  PG[(Postgres via Prisma 8<br/>schema defined, NOT used yet)]:::dim
  classDef dim stroke-dasharray: 4 4,color:#888
```

## One request: POST /order

```mermaid
sequenceDiagram
  participant C as Client
  participant B as Backend (express)
  participant Po as Poller (same process)
  participant R as Redis
  participant E as Engine

  C->>B: POST /order {userId, side, type, symbol, qty, price}
  B->>B: shallow validation (index.ts:17-22)
  B->>R: LPUSH incoming-orders {order, identifier, queue_id}
  B->>B: untilWeGotBack(identifier) -> pending Promise
  E->>R: BRPOP incoming-orders (blocks)
  R-->>E: order JSON
  E->>E: re-validate, lock balance
  E->>E: match vs opposite book side (price-time priority)
  E->>E: settle balances per fill, rest/cancel leftover
  E->>R: LPUSH response-queue<queue_id> {identifier, orderId, filledQty, status, fills}
  Po->>R: BRPOP response-queue<queue_id>
  R-->>Po: reply
  Po->>B: pendingResolves[identifier](reply)
  B-->>C: {status:'queued', filledQty}
```

## Design decisions

| Decision | Why | Trade-off | Alternative |
|---|---|---|---|
| One engine, one loop | No locks needed: orders are processed one at a time, so no race on balances/book | Throughput capped by one core; single point of failure | Shard by symbol (one engine per symbol) |
| Redis list as queue | Decouples API from engine; simple | BRPOP removes the message before processing: crash = lost order (at-most-once) | Redis Streams + consumer groups, or BLMOVE to a processing list |
| Per-instance reply queue (`queue_id`) | Many backend replicas can share one engine and each gets only its own replies | Queues leak when an instance dies | Pub/Sub channel, or reply via stream with TTL |
| `identifier` -> promise map | Turns async queue into request/response | In-memory only; no timeout; leaks | Return 202 + order id, client polls/WebSocket |
| In-memory book + balances | Fast, simple | Everything lost on restart; Postgres schema unused | Event-source orders to a log, rebuild on boot, persist async |
| Lock funds before matching | Prevents spending the same money twice | Must unlock/refund precisely (see bugs) | Check-and-debit at settlement only (unsafe) |
| price -> FIFO array per level | Price-time priority | `Object.keys().sort()` per order is O(levels log levels) | Sorted structure / heap of prices |

## Known bugs / risks (file:line)

1. **Hang on rejected orders**: `engine/index.ts:154,164,171` `continue` without replying, so `backend/index.ts:40` awaits forever.
2. **MARKET BUY corrupts balance**: `engine/index.ts:161` `price! * qty` is `NaN` when price is undefined; `available < NaN` is false so the check passes and balances become NaN. Backend allows it (`index.ts:20`).
3. **Price-improvement funds stay locked**: BUY locks at limit price (`:161`) but fills at resting price (`:222,:234`); the difference is never released.
4. **Wrong refund for market remainder**: `:271` needs `price`; for MARKET BUY it falls to the stock branch (`:275`).
5. **Resting orders never change status**: `:232` updates `filledQty` only, never `FILLED`/`PARTIAL`.
6. **Reply registration race**: `backend/index.ts:26` pushes before `:40` registers the resolver; a fast reply could be dropped.
7. **No timeout / leak**: `poller_queue.ts:40` `pendingResolves` entries never expire.
8. **Poison message kills the engine**: no try/catch around `JSON.parse` / loop (`engine/index.ts:132`); same for poller `:20`.
9. **Crash = lost order** (BRPOP is destructive) and **no persistence** of state.
10. **Validation gaps**: `side`/`type` not checked against enums (`:137-139`); fractional qty allowed; `symbol` like `"constructor"` passes `ORDERBOOK[symbol]` (`:150`).
11. **No auth**: `userId` comes from the request body; passwords plaintext in `USERS`.
12. **Floats for money** (`price * qty`); Prisma schema uses `Decimal`, engine doesn't.
13. **Self-trade** possible (user matches own resting order).
14. **Missing**: `DELETE /order` never responds (`index.ts:53`), `/fills`, `/stocks` stubs; Prisma schema lacks `symbol`/`type`, and `password @unique` is wrong.
15. **Perf**: `ORDERS.find` per fill is O(n) (`engine/index.ts:231`).
16. Convention drift: `CLAUDE.md` says use Bun.serve/Bun.redis, code uses express/redis.
17. **Seed balances don't match seed orders**: user 2 has 200 AXIS resting on the book (`engine/index.ts:110,126`) but only 20 AXIS locked (`:80`); fills drive `seller.AXIS.locked` negative (`:244`). User 1 has 5000 INR locked with no order (`:75`).
18. **Asymmetric settlement**: `engine/index.ts:242` credits the seller only if `seller[symbol]` exists, but the buyer is always debited/credited (`:237-239`); money can vanish. Settlement should be all-or-nothing and conserve totals.
19. **Poller dies silently**: `backend/poller_queue.ts:14` `brPop` rejection (Redis restart) is unhandled; the loop stops and every later request hangs.
20. **Weak correlation id**: `backend/index.ts:24` and `poller_queue.ts:3` use `Math.random()`; use `crypto.randomUUID()`.
21. **Repo hygiene**: commit `a7b13bd` committed root `node_modules/` (no root `.gitignore`); root `package.json` duplicates the `redis` dep.
22. **MARKET BUY with a price overspends**: the price cap is only enforced for LIMIT (`engine/index.ts:202`), but the lock uses `price * qty` (`:161`). A MARKET BUY with `price: 1, qty: 100` locks 100 INR, then fills at 1500 and subtracts 150,000 from `INR.locked` (`:237`), so it goes negative. The user gets stock they never paid for.
23. **Misleading reply**: the backend answers `status: 'queued'` (`backend/index.ts:42`) after the order has already been matched, and drops `orderId`, so the client cannot cancel or look up its order.
