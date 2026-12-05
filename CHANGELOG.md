# Changelog

All notable changes to fix-quera are documented in this file.

## v0.5.10 - 2026-12-05

- Redirect legacy Quera post links in emails to the post on the course page.
- Automatically redirect confirmed course 404 pages, including Next.js 404s, from `/course/{id}` to `/course/add_to_course/course/{id}/` instead of showing a registration link.
- Add a paired delay bucket. Set two keywords once (such as theory and practical), and the bucket automatically charges the greater delay in each matching pair. Unmatched assignments count individually; the course total and other buckets are unchanged.

## v0.5.9 - 2026-08-20

- Added a «ثبت‌نام در این کلاس» link on course pages that show Quera's 404 page for unenrolled users, pointing to the course registration (`add_to_course`) URL. The link is shown only — no automatic redirect.

## v0.5.8 - 2026-08-19

- Added a live delay (`تاخیر جاری`) for overdue assignments that have no final submission yet, shown on assignment badges next to a small ticking clock, in the assignment-page sidebar, in course totals, and as a lighter primary-colored segment on the delay budget bar that explains itself on hover.
- Kept the live delay separate from consumed delay and remaining capacity, so a budget is only charged once a final submission confirms the delay.
- Turned the live segment on the delay budget bar a faded red when the live delay would push the budget past its capacity, before any of it is confirmed.
- Prefilled the manual-delay dialog on assignment pages with the live delay instead of zero.
- Ordered the delay budget figures as `مصرف‌شده` then `باقی‌مانده`, matching the direction the bar fills.

## v0.5.7 - 2026-07-26

- Added the extension icon at 16px, 32px, 48px, and 128px sizes, with a transparent background so it sits on light and dark browser themes without a white tile.
- Included the icon files in Chrome and Firefox release archives.

## v0.5.6 - 2026-07-25

- Rewrote the README and extension description in English, grouped by what each feature is for.
- Added `docs/store-listing.md` with the canonical Chrome Web Store and Firefox Add-ons listing copy.

## v0.5.5 - 2026-07-11

- Rounded extra-time allowances down while continuing to round used delay up.
- Displayed extra-time allowances under three hours in minutes.
- Displayed deadlines within 24 hours as Persian-digit timestamps, with the date shown on hover; deadlines farther away keep the inverse presentation.
- Replaced zero-hour delay labels with `بدون تاخیر`, and used `بدون ارسال` when cached submission data confirms there are no final submissions.

## v0.5.4 - 2026-07-08

- Added Google Calendar prompt buttons on assignment pages and course assignment cards for normal and hard deadlines.
- Kept course-card Calendar prompts hidden after use until the assignment deadline signature changes.
- Stored deadline, hard-deadline, extra-time, and observed delay details in the existing assignment delay cache so incomplete cache entries are repopulated before use.
- Refined assignment delay badge coloring so zero-delay fresh values use the same fresh styling as non-zero values.

## v0.5.3 - 2026-07-07

- Added local assignment done state and manual assignment delay overrides.
- Made course assignment delay badges clickable and applied manual delay overrides to assignment badges, course totals, and delay buckets.
- Added assignment-page controls for editing effective delay and marking an assignment done with an `انجام شد` checkbox.
- Filtered done assignments out of Quera's upcoming-deadline widget.
- Updated assignment delay labels to distinguish final-submission delay from manual delay.

## v0.5.2 - 2026-07-07

- Refined extension UI to better match Quera's Chakra course pages and legacy assignment pages in light and dark themes.
- Changed the assignment-page deadline bar to a compact two-row layout, collapsed identical deadline/hard-deadline values into one label, and prefixed earlier deadlines with Persian daypart labels.
- Moved course assignment delay badges into the existing assignment metadata row with a vertical separator.
- Reduced delay text visual weight in submission tables and course assignment cards.
- Fixed course follow controls on client-side course navigation by preferring route and visible heading metadata over stale Next.js page data.
- Added documented Quera UI style guidance for future extension changes.

## v0.5.1 - 2026-07-04

- Reduced route poll interval from 2s to 500ms for snappier SPA navigation detection.

## v0.5.0 - 2026-07-04

- Added local per-course delay budget buckets in the `درسنامه‌ها` section.
- Added bucket creation and editing with optional title, keyword, days+hours capacity, and none/hour/day rounding.
- Matched assignments into buckets by keyword, with manual assignment include/exclude overrides.
- Showed bucket usage, remaining capacity, progress bars, stale/loading/error states, and overlap warnings.
- Moved bucket creation, editing, and assignment management into a modal with a simpler capacity field and member-only assignment controls.
- Simplified bucket cards and refined the modal capacity, rounding, and assignment-add controls.
- Kept delay bucket settings local in browser extension storage.

## v0.4.3 - 2026-07-04

- Added adaptive rate limiter for course delay fetches: starts at 1 req/sec, escalates to 1 req/2sec after 10s, 1 req/3sec after 30s, etc. De-escalates after 30s idle. Immediately escalates on 429/5xx responses.
- Added smart cache TTLs: 3 days for assignments past hard deadline, 1 hour for active assignments on course pages, 5 minutes on assignment pages, instant on submissions pages.
- Added hard-deadline detection from fetched submission page HTML to determine cache tier.
- Skipped fetch entirely for assignments whose deadline has not been reached yet.
- Added lazy delay cache enrichment on assignment and submissions page visits.
- Fixed input focus loss during background delay fetching by deferring DOM updates while the user is typing and updating badges in-place instead of tearing down and rebuilding.
- Broke MutationObserver feedback loop in course follow controls via render-key deduplication.
- Increased route poll timer from 1s to 2s and suppressed it while typing.
- Changed fetch cache policy from `no-store` to `no-cache` to allow browser 304 responses.

## v0.4.2 - 2026-06-29

- Fixed archived course deadlines leaking into the upcoming-deadline widget when the course list was viewed with the active filter.
- Stopped inferring a course's archived state from the selected course-list status filter, so a course referenced outside the current filter (e.g. in the deadline widget) can no longer be mislabeled as active.
- Made the stored archived flag sticky so a value inferred without page data can no longer overwrite a known archived state.
- Verified the Chrome release zip contents and compressed data.
- Verified Firefox 152.0.3 accepts the current temporary add-on manifest with `world: "MAIN"`.
- Documented compatibility checks and local follow-state default/reset behavior.

## v0.4.1 - 2026-06-29

- Added a compact calendar-check indicator on followed Quera course-list cards.
- Kept course follow/unfollow actions in each course card's three-dot menu.

## v0.4.0 - 2026-06-29

- Added local follow/unfollow controls for Quera courses.
- Filtered Quera's upcoming-deadline widget to show deadlines only for followed courses.
- Added local course follow preferences, course metadata, and assignment-to-course mapping storage.
- Defaulted active courses to followed and archived courses to unfollowed until manually overridden.
- Added a page-world `document_start` data filter so hard loads and Quera client-side route JSON can be filtered before rendering.
- Documented observed Quera course-list and course-detail data shapes for future development.

## v0.3.0 - 2026-06-24

- Added course-page per-assignment final-submission delay badges.
- Added course-page total delay display as `مجموع تاخیر`.
- Added local browser-extension cache for course delay results.
- Added throttled course-delay refreshes to avoid sending all Quera requests at once.
- Updated delay formatting to Persian digits and Persian duration text.
- Replaced Quera submission-table delay coefficient columns with `میزان تاخیر`.
- Added fallback submission delay calculation when Quera does not provide a delay column.
- Improved behavior on Quera client-side navigation so extension UI loads without manual reloads.
- Added Chrome and Firefox WebExtension packaging support.
