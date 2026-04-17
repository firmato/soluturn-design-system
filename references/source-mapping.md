# Source Mapping

This page maps the public Soluturn design-system artifacts back to the current implementation sources.

## Foundations

- token source: `theme.json`
- exported bridge source: `design-system/tokens.json`
- Figma token mirror: Soluturn Theme Design System library

## Component Mapping

| Public component | Current implementation source | Figma reference |
| --- | --- | --- |
| Site Notice | `patterns/site-notice.php` | `Marketing/Site Notice` |
| Header | `parts/header.html` + `style.css` | `Shell/Header` |
| Button | `theme.json` + `style.css` | `Components/Button/Primary`, `Components/Button/Large` |
| Accordion | `theme.json` + `style.css` | `Components/Accordion` |
| Text Input | `style.css` | `Components/Text Input` |
| Banner | `patterns/banner.php` + `style.css` | `Components/Banner` |
| Rating | `style.css` | `Components/Rating` |
| Masthead | `patterns/masthead.php` | `Marketing/Masthead` |
| Product Grid | `patterns/product-grid.php` | `Commerce/Product Grid` |
| Product Card | `patterns/product-grid.php` | `Commerce/Product Card` |
| Cart Layout | `woocommerce/cart/cart.php` | `Commerce/Cart Layout` |
| Cart Summary | `woocommerce/cart/cart-totals.php` | `Commerce/Cart Summary` |
| Post Meta | `parts/post-meta.html` | `Content/Post Meta` |
| Footer | `patterns/footer.php` | `Shell/Footer` |

## Figma Nodes

| Node | Component |
| --- | --- |
| `1:310` | Primary Button |
| `1:499` | Large Button Variants |
| `26:184` | Header |
| `26:321` | Accordion Item |
| `29:206` | Text Input |
| `29:1201` | Banner |
| `30:58` | Rating |
| `30:369` | Rating Summary Default |
| `30:594` | Rating Summary Link |
| `30:603` | Rating Summary Link Hover |

## Mapping Rules

- primary docs stay framework-agnostic
- implementation detail belongs here, not in the component front-door docs
- token updates should be reflected in both the public token exports and the mapped implementation source
