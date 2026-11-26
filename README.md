# LB-1409: Label artist links on album pages

Captured from the local Docker frontend using the real AlbumPage, Navbar, Footer,
link components, and production Sass. Both desktop images use the same public
metadata snapshot of the album reported in LB-1409:
https://listenbrainz.org/album/d10872cf-5399-465e-bb20-9db7fc724c02/

- before-artist-links.png: original AlbumPage at upstream c4d8d488f95e01dda9a19dc2890e6fc1d5a1a00f.
- after-artist-links.png: AlbumPage with the LB-1409 label and separated MusicBrainz button.
- after-artist-links-mobile.png: fixed page at a 390 x 844 CSS viewport.
- after-artist-links-dark.png: fixed page with the site's dark theme.

Desktop CSS viewport: 1440 x 1000. PNG files use the preview tool's output size.
No image editing or generated imagery was used.

The frontend fixture preloads the public album JSON into React Query. Reviews are
empty and other API responses are stubbed. This validates rendering and link
metadata; it does not validate production backend/database behavior or external
services. The original artist relationship URLs and album MusicBrainz destination
are unchanged. Cover art was loaded from its public Cover Art Archive image.

The code contribution is kept separate from this screenshot-only branch.
