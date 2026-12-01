# stuffvsthings-data

Open data behind [Stuff VS Things](https://stuffvsthings.com) studies, released under [CC BY 4.0](LICENSE).

**Stuff VS Things** is an independent comparison site that does the Amazon, Reddit, YouTube and review-site research for the buyer, in one place, honestly. Published by Unbroken Ads LLC.

Every file here is the exact download offered on the live study page. Nothing else is held back or added.

## Independence

- We do not test products ourselves. Every study says what it is built from (owner posts, store and review-site reads, published certificates).
- No brand pays for a score, a ranking, a review or a placement. Affiliate commission never moves a score.
- No manufacturer sees a page before it goes up. Errors are corrected, not quietly left.

## Studies

| # | Study | Page | Published | Rows | Folder |
|---|---|---|---|---|---|
| 1 | What Owners Complain About Most in Red Light Therapy | https://stuffvsthings.com/studies/red-light-therapy-complaints/ | 2026-11-29 | 12 themes (from 1,797 complaint chips on 182 products) | [`01-red-light-therapy-complaints`](01-red-light-therapy-complaints/) |
| 2 | E-bike study | Coming: added after it is live and checked | - | - | - |

### Study 1: red light therapy complaints

- **Method:** read every complaint chip stored for the 182 red light therapy products listed on the site (panels 49, masks 47, helmets/caps 40, handhelds/wands 26, wraps 20). A 12-theme codebook was written before tagging. An AI model (Claude Sonnet) gave each chip one primary theme. Chips were counted by theme, with owner-side sources (Reddit, Amazon, store reviews) and reviewer-side sources (Google press, YouTube) kept apart, and products counted by type. An independent keyword check agreed on 64% of chips; a hand check of 50 random chips agreed on 48 (96%).
- **Limits:** chips are summary lines, not post counts; 665 of 1,797 state a count. 166 chip texts repeat across one brand's products, so product counts show breadth, not independent owners. One AI tagger plus a 50-chip hand check, no second human coder. Complaints only, not a satisfaction rate. Snapshot 29 Nov 2026.
- **Codebook:** the 12 themes and their definitions are in the `definition` column of the CSV and on the study page.
- **Data:** [`01-red-light-therapy-complaints/data.csv`](01-red-light-therapy-complaints/data.csv) (12 rows, one per theme) and its [data dictionary](01-red-light-therapy-complaints/DATA_DICTIONARY.md).

## How to cite

> Stuff VS Things. "What Owners Complain About Most in Red Light Therapy." 2026. https://stuffvsthings.com/studies/red-light-therapy-complaints/ (data: https://github.com/UnbrokenAds/stuffvsthings-data). CC BY 4.0.

Credit "Stuff VS Things" with a link to the study URL.

## License

[Creative Commons Attribution 4.0 International](LICENSE). Share and adapt with credit.
