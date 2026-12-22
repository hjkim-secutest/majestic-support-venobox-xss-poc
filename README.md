# Majestic Support — Unauthenticated Stored XSS via VenoBox Gallery Title (incomplete fix of 1.2.5)

Proof-of-concept and write-up for a stored DOM-based cross-site scripting issue in
[Majestic Support](https://wordpress.org/plugins/majestic-support/) (`majestic-support`),
a WordPress help-desk / support-ticket plugin by JoomSky.

- **CVE ID:** CVE-2026-133410 ([Wordfence Intelligence advisory](https://www.wordfence.com/threat-intel/vulnerabilities/id/c7bc9e8a-5763-4cc4-8514-9159a2680372))
- **Weakness:** CWE-79 Improper Neutralization of Input During Web Page Generation (DOM-based, stored)
- **CVSS 3.1:** `AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N` (6.1, Medium)
- **Affected:** `<= 1.2.5` &nbsp;·&nbsp; **Fixed:** `1.2.6` (released 2026-12-07) — **update to 1.2.6 or later**
- **Credit:** KHJ ([@hjkim-secutest](https://github.com/hjkim-secutest))
- **Disclosure:** reported to the Wordfence Intelligence vulnerability program on
  2026-11-17 (validated 2026-11-19), coordinated through Wordfence, and published
  on 2026-12-08 after the vendor released the fix.

> This repository is for educational and defensive-research purposes. All dynamic
> testing was performed locally against an isolated lab. Do not use it against
> systems you do not own or are not authorized to test.

## Background

1.2.5 (released 2026-11-12) fixed an earlier VenoBox lightbox XSS by adding
`MJTC_stripVenoboxBinding()` to the editor sanitizer. That function removes the
`venobox` class token and any `data-href` from user-authored content, so user
markup can no longer *start* a lightbox.

The sibling plugin from the same vendor, `js-support-ticket` 5.0.6, fixed the same
bug (CVE-2026-118046) more completely: it also changed the title sink to
`blocktitle.text(title)` and filtered which elements may join a gallery. Majestic
Support 1.2.5 did neither, so user markup can still *join* a lightbox that a
legitimate attachment link opens.

## Root cause

Line numbers are from 1.2.5.

1. **Sanitizer only strips the trigger class.**
   `modules/majesticsupport/model.php:3151` `getSanitizedEditorData()` →
   `:3173` `MJTC_stripVenoboxBinding()` removes `venobox` and `data-href`, but
   keeps `class="vbox-item"`, `data-gall`, `data-titleattr` and `title`
   (all allowed by `wp_kses_post`). Reply messages are saved through it
   (`modules/reply/model.php:191`).
2. **Stored reply is entity-decoded before output.**
   `modules/ticket/tpls/admin_ticketdetail.php:1610`
   `echo wp_kses_post(html_entity_decode($MJTC_reply->message));`
   A double-encoded value such as `&amp;lt;img …&amp;gt;` survives the save path
   and is rendered as `&lt;img …&gt;` inside the `title` attribute, which the
   browser decodes to the literal string `<img …>`.
3. **Legitimate attachment links open a gallery keyed by reply ID.**
   `admin_ticketdetail.php:1685`
   `<a data-gall="gallery-<replyid>" class="button venobox" …>` and
   `:3185` `jQuery('.venobox').venobox({ infinigall: true, … })`.
4. **Gallery membership is any `.vbox-item` with the same `data-gall`.**
   `includes/js/venobox.js:315-323`
   `items = $('.vbox-item[data-gall="' + thisgall + '"]');`
   An attacker-authored `<a class="vbox-item" data-gall="gallery-<replyid>">`
   becomes a gallery item even though it never had the `venobox` class.
5. **Title is taken from an attacker-chosen attribute and written as HTML.**
   `venobox.js:398` `title = destination.attr(destination.data('titleattr')) || '';`
   `venobox.js:716` `blocktitle.html(title);`

## Exploit

Preconditions: visitor ticketing is enabled (the default). No account is needed;
a registered subscriber can do the same through their own ticket.

1. As a visitor, open a ticket and add a reply with an **image attachment**.
   Note that reply's ID — it appears in the ticket page markup as
   `data-gall="gallery-<replyid>"`.
2. Add a second reply whose message contains the payload from
   [`poc/payload.html`](poc/payload.html), with `<replyid>` replaced
   (or generate it with `python3 poc/make_payload.py <replyid>`). The `href` must be
   any loadable image URL: VenoBox writes the caption only after the image loads:

   ```html
   <a class="vbox-item" data-gall="gallery-<replyid>" data-titleattr="title"
      href="/wp-includes/images/w-logo-blue.png" title="&amp;lt;img src=x onerror=alert(document.domain)&amp;gt;">ref</a>
   ```
3. A staff member or administrator opens the ticket in wp-admin, clicks **View**
   on the image attachment, then **Next** (or the arrow key) in the lightbox.
   VenoBox moves to the attacker's item and writes its title with `.html()`,
   so the script runs in the administrator's session (`wp-admin` origin), where it
   can, for example, create an administrator account using the page's nonces.

## Lab evidence

**2026-11-12 (1.2.5):** reproduced on a local Docker lab (WordPress +
majestic-support 1.2.5, loopback only). The payload reply was stored unchanged
apart from the double-decoding, and clicking View → Next in the admin ticket view
executed the `onerror` handler.

**2026-12-08 (1.2.6 retest):** same lab setup (WordPress 7.1.5, loopback only),
plugin zips from downloads.wordpress.org.

| Version | Case | Result |
|---|---|---|
| 1.2.5 | original payload | script runs (control) |
| 1.2.5 → 1.2.6 | payload stored under 1.2.5, viewed after upgrading | blocked |
| 1.2.6 | original payload stored under 1.2.6 | blocked |
| 1.2.6 | whole anchor entity-encoded | blocked |
| 1.2.6 | attacker item forced into the gallery by hand | blocked; title shown as text |

## Fix in 1.2.6

1.2.6 fixes the issue on the client side with two independent layers in
`includes/js/venobox.js`, each of which blocks the exploit on its own:

- gallery membership is limited to links the plugin itself initialised, so a
  user-authored `.vbox-item` no longer joins the lightbox;
- the caption is written with `blocktitle.text(title)`, so a title is shown as
  plain text.

The changelog also notes that `javascript:` / `data:` URLs are refused.

## Suggested fix (as reported against 1.2.5)

- Use `blocktitle.text(title)` in `venobox.js` (as js-support-ticket 5.0.6 does).
- Build gallery membership only from plugin-generated links (for example a
  plugin-only flag such as js-support-ticket's `jsstVenobox`), not from any
  `.vbox-item`.
- Strip `vbox-item`, `data-gall` and `data-titleattr` from user content, and stop
  calling `html_entity_decode()` before `wp_kses_post()` on stored messages.

## Timeline

| Date (UTC) | Event |
|---|---|
| 2026-11-12 | majestic-support 1.2.5 released; incomplete fix identified and lab-confirmed |
| 2026-11-17 | Reported to Wordfence Intelligence |
| 2026-11-19 | Validated; CVE-2026-133410 assigned |
| 2026-12-07 | majestic-support 1.2.6 released with the fix |
| 2026-12-08 | Fix verified in lab; Wordfence advisory and CVE-2026-133410 published |
