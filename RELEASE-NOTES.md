Pagecraft WordPress 0.2.26

Status and site output

- Status now lists an imported header or footer as "Update available" once the site has its own design styles, which a Site Settings save writes. Until now those styles could replace the colours and text sizes set on an imported header or footer with the site's general text styles, and nothing in WordPress pointed to a repair.
- "Update site output" repairs such a header or footer: it gets its own stylesheet, which loads after the site's design styles. A freshly imported site that has not saved Site Settings is still shown as up to date.

Release validation requires hosted WordPress desktop/mobile acceptance for the packaged artifacts; local fixture and CI testing alone do not certify production hosting.
