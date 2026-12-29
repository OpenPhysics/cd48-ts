# Tests

| Layer | Location | Tooling | Command |
|---|---|---|---|
| Unit | `tests/unit/` | Vitest | `npm test` (`test:coverage`, `test:ui`) |
| Integration (mock hardware) | `tests/integration/` | Vitest | `npm run test:integration` |
| Benchmarks | `tests/benchmarks/` | Vitest | `npm run test:bench` |
| E2E (example pages, main UI, accessibility, error scenarios) | `tests/e2e/` | Playwright | `npm run test:e2e` |
| Visual regression | `tests/e2e/visual-regression.spec.ts` | Playwright | `npm run test:e2e:visual` |
| Link/button fuzzing | `tests/e2e/link-button-fuzzing.spec.ts` | Playwright | `npm run test:e2e -- tests/e2e/link-button-fuzzing.spec.ts` |

`npm run test:all` runs unit, integration and E2E. Other Playwright variants: `test:e2e:headed`, `test:e2e:ui`, `test:e2e:debug`, `test:e2e:report`.

## Mocks
- `tests/mocks/web-serial.ts` mocks the Web Serial API.
- `tests/mock-cd48.ts` exports `MockCD48`, a hardware-free device with auto-incrementing counts, configurable command delay, and helpers such as `setCounts`, `failNextCommand` and `setDisconnectAfter`.

## Visual checks
`visual-regression.spec.ts` checks that key content renders, then takes full-page screenshots in Chromium with animations disabled and compares them using Playwright's `toHaveScreenshot` (allowing up to 2% of pixels to differ). It covers the examples index at desktop and mobile widths, the code playground with a template loaded, and the calibration wizard.

The spec is opt-in. `playwright.config.js` excludes it from `npm run test:e2e`, and CI does not run it.

The repository stores no baseline images, so create your own local baselines first with `npm run test:e2e:update-snapshots`. Playwright writes them to `tests/e2e/visual-regression.spec.ts-snapshots/`. After that, `npm run test:e2e:visual` compares new screenshots against them. If a baseline is missing, that run writes one and reports the test as failed. Run `npm run test:e2e:update-snapshots` again after an intentional UI change. Rendering varies between hosts, so compare against baselines made on the same machine.

## Fuzzing
See `tests/e2e/FUZZING_README.md`.
