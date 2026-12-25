# Contracts — EDITORS.SnpWrangler

← [Wiki home](../README.md)

Each row names the code that keeps the contract. Line numbers are correct for the commit that wrote this page.

## Block format

`{type: "snpwrangler", id, unitName, mgmtIp, deviceId, personalities, rows: [{id, signalType, txName, enabled, primaryMulticast, primaryDestPort, secondaryMulticast, secondaryDestPort, audioChannels, nickname}], bimId?, hardwareName?}` ([`js/snpModel.js:205`](../../js/snpModel.js#L205)).

## CSV export

Header: `Signal Type,TX NAME,TX Enable,TX Primary Multicast,TX Primary Dest Port,TX Secondary Multicast,TX Secondary Dest Port,Audio Num Channels,NickName` ([`js/snpModel.js:164`](../../js/snpModel.js#L164)). File `<unit>_streams.csv`.

## Audit rules

Error when red equals blue; error when two enabled senders share `address:port` on one leg ([`js/snpModel.js:118`](../../js/snpModel.js#L118)).

## IFC twin

See the table in [PRINCIPLES](../%F0%9F%8F%9BPhilosophy/PRINCIPLES.md) ([`js/snpIfc.js:3`](../../js/snpIfc.js#L3)).

## Config

`config/discovered.json` kinds; `config/vocabulary.json` signal types, each tied to a CAD catalogue essence ([`config/vocabulary.json:7`](../../config/vocabulary.json#L7), [`js/signalTypes.js:10`](../../js/signalTypes.js#L10)).

## CAD block bridge: `cad.like.audio/host@1`

The app sends and receives window messages with the CAD that frames it. The block type is `snpwrangler`.

| Direction | `type` | Fields | Kept by |
|---|---|---|---|
| to CAD | `editorReady` | `editor`, `blockType` | [`vendor/apk-softapp/apk-softapp.js:277`](../../vendor/apk-softapp/apk-softapp.js#L277) |
| to CAD | `blockChanged` | `block`, `meta` | [`vendor/apk-softapp/apk-softapp.js:281`](../../vendor/apk-softapp/apk-softapp.js#L281) |
| to CAD | `blockSave` | `editor`, `blockType`, `block`, `meta` | [`vendor/apk-softapp/apk-softapp.js:289`](../../vendor/apk-softapp/apk-softapp.js#L289) |
| to CAD | `editorClose` | `editor` | [`vendor/apk-softapp/apk-softapp.js:294`](../../vendor/apk-softapp/apk-softapp.js#L294) |
| from CAD | `load` | `block`, `meta` | [`vendor/apk-softapp/apk-softapp.js:257`](../../vendor/apk-softapp/apk-softapp.js#L257) |
| from CAD | `request` | none | [`vendor/apk-softapp/apk-softapp.js:262`](../../vendor/apk-softapp/apk-softapp.js#L262) |

The app takes a message only from `window.parent` at its own origin, with the same protocol string ([`vendor/apk-softapp/apk-softapp.js:254`](../../vendor/apk-softapp/apk-softapp.js#L254)). It never posts to `*`.

## Message bus (read only unless a section above says otherwise)

| Item | Contract | Kept by |
|---|---|---|
| discovery feed | subscribes `Topics.protocols.wildcard()`, `Topics.bareMetal.wildcard()`, then each protocol's discovery and `/verified` wildcards | [`vendor/apk-softapp/apk-softapp.js:698`](../../vendor/apk-softapp/apk-softapp.js#L698) |
| identity | MAC, else serial, else agent name; never an IP address | [`vendor/apk-softapp/apk-softapp.js:79`](../../vendor/apk-softapp/apk-softapp.js#L79) |
| trust | verified within 5 minutes is `good`, older is `kinda`, lost or offline is `dead` | [`vendor/apk-softapp/apk-softapp.js:178`](../../vendor/apk-softapp/apk-softapp.js#L178) |

## Problem reports on the bus

A problem card also publishes a retained record on `APK.audio/System/Problems/{source}/{key}` and a log line on `APK.audio/System/Log/{source}/{level}` ([`vendor/apk-softapp/apk-softapp.js:1153`](../../vendor/apk-softapp/apk-softapp.js#L1153)). Without a broker the app sends nothing.

## Loaded scripts and shared contracts

| File | Origin |
|---|---|
| `/FrontEnd/shared/apk-bus.js` | the site root; not part of this repository |
| `vendor/apk-contracts/` | generated from the APK.audio `contracts/` tree |
| `vendor/apk-softapp/` | generated from `shared/apk-softapp/` ([`vendor/apk-softapp/apk-softapp.js:3`](../../vendor/apk-softapp/apk-softapp.js#L3)) |

## The app description

`APKSoftapp.describe()` declares the inputs, outputs and controls, and the **?** panel shows them ([`js/app.js:218`](../../js/app.js#L218)). The package script `npm test` runs the node test files.

## OS registration

`display.json` gives the name, icon and menu group to the OS ([`display.json:2`](../../display.json#L2)).

## External standards

| Standard | Use here |
|---|---|
| SMPTE ST 2110 | video, audio and ancillary senders |
| SMPTE ST 2022-7 | red and blue legs |
| ISO 16739-1:2024 (IFC4X3_ADD2) | the `.ifc` twin of the saved model |

## Other contracts

| Item | Contract | Kept by |
|---|---|---|
| block type and editor | `snpwrangler`, editor `SNP Stream Wrangler`; `display.json` also lists `st2110`, `st2022_7`, `multicast` | [`js/snpHost.js:9`](../../js/snpHost.js#L9) |
| IFC property sets | `APK_SnpUnit`, `APK_SnpStream` (StreamId, Leg, Enabled, SignalType), `APK_MediaStream`, `APK_Identity.MacAddress`, `APK_Part.PartId` | [`js/snpIfc.js:121`](../../js/snpIfc.js#L121) |
| essence names | VIDEO `ST2110-20`, AUDIO `ST2110-30`, ANC `ST2110-40` | [`js/snpIfc.js:33`](../../js/snpIfc.js#L33) |
| exports | `snpToIfc`, `snpFromIfc`, `schemaOf` | [`js/snpIfc.js:61`](../../js/snpIfc.js#L61) [`js/snpIfc.js:204`](../../js/snpIfc.js#L204) |
| device binding | `deviceId` is the MAC, serial or agent name of the discovered unit | [`js/snpModel.js:196`](../../js/snpModel.js#L196) |

## Audit coverage

Line-by-line audit of the source. Files under `vendor/` and `Documentation/` are not included.

Read: display.json, config/*.json, js/signalTypes.js, js/vocabulary.js, js/snpHost.js, js/snpModel.js, js/snpIfc.js, js/app.js to about line 213, scripts/vendor-ifc.mjs.

Not read: the rest of js/app.js, js/snpSvg.js, index.html, css/theme.css, package.json, test/*, README.md.

Rows above that concern the files that were not read were not re-checked.
