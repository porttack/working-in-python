% DRAFT NOTES, delete before publishing
% - Written by Claude, 2026-12-13, from an audit of the built site (the gh-pages branch): every page's scripts, stylesheets and images, and the browser-storage calls in its theme scripts. Modeled on the policy at learn.porttack.com/privacy/. The FERPA and children's wording is simplified from that policy and not reviewed by a lawyer; those are legal claims for you to confirm.
% - What I found: no analytics, forms or cookies of our own; the footer loads a Creative Commons badge image from i.creativecommons.org on every page; five chapters load MathJax from cdn.jsdelivr.net; two chapter pages show pictures hot-linked from github.com/AllenDowney/ThinkPython; the theme keeps light/dark choice, sidebar width and scroll position and a few other display items in browser storage; the live notebook (JupyterLite) keeps your notebooks in browser storage.
% - Not checked: what JupyterLite and the pydata theme store beyond the keys I found by searching their scripts; how GitHub, jsDelivr or Creative Commons log requests; the Colab and Codespaces links, which are links only.
% - This page is also the one to mirror into learn.porttack.com/working-in-python/ the next time that mirror is updated.

# Privacy Policy

Effective date: December 13, 2026

## Short version

This site does not collect, store, or transmit any personal information from anyone who visits it. There are no accounts, no forms, no analytics or tracking scripts, and no cookies of its own.

A few things are worth knowing. The live notebook on the "About Jupyter Notebooks" page keeps your work in your own browser. The site remembers display choices (such as light or dark mode) in your browser. And a few pages load a picture, a logo or math-display code from another site. Each is explained below.

## Why that is true, technically

This site is built with [Jupyter Book](https://jupyterbook.org/) and published through [GitHub Pages](https://pages.github.com/). Every page is compiled once into a plain HTML file, and GitHub serves those files to every visitor. There is no server-side application and no database run by this site. The source is public in the repository at [github.com/porttack/working-in-python](https://github.com/porttack/working-in-python), so anyone can check this policy by reading it.

## What is not on this site

- No user accounts or login of any kind
- No analytics (for example, Google Analytics), tracking pixels, or advertising code
- No forms, comment sections, or file uploads
- No cookies used to identify, track, or recognize you across visits or across sites

## Live notebooks (JupyterLite)

The "About Jupyter Notebooks" page embeds [JupyterLite](https://jupyterlite.readthedocs.io/), a Python environment that runs entirely inside your browser tab using WebAssembly. There is no server-side Python anywhere. When you run a cell, the computation happens on your own device.

To let you keep your work between visits, JupyterLite stores your notebook files and workspace settings in your browser's own local storage, mainly `IndexedDB` and `localStorage`. That storage stays on your device, is scoped to this site's address so other sites cannot read it, and is never sent to this site, the teacher or GitHub. You can clear it any time through your browser's site settings, which resets your saved notebooks in that environment. (Its underlying code can look for a `_xsrf` cookie when talking to a real Jupyter server. There is no server here, so that check does nothing and carries no information about you.)

## What the site remembers in your browser

The book's theme keeps a few display choices in your browser's local storage so they are still there next time: whether you chose light, dark or automatic mode, how wide you made the sidebar and where it was scrolled, which tab you picked on pages that have tabbed code, and whether you closed a banner. Searching highlights your search words on the page you open, using your browser's session storage, which is cleared when you close the tab. None of this is sent anywhere, none of it is a cookie, and you can clear it through your browser's site settings.

## Other sites that pages load files from

- **Creative Commons.** The footer on every page shows a Creative Commons license badge, which is a small image loaded from i.creativecommons.org. Loading it tells that site your IP address and browser type, as any web request does.
- **jsDelivr.** Chapters with math load MathJax, the code that draws equations, from cdn.jsdelivr.net, a public code host.
- **GitHub.** Two chapter pages show pictures that are loaded straight from Allen Downey's *Think Python* repository on github.com.

Those sites can see your IP address, browser type and which page asked, as with any request. Nothing you do on the pages is sent to them.

## Links to Colab and Codespaces

Most chapters have a button that opens the chapter in Google Colab, and one page explains GitHub Codespaces. Those are links to other services. If you follow one, that service's own privacy policy applies, and you may be asked to sign in to your own Google or GitHub account there. This site does not see or store anything you do on them.

## Hosting and standard web server logs

This site is hosted by GitHub, Inc. through GitHub Pages. Like any web host, GitHub's infrastructure processes basic connection information (such as IP address, browser type and requested page) to deliver files. That is standard web server operation by the hosting provider, and it is not seen by whoever writes this site's content. GitHub's handling of that information is described in [GitHub's Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

## Student information

This site collects no student-identifiable information and stores no grades, assignments or student work on any server. Work a student does in the live notebook stays in that student's own browser storage, as described above. Because it collects no personally identifiable student information, its use does not implicate the disclosure or consent requirements of the Family Educational Rights and Privacy Act (FERPA).

## Children's privacy

Because this site collects no personal information from any visitor, it does not knowingly collect personal information from children under 13. There is no consent mechanism because there is nothing to consent to.

## Changes to this policy

If this site ever adds something that changes what is described above (analytics, a form, a hosted notebook server or similar), this page will be updated first, with a new effective date. The history of this page is public in the [repository](https://github.com/porttack/working-in-python/commits/v3/jb/privacy.md).

## Questions

Questions about this policy can be filed as an issue on the [public repository](https://github.com/porttack/working-in-python/issues). *Working in Python* is also part of [learn.porttack.com](https://learn.porttack.com/), whose [privacy policy](https://learn.porttack.com/privacy/) covers that site.
