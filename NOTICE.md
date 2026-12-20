# Font notices

Krigsvold code and design definitions are MIT licensed. The pinned Fontsource dependencies retain their own licenses:

- Roboto: OFL-1.1, @fontsource/roboto/LICENSE.
- Roboto Slab: Apache-2.0, @fontsource/roboto-slab/LICENSE.
- Roboto Mono: OFL-1.1, @fontsource/roboto-mono/LICENSE.

Verbatim license copies ship in dist/licenses/. fonts.css resolves local dependency assets through the consuming bundler and makes no Google Fonts or CDN request. Retain these notices when copying or redistributing font files outside npm's dependency layout.

The package includes no arms, badges, site content, tracking identifiers, consent policy, Material Icons, Bootstrap, or Material Kit code.

## Distribution provenance

Core-generated CSS and JavaScript carry the complete MIT notice and versioned package identity in a `/*!` license banner. CSS also provides namespaced design-system, version and license custom properties. Preserve legal comments when bundling or minifying and retain the full license notice in redistributed substantial portions. These markers make public adoption discoverable; they do not make network requests or collect telemetry. HTML metadata is optional and belongs to the host layout. Third-party assets retain their own notices.
