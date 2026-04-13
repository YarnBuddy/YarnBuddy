YarnBuddy
The smart Chrome extension that helps knitters and crocheters find the best yarn deals, discover perfect alternatives, and calculate exactly what they need — all without leaving their favorite shop.
YarnBuddy lives in Chrome's Side Panel and activates automatically when you browse supported yarn shops. It reads the product page you're viewing, enriches the data with verified specifications from the Ravelry database, and gives you everything you need to make confident purchasing decisions.

Features
Smart Price Comparison
Finding the best price for a specific yarn shouldn't require opening six browser tabs. YarnBuddy automatically identifies the yarn you're viewing and checks whether the same product is available at a lower price in another shop.
The comparison works across major European yarn retailers including Wollplatz.de, LoveCrafts.com, Junghans-Wolle.de, and WoolWarehouse.co.uk. When you browse a product page, YarnBuddy normalizes the brand and product name, matches it against its local catalog of previously seen yarns, and surfaces any price differences. Results include a per-100-meter cost breakdown so you can compare value accurately, even when skein sizes differ between shops.
All data is stored locally on your device. YarnBuddy never sends your browsing history to external servers.
Yarn-Twin Matching
Sometimes the yarn you want is discontinued, out of stock, or simply too expensive. YarnBuddy's twin-matching algorithm finds alternatives that will behave similarly in your project.
The algorithm scores candidates across five weighted dimensions:

Material composition (highest weight) — matches fiber content by type and percentage, using a normalized taxonomy that handles both German and English fiber names.
Gauge — compares the stitch count per 10 cm with graduated tolerance. An exact match scores highest; yarns within 2 stitches still rank well.
Needle size — ensures the recommended needle size falls within a reasonable range.
Weight category — verifies the yarn belongs to the same standard category (Lace, Fingering, Sport, DK, Worsted, Aran, Bulky, Super Bulky).
Price — gives a bonus to alternatives that are more affordable.

Each candidate receives a score from 0 to 100. Only yarns that clear a configurable quality threshold are shown, ranked by relevance. The result is not a generic "similar yarns" list but a technically grounded recommendation that a knitter can trust for gauge-critical projects.
Project Requirement Calculator
Knowing the per-skein yardage is only half the answer. YarnBuddy's built-in calculator determines exactly how many skeins you need to complete a project.
The calculator supports two input modes. In yardage mode, you enter the total meters your pattern requires, and the tool divides by the skein length to give you a precise count (always rounded up — nobody wants to run out mid-project). In project mode, you select a project type (sweater, scarf, hat, blanket, socks) and enter your measurements. YarnBuddy applies standard yardage estimates for that garment type and adjusts based on the yarn weight category.
The result includes a total cost estimate, so you see not just "you need 7 skeins" but "7 skeins at 2.30 EUR each = 16.10 EUR total." Combined with the price comparison, this lets you calculate the full project cost across different shops in seconds.
Weight Compatibility Check
When you select a pattern that calls for DK-weight yarn but you're viewing a Worsted-weight product, YarnBuddy flags the mismatch. The compatibility check compares the yarn's gauge and weight category against standard ranges and displays a clear indicator: green for a match, yellow for adjacent categories, and red for a significant mismatch. This prevents one of the most common beginner mistakes in knitting.

Why Ravelry?
Yarn shops display product information inconsistently. One shop might list gauge as "22 stitches," another writes "22 M / 10 cm," and a third omits it entirely. Material composition can appear as "100% Merino Wool," "100% Merinowolle," or simply "Merino" with no percentage. This inconsistency is the core problem for any tool that tries to compare yarns across shops.
Ravelry's yarn database is the industry's most comprehensive and standardized source of truth. With data on over 300,000 yarns, maintained by a dedicated community of millions of fiber artists, it provides exactly what YarnBuddy needs:

Standardized weight categories — Ravelry classifies every yarn into well-defined categories (Fingering, DK, Worsted, etc.), which directly powers our twin-matching algorithm.
Verified gauge ranges — min/max gauge values that are community-validated, not just copied from a manufacturer's band.
Structured fiber content — fiber types with exact percentages in a consistent format, enabling accurate material-based matching.
Needle size ranges — standardized metric values that eliminate unit confusion.
Discontinuation status — knowing when a yarn has been discontinued allows YarnBuddy to proactively suggest alternatives.
Community ratings — aggregate quality signals from real projects, helping users make informed choices.

How YarnBuddy Uses the API
YarnBuddy uses the Ravelry API exclusively for read-only yarn specification lookups. The integration follows a lazy enrichment pattern:

When a user visits a yarn product page, the extension first reads the shop's own data.
It then queries the Ravelry API to find the matching yarn entry and retrieve its verified specifications.
The Ravelry data is used to fill in gaps (missing gauge, incomplete material info) and validate the shop's data.
Verified specs are cached locally with a 30-day TTL to minimize API load.

This approach means YarnBuddy typically makes one API call per unique yarn, not per page visit. A user who browses the same yarn across four shops generates a single Ravelry lookup, not four.
YarnBuddy does not:

Access user accounts, stashes, projects, or any personal Ravelry data
Display Ravelry content (photos, reviews, project galleries) within the extension
Redistribute or mirror Ravelry's database
Use Ravelry data for advertising, resale, or any purpose beyond enhancing the user's local yarn comparison experience


Privacy & Compliance
YarnBuddy is built with privacy as a foundational principle, not an afterthought.
Local-first architecture. All yarn data, comparison results, and user preferences are stored in the browser's local IndexedDB. Nothing is transmitted to external servers operated by YarnBuddy.
Ravelry API respect. API calls are rate-limited to a maximum of one request per second. Responses are cached locally for 30 days, and conditional requests (ETag/If-None-Match) are used for cache refreshes to minimize bandwidth. YarnBuddy will never perform bulk downloads or attempt to mirror the Ravelry database.
No tracking. The extension does not collect analytics, does not track browsing behavior beyond the supported shop pages, and does not transmit any user-identifiable information.
Minimal permissions. The Chrome extension requests only the permissions strictly necessary for its function: Side Panel access, active tab reading (limited to supported shop domains), and local storage.
Content Security Policy. The extension enforces a strict CSP (script-src 'self'; object-src 'self') that prevents any remote code execution.

Supported Shops
ShopRegionURLWollplatzDE/NL/ATwollplatz.deLoveCraftsEU/UKlovecrafts.comJunghans-WolleDE/ATjunghans-wolle.deWool WarehouseUKwoolwarehouse.co.uk
Additional shops are planned based on community demand.

Technical Overview

Platform: Chrome Extension (Manifest V3)
UI: Side Panel API — non-intrusive, always accessible alongside the shop page
Storage: IndexedDB for the local yarn catalog; chrome.storage.local for user preferences
Security: Strict Content Security Policy, no remote code execution, no innerHTML — all DOM operations use safe createElement/textContent APIs
Ravelry Integration: Basic Auth (read-only), lazy enrichment with local caching
Languages: German and English (full i18n support)


Development Status
YarnBuddy is in active development. The core features — price comparison, twin matching, and the project calculator — are functional. The Ravelry API integration is the current focus area, designed to elevate the data quality from "good enough" to "verified and reliable."
MilestoneStatusSide Panel UI with tab navigationCompleteShop scraping (4 shops)CompletePrice-per-meter badgeCompleteProject cost calculatorCompleteWeight compatibility checkCompleteLocal yarn catalog (IndexedDB)CompleteTwin-matching algorithmCompleteStarter catalog (70+ curated yarns)CompleteRavelry API integrationIn ProgressChrome Web Store submissionPlanned

About
YarnBuddy is a community-focused tool built by knitters, for knitters. It exists because buying yarn online should be fun and informed — not a spreadsheet exercise.
If you have questions about the project, the API integration, or would like to collaborate, feel free to open an issue or reach out directly.

This repository serves as the project's public-facing documentation. Source code is not published to protect proprietary matching algorithms.
