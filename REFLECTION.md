# Reflection

By the third page I was pasting the same four elements everywhere:
the `<header>` with the logo link, the `<nav>` with the same four
`<li><a>` pairs, and the `<footer>` copyright line. Six pages later
that's six copies of the same markup, differing only in how many
`../` prefixes the links need and which `aria-current="page"` moved.
The nav alone is nine lines, repeated nine times — 81 lines of HTML
that exist only because there's no way to define it once and
reference it everywhere.

What broke when I moved a file: everything relative. Building the
family pages inside `guide/` meant every link back to `index.html`,
`about.html`, and `images/logo.svg` needed an extra `../`, and I
missed one on my first pass at `soft.html` — the logo silently
404'd because I'd copied the root version's `images/logo.svg`
instead of `../images/logo.svg`. Nothing in HTML complains about a
broken relative path; the browser just quietly fails to load the
image. I only caught it by clicking through every page after
deploying, which is not a scalable QA strategy for a site that will
grow past nine pages.

The other repetition was structural rather than literal: four family
pages sharing one CSS file was fine, but the *shape* of each page —
hero image, h1, a fixed sequence of h2 sections, then a prev/next
row — is itself a template I filled in by hand each time, copying
`fresh.html` and swapping content and links. Get a family name and
its four paragraphs wrong in the copy-paste and the page silently
renders someone else's content under the wrong heading.

If I had a tool for this, I'd want to write the header/nav/footer
skeleton exactly once — as a partial, component, or include — and
have every page reference it, so a nav-link typo is one fix instead
of nine. I'd also want the family pages generated from a small data
file (name, image, four text blocks) plus one template, so adding a
fifth family family means adding data, not copying and editing a
whole HTML file and hoping I get every relative path and
prev/next link right. That's exactly the gap web components and
static site generators are built to close, and now I've felt why.
