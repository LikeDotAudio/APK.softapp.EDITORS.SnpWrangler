# Architecture — EDITORS.SnpWrangler

← [Wiki home](../README.md)

Plain web files with no build step. `index.html` loads the shared classic scripts, then one ES module.

## Modules

| Module | Role |
|---|---|
| `js/app.js` | screen, inspector, audit, buttons |
| `js/snpModel.js` | streams, audit, CSV |
| `js/snpSvg.js` | the pipeline drawing |
| `js/snpHost.js` | CAD bridge |
| `js/snpIfc.js` | block to IFC and back |
| `js/vocabulary.js`, `js/signalTypes.js` | signal words from config and the CAD catalogue |

## Flow

Model evaluation waits for `config/vocabulary.json`. A CAD `load` or an opened file fills the model. Each edit posts `blockChanged`.

## Tests

`npm test` runs node's test runner. 19 tests in `test/`: model, host bridge, vocabulary and IFC.
