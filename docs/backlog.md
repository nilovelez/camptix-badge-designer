# Backlog

Ideas and pending work that belong to no milestone yet. Nilo decides if and when each one goes into a milestone (`docs/milestones.md`).

## Quick jumps in the attendee pagination

Buttons to go to the next attendee without a QR code, without a Gravatar, or with text that is cut, to review them before printing. Nilo moved it here from milestone 5: it will probably be done another way (October 2026).

## Canvas zoom

Planned for milestone 11, moved here by Nilo after bor0's review (November 2026). − and + buttons and a menu in the toolbar (Fit to view, as today, then 50%, 100% at real size, 200% and 400%), and Ctrl + wheel over the canvas only, to zoom towards the pointer (in Chrome and Edge this also gives trackpad pinch). No keyboard shortcuts for zoom, so the browser's own zoom keeps working in wp-admin (decided by Nilo: the basic tool, nothing delicate to maintain). When the badge does not fit, the canvas scrolls and Space + drag pans, except while typing in a field. View only: the design and the PDF do not change. The PDF background render needs a size cap at high zoom.

## Integration into WordCamp.org

Waiting for the WordCamp.org team (asked in WordPress/wordcamp.org#2286 on 2026-11-26: https://github.com/WordPress/wordcamp.org/issues/2286#issuecomment-7192242529). Two ways, their call:

- The original plan: a pull request that adds the editor to `camptix-badge-generator` as a folder inside that plugin (see "Name, and the road to WordCamp.org" in `docs/decisions.md`).
- The alternative Nilo proposed: keep Badge Designer as a standalone plugin, hosted on GitHub (or in the plugin directory if needed), installed on the WordCamp.org network as its own plugin. One codebase for both uses (below), nothing to keep in sync.

Either way, go through `docs/integration-tests.md` before it goes live on WordCamp.org.

## Standalone use without CampTix (decided by Nilo, November 2026)

From a request by Benni in #2286: his WordCamp prints each attendee's Wi-Fi username and password on the badge. The same plugin, installed on any WordPress site without CampTix, lets the organizer:

1. Upload the attendee CSV exported from CampTix, with any extra columns added (`wifi_user`, `wifi_password`…). The file goes to the Media Library: deleting it there, or deleting the site, deletes the data; no folders of its own.
2. Assign each column: the standard CampTix export columns are recognized, the rest are assigned by hand or left out. Assigned columns become text box variables.
3. Upload a new version to replace it, keeping the assignments when the columns match.

With CampTix active, as on a WordCamp site, the upload option never shows and the attendee list is never touched: the attendees come from CampTix as now. Today's CSV mode (`test-data/`, development only) becomes this. Releases of the standalone plugin as zips on GitHub (decided by Nilo). Not started: it needs Nilo's OK as a milestone.