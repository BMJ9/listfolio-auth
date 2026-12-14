# Listfolio sign-in pages

Static pages published with GitHub Pages at https://bmj9.github.io/listfolio-auth/ (repository BMJ9/listfolio-auth).

- `etsy.html`: Etsy's OAuth only redirects to registered https addresses. Listfolio registers
  `https://bmj9.github.io/listfolio-auth/etsy.html` as its callback; the page forwards the query string
  (code and state) to `listfolio://etsy-callback`, which Listfolio's ASWebAuthenticationSession receives.
  It stores and sends nothing else. The PKCE code verifier never leaves the app, so the code alone is useless.

- `shopify.html`: the same hand-off for Shopify's authorization code grant, forwarding to
  `listfolio://shopify-callback`. The app verifies Shopify's HMAC signature and the state before using the code.

This folder is the source of truth; to change the live pages, update the BMJ9/listfolio-auth repository to match.
