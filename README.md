# LSU Moodle Theme Customizations

A collection of SCSS snippets and a JavaScript enhancement for improving the appearance, usability, and accessibility of LSU's Moodle sites. The styles are designed primarily for **Boost Union**, with LSU-inspired purple and gold, distinct light and dark palettes, understated gradebook category bands, improved navigation, and responsive course layouts.

> [!IMPORTANT]
> **This repository is not an installable Moodle theme or plugin.** The `.scss` files are theme overrides; the `.js` file is installed separately through Moodle's **Additional HTML** settings. Enable only the customizations appropriate for your site.

## Repository contents

The `main` branch contains **11 SCSS snippets** and **one JavaScript enhancement**.

| File | Scope | What it does |
| --- | --- | --- |
| [`lsu_accessible_colors.scss`](lsu_accessible_colors.scss) | Global | Defines light/dark LSU-inspired Moodle and Bootstrap color tokens; refines link, warning, activity-icon, form, alert, drawer, and YUI file-manager contrast and backgrounds. |
| [`lsu_gradebookrows.scss`](lsu_gradebookrows.scss) | Global | Refines grade-report stripes and hover behavior; uses subtle alternating purple/gold category-level backgrounds, seamless category/filler bands, and coordinated grade-item title colors. |
| [`lsu_table_highlights.scss`](lsu_table_highlights.scss) | Global | Improves dark-mode primary and hovered table rows, preserves danger-cell contrast in both modes, styles links/focus states, and separates scheduled-task rows. |
| [`lsu_siteadmin.scss`](lsu_siteadmin.scss) | Global | Compacts the Site/Course Administration tree, draws branch chevrons, adjusts item spacing, and adds light/dark keyboard-focus outlines. |
| [`lsu_hovermenubar.scss`](lsu_hovermenubar.scss) | Global | Turns user-navigation icons LSU gold on hover and gives them a brief `jiggle` animation. |
| [`lsu_qol.scss`](lsu_qol.scss) | Global | Refines dark-mode link underlines on hover, course-index/admin hover colors, drawer surfaces, section corners, SVG icon rendering, and selected badges. |
| [`dark_mode_icons.scss`](dark_mode_icons.scss) | Global | Uses the body text color for Font Awesome icons in dark mode and renders activity/course-index icon images white using a CSS filter. |
| [`lsu_mobile_drawers.scss`](lsu_mobile_drawers.scss) | Global | Moves drawer-toggle buttons near the top of mobile viewports (at Bootstrap's `md` breakpoint and below). |
| [`lsu_modal_width.scss`](lsu_modal_width.scss) | Global | Sets large/extra-large dialogs to `80vw`, centers the activity chooser, and removes a conflicting inner modal-content width limit. |
| [`lsu_course_header_full_width.scss`](lsu_course_header_full_width.scss) | Course | Gives eligible Boost Union course pages a full-width, **scrolling** banner and a grid-based layout with edge-mounted drawer toggles, fixed desktop drawers, and mobile drawer overlays. |
| [`lsu_section_header_delete.scss`](lsu_section_header_delete.scss) | Course | Hides `#courseheaderimage` in single-section course views. |
| [`lsu_tinymce_source_editor.js`](lsu_tinymce_source_editor.js) | Site-wide Additional HTML | Adds dark-mode contrast and syntax highlighting to TinyMCE's HTML source editor, including CodeMirror content inside its shadow DOM. |

Individual SCSS files retain their own metadata headers, author/license notices, and (where supplied) tested versions and browsers. The JavaScript file has its own installation comment.

## Compatibility and prerequisites

- A Moodle site using **Boost Union** or another theme with a compatible SCSS compilation mechanism.
- Administrator privileges to manage Boost Union SCSS snippets and, for the JavaScript enhancement, **Site administration → Appearance → Additional HTML**.
- The Bootstrap/Moodle SCSS variables and mixins referenced in the snippets. Examples include `$navbar-height`, `$drawer-left-width`, `$drawer-right-width`, `$gray-100`, and `media-breakpoint-down`.
- For `lsu_course_header_full_width.scss`, support for the CSS `:has()` selector and `subgrid`, together with the specific Boost Union course-header and drawer markup it targets.
- For `lsu_tinymce_source_editor.js`, a TinyMCE HTML source dialog exposing the CodeMirror host selector used in the script (`[id$="_codeMirrorContainer"]`) and an accessible shadow root.

The source headers reference testing on **Moodle 4.5.4** and **Moodle 5.3** for various snippets; some identify particular browsers, and some do not provide a tested-version statement. These declarations are *file-specific*, not a guarantee that every customization works unchanged across all Moodle, Boost Union, or browser versions.

## Install the SCSS with Boost Union

1. Download the desired `.scss` files. If using **Upload snippets** with a ZIP, create a ZIP containing the **SCSS files only**; the `.js` file is not an SCSS snippet.
2. In Moodle, open **Site administration → Appearance → Boost Union → SCSS snippets → Settings**.
3. Enable uploaded snippets, upload the SCSS ZIP, and save your settings.
4. Open **SCSS snippets → Overview**, enable the required snippets, and set their order if necessary.
5. Purge Moodle/theme caches if changes are not reflected, then test in light and dark modes and at desktop, tablet, and mobile widths.

A useful starting point is to load the general color overrides first, followed by the more targeted gradebook, table, navigation, and course-layout overrides. **Cascade order matters**: later snippets may override earlier rules. Introduce changes one at a time on a test site so regressions are easy to isolate.

For more information about the integration, see [Boost Union](https://github.com/moodle-an-hochschulen/moodle-theme_boost_union) and [Boost Union community snippets](https://github.com/moodle-an-hochschulen/moodle-theme_boost_union_snippets).

### Alternative: integrate SCSS directly into a theme

Selected files can be included in a custom SCSS-capable theme after any needed Bootstrap/Moodle variables and mixins are available. Load overrides after the styles they are intended to replace. Do **not** paste SCSS containing variables, mixins, loops, or nested selectors into a plain CSS-only field, and do not load the same snippet through two mechanisms.

`lsu_accessible_colors.scss` includes YUI file-manager overrides intended to take effect after Moodle's core styling. Keep that load-order requirement in mind if integrating it outside Boost Union's snippets feature.

## Install the TinyMCE JavaScript

**Do not upload `lsu_tinymce_source_editor.js` as a Boost Union SCSS snippet.** It must execute as JavaScript on Moodle pages.

1. Open [`lsu_tinymce_source_editor.js`](lsu_tinymce_source_editor.js) and copy its **entire contents**.
2. In Moodle, go to **Site administration → Appearance → Additional HTML**.
3. Paste the code into **Before BODY is closed** and save.
4. The file **already includes opening and closing `<script>` tags**. Do not wrap it in another pair.
5. Open an editing page, switch Moodle to **dark mode**, launch TinyMCE's **HTML source** editor, and confirm that the editor background, gutters, selection, HTML tags, and quoted strings have clear contrast.

The script watches for dynamically created source dialogs with `MutationObserver`, locates the CodeMirror editor inside its shadow root, and inserts contrast styles. It detects generated CodeMirror token classes at runtime so it does not rely on a single build-specific class name. Its changes are scoped to supported **dark-mode** source dialogs, rather than the ordinary TinyMCE editing surface.

**Maintenance note:** the code depends on TinyMCE/CodeMirror DOM structure. Re-test after editor upgrades. Its styles are inserted when an eligible dialog is detected in dark mode; switching theme modes while an existing source dialog stays open should be tested separately.

## Implementation notes

### Course header, drawers, and single-section pages

`lsu_course_header_full_width.scss` applies to **course-view pages** matching its Boost Union stacked-header-with-image and page-wrapper selectors. It uses CSS grid/subgrid and `:has()` to restructure the page while preserving Moodle's existing elements. Its purpose is to let the course banner **scroll normally with the page**, while desktop drawer panels and drawer toggles remain positioned independently.

- On wider viewports, showing a drawer changes its corresponding grid track instead of laying the drawer over the course content; the left and right toggles are fixed at the window edges.
- At widths below `992px`, the layout changes to drawer overlays with reduced banner height and adjusted title/navigation spacing.
- The banner receives a subtle bottom border: white in dark mode and `var(--bu-navbar-bg)` by default in light mode.
- The banner is hidden on `.single-section-page` views.

`lsu_section_header_delete.scss` independently contains the same single-section hiding rule. It can be enabled on its own when the full-width course-header layout is not enabled; using both is normally **redundant for that rule**.

`lsu_mobile_drawers.scss` adjusts the general mobile drawer-toggle position, independently of the more extensive course-layout styling. Check both snippets together on eligible course pages as well as dashboards, activity pages, and other non-course views.

### Gradebook and table styling

`lsu_gradebookrows.scss` applies category-level background colors to category and filler cells for levels 1–24. It intentionally restricts its `tr.heading` changes to grade-item header cells (`th.item`, `th.categoryitem`, and `th.courseitem`), leaving structural name/email header cells alone. It also limits changes to the actual grade-item title instead of overriding heading-cell borders, padding, and focus treatments.

`lsu_table_highlights.scss` supplies a separate set of general Bootstrap table rules. In dark mode it distinguishes `table-primary` rows from hover states, keeps `.table-danger` cells visibly distinct, and improves action-link readability. Light mode retains a danger highlight, while scheduled-task tables receive dark-mode row separators. Test grade-report tables when both table and gradebook snippets are active because their table selectors can overlap.

### Color, navigation, and icon behavior

`lsu_accessible_colors.scss` defines custom `--mds-*` and Bootstrap runtime tokens for light and dark modes, including typography, borders, feedback colors, focus rings, surfaces, and Moodle activity icons. It also adjusts the YUI file manager's alternating rows and dark-mode controls.

`dark_mode_icons.scss` globally changes Font Awesome colors in dark mode and applies white-rendering filters to selected activity/course-index images. `lsu_qol.scss` adds specific SVG handling for course sections and book content, including pluginfile-hosted SVG images. **Filters may remove semantic colors** from an icon or illustration; verify that affected assets still communicate their meaning.

`lsu_hovermenubar.scss` animates icons when navigation links are hovered. The current source does not include a `prefers-reduced-motion` exception, so consider reduced-motion behavior when evaluating accessibility.

`lsu_qol.scss` also removes outlines and box shadows from focused elements inside `.block`. Check keyboard focus visibility closely, since focus indication may need another rule to remain perceivable.

### Modal sizing

`lsu_modal_width.scss` changes `.modal-lg` and `.modal-xl` widths to `80vw` and explicitly sizes/centers the course activity chooser. It also applies a broad `.modal-content { max-width: 100%; }` override. Check dialogs on smaller viewports and in plugins that provide their own modal dimensions.

## Recommended regression checks

After changing snippets or Moodle/Boost Union versions, verify:

- **Theme modes:** pages in both light and dark mode; text, icon, link, alert, form-control, and focus contrast.
- **Gradebook:** grader report, user report, single view, nested category levels, tinted headers, alternating rows, heading cells, and hover/focus states.
- **Course layouts:** stacked course banner, single-section view, course index, block drawer, title/icon spacing, and page scrolling.
- **Responsive behavior:** drawer toggles, overlays, and expanded desktop drawers at both sides of the `768px` and `992px` breakpoints.
- **Navigation:** Site/Course Administration tree, menu hover animation, link underlines, hover backgrounds, and keyboard navigation.
- **Dialogs/editor:** large and extra-large modals, activity chooser, and TinyMCE HTML source editor (including empty source documents).
- **Tables and file manager:** highlighted/danger rows, scheduled tasks, YUI alternating rows, toolbar icons, and image previews.
- **SVGs:** course-section and activity images that contain meaningful colored detail.

These files are intended to **improve** accessibility; inclusion in this repository is **not** a WCAG conformance certification. Validate contrast, keyboard access, focus appearance, and responsive behavior against the actual site.

## Updating and troubleshooting

If a change does not appear, verify that the correct uploaded snippet is enabled, check the compiled styles in browser developer tools, and purge Moodle caches. If compilation fails, verify SCSS variable/mixin availability. If a layout breaks, disable the most recently enabled snippet first and inspect CSS precedence, matching selectors, and the site's `data-bs-theme` value.

For the TinyMCE JavaScript, check that the Additional HTML code was saved with exactly one outer pair of `<script>` tags, and that the active source editor still renders the expected CodeMirror host and shadow DOM. For the full-width course header, confirm that the page has the required stacked header/image and matching wrapper before expecting the layout rules to apply.

## Contributing

Issues and pull requests are welcome. Include the affected file, Moodle/Boost Union version, relevant browser/device, reproduction steps, and results in both light and dark modes. Screenshots are helpful for layout and accessibility changes. Preserve the existing source-file documentation, credits, and license notices.

## License and credits

Distributed under the **GNU General Public License, version 3**. See [LICENSE](LICENSE).

Source-file headers credit Robert Russo (2026), and several also include Louisiana State University copyright notices. See each file for its precise attribution and license terms. These are LSU-specific customizations, not a distribution of Moodle core or a standalone Moodle theme.

