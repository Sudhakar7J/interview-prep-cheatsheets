# Interview Prep Cheat Sheets

Free, copy-pasteable cheat sheets for software engineering interviews. No signup, no
paywall. If you find them useful, the full question banks with model answers are at
[CheatsheetKit](https://cheatsheetkit.store?utm_source=github&utm_campaign=interview-prep-cheatsheets).

## JavaScript fundamentals

- `var` is function-scoped and hoisted (to `undefined`); `let`/`const` are
  block-scoped and stay in the temporal dead zone until initialised.
- `==` coerces; `===` does not. Use `===` everywhere except the deliberate
  `value == null` idiom.
- Closures retain access to their lexical scope after the outer function returns.
  Basis of private state, debounce, throttle, memoization.
- `this` is decided at call time: method call -> receiver, plain call -> `undefined`
  (strict) / global, `new` -> instance, `call/apply/bind` -> explicit. Arrows
  capture `this` lexically and cannot be rebound.

## The event loop

- One call stack + a macrotask queue (timers, I/O) + a microtask queue
  (promise callbacks, `queueMicrotask`).
- After each macrotask, the engine drains the **entire** microtask queue before
  the next macrotask.
- So `Promise.resolve().then(f)` runs before `setTimeout(f, 0)`.
- `async/await` is syntax over promises; `await` suspends the function and
  resumes as a microtask.
- Long synchronous work blocks rendering and input - chunk it or move it to a
  Worker.

## CSS layout

- Box model: content, padding, border, margin. `box-sizing: border-box` makes
  `width` include padding + border.
- Flexbox = one axis; Grid = two axes. Grid for page layout, Flex for a row/column.
- Specificity: inline > id > class/attr/pseudo-class > element. `!important`
  beats all - treat it as a smell.
- Stacking contexts: e.g. positioned + `z-index` (not `auto`), `transform`, `opacity < 1`, `filter`, `isolation: isolate`.
- Centre both ways: `display: grid; place-items: center`.

## DOM & events

- Events bubble target -> root; capture runs on the way down.
- Event delegation: one listener on a parent, read `event.target`. Cuts memory
  and covers children added later.
- `preventDefault` cancels default action; `stopPropagation` stops bubbling.
- Batch DOM reads then writes to avoid layout thrash.
- Use semantic elements (`button`, `nav`, `main`, `label`); a `div` with a click
  handler is invisible to keyboards and screen readers.

## Performance

- Measure first (Lighthouse, Performance panel). The bottleneck is usually a big
  bundle or an N+1, not CSS.
- Ship less JS: code-split, tree-shake, defer non-critical scripts.
- Images: correct dimensions, lazy-load below the fold, AVIF/WebP.
- Virtualise long lists; use `content-visibility` for off-screen content.
- Reserve space for async content to avoid layout shift (CLS).

## Async patterns

- Promise states: pending -> fulfilled/rejected, once.
- `Promise.all` fails fast; `Promise.allSettled` waits for all; `Promise.race`
  settles on the first.
- `await` inside a loop serialises - collect promises first, then `Promise.all`.
- Cancel fetch with `AbortController`.

## HTTP / browser

- CORS is a browser-enforced same-origin policy, not server-side security.
  Authenticate and authorize on the server.
- `localStorage`: sync, string-only, small. `IndexedDB`: async, structured.
- `Cache-Control` (max-age, no-cache) + `ETag` (conditional requests, 304).
- Status codes: 200 OK, 201 created, 204 no content, 400 bad request, 401
  unauthenticated, 403 forbidden, 404 not found, 422 validation, 429 rate
  limited, 5xx server.

## Want the full question banks?

These cheat sheets are the short version. The full packs have 360 questions per
topic with model answers, plus 5-day prep plans:

- [Frontend Developer Pack](https://cheatsheetkit.store/packs/frontend-developer/) (free sample)
- [React Developer Pack](https://cheatsheetkit.store/packs/react-developer/)
- [Go Backend Pack](https://cheatsheetkit.store/packs/go-backend/)
- [System Design Packs](https://cheatsheetkit.store/packs/system-design-core/)
- [Top 100 Behavioral Questions](https://cheatsheetkit.store/packs/behavioral-top-100/)

Full catalog: [cheatsheetkit.store](https://cheatsheetkit.store)

## License

MIT. Use these cheat sheets freely. The full PDF packs are licensed for personal
use only.
