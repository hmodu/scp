# Test Coverage Analysis

## Current State

The codebase is a single-file static website (`index.html`) containing ~140 lines of embedded
JavaScript with **zero test coverage**. No test runner, test configuration, or CI pipeline exists.

All interactive behaviour lives in one `<script>` block (lines 973–1111 of `index.html`).

---

## JavaScript Behaviours Identified

| # | Feature | Lines | Notes |
|---|---------|-------|-------|
| 1 | Mobile menu toggle | 975–980 | `classList.toggle('active')` on `#nav-menu` |
| 2 | Smooth scroll navigation | 983–996 | `scrollIntoView` on all `a[href^="#"]` links; also closes menu |
| 3 | Logo upload | 1001–1023 | File picker → `FileReader` → replaces `#logo-placeholder` with `<img>` |
| 4 | `handleImageUpload(file, el)` | 1026–1036 | Sets `backgroundImage` via `FileReader`; validates `image/*` MIME |
| 5 | About-image click-to-upload | 1039–1048 | Calls `handleImageUpload` on selected file |
| 6 | Drag-and-drop on about image | 1051–1071 | `dragover` / `dragleave` / `drop` with visual feedback |
| 7 | Header scroll effect | 1078–1087 | Changes header background when `scrollY > 100` |
| 8 | Service card scroll animation | 1090–1110 | `IntersectionObserver` fades/slides cards in |

---

## Recommended Testing Strategy

### Tooling

| Tool | Purpose |
|------|---------|
| **Jest + jsdom** | Unit & DOM interaction tests (no browser needed) |
| **Playwright** (or Cypress) | End-to-end / visual regression tests |
| **jest-environment-jsdom** | Simulates the browser DOM inside Jest |

A minimal `package.json` + `jest.config.js` is all that is needed to get started.

---

## Priority Areas for New Tests

### Priority 1 — `handleImageUpload` (pure-ish utility)

This is the only function with a name and clear inputs/outputs, making it the easiest to unit test.

**Proposed tests:**
- Accepts a valid `image/png` file → sets `backgroundImage` on the target element.
- Accepts a valid `image/jpeg` file → sets `backgroundImage`.
- Rejects a non-image file (e.g. `text/plain`) → target element is **not** modified.
- Handles a `null` / `undefined` file gracefully → no crash.

```js
// Example (Jest + jsdom)
describe('handleImageUpload', () => {
  it('sets backgroundImage for a valid image file', async () => {
    const el = document.createElement('div');
    const file = new File(['data'], 'photo.png', { type: 'image/png' });
    await handleImageUpload(file, el);
    expect(el.style.backgroundImage).toMatch(/^url\(/);
  });

  it('does nothing for a non-image file', async () => {
    const el = document.createElement('div');
    const file = new File(['data'], 'doc.txt', { type: 'text/plain' });
    await handleImageUpload(file, el);
    expect(el.style.backgroundImage).toBe('');
  });
});
```

---

### Priority 2 — Mobile Menu Toggle

A regression here would visually break navigation on small screens.

**Proposed tests:**
- Clicking `#mobile-menu` once adds `active` to `#nav-menu`.
- Clicking again removes `active` (toggle behaviour).
- Navigating to an anchor link removes `active` (menu closes on nav).

---

### Priority 3 — Smooth Scroll Navigation

**Proposed tests:**
- Clicking an `a[href="#services"]` calls `preventDefault` (no page jump).
- `scrollIntoView` is called on the correct target element.
- Invalid/missing anchor (`href="#nonexistent"`) does not throw.

---

### Priority 4 — Header Scroll Effect

**Proposed tests:**
- At `scrollY = 0`, header has the gradient background.
- At `scrollY = 101`, header background switches to the `rgba(44, 95, 95, 0.95)` value.
- Scrolling back below 100 restores the gradient.

---

### Priority 5 — Logo Upload

This feature permanently mutates the DOM (replaces `#logo-placeholder` with an `<img>`), so a
regression could silently break the logo.

**Proposed tests:**
- After upload, `#logo-placeholder` no longer exists in the DOM.
- After upload, a `.logo-image` element is present with the correct `src` (data URL).
- Only image MIME types are accepted (the `input.accept` attribute is set correctly).

---

### Priority 6 — Drag-and-Drop on About Image

**Proposed tests:**
- `dragover`: `borderColor` changes to `#1a4040` and `transform` scales up.
- `dragleave`: styles reset to their initial values.
- `drop`: calls `handleImageUpload` with the dropped file; styles reset.
- `drop` with a non-image file: `handleImageUpload` rejects it; no background change.

---

### Priority 7 — Service Card IntersectionObserver Animation

**Proposed tests (jsdom mocking of `IntersectionObserver`):**
- All `.service-card` elements start with `opacity: 0` and `transform: translateY(20px)`.
- When the observer fires with `isIntersecting: true`, `opacity` becomes `1` and `transform` resets.
- Cards not yet intersecting remain hidden.

---

## Suggested File Structure

```
scp/
├── index.html
├── package.json
├── jest.config.js
└── tests/
    ├── handleImageUpload.test.js
    ├── mobileMenu.test.js
    ├── smoothScroll.test.js
    ├── headerScroll.test.js
    ├── logoUpload.test.js
    ├── dragAndDrop.test.js
    └── serviceCardAnimation.test.js
```

To enable unit testing, the JavaScript functions should be extracted from the inline `<script>`
block into a separate `app.js` module that can be imported by tests. The `<script>` tag in
`index.html` would then just do `<script src="app.js"></script>`.

---

## Quick-Start Checklist

- [ ] `npm init -y`
- [ ] `npm install --save-dev jest jest-environment-jsdom`
- [ ] Add `"test": "jest"` to `package.json` scripts
- [ ] Extract JS from `index.html` into `app.js`, export functions
- [ ] Write tests in `tests/` following the examples above
- [ ] Add a GitHub Actions workflow to run `npm test` on every push/PR
