# Akira UI: shot list

Source: https://github.com/akira-io/akira-ui (@akira-io/ui), site https://ui.akira-io.com
How to shoot: browser window on the docs site (light theme unless stated), or the site run locally from main

Screens to capture and their status. Build or open it from an up-to-date main, demo data only, window-only `screencapture` on Retina, never cropped or edited. The post that uses a feature's shots goes in that feature's folder as `post.md` (written by Claude).

- [x] `overview/01-components-index.png`: The components index page on ui.akira-io.com, showing the size of the set. NEEDED BY Mon 16/11 16:00
- [x] `overview/02-blocks.png`: The same gallery scrolled to the Blocks section (brand logo, command palette, danger zone).
- [x] `overview/03-shells.png`: The same gallery scrolled to the Shells section (app content, app shell, content header).
- [x] `theming/01-default-purple.png`: A component page (e.g. Button) in the default Akira purple.
- [x] `theming/02-custom-brand.png`: The same page after swapping the brand with a single CSS import. Same framing as 01 so they work side by side.
- [x] `blocks/01-app-shell.png`: one of the application shells (sidebar, header, user menu).
- [x] `blocks/02-app-shell.png`: the App Shell page, its preview in the header layout.
- [x] `blocks/03-user-menu.png`: the App Sidebar preview with the user menu open (Settings, Log out).
- [x] `blocks/04-sidebar-collapsed.png`: the App Sidebar preview with the sidebar collapsed to icons.
- [x] `blocks/05-usage.png`: the App Sidebar page scrolled to Usage, the imports and the AppSidebar snippet.
- [x] `data-table/01-row-actions.png`: The data table with the row actions menu open and the pagination and rows-per-page controls visible, built from main. Optional `data-table/02-accessibility.png`: the browser accessibility inspector showing the named controls.
- [x] `tour/01-product-tour.png`: A product tour step from the blocks open over a demo page (the tour popover with its step counter and Next button).
- [x] `tour/02-last-step.png`: The same tour on its last step, "2 of 2" with Previous and Done.

## Weekly check 01/01 (main, 24/12 to 01/01)

Build the docs site locally from main (these fixes may not be on ui.akira-io.com yet).

- [ ] `spacing/01-card-padding-sizes.png`: the Card page (or a demo page) with three cards side by side at padding sm, md and lg, each with the same inset on all four sides (before the fix sm was 16 by 24 and lg 32 by 24) (#309, eb717a2).
- [ ] `spacing/02-stacked-labels.png`: lesson "an inline label ignores space-y": a settings block (SettingsField / ToggleRow) in a small card, each label on its own line with the declared gap to its control and the field flush with the card's margin; browser inspector open on one label showing it is a block element (#309, 62932e1, e60e4df).
