Pagecraft WordPress 0.2.21

Theme Builder display conditions

- A display rule is no longer replaced by "Entire site" when the dialog is opened and saved. This happened when the rule pointed at something the list does not offer: a page in the Trash, a page beyond the hundred most recently changed, a term beyond the first fifty, deleted content, or a post type whose plugin is switched off. For an active header or footer it meant the template took over every page.
- Such a rule now shows as itself in the dialog, with "(in Trash)" when the content is in the Trash.
- "Add condition" still starts a new rule on the first choice and does not offer the entry that can no longer be chosen.
- A template that was already changed to "Entire site" this way is not changed back. Check Theme Builder for a template that lists "Entire site" unexpectedly.

Release validation requires hosted WordPress desktop/mobile acceptance for the packaged artifacts; local fixture and CI testing alone do not certify production hosting.
