# KRC Rock redesign catalog

These public files supply the KRC Rock preview. Edits here are for the redesign only. Keep customer records, private pricing, access keys and internal inventory out of this repository.

| File | Contents |
| --- | --- |
| `master-products.json` | Product names, descriptions, categories, image links, options, estimate units and architectural details |
| `master_attributes_widget.json` | Existing product specifications, coverage references, uses and installation notes keyed by product ID |
| `krc_spec_sheets_master.json` | Downloadable PDFs by product ID and category, plus standalone documents |

## Editing a product

1. Locate the product by its unique `id`. Match the category as well as the name. Indian Black pavers and Indian Black ledger panels have separate records.
2. Keep the ID and relative site path stable. Check units, sizes and packaging against the current KRC listing. Keep image and PDF links on the KRC asset host.
3. Use `shortDesc` for a brief description and `bestFor` for applications. For a new specification, use the existing two-paragraph field format. Never copy pricing or stock from an older export.
4. Link a verified document by its exact `productId`. A null value keeps a standalone PDF in the library without assigning it to the wrong product.
5. Check the preview listing, measurements and quote after editing. The browser can briefly cache a previous revision.

Coverage references may use a different unit from the estimator. Never infer a standard Super Bag capacity. A blank field indicates that KRC should confirm that detail. Finish images and manufacturing options still require corresponding assets and configuration in the site editor.
