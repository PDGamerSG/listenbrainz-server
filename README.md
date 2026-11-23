# LB-2010 import cancellation screenshots

Captured on 2026-11-24 for https://github.com/metabrainz/listenbrainz-server/pull/4024.

- `before-cancel-import.png`: the original component requests the URL without its
  trailing slash. The real Flask route returns a 308 redirect without CORS
  headers. The browser reports a fetch error and the waiting import remains.
- `after-cancel-import.png`: the component at commit
  `9c7da19f178bbb26088412ee0ce8ab7d32715318` requests the canonical URL. The
  cancellation succeeds, the waiting import disappears, the success notification
  appears, and the separate completed import remains visible.

Both captures use the same synthetic `import-demo` account, one waiting Spotify
import and a separate completed ListenBrainz import containing 123 synthetic
listens. The green completed card is existing history, not the cancelled import.
No real account, token, uploaded archive or listening history was used.

## Scope of the local run

This is a controlled local Docker/browser harness using the actual
`ImportListens.tsx`, settings layout, navigation, footer and project styles. Its
frontend and API run on separate loopback ports so the browser enforces CORS.
The before version loads the original upstream component; the after version
loads the unchanged PR component. Toast notifications are kept open for capture.

The API uses the real Flask import blueprint, cancellation function and CORS
decorator. Authentication, database and file storage use synthetic fixtures;
listenstore availability and rate-limit wrappers are bypassed. These screenshots
are not a full importer, database, or external-service integration test.

Browser assertions also checked that a rejected cancellation still returns 404
with CORS headers, displays an error, retains both imports, and performs no commit
or file deletion. The original request performed no cancellation. The successful
request performed one simulated database commit and one simulated file deletion.

The screenshot harness and evidence are saved locally under
`LB-2010/verification/browser-*` and `LB-2010/verification/webpack.browser.cjs`.
The frontend was compiled with the existing Node 22.23.4 Docker image. No PR source
or test files were changed to capture these images.
