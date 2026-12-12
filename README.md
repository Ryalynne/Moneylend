# MoneyLend

A mobile-friendly borrower tracker designed for iPhone. It stores records in the browser's local storage and works offline after the first load.

## Weekly tubo rule
- ₱100 for every ₱500 borrowed, per week.
- The borrowing date counts as Week 1.
- Every additional 7 elapsed days increments the week.
- Tubo is calculated against the original principal.
- Payments reduce the outstanding balance.

Formula:
`weeks = floor(days_since_borrowed / 7) + 1`
`weekly_tubo = principal / 500 * 100`
`outstanding = principal + (weekly_tubo * weeks) - payments`

## Publish with GitHub Pages
In the repository, open **Settings → Pages**. Under Build and deployment, choose **Deploy from a branch**, select **main** and **/(root)**, then Save.

After deployment, open the Pages URL in Safari on your iPhone, tap Share, then **Add to Home Screen**.

## Data and backup
Records stay on the iPhone/browser that created them. Use **Export backup** regularly. **Import backup** replaces the current records with the selected backup. Clearing Safari website data can erase locally stored records.
