# SNP Stream Wrangler — user manual

← [Wiki home](../README.md)

This manual is in ASD-STE100 Simplified Technical English.

## Purpose

Use this app to lay out the ST 2110 senders of one Selenio Network Processor. Each stream has a primary (red) and a secondary (blue) multicast leg.

## Before you start

- Use a current web browser.
- Serve the files from a web server. The browser does not load the modules from a `file:` address.
- **CAUTION:** In this release the editor can fail to start: the stage stays empty and the buttons do nothing. See Troubleshooting.

## Start the app

1. In the APK.audio OS, open the **Design** group.
2. Select **SNP Stream Wrangler**.

As an alternative, open `index.html` through your web server. The app then runs standalone.

Inside the CAD, **Save** puts the block in the drawing. Standalone, **Save** writes files to your computer.

## The screen

![SNP Stream Wrangler](../%F0%9F%93%B8Shots/snp.png)

*Screenshot of `index.html` served standalone: no CAD and no message broker. This is the page as it loads today: the stage is empty because the start code does not run.*

| Area | Contents |
|---|---|
| Top bar | Open Block, Discovered, Export CSV, Save & Return, close |
| Second bar | Add Stream Leg |
| Stage | One row for each stream: type, name, red leg, blue leg and enable mark |
| Right panel | Stream inspector and the redundancy audit |

![The same page after the start event was sent by hand from the browser console, for this picture only. It shows the five sample streams.](../%F0%9F%93%B8Shots/snp-started.png)

*The same page after the start event was sent by hand from the browser console, for this picture only. It shows the five sample streams.*

## Operate the app

### Lay out streams

1. Select **Add Stream Leg**.
2. Select the stream row.
3. Set the signal type, TX name and nickname.
4. Type the red and blue multicast address and port.
5. Read the redundancy audit.

### Bind a unit

1. Select **Discovered**.
2. Select **Bind** on the row of the unit.

### Export and save

1. Select **Export CSV** to write the stream table.
2. Select **Save & Return**.
3. Select **Open Block** to read a `.json` or `.ifc` file.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| The stage and inspector are empty and no button works | `js/vocabulary.js` waits for a file before the module runs, so `js/app.js` adds its start listener too late | This is a defect in the code. There is no action for the operator. |
| The audit reports identical red and blue addresses | Both legs use one group | Give the blue leg a different group. |
| The audit reports a socket collision | Two senders use one address and port | Change one of them. |
| A card says the file cannot be read | The file is not JSON, or is not a model of this app | Select a file that this app saved. |
| A `.csv` file does not open | CSV is an export only | Open the `.json` or `.ifc` file. |

## Limits

- The app does not send settings to the unit.
- The app does not read streams from the unit.
- The column header on the stage spells "SECONDAY".
