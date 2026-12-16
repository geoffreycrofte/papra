# Accessibility

Papra keeps people's important papers: contracts, receipts, medical and administrative documents.
It should work for everyone who needs to find them, including people who use a screen reader, a
keyboard, a switch, magnification or high contrast settings. This page explains what we aim for,
what we know does not work yet, and how to report a problem.

## What we aim for

We use the [Web Content Accessibility Guidelines (WCAG) 2.2](https://www.w3.org/TR/WCAG22/),
level AA, as our reference for the web app. Contributors working to European requirements can
use [RAWeb 1.1](https://accessibilite.public.lu/fr/raweb1/) or
[RGAA 4.1](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/): both map their
criteria to WCAG, and some issues and pull requests cite them alongside it.

Our priorities, in order:

1. **Getting in**: sign-up, login, two-factor authentication and password reset.
2. **Finding and reading a document**: search, the documents list, the document page, the PDF
   viewer and public share links.
3. **Organising documents**: upload, tags, custom properties, views and tagging rules.
4. **Everything else**: organization settings, members, API keys, webhooks and administration.

This page covers the web app in `apps/papra-client`. The mobile app, the CLI and the API follow
the accessibility features of their own platforms.

## Supported environments

We aim to work with the current versions of Chrome, Edge, Firefox and Safari, on desktop and
mobile, with:

- keyboard only, without a mouse
- screen readers: NVDA and JAWS on Windows, VoiceOver on macOS and iOS, TalkBack on Android
- browser zoom up to 400 % and text-only zoom up to 200 %
- both the light and dark themes, the operating system's contrast settings and reduced motion

## Known barriers

Some parts of Papra still have known accessibility issues. They are tracked as
[open issues that mention accessibility](https://github.com/papra-hq/papra/issues?q=is%3Aissue%20is%3Aopen%20accessibility).
If something you rely on is not listed there, please tell us.

## Reporting a problem

Please [open a bug report](https://github.com/papra-hq/papra/issues/new?template=bug-report.yml).
Say what you were trying to do, on which page, with which browser and assistive technology, what
happened and what you expected. A screenshot or a short recording helps, but it is not required.

You can also ask on the [Discord server](https://papra.app/discord) if you are not sure whether it
is a bug.

## Contributing

The [contributing guide](../CONTRIBUTING.md) applies to accessibility fixes like any other change.
When you change something people see or use:

- use native elements first (`button`, `a`, `label`, `input`) and the components in
  `apps/papra-client/src/modules/ui/components`, which are built on Kobalte and already handle
  focus and roles; add ARIA only when no element does the job
- give every icon-only button or link an `aria-label`, and every form field a label, through a
  translation key in `apps/papra-client/src/locales/en.dictionary.ts` like any other text; hide
  the icon itself with `aria-hidden="true"`
- for Kobalte checkboxes, pass the label to the input with
  `<CheckboxControl inputProps={{ 'aria-label': … }} />`: a label on the root does not reach it
- make sure everything works with the keyboard alone, with a visible focus indicator and in a
  logical order
- keep text contrast at 4.5:1 or more (3:1 for large text, icons and the borders of controls) in
  both themes; the faded variants of a colour (`text-muted-foreground/50`) usually fall below it
- keep one `main` landmark per page, and headings that follow the structure of the page

Automated checks catch only part of the problems. Before you open a pull request, please try your
change with the keyboard and, if you can, with a screen reader.

## Maintenance

This page is reviewed when accessibility work is planned or released, and at least once a year.
Changes to it go through a pull request like any other change.

## Contributors

Thanks to everyone who has reported or fixed accessibility issues in Papra.

- [Geoffrey Crofte](https://github.com/geoffreycrofte), first accessibility review and fixes, with
  [CheckFox](https://checkfox.eu), an accessibility audit tool.
