# Week 1 — Auction Core Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.
>
> **For this project specifically:** the author implements every step by hand
> (design §2 anti-goal, §15). An AI helper may explain, hint and review — it
> does not write the code. Test code below is the *specification*: type it in
> yourself rather than pasting, so you read every line.

**Goal:** A TypeScript workspace with money helpers, OpenRTB types and a pure,
fully tested `runAuction` function, checked by CI on every push.

**Architecture:** npm workspaces with two packages: `shared` (types + money
helpers used by every TS service) and `exchange` (the auction logic; HTTP comes
in week 2). All logic this week is pure functions — no network, clock or
randomness — tested with Vitest.

**Tech Stack:** Node.js 26 LTS (native type stripping), TypeScript 7 (`tsc` for
type-checking only), Vitest 4, GitHub Actions.

**Spec:** `docs/superpowers/specs/2026-12-04-admarkt-design.md` (§6.1–6.2 data
shapes, §7 auction rules, §11 testing). Learning material: `docs/guide/README.md`
Parts 1–2.

## Global Constraints

- Node.js **26 LTS**; `.nvmrc` contains `26`.
- TypeScript **7.x**, run as `tsc --noEmit` only — Node runs `.ts` files directly.
- **No `enum`, no `namespace`** (erasable syntax only). Use string-literal unions.
- Relative imports include the `.ts` extension (`import { x } from "./money.ts"`).
- Type-only imports use `import type`.
- Money is **integer micros** internally: 1 USD CPM = `1_000_000`. Minimum price increment = **0.01 CPM = `10_000` micros**.
- Only USD is supported.
- Root `"type": "module"`.

## Review Focus

Inputs the spec implies but its rule list doesn't spell out; each has a test in the owning task:

1. **A bid exactly equal to the floor** is accepted (`>=`, not `>`) → Task 3, `accepts a bid equal to the floor`.
2. **Float CPMs that don't convert cleanly** (`0.29 * 1_000_000 = 289999.99999999994`) must round to `290_000` → Task 1, `rounds float noise`.
3. **`NaN` / `Infinity` prices** from a broken bidder must be rejected as `invalid`, never win → Task 3, `rejects zero, negative and non-finite prices`.
4. **Two equal top bids under second price**: winner pays its own bid (the `+0.01` is capped) → Task 4, `tie at the top pays own bid`.
5. **Bids for a different `impid`** are ignored, not counted for this impression → Task 3, `ignores bids for other impressions`.

---

## File Structure

| File | Responsibility |
|---|---|
| `package.json` | Root: workspaces, `type: module`, scripts `test`, `typecheck`, `check` |
| `tsconfig.json` | One strict config for all packages (guide Part 1.3) |
| `.nvmrc`, `.gitignore` | Node version; ignore `node_modules/`, `coverage/` |
| `.github/workflows/ci.yml` | Type-check + tests on push and PR |
| `shared/package.json` | Package `@admarkt/shared`, `exports` → `./src/index.ts` |
| `shared/src/money.ts` | CPM ↔ micros conversion |
| `shared/src/openrtb.ts` | OpenRTB 2.6 subset types |
| `shared/src/index.ts` | Re-exports `money.ts` and `openrtb.ts` |
| `shared/test/money.test.ts` | Money tests |
| `exchange/package.json` | Package `@admarkt/exchange`, depends on `@admarkt/shared: "*"` |
| `exchange/src/auction.ts` | Pure `runAuction` |
| `exchange/test/auction.test.ts` | Auction rule tests |

---

### Task 1: Workspace, money helpers and CI

**Files:**
- Create: `package.json`, `tsconfig.json`, `.nvmrc`, `.gitignore`, `.github/workflows/ci.yml`
- Create: `shared/package.json`, `shared/src/money.ts`, `shared/src/index.ts`
- Test: `shared/test/money.test.ts`

**Interfaces:**
- Produces (from `@admarkt/shared`):
  - `cpmToMicros(cpm: number): number`: rounds to the nearest integer; throws `RangeError` if `cpm` is not finite or is negative.
  - `microsToCpm(micros: number): number`
  - `const MIN_INCREMENT_MICROS = 10_000`

- [x] **Step 1: Create the workspace.** Write the root `package.json` with
  `"private": true`, `"type": "module"`, `"workspaces": ["shared", "exchange"]`, and these scripts:
  `"test": "vitest run"`, `"typecheck": "tsc --noEmit"`, `"check": "npm run typecheck && npm test"`.
  Then install the dev dependencies:

```powershell
npm install --save-dev typescript@latest vitest@latest @types/node
```

  Write `tsconfig.json` exactly as in guide Part 1.3, plus `"types": ["node"]`, `"include": ["shared", "exchange"]` and `"exclude": ["node_modules"]`.
  Write `shared/package.json`: `"name": "@admarkt/shared"`, `"type": "module"`, `"exports": { ".": "./src/index.ts" }`.

- [ ] **Step 2: Write the failing tests** in `shared/test/money.test.ts`:

```ts
import { describe, it, expect } from "vitest";
import { cpmToMicros, microsToCpm, MIN_INCREMENT_MICROS } from "../src/money.ts";

describe("money", () => {
  it("converts CPM to micros", () => {
    expect(cpmToMicros(1.2)).toBe(1_200_000);
    expect(cpmToMicros(0)).toBe(0);
  });
  it("rounds float noise", () => {
    expect(cpmToMicros(0.29)).toBe(290_000);
    expect(cpmToMicros(0.1 + 0.2)).toBe(300_000);
  });
  it("rejects bad input", () => {
    expect(() => cpmToMicros(Number.NaN)).toThrow(RangeError);
    expect(() => cpmToMicros(Infinity)).toThrow(RangeError);
    expect(() => cpmToMicros(-1)).toThrow(RangeError);
  });
  it("converts micros back to CPM", () => {
    expect(microsToCpm(1_200_000)).toBe(1.2);
  });
  it("has a one-cent increment", () => {
    expect(MIN_INCREMENT_MICROS).toBe(10_000);
  });
});
```

- [ ] **Step 3: Run the tests and watch them fail.**
  Run: `npm test`. Expected: FAIL, because `../src/money.ts` can't be found.

- [ ] **Step 4: Implement** `cpmToMicros`, `microsToCpm` and `MIN_INCREMENT_MICROS` in `shared/src/money.ts`. Use `Math.round` and `Number.isFinite`.
  In `shared/src/index.ts`, write `export * from "./money.ts";`.

- [ ] **Step 5: Run the checks.** Run: `npm run check`. Expected: 5 tests pass and `tsc` prints no errors.

- [ ] **Step 6: Add CI.** Create `.github/workflows/ci.yml`: trigger on `push` and `pull_request`, run on `ubuntu-latest`, with these steps:
  `actions/checkout@v5`, `actions/setup-node@v5` with `node-version-file: .nvmrc` and `cache: npm`, then `npm ci`, then `npm run check`.
  (Use whatever major versions the GitHub docs show as current.)

- [ ] **Step 7: Commit and push.** Expected: the GitHub Actions run is green.

```powershell
git add package.json package-lock.json tsconfig.json .nvmrc .gitignore .github shared
git commit -m "feat(shared): money helpers with tests and CI"
```

- [ ] **Step 8: Review checkpoint.** Ask for a review of `money.ts`. Be ready to explain why `Math.round` is needed (see Review Focus 2).

---

### Task 2: OpenRTB types and the exchange package

**Files:**
- Create: `shared/src/openrtb.ts`, `exchange/package.json`, `exchange/src/smoke.ts` (temporary)
- Modify: `shared/src/index.ts`

**Interfaces:**
- Produces (from `@admarkt/shared`). All fields are `readonly`; optional fields are as marked.
  - `Banner { w: number; h: number }`
  - `Imp { id: string; banner: Banner; bidfloor?: number; bidfloorcur?: "USD" }`
  - `BidRequest { id: string; imp: Imp[]; site?: { domain?: string }; device?: { ua?: string; geo?: { country?: string } }; user?: { id?: string }; tmax?: number; at?: AuctionTypeCode }`
  - `type AuctionTypeCode = 1 | 2` (1 = first price, 2 = second price, per OpenRTB)
  - `Bid { id: string; impid: string; price: number; adm?: string; crid?: string }`
  - `SeatBid { seat: string; bid: Bid[] }`
  - `BidResponse { id: string; seatbid: SeatBid[]; cur?: "USD" }`

- [ ] **Step 1: Write the types** in `shared/src/openrtb.ts`, exactly as listed above. Cross-check the field names against the OpenRTB 2.6 spec (guide Part 0). Add `export type * from "./openrtb.ts";` to `index.ts`.

- [ ] **Step 2: Create `exchange/package.json`** with `"name": "@admarkt/exchange"`, `"type": "module"` and `"dependencies": { "@admarkt/shared": "*" }`. Then run `npm install` at the root to link the workspace.

- [ ] **Step 3: Check that Node can import the shared package.** In `exchange/src/smoke.ts`, import `cpmToMicros` from `"@admarkt/shared"` and `console.log(cpmToMicros(1.2))`.
  Run: `node exchange/src/smoke.ts`. Expected: `1200000`.
  *If it fails with `ERR_UNSUPPORTED_NODE_MODULES_TYPE_STRIPPING`*, Node won't strip types from a path under `node_modules`. In that case, switch every `@admarkt/shared` import to a relative path (`../../shared/src/index.ts`), write that decision down in the README, and continue.

- [ ] **Step 4: Delete `smoke.ts` and run the checks.** Run: `npm run check`. Expected: it passes.

- [ ] **Step 5: Commit.**

```powershell
git add shared exchange package-lock.json
git commit -m "feat(shared): OpenRTB 2.6 subset types; add exchange package"
```

---

### Task 3: `runAuction`: filtering, winner selection, first price

**Files:**
- Create: `exchange/src/auction.ts`
- Test: `exchange/test/auction.test.ts`

**Interfaces:**
- Consumes: `MIN_INCREMENT_MICROS` from `@admarkt/shared` (Task 1).
- Produces (from `exchange/src/auction.ts`; week 3 and week 5 rely on these names):

```ts
export type AuctionType = "first_price" | "second_price";

export interface CandidateBid {
  readonly bidder: string;
  readonly impId: string;
  readonly priceMicros: number;   // already converted from CPM
}

export interface AuctionInput {
  readonly impId: string;
  readonly floorMicros: number;   // >= 0
  readonly auctionType: AuctionType;
  readonly bids: readonly CandidateBid[];  // in the order they were received
}

export type RejectReason = "invalid" | "below_floor" | "wrong_imp";

export interface AuctionResult {
  readonly winner: CandidateBid | null;
  readonly clearingPriceMicros: number | null;  // null exactly when winner is null
  readonly rejected: readonly { bid: CandidateBid; reason: RejectReason }[];
}

export function runAuction(input: AuctionInput): AuctionResult;
```

Rules (design §7):
- A bid whose `impId` differs from the input's → `wrong_imp`.
- A price that is not a finite integer, or is `<= 0` → `invalid`.
- A price below `floorMicros` → `below_floor`. A price equal to the floor is accepted.
- The highest price wins. On a tie, the earliest bid in the array wins.
- First price: the winner pays its own bid. Second price comes in Task 4.

- [ ] **Step 1: Write the failing tests.** Use a helper `bid(bidder, priceMicros, impId = "1")` to build `CandidateBid`s, and `fp(bids, floorMicros = 0)` to build a first-price input for imp `"1"`.

```ts
it("no bids → no winner", () => {
  const r = runAuction(fp([]));
  expect(r.winner).toBeNull();
  expect(r.clearingPriceMicros).toBeNull();
});
it("all below floor → no winner", () => {
  const r = runAuction(fp([bid("a", 400_000)], 500_000));
  expect(r.winner).toBeNull();
  expect(r.rejected).toEqual([{ bid: bid("a", 400_000), reason: "below_floor" }]);
});
it("accepts a bid equal to the floor", () => {
  expect(runAuction(fp([bid("a", 500_000)], 500_000)).winner?.bidder).toBe("a");
});
it("rejects zero, negative and non-finite prices", () => {
  const bad = [bid("z", 0), bid("n", -5), bid("x", Number.NaN), bid("i", Infinity), bid("f", 1.5)];
  const r = runAuction(fp(bad));
  expect(r.winner).toBeNull();
  expect(r.rejected.map((x) => x.reason)).toEqual(["invalid", "invalid", "invalid", "invalid", "invalid"]);
});
it("ignores bids for other impressions", () => {
  const r = runAuction(fp([bid("a", 900_000, "2"), bid("b", 600_000)]));
  expect(r.winner?.bidder).toBe("b");
  expect(r.rejected[0]?.reason).toBe("wrong_imp");
});
it("first price: highest bid wins and pays its own bid", () => {
  const r = runAuction(fp([bid("a", 1_000_000), bid("b", 1_200_000), bid("c", 800_000)]));
  expect(r.winner?.bidder).toBe("b");
  expect(r.clearingPriceMicros).toBe(1_200_000);
});
it("tie → earliest bid wins", () => {
  expect(runAuction(fp([bid("a", 1_000_000), bid("b", 1_000_000)])).winner?.bidder).toBe("a");
});
```

- [ ] **Step 2: Run the tests and watch them fail.** Run: `npx vitest run exchange`. Expected: FAIL, because the module can't be found.

- [ ] **Step 3: Implement `runAuction`** for the first-price path. Approach: a single pass that sorts each bid into `rejected` or `valid`, then a loop that finds the maximum using strict `>`. Strict `>` is what keeps the earliest bid on a tie, so don't use `sort`. For `auctionType === "second_price"`, `throw new Error("not implemented")` for now.

- [ ] **Step 4: Run the tests.** Run: `npm run check`. Expected: all tests pass and the type-check is clean.

- [ ] **Step 5: Commit.**

```powershell
git add exchange
git commit -m "feat(exchange): pure first-price auction with bid filtering"
```

---

### Task 4: Second-price clearing

**Files:**
- Modify: `exchange/src/auction.ts`
- Test: `exchange/test/auction.test.ts`

**Interfaces:**
- Consumes and produces the same `runAuction` signature as Task 3. No new exports.

Rule: clearing = `min(max(secondHighestValid, floor) + MIN_INCREMENT_MICROS, winner.priceMicros)`. With one valid bid, `secondHighestValid` is treated as `floor`.

- [ ] **Step 1: Write the failing tests.** Use a helper `sp(bids, floorMicros = 0)` that builds a second-price input.

```ts
it("one bid → pays floor + 0.01", () => {
  expect(runAuction(sp([bid("a", 2_000_000)], 500_000)).clearingPriceMicros).toBe(510_000);
});
it("two bids → pays second + 0.01", () => {
  expect(runAuction(sp([bid("a", 2_000_000), bid("b", 1_000_000)], 500_000)).clearingPriceMicros).toBe(1_010_000);
});
it("never charges more than the winner's own bid", () => {
  expect(runAuction(sp([bid("a", 505_000)], 500_000)).clearingPriceMicros).toBe(505_000);
});
it("tie at the top pays own bid", () => {
  const r = runAuction(sp([bid("a", 1_000_000), bid("b", 1_000_000)]));
  expect(r.winner?.bidder).toBe("a");
  expect(r.clearingPriceMicros).toBe(1_000_000);
});
it("rejected bids don't set the second price", () => {
  const r = runAuction(sp([bid("a", 2_000_000), bid("low", 300_000)], 500_000));
  expect(r.clearingPriceMicros).toBe(510_000);
});
```

- [ ] **Step 2: Run the tests and watch them fail.** Run: `npx vitest run exchange`. Expected: the 5 new tests fail with "not implemented".

- [ ] **Step 3: Implement second-price clearing** in `runAuction`. Track the runner-up during the same loop that finds the winner. Don't sort.

- [ ] **Step 4: Run the checks.** Run: `npm run check`. Expected: all 17 tests pass and the type-check is clean. Push, and check that CI is green.

- [ ] **Step 5: Commit.**

```powershell
git add exchange
git commit -m "feat(exchange): second-price clearing"
```

- [ ] **Step 6: Review checkpoint.** Ask for a review of `auction.ts`, and practise explaining these out loud:
  - why integer micros
  - why ties go to the earliest bid
  - why the second price is capped at the winner's bid
  - why this function is pure, and what that buys you in week 3
