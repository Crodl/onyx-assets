# ONYX Assets

Public runtime model downloads for ONYX games. Game source, server code and credentials are not included. ONYX-owned artwork and models are available for non-commercial artwork, fan art and private local experimentation under the [ONYX Fan Art and Personal Use License](LICENSE). Production and commercial use require permission. [Third-party materials](THIRD_PARTY_NOTICES.md) retain their original terms.

The `Images/` tree contains only previously public Clash and Game Room web
images (including public practice-game artwork). Its independent SHA-256
manifest is `image-manifest.json`. Private question banks, ranked-location
source art, editable masters, credentials and player content are excluded.

The Media/ tree contains approved game-ready models and silent spotlight videos.
Runtime/Clash contains compiled public-client JS/CSS only, governed by the separate [runtime notice](RUNTIME_LICENSE.md); not editable source, server code or source maps.

### Precompressed Clash runtime companions

`RuntimeBrotli/<runtime-version>/Runtime/Clash/` retains the exact public
Brotli companions for the corresponding hashed JavaScript and CSS. The
`runtime-brotli-manifest.json` records both compressed and original hashes
and sizes. When publishing the complete Pages tree, preserve these immutable
companions at `/<runtime-version>/Runtime/Clash/<hashed-file>.br`, in addition
to the original two runtime files and every older snapshot. Verify identity
bytes and decompression back to the original before serving. Normal .js and
.css URLs retain their existing content types and immutable/CORS headers.
