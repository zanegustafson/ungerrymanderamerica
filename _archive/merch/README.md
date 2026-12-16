# Merch archive

The merch store was taken offline and removed from the site on 2026-12-15 (check git log for the exact commit).
Everything needed to bring it back is here. Files end in .txt on purpose, so this folder can't be opened as a live page.

## Fastest restore: from git
The last commit that still had merch everywhere is tagged `merch-last-live`.
- See the old site:        git show merch-last-live:index.html
- Restore one file:        git checkout merch-last-live -- merch/index.html
- Compare to now:          git diff merch-last-live -- index.html

## Manual restore, step by step
1. Merch page: copy merch-page_index.html.txt to merch/index.html and merch-redirect_merch.html.txt to merch.html (the current files in those spots are redirects to the home page).
2. CSS: paste the rules from css-removed-rules.css.txt back into styles.css.
   - Put the "Merch Section" block back above the "Book Feature" block.
   - Restore the .support-btn--merch rule next to the other .support-btn rules.
   - Restore the .support-tier--merch rules (placement, background, text color) in the Support page section.
   - Re-add .support-tier--merch to the 720px rule that sets grid-column: auto.
   - Restore the .merch-grid rules in the two small-screen media queries.
   - Support page grid: set .support-tier--book back to `grid-column: 2 / span 2` so the Book and Merch tiers sit side by side. It was changed to `3 / span 2` to center the Book tier alone.
3. Home page (index.html): paste home-merch-section.html.txt just above the line `<!-- SUPPORT SECTION -->`, and home-shop-merch-button.html.txt after the "Buy the Book" button inside `<div class="support-buttons">`.
4. Support page (support/index.html): paste support-page-merch-tier.html.txt after the Book tier, inside `<div class="support-grid">`.
5. Navigation and footer, on every page:
   - Desktop nav:  <li><a href="/merch/" class="nav-link">Merch</a></li>   (after the About item)
   - Mobile nav:   <a href="/merch/" class="nav-link">Merch</a>              (after the About link)
   - Footer links: <a href="/merch/">Merch</a>                               (after the About link)
   - Footer "Support the Work": <a href="https://ungerrymander-america.myshopify.com/" target="_blank" rel="noopener">Merch Store</a>   (after "Buy the Book")
   - Generator: build-states/generate.ps1 (desktop and mobile nav) and build-states/footer.html (footer) need the same lines, then re-run the generator so the 52 state pages match.
   A find and replace on `About</a>` in the nav and footer blocks does most of this; the git tag above shows the exact original lines.
6. Images: the files in images/Merch/ were left in place.
7. Before relaunch, check the Shopify product links and prices in home-merch-section.html.txt. They are the ones from when the store closed.