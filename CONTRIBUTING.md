# Contributing

**The accessibility problems in this application are deliberate. Do not fix them.**

This is a test fixture. Every accessibility defect in it was planted on purpose and is recorded in
an answer key held elsewhere. "Improving" a page silently destroys the measurement it exists to
support: a scan then finds nothing, and nobody can tell that from a broken scanner.

Before changing anything, read `PROVING_GROUND_BUILD_GUIDE.md` in the SDLC platform repository
under `docs/web-accessibility/evaluation/`.

## The rules

1. Never fix a planted defect.
2. Never rename a route to describe what is wrong with it. The URL is visible to the scanner, in
   screenshots, and on screen during a demo.
3. Every element under test keeps a stable, neutral `id`. Name it after the content, never the
   defect.
4. The header and footer hold no image and no form control, and the header is never sticky. They
   render on all 68 pages, so anything added there becomes a candidate on every one of them — and
   one page has to hold none. A sticky header would also sit over the row that `/catalogue/all-titles`
   needs left exposed.
5. Any change to a rendered view bumps the version in `package.json`. The answer key is pinned to
   that version and refuses to score against a mismatch.
6. Run the checks below after any change and commit the updated `axe-baseline.json`.
7. Adding a page is cheap. Changing an existing one invalidates its labels, so prefer adding.

## The checks

Start the server first. All of them except the contrast check drive a real browser against it.

```
npm run routes           # rewrite routes.json from the server's own route table
npm run verify:contrast  # every colour pair, including the one that must keep failing
npm run verify           # what axe reports on every route, against what it should report
npm run verify:plants    # whether each planted case is really in the page, and its twin really clean
npm run verify:counts    # how many candidates the long pages actually hold
npm run verify:journeys  # whether the interaction pages really behave as planted
npm run audit            # leaks, external origins, determinism, duplicate ids, orphan views
```

`npm run verify` is the one that matters most, and it cuts both ways: a page that reports a rule
nobody planted has a defect it was not meant to have, and a page that reports nothing where a
failure was expected has lost its defect. Both are bugs in the fixture.

`npm run verify:journeys` exists because axe reports nothing at all on the interaction pages —
focus order, focus return, keyboard traps, a row scrolling behind a sticky header. Without it
there would be no way to tell a working focus trap from a broken one, and a scan that correctly
reported the trap would look like a false positive.

`npm run verify:plants` covers the same blind spot for the static pages. Most of this app is
built so that axe stays quiet — which is also exactly what you get from a page that has lost the
markup it was built around. This asserts the markup is still there, and that each twin is still
correct, so silence can be trusted.

`npm run audit` checks the things no single page owns. The most easily broken is the first one:
**the stylesheet and the scripts are downloaded by every page**, so a comment in them is as
readable as the markup. A note like "this page has to fail" in `styles.css` hands over part of
the answer key to anything that reads the page's own assets. Say what the CSS does, never why it
is that way — the why belongs in this file and in the build guide, which do not ship to a browser.

When a check disagrees with the build guide, the check is right about what the page does. Change
the guide, unless the page has picked up a defect the guide never asked for.
