# Character — EDITORS.SnpWrangler

← [Wiki home](../README.md)

A patient auditor of multicast pairs. It draws red and blue and complains about each shared socket.

## What it cares about

- Path isolation of the two legs.
- Identity from MAC or serial.
- Signal words from the CAD catalogue.

## Its voice

- "message: `Red and Blue legs share identical multicast IP (${r.primaryMulticast}). Violates ST 2022-7 path isolation.`," ([`js/snpModel.js:132`](../../js/snpModel.js#L132))
- "The discovered unit this block describes: its MAC or serial (never its IP), '' when unbound." ([`js/snpModel.js:9`](../../js/snpModel.js#L9))
- "own extras are data there, never a list in source." ([`js/vocabulary.js:7`](../../js/vocabulary.js#L7))
- "fixed: the file is a function of the block, never of the clock" ([`js/snpIfc.js:30`](../../js/snpIfc.js#L30))

## Odd choices and scars

- The vocabulary load uses a top-level `await` ([`js/vocabulary.js:10`](../../js/vocabulary.js#L10)). The start code then listens for `DOMContentLoaded` after it fired ([`js/app.js:217`](../../js/app.js#L217)). Panel Buddy checks `document.readyState` for this reason.
- The 19 unit tests pass, because they do not load the page.
- "SNP" here is a network processor, not an S-parameter file.
