# Contributing to NOW Campaign Storefronts for WooCommerce

Thank you for helping improve NOW Campaign Storefronts for WooCommerce.

## Principles

NOW Campaign Storefronts must not create a second source of truth for WooCommerce products, inventory, carts, discounts, orders, or refunds. Changes should preserve WooCommerce as the commerce and financial authority.

## Before opening a pull request

- Keep changes focused and avoid unrelated refactors.
- Sanitize input, verify nonces/capabilities, and escape output according to WordPress standards.
- Preserve WooCommerce HPOS compatibility.
- Test simple products and purchasable variations.
- Test Campaign Price together with WooCommerce coupons and store pricing rules.
- Test cart/session isolation, checkout, attribution, reporting, and partial refunds when relevant.
- Check responsive storefront behavior when changing presentation code.
- Do not include customer data, production databases, credentials, paid plugins, themes, or local environment files.

## Syntax checks

Run PHP syntax checks over the plugin PHP files and `node --check` over JavaScript files before submitting changes.

## Integration tests

Clone this repository as `wp-content/plugins/now-campaign-storefronts` on a disposable WordPress site with WooCommerce active. From the WordPress root, run the relevant WP-CLI checks in `tests/`. For example:

```sh
wp eval-file wp-content/plugins/now-campaign-storefronts/tests/campaign-editor-save.php
wp eval-file wp-content/plugins/now-campaign-storefronts/tests/campaign-stock.php
```

Keep local site files under the ignored `.dev/` directory and maintainer notes in an ignored `AGENTS.md` or `*.local.md` file.

## Build an installable ZIP

From the repository root, use the committed source to create a ZIP for a test installation:

```sh
mkdir -p dist
git archive --format=zip --prefix=now-campaign-storefronts/ \
  -o dist/now-campaign-storefronts.zip HEAD \
  LICENSE assets src templates now-campaign-storefronts.php readme.txt
```

## Security issues

Do not open a public issue for a suspected vulnerability. Follow SECURITY.md.
