<!-- AUTO-GENERATED from packages/astro/src/packs/woo/components/ProductQa. Edit there, then run: npm --prefix packages/astro run gen -->

# Product Q&A

Visitor asks a question on a product page; AI answers using only the product description and admin-curated facts. No hallucinated specs.

## Manifest

```json
{
  "manifest_version": 1,
  "id": "woo-product-qa",
  "name": "Product Q&A",
  "description": "Visitor asks a question on a product page; AI answers using only the product description and admin-curated facts. No hallucinated specs.",
  "version": "0.1.0",
  "entry": "index.html",
  "isolation": "iframe",
  "display": {
    "modes": [
      "block"
    ],
    "default": "block"
  },
  "permissions": {
    "read": [
      "commerce",
      "ai",
      "user"
    ],
    "write": []
  },
  "commerce": {
    "providers": [
      "woocommerce"
    ],
    "endpoints": [
      "products"
    ]
  },
  "ai": {
    "max_tool_calls": 0,
    "timeout_seconds": 20
  },
  "runtime": {
    "sandbox": "strict",
    "external_origins": []
  },
  "bundleDefaults": {}
}
```

## Install

Upload this bundle as a zip via `wp-admin → DesignSetGo Apps → Add app`, or deploy with the CLI:

```bash
designsetgo apps deploy --path examples/woo-product-qa/
```

## Source

Generated from `packages/astro/src/packs/<pack>/components/<Component>/`. To edit, change the source and re-run `npm --prefix packages/astro run gen`.
