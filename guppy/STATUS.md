# Status

Milestones 0 to 9 are done: a visual badge editor in the WordPress admin that reads CampTix attendees live and generates the print-ready badges PDF in the browser, and a public Playground demo. Milestone 9 waits for Nilo's review.

Milestone 10 (present it) is almost done: user guide on GitHub Pages, README, proposal issue WordPress/wordcamp.org#2286 (PR #2278 was closed in its favor), translatable editor, folded badges. The Make/Community proposal post is waiting to be published.

Milestones 11 and 12 answer bor0's two reviews in #2286 and wait for Nilo's review. After milestone 12, also: lanyard hole mark on by default, custom text colors, Badge Designer after Setup in the Tickets menu, inactive Font Library fonts documented as usable, sandbox pinned to the current wordcamp.org production commit. Nilo posted the summary in #2286.

Milestone 13 (names in other scripts, from bor0's third review) is done and published: automatic fallback to Inter and installed Noto fonts, a checklist of fonts to install, WordPress 7.0 minimum, new guide screenshots.

The call for testing ran on the Make WordPress Community blog from 2026-11-06 to 2026-11-20, with feedback in #2286. On 2026-11-26 the WordCamp.org team (bor0) agreed to run Badge Designer as a standalone plugin, hosted in the WordPress.org plugin directory (WordCamp.org pulls plugins through `svn:externals`), keeping compatibility with CampTix. Next: the standalone use without CampTix (attendee CSV in the Media Library), a default badge design and SVN deployment, all before publishing. Nilo's review of milestones 9 to 13 is still pending.

## Log

Newest entries first. One per work session, brief.

- 2026-11-26: WordCamp.org agreed to a standalone plugin in the WordPress.org directory. Backlog updated with what comes before publishing (standalone CSV mode, default design, SVN deployment).

- 2026-11-06: Milestone 13 done (names in other scripts: Indic editor fix, fallback fonts, font checklist, WordPress 7.0). Call for testing published on Make/Community, feedback until 2026-11-20.
- 2026-11-05: Milestones 11 and 12 done (bor0's reviews), plus hole mark on by default, custom colors, menu position, new wordcamp.org pin. Paused waiting for feedback in #2286.
- 2026-11-02: Milestones 8 and 9 done; milestone 10 almost done (guide, README, issue #2286, translatable editor, folded badges; Make post pending). Milestone 11 planned.
- 2026-10-31: Milestones 1 to 7 done, from the CSV reader to PDF generation and design export. Renamed to CampTix Badge Designer; repo moved to nilovelez/camptix-badge-designer. Milestones 8 and 9 proposed.
- 2026-10-31: guppy/STATUS.md created.
