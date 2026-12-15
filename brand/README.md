# Brand and report assets

`utquality.png` is the official transparent logo downloaded unchanged from [UTquality's website](https://www.utquality.eu/img/utq_logo_transparent-min.png) on 2 November 2026. Dimensions: 3530 × 1440 px. It replaces the older low-resolution logo previously extracted from the example PDF, and is shared by the application and PDF exports.

`favicon.png` is the site's official [square favicon](https://www.utquality.eu/img/utq_logo_square-min.png), downloaded unchanged on the same date. Dimensions: 1440 × 1440 px. The website's `shortcut icon` link identifies this asset; the app links it as its PNG favicon.

`report-font.woff` is the static Latin Inter Regular font from the installed `@fontsource/inter` package (`files/inter-latin-400-normal.woff`). The report uses static Inter because PDF font subsetting failed with the variable font. The original OFL license is included as `FONT-LICENSE`. The application UI continues using Inter Variable.

The original PDFs and Word media remain reference material under `examples/`; report drawings are generated from numerical inputs and are not copied screenshots of those diagrams.
