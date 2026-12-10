# web3-dex-automation-suite (Dexflo)

[![CI](https://github.com/MarianC-programing/dexflo/actions/workflows/playwright.yml/badge.svg)](https://github.com/MarianC-programing/dexflo/actions/workflows/playwright.yml) ![gitleaks](https://img.shields.io/badge/protected%20by-gitleaks-blue)

E2E and API testing framework for Web3/DEX DApps: **TypeScript + Playwright Test**, featuring the Page Object Model, deterministic mocking of the EIP-1193 provider (`window.ethereum`), and an optional RPC layer with [viem](https://viem.sh).

The complete plan of phases and architectural decisions is available in [`docs/plan.md`](https://www.google.com/search?q=docs/plan.md).

## Stack

- Node.js 20+ · TypeScript 5 (strict mode)
- Playwright Test Runner (headless, retries in CI only)
- ESLint + Prettier + Husky (pre-commit / pre-push hooks)
- viem for on-chain validations (Phase 3+)
- CI/CD: GitHub Actions with SHA-pinned actions, artifact reports, and gitleaks (Phase 7)

## Framework Status

| Phase | Scope                                                                            | Status |
| ----- | -------------------------------------------------------------------------------- | ------ |
| 1     | Project foundation, quality tooling, Playwright configuration                    | ✅     |
| 2     | Environment configuration and deterministic data (`env`, `networks`, `mockData`) | ✅     |
| 3     | Simulated EIP-1193 wallet + blockchain layer (viem)                              | ✅     |
| 4     | Page Objects, adapters, and local DEX sandbox                                    | ✅     |
| 5     | Deterministic API and network (`routes.ts`, CoinGecko client)                    | ✅     |
| 6     | Functional test suites (`@smoke`, `@e2e`, `@api`, `@web3`)                       | ✅     |
| 7     | CI/CD (GitHub Actions) and complete documentation                                | ✅     |
| 8     | Hardening: auditing, `main` branch protection, ESLint 9                          | ✅     |
| 9     | Live verification: Uniswap adapter and scheduled contract tests                  | ✅     |
| 10    | Haskell module `dexflo-report` (JUnit-based reporting)                           | ✅     |
| 11    | Static results dashboard (GitHub Pages)                                          | ✅     |

Phases 8 through 11 are detailed in [`docs/ROADMAP.md`](https://www.google.com/search?q=docs/ROADMAP.md).

## Getting Started

```bash
npm install          # installs dependencies and sets up husky hooks
npx playwright install chromium
npm run typecheck    # validates strict types
npm run lint         # eslint (type-checked + playwright rules)
npm run format:check # prettier
npm run test:unit    # configuration and security guards
npm run test:web3    # mocked EIP-1193 provider
npm run test:api     # API clients against deterministic stubs
npm run test:e2e     # Page Objects against the local sandbox
npm test             # full test suite

```

## Configuration

Copy `.env.example` to `.env` (not tracked by Git). Configuration is type-validated in `src/config/env.ts` and networks in `src/config/networks.ts`:

| Variable                | Default                                              | Usage                                                                  |
| ----------------------- | ---------------------------------------------------- | ---------------------------------------------------------------------- |
| `BASE_URL`              | `[https://app.uniswap.org](https://app.uniswap.org)` | Target DApp URL.                                                       |
| `NETWORK`               | `sepolia`                                            | Network from the catalog (`mainnet`…`sepolia`).                        |
| `ALLOW_MAINNET`         | `false`                                              | Explicit opt-in for `NETWORK=mainnet`.                                 |
| `DAPP_TARGET`           | `sandbox`                                            | E2E adapter: `sandbox` (deterministic) · `uniswap` (reference).        |
| `RPC_URL`               | —                                                    | On-chain RPC; without it, `@web3` contract tests are skipped.          |
| `PRIVATE_KEY`           | —                                                    | Ephemeral wallet; only for local `RPC_URL` (fork/Anvil); never logged. |
| `CONTRACTUAL_API`       | disabled                                             | `1`/`true` enables `@api` contract tests against `api.coingecko.com`.  |
| `HEADLESS`              | `true`                                               | Headless by default (`--headed` overrides it locally).                 |
| `CI`                    | `false`                                              | Set by Actions: enables retries, workers, and JUnit reporter.          |
| `TEST_TIMEOUT_MS`       | `45000`                                              | Maximum timeout per test.                                              |
| `NAVIGATION_TIMEOUT_MS` | `30000`                                              | Navigations (`goto`).                                                  |
| `ACTION_TIMEOUT_MS`     | `15000`                                              | Actions (click, fill, combo).                                          |
| `EXPECT_TIMEOUT_MS`     | `10000`                                              | `expect` waits (DOM and network).                                      |

Safe defaults: `NETWORK=sepolia`; `mainnet` requires `ALLOW_MAINNET=true`. `PRIVATE_KEY` is only accepted with a local `RPC_URL` (fork/Anvil), and URLs do not allow embedded credentials. None of these variables are defined in CI (see [CI](https://www.google.com/search?q=%23ci-github-actions)). Details in [`docs/SECURITY.md`](https://www.google.com/search?q=docs/SECURITY.md); session state in [`docs/CONTEXT.md`](https://www.google.com/search?q=docs/CONTEXT.md).

## CI (GitHub Actions)

Single workflow in `.github/workflows/playwright.yml`; triggers on _push_ and _pull request_ to `main` (and manually via `workflow_dispatch`) on `ubuntu-latest` with Node 20:

| Job        | Contents                                                                    |
| ---------- | --------------------------------------------------------------------------- |
| `quality`  | `typecheck` · `lint` · `format:check` — fails fast, no browsers required    |
| `tests`    | `npm ci` → chromium → `npm test` (full suite; retries and JUnit in CI only) |
| `gitleaks` | secret scanning across full commit history (`fetch-depth: 0`)               |

Enforced policy (details in [`docs/SECURITY.md`](https://www.google.com/search?q=docs/SECURITY.md)):

- **No secrets or live network**: the workflow does not define `ALLOW_MAINNET`, `RPC_URL`, or `PRIVATE_KEY` — contract test cases are skipped (opt-in via environment), and no published artifact can contain a private key.
- **Always upload reports**: `playwright-report/`, `test-results/` (traces, screenshots, and failure videos), and `results/junit.xml` are uploaded with `if: always()` even if the suite fails; 7-day retention.
- **Deterministic supply chain**: `npm ci` and actions pinned by tag commit SHA — the tag is commented on each `uses` line (`checkout v7.0.1`, `setup-node v7.1.0`, `upload-artifact v7.0.2`, `gitleaks-action v3.0.0`).

To diagnose a CI failure: download the `test-results` (trace/screenshot/video) or `playwright-report` artifacts from the run and open them with `npx playwright show-trace <trace>` / `npx playwright show-report <folder>`.

## Diagnostics

- **Local**: `npx playwright show-report` opens the HTML report from the latest run; failure artifacts are saved in `test-results/` (`retain-on-failure`: trace, screenshot, and video) alongside `error-context.md`.
- **JUnit**: `results/junit.xml` is generated only when `CI=true` (GitHub Actions sets this automatically; see [CI](https://www.google.com/search?q=%23ci-github-actions)).
- **Silent errors**: every `BasePage` collects console errors and `pageerror` events — specs end with `expectNoPageErrors()` so a DApp error fails the test instead of going unnoticed.
- **Timeouts and sanitization** (`forbidOnly`, retries) are controlled from `src/config/env.ts` and `playwright.config.ts`.

## Wallet Fixture (Phase 3)

`web3Page` injects an EIP-1193-compatible `window.ethereum` provider via `addInitScript` before the DApp loads. Each test selects its scenario using deterministic presets:

```ts
import { expect, test } from '../../src/fixtures/web3Fixture';
import { rejectingTransaction } from '../../src/fixtures/walletScenarios';

test.describe('payment flow', () => {
  test.use({ walletState: rejectingTransaction() }); // 4010 from spec

  test('DApp displays rejection error', async ({ web3Page }) => {
    await web3Page.openMockDApp(); // sandbox without real target
    const error = await web3Page.requestCapturingError('eth_sendTransaction');
    expect(error?.code).toBe(4010);
  });
});
```

Available presets: `connectedWallet`, `lockedWallet`, `approvingConnectWallet`, `rejectingTransaction` (4010), `rejectingSignature` (4001), `insufficientFundsWallet` (-32000), `wrongNetwork(network)`, `highLatencyWallet(ms)`, and `unresponsiveWallet(methods)` (network timeout). Runtime controls: `configureWallet`, `emitWalletEvent`, `state`.

## Page Objects and Adapters (Phase 4)

Tests interact with `SwapPage` and `WalletModal`; these have no knowledge of selectors or URLs, retrieving them instead from a `DexAdapter` (`src/domain/adapters/`). The adapter is selected via `DAPP_TARGET`:

- `sandbox` (default): local mini-DEX served with `page.route`, requiring no network or external servers; used as the CI target.
- `uniswap`: reference adapter **unverified** against the live UI; `selectToken` and `txStatus` throw an explicit error until validated (see header comment in `uniswap.adapter.ts`).

```ts
import { test } from '../../src/fixtures/dappFixture';
import { approvingConnectWallet } from '../../src/fixtures/walletScenarios';

test.use({ walletState: approvingConnectWallet() });

test('connects and gets a quote', async ({ swapPage }) => {
  await swapPage.open();
  await swapPage.wallet.open();
  await swapPage.wallet.connectWithInjectedWallet();
  await swapPage.enterAmount('1');
  await swapPage.expectQuote('3000.0000');
});
```

To target another DApp (staging or local), implement a new `DexAdapter` and register it in `resolveAdapter`; the tests remain unchanged. `waitForTimeout` is never used: all waits rely on DOM state or network responses.

## Deterministic API and Network (Phase 5)

`src/api/` layer with frictionless clients and no live network dependency: the `fetch` function is injected (`FetchLike`), allowing `tests/api/` to test the contract with deterministic stubs while live service tests are opt-in contract tests (`CONTRACTUAL_API=1`, see `.env.example`).

- `coingecko.api.ts`: `/simple/price` price feed. The API key is sent via the `x-cg-demo-api-key` header (never in the query string); validates strict schema (requested IDs present, numeric `usd` and 24h change) and accepts both change field formats (`usd_24h_change` from the live API and `usd24hChange` from the `mockData` feed, allowing the sandbox and live service to be validated with the same code).
- `rpc.api.ts`: typed JSON-RPC 2.0 client independent of viem. Shares the mainnet guard and catalog resolution with `src/blockchain/rpc.client.ts` (reuses `assertNetworkAllowed` and `resolveRpcEndpoint`).
- `network/routes.ts`: precise browser network interceptors using `page.route` — each registration targets an EXACT URL (`${origin}${path}`, no `**` wildcards) on the sandbox origin. Overlays (`status`, `body`, `delayMs`, `abort`) are registered AFTER the adapter (Playwright prioritizes the last registered handler) to simulate HTTP errors, latency, or timeouts without touching the rest of the DApp.
- Rule inherited from `docs/SECURITY.md`: error messages never echo the URL or server response body (API keys often appear in URL paths). Shared transport in `src/api/http-fetch.ts` (`AbortController`-based timeout, timeout/network error classification).

Contract usage documentation lives directly in the specs: `tests/api/token-prices.spec.ts` and `tests/api/rpc-jsonrpc.spec.ts` (31 cases covering valid responses, incomplete schemas, HTTP errors, timeouts, and ensuring keys are never leaked in errors). The only case hitting `api.coingecko.com` is a contract test requiring `CONTRACTUAL_API=1`.

## Structure

```text
src/config/env.ts            # validated environment variables + timeouts
src/config/networks.ts       # chain catalog (chain IDs, RPC, explorers)
src/fixtures/eip1193.ts      # typed EIP-1193 contract + injection script
src/fixtures/walletScenarios.ts  # deterministic wallet presets
src/fixtures/web3Fixture.ts  # `web3Page` fixture (injection + control channel)
src/blockchain/rpc.client.ts # viem client (actions in viem/actions)
src/blockchain/contracts.ts  # ERC-20: balanceOf, metadata, Transfer
src/blockchain/transaction.ts # hash validation + summarized receipts
src/utils/mockData.ts        # deterministic addresses/txs/balances/tokens/prices/errors
src/api/http-fetch.ts        # shared JSON transport (timeout + classification)
src/api/coingecko.api.ts     # typed price feed client (/simple/price)
src/api/rpc.api.ts           # typed JSON-RPC 2.0 client (without viem)
src/network/routes.ts        # exact network interceptors with page.route
src/domain/adapters/         # DexAdapter contract + sandbox and uniswap adapters
src/domain/sandbox/          # local mini-DEX (HTML + selectors)
src/page-objects/            # base.page, wallet-modal.component, swap.page
src/fixtures/dappFixture.ts  # `adapter` and `swapPage` fixtures
tests/e2e/connect-wallet.spec.ts  # wallet connection: modal/address/chain ID (6 cases)
tests/e2e/swap-tokens.spec.ts     # swap: quote/hash/4010/-32000/timeout (8 cases)
tests/web3/provider-injection.spec.ts # mocked provider contract (10 cases)
tests/web3/transaction-state.spec.ts  # hash/receipt/balance/events (3 + 1 contract test)
tests/unit/env.spec.ts       # config and security guards (18 cases)
tests/unit/adapters.spec.ts  # adapter contract (5 cases)
tests/api/token-prices.spec.ts # price client contract (19 cases + 1 contract test)
tests/api/rpc-jsonrpc.spec.ts  # JSON-RPC client contract (11 cases)

```

## Determinism

The main test suite **never touches real funds or volatile networks**: prices (`page.route`), quotes, and RPC responses are mocked, and the wallet is injected programmatically as an EIP-1193 provider. Tests against live services are contract-based or opt-in (`@web3` requires `RPC_URL`).
