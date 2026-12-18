---
name: formidable-mcp
description: Create, query, and manage Formidable Forms via MCP — setup, forms, fields, repeaters, entries, views, styles, actions, workflows and approvals, applications, coupons, payments/subscriptions, membership levels and member/group/gift records, booking resources/staff, locations, services, schedules, availability, bookings and waitlists, WPML translations, landing pages, PDFs, templates, and MCP troubleshooting
---

## Overview

This skill covers all Formidable Forms work through the Formidable MCP adapter. It is self-contained and portable: everything needed to do the work correctly is in this file and the `references/` directory. Site-specific access details (credentials, URLs, local paths) belong in a local `scripts/frm-mcp.env` file beside the installed helper. The file is gitignored and stays separate from the shared skill instructions. After a plugin update, keep the connection file beside the current helper.

## Not connected yet? Start here

If the site has never been connected from this machine — no `frm-mcp.env`, no working MCP tool, or the first call fails on auth — **read `references/getting-started.md` and walk the user through it.** The usual route is two steps in WP Admin → Formidable → Settings → MCP: **Download frm-mcp.env**, then **Copy setup prompt** into the assistant. If the user pastes that prompt (it asks you to install the skill, move the newest `frm-mcp*.env` from Downloads, and run `frm-mcp-setup`), follow `references/getting-started.md` § "The two-step setup". `scripts/frm-mcp-setup` diagnoses each step automatically.

**Never ask the user for credentials.** Not in chat, not as a command to run, not "just paste it and I'll write the file". The application password reaches the machine as a file — downloaded from Formidable's settings, or typed into `frm-mcp.env` by the user. You may `mv` a downloaded file into place, but never open, `cat`, or quote it; otherwise you only confirm the file exists and run calls that read it. A password pasted into a conversation is in the transcript and must be rotated — so don't create that situation. Full reasoning in `references/mcp-protocol.md` § "Connecting".

## Routing: which reference to read

Read the reference file(s) for the task at hand BEFORE making MCP calls. Do not work from recall — these documents encode hard-won corrections; skipping them repeats solved mistakes.

| Task | Read |
|---|---|
| **First-time setup / "how do I connect this?" / auth failures on the first call** | `references/getting-started.md` |
| List/count forms, compare counts with the Forms screen, create/edit forms, add fields, field types & options, "Other" placeholders, form settings | `references/forms-and-fields.md` |
| **7.0 advanced settings** — submission counts/time periods, GDPR consent/retention, linked image choices, composite-field logic, date/time ranges, autocomplete | `references/advanced-settings.md` plus the relevant task reference |
| Repeaters (repeatable sections) or nested/embedded forms | `references/repeaters.md` — **always**, this is the most error-prone area |
| Entries (submissions), spam entries, views, field statistics | `references/entries-and-views.md` (spam: § "Spam entries") |
| **Choosing a view type, styling a view, or laying one out** — tables, card grids, column counts, view Custom CSS | `references/entries-and-views.md` § "Styling views", § "Grid views" and § "Table views" — **read before writing any view content**, see rule 9 |
| Nested views — showing a second form's related entries inside a view (parent/child, shared field) | `references/shortcodes.md` §7 `[display-frm-data]` → "Nested Views", plus view filters in `references/entries-and-views.md` |
| Styles / appearance / themes | `references/styles.md` |
| Email notifications, confirmations, webhooks | `references/actions.md` |
| Gated content — restrict private pages/posts/files/PDFs/Views behind a form submission, access tokens/links | `references/actions.md` (action + tokens) and `references/shortcodes.md` §5 (`[frm_gated_content]`) |
| Writing shortcodes — email/confirmation bodies, View content, form HTML, field defaults, conditionals, stats/graphs | `references/shortcodes.md` |
| Applications (Pro) | `references/applications.md` |
| **Workflows** — create/edit graphs, approvals, routing, templates, activation problems, inspect runs | `references/workflows.md` — read before creating workflow definitions. Requires the Workflows add-on with its abilities integration. |
| **Coupons / discount codes** — creating codes, percentage vs flat discounts, assigning a coupon to a form, usage limits, coupon status | `references/coupons.md` — **read before any `create-coupon`**, three required fields alone produce a coupon that never applies |
| **Payments** — payment/payment-gateway fields, Stripe/Square/PayPal/Authorize.net gateway actions, listing/refunding payments or cancelling subscriptions | `references/payments.md` — **never submit a test payment against a connected merchant account; verify by reading the action back, not by charging a card** |
| **Memberships** — create/edit levels, roles, approval requirements, terms, group seats; inspect memberships, groups, gifts and invitations | `references/memberships.md` — level CRUD plus read-only operational records; creating a level does not enroll a member or configure a payment action |
| **Bookings** — resources/staff, locations, services, weekly hours, service assignments, time-off, availability, booking records and waitlists | `references/bookings.md` — schedules and assignments replace the full set; booking/waitlist records are read-only; availability does not reserve a slot |
| **Translations** — WPML-backed form/field string translations (requires the WPML compatibility add-on + WPML active) | `references/translations.md` — `string_id` (source string) and `translation_id` (one language's translation) are different IDs, don't mix them up |
| **Form landing pages** — giving a form its own page, editing content/design, enabling or removing one | `references/landing-pages.md` |
| PDF downloads — `[frm-pdf]` links in views/pages/emails, entry/View PDFs, email PDF attachments, Dompdf rendering constraints | `references/pdfs.md` |
| Graphs/charts (`[frm-graph]`), stats, search — full treatment is in the shortcodes reference | `references/shortcodes.md` §8 |
| MCP setup, session protocol, abilities catalog, auth, errors | `references/mcp-protocol.md` |
| Form template XML import/export | `references/templates.md` |
| Something behaves wrong / MCP call fails unexpectedly | `references/gotchas.md` |

## Universal rules (apply to every task)

1. **MCP exclusively.** All creates/updates/deletes go through Formidable MCP abilities. Never fall back to the REST API, and never write to the database directly.
2. **Every field gets a label** (accessibility requirement — no label-less fields).
3. **Use specialized field types** — `name`, `email`, `phone`, `url` — not generic `text`, whenever the data has a specialized type.
4. **Option fields have minimums:** radio buttons ≥ 2 options, dropdowns ≥ 2, checkboxes ≥ 1. Always provide options at creation.
5. **If the form has a `submit` field, it must keep the highest `field_order`** so it renders last — re-check when appending fields. Note `submit` is **not** a `create-field` type (the enum rejects it): forms created via MCP have no submit field, and their button text comes from `update-form` `options.submit_value`. Older forms often do have one.
6. **`form_select` is never empty** on divider (repeater) and dynamic (data) fields — see `references/repeaters.md` and `references/forms-and-fields.md`.
7. **Verify after writing.** After creating or changing anything, verify via MCP reads (and browser inspection for rendering) before declaring success.
8. **Cache:** if fields don't appear in the form editor after API changes, it's almost always browser cache — hard refresh first; server caches are cleared automatically by the API (see `references/forms-and-fields.md` for the manual wp-cli cache clear if needed).
9. **Never inline-style a view, and never hand-roll a CSS grid.** Put semantic class names in the view content and the rules in the View Custom CSS setting (`options.listing_page_custom_css`, auto-scoped to the view) — never `style=` attributes repeated per entry, never a `<style>` block inside `content`. For tabular data create the view as **`type: "table"`** (columns are boxes in the `content` array — headers, responsive collapse, zebra striping and an editable column list come with it) rather than hand-writing `<table>` markup in a classic view; fall back to classic only for what a table view genuinely cannot express (`colspan`/`rowspan`, grouped headers, a `<tfoot>` totals row). For card/column layouts create the view as **`type: "grid"`** and set `options.grid_column_count`; do not build `display:grid` in a classic view's `before_content`, and do not try to set the column count from Custom CSS (Views writes it inline, so your rule silently loses). Frame styling — background, border, radius, padding, font size — belongs in a box's **`style` object**, not CSS: box 0 styles every card, a content box styles just that cell (the editor's "Cell Settings"). Both render inline, so Custom CSS cannot override them. Read `references/entries-and-views.md` § "Styling views", § "Grid views" and § "Table views" **before writing view content**; this is the single most commonly skipped rule here.
10. **Write markup like a person.** View content and form HTML get newlines and indentation — block tags on their own lines, nesting indented. Never emit one unbroken line of HTML. Keep inline runs unbroken though: a newline between inline elements becomes a `<br>`. See `references/entries-and-views.md` § "Write view content as readable HTML".
11. **Lay form fields out in rows.** Short related fields belong side by side via `field_options.classes` (`frm_first frm6` + `frm6`, thirds with `frm4`, etc.) — not stacked one per line. Long text, textareas, and uploads stay full width. See `references/forms-and-fields.md` § "Field layout".
12. **Keys in content, numeric IDs in settings.** Use field/form/view KEYS in shortcodes and entry payloads (`[preferred-shift]`, `[formidable id=my-form]`), and numeric field IDs in stored settings — conditional logic (`hide_field`; composite subfields use numeric ID plus suffix, e.g. `123_country`), `calc`, `form_select`, `in_section`, lookup fields, view `order_by`/`where`/`date_field_id`, and action settings like quiz `enable`. A key in a setting is **silently ignored**, not rejected. IDs in settings are import-safe (Formidable remaps them), so portability is not a reason to avoid them. Details and the full list in `references/repeaters.md` § "Keys in CONTENT, Numeric IDs in SETTINGS". Entry payloads accept either form at every level; the one structural rule there is that repeater ROWS must be keyed `i0`, `i1`, … (see § "Writing Entry Data for Repeaters").

## Version-aware settings

Core MCP abilities ship in Lite/Pro in 7.0; the API add-on is not required for them. If a documented endpoint is unavailable or an ability is missing, check whether Formidable or the add-on implementing it needs updating. Coupon abilities require Coupons v1.1 or later. Read `references/advanced-settings.md` for 7.0 settings and capability boundaries. New `field_options` merge with type defaults; updates merge with stored options, and nested arrays/maps are replaced as a whole. Use targeted payloads and verify saved values rather than copying unrelated settings from another form. Do not infer feature support merely because an options object was accepted.

For Lite/Pro 7.1+, consult the task references for setup readiness, spam moderation, form creation defaults, entry editing, container placement, field options, and After Payment updates. Check available abilities on older sites.
