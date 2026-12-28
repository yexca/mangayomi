## Added

- **Settings → Appearance → Loading long lists** switches the library, series,
  and author lists between infinite scroll and pages. Pages keep the page
  number in the address, so going back returns to the same page.

## Changed

- Infinite-scroll lists skip rendering for cards outside the viewport and keep
  at most five pages cached after you leave them, which reduces work and
  refetching on large libraries.

## Fixed

- Pressing `Esc` while the reader settings are open closes only the settings
  instead of also leaving the reader.
- The `←`, `→`, `Page Up`, and `Page Down` keys turn exactly one page or pair in the
  documented direction while the reader's page slider has focus, which it keeps
  after a click or drag. The slider also ignores browser shortcuts such as `Alt+←`.
- `Space` presses the reader button that has keyboard focus instead of turning the
  page.
- Screen readers announce the reader's page slider by name, with the page numbers
  shown on screen.

## Security

- The server builds with Go 1.27.5, which carries the standard library fixes
  for an HTTP/1 server crash in `net/http`
  ([GO-2026-6859](https://pkg.go.dev/vuln/GO-2026-6859)), excessive memory use
  when decoding JSON
  ([GO-2026-7038](https://pkg.go.dev/vuln/GO-2026-7038)), and CPU and
  connection-pooling issues in the `net/http` client
  ([GO-2026-7049](https://pkg.go.dev/vuln/GO-2026-7049),
  [GO-2026-7051](https://pkg.go.dev/vuln/GO-2026-7051),
  [GO-2026-7052](https://pkg.go.dev/vuln/GO-2026-7052)).
