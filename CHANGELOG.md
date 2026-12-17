# Changelog

## 1.1.0

- 120 new icons (72 outline and 48 solid), bringing the total to 515: 280 outline and 235 solid variants.
- New outline icons: `arrows-repeat-count-outline`, `arrows-repeat-outline`, `backward-step-outline`, `bacon-outline`, `barcode-outline`, `bed-outline`, `beer-mug-empty-outline`, `bell-active-alt-outline`, `bell-ring-outline`, `blender-phone-outline`, `bone-outline`, `booth-curtain-outline`, `bowl-food-outline`, `bowl-rice-outline`, `brain-outline`, `bread-slice-outline`, `burger-outline`, `cake-candles-outline`, `candy-cane-outline`, `caption-outline`, `caret-down-outline`, `caret-left-outline`, `caret-right-outline`, `caret-up-outline`, `carrot-outline`, `cart-outline`, `cart-plus-alt-outline`, `cart-plus-outline`, `cash-outline`, `cash-register-outline`, `cell-attributes-outline`, `chalkboard-outline`, `chalkboard-user-outline`, `champagne-glasses-outline`, `chart-line-down-outline`, `chart-mixed-dollar-outline`, `chart-mixed-outline`, `check-plus-circle-outline`, `cheese-outline`, `circle-minus-outline`, `circle-pause-outline`, `clapperboard-play-outline`, `clipboard-clean-outline`, `clipboard-list-outline`, `close-outline`, `close-sidebar-alt-outline`, `close-sidebar-outline`, `code-fork-outline`, `column-outline`, `command-outline`, `compress-outline`, `computer-speaker-outline`, `delete-column-outline`, `delete-row-outline`, `delete-table-outline`, `inbox-full-outline`, `incoming-call-outline`, `insert-row-after-outline`, `insert-row-before-outline`, `insert-table-alt-outline`, `insert-table-outline`, `laptop-file-outline`, `lemon-outline`, `lock-time-outline`, `sale-percent-outline`, `scale-balanced-outline`, `t-shirt-outline`, `toggle-header-cell-outline`, `toggle-header-column-outline`, `toggle-header-row-outline`, `tools-outline`, `truck-clock-outline`.
- New solid icons: `aws-solid`, `bacon-solid`, `bed-solid`, `beer-mug-empty-solid`, `bell-active-alt-solid`, `bell-ring-solid`, `blender-phone-solid`, `bone-solid`, `booth-curtain-solid`, `bowl-food-solid`, `bowl-rice-solid`, `brain-solid`, `bread-slice-solid`, `burger-solid`, `cake-candles-solid`, `candy-cane-solid`, `caption-solid`, `carrot-solid`, `cart-plus-alt-solid`, `cart-plus-solid`, `cart-solid`, `cash-register-solid`, `cash-solid`, `chalkboard-solid`, `chalkboard-user-solid`, `champagne-glasses-solid`, `cheese-solid`, `circle-pause-solid`, `clapperboard-play-solid`, `clipboard-clean-solid`, `clipboard-list-solid`, `close-sidebar-alt-solid`, `column-solid`, `computer-speaker-solid`, `css-solid`, `file-ppt-solid`, `folder-plus-solid`, `incoming-call-solid`, `laptop-file-solid`, `laravel-solid`, `lemon-solid`, `react-solid`, `reddit-solid`, `sale-percent-solid`, `scale-balanced-solid`, `t-shirt-solid`, `truck-clock-solid`, `twitter-solid`.
- README icon list updated with the new icons.
- CI now type-checks with TypeScript and runs with read-only repository permissions.

## 1.0.0

- Initial stable release of `@aw-ng/icons`.
- Reusable `Icon` React component for rendering SVG icons consistently across applications.
- Component props: `name`, `color` (default `#000`), `size` (default `24`), `weight` (default `1`) and `containerStyle`.
- 395 icons across two styles: 208 outline and 187 solid variants, each addressable by name (e.g. `bell-outline`, `paragraph-solid`).
- Raw SVG source files for every icon, alongside a name-to-component mapping for icon lookup.
- Unit and snapshot tests for the `Icon` component (Jest).
- ESLint and Prettier configuration.
- CI and build workflows via GitHub Actions.
- README with installation, usage, props reference and contribution guide.
