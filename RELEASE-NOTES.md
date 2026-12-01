Pagecraft WordPress 0.2.20

Page caches

- Saving a header, footer or other template now clears the site's page cache, so visitors get the change on their next visit. Before, cached pages kept the old header or footer until the cache expired on its own, which can take a week.
- The cache is also cleared when a template is restored to an earlier version, paused, moved to Trash or deleted, when its display rules or priority change, when the sitewide header or footer is chosen, and when Site Settings are saved.
- On LiteSpeed Cache, the signed-in person's own copy of each page is cleared too, so they see their change.
- Saving an ordinary page is unchanged: the cache plugin clears that one page, as before.
- The request goes to LiteSpeed Cache, WP Rocket, W3 Total Cache, WP Super Cache, SiteGround Optimizer and Cache Enabler. A host with its own cache can listen for the `pagecraft_clear_page_caches` action.

Release validation requires hosted WordPress desktop/mobile acceptance for the packaged artifacts; local fixture and CI testing alone do not certify production hosting.
