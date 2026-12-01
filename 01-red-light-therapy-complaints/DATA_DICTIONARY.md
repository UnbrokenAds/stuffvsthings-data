# Data dictionary: data.csv (study 1)

Source: https://stuffvsthings.com/studies/red-light-therapy-complaints/ (snapshot 2026-11-29). The file starts with 5 comment lines (`#`: title, license, snapshot, definitions, method), then a header row, then 12 theme rows. Skip lines starting with `#` when reading (e.g. `pandas.read_csv(..., comment="#")`).

A **chip** is one complaint summary line stored for a product from a source. It is not a post or owner count. **Owner-side** = Reddit, Amazon, store/Trustpilot/BBB reviews. **Reviewer-side** = Google (press and review sites) and YouTube reviewer channels. No hands-on testing by Stuff VS Things.

| Column | Meaning |
|---|---|
| theme_code | Three-letter code of the primary theme (FIT, SUP, BLD, USE, OUT, BAT, REL, PRC, SKN, SHP, TRN, OTH) |
| theme | Theme name |
| definition | Codebook definition of the theme |
| chips | Complaint chips tagged with this primary theme |
| share_of_chips_pct | `chips` as a percent of all 1,797 chips |
| distinct_chip_texts | Chips counting identical text once |
| products_with_theme | Products (of 182) carrying at least one chip in the theme; breadth across the catalogue, not owner counts |
| share_of_products_pct | `products_with_theme` as a percent of 182 |
| owner_side_chips | Chips from owner-side sources |
| owner_side_share_pct | Percent of the 972 owner-side chips |
| reviewer_side_chips | Chips from reviewer-side sources |
| reviewer_side_share_pct | Percent of the 825 reviewer-side chips |
| chips_reddit, chips_amazon, chips_user_review, chips_google, chips_youtube | Chips by source (user_review = store/Trustpilot/BBB) |
| products_panel, products_mask, products_helmet_cap, products_wand, products_wrap | Products of that type with at least one chip in the theme |
| share_panel_pct, share_mask_pct, share_helmet_cap_pct, share_wand_pct, share_wrap_pct | Percent of products of that type (panels 49, masks 47, helmets/caps 40, wands 26, wraps 20) |

License: CC BY 4.0. Credit "Stuff VS Things" with a link to the study URL.
