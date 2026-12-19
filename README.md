# Yabu Translate

Visual translation for WordPress. Edit a phrase in your layout, keep drafts private, and approve the words visitors see.

**[Open the live demo and download the plugin](https://faiz46.github.io/yabu-translate/)**

## Start on staging

Requires WordPress 6.3+ and PHP 7.4+. Use maintained versions.

1. Upload the plugin ZIP through Plugins → Add Plugin → Upload Plugin and activate it.
2. Open Yabu Translate and select your source and target languages. Enable the floating switcher or add `[yabu_translate]` in a Shortcode block.
3. Open a public page or post, select text and enter a translation. Check all identical matches before approving. The menu appears after the first phrase is published.
4. Test logged out. Vary caches by `jy_lang`, skip logged-in requests and exclude `jy_edit` from caching.

Manual editing needs no API. Optional Google Cloud suggestions send the selected text to Google and can incur charges. Keep API keys outside this repository. Only approve public text. The client-side page script includes approved source and translated strings.

## Scope

The beta supports 18 language options, four switcher styles, private drafts, protected terms and reusable exact phrases. It translates initial text nodes on individual public pages and posts. Dynamic widgets, SEO metadata, archives and store products are outside its scope.

## Source and licenses

The self-contained landing page includes the WordPress plugin ZIP with editable PHP, JavaScript and CSS. Download and extract it to inspect the source. The plugin and site code use GPL-2.0-or-later. Flag icons by Panayiotis Lipiridis use MIT. DM Sans and Fraunces use the SIL Open Font License. Font and flag notices are embedded in the page.
