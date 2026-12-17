# KREEKET blocks

Ready-made **blocks of radio channels** for [KREEKET](https://github.com/michalsiman/kreeket),
the desktop tool for programming handheld radios: PMR446, CB, amateur simplex
grids, marine VHF, airports, national shared channels, repeaters…

Each block is **one JSON file** in [`blocks/`](blocks). KREEKET does not ship
any blocks – in the app open **Scratch list → Load block → Block library…** and
click **Update blocks**. The app downloads this repository (one ZIP archive),
checks every file and keeps a local copy, so it works offline afterwards.

Anyone can add a block: write one file, open a pull request, the automatic
check tells you if anything is wrong. See [How to add a block](#how-to-add-a-block).

<div align="center">
<img src="docs/block-library.png" alt="Block library in KREEKET" width="820">
<br><sub>The block library in KREEKET – search, country and category filters, channel preview</sub>
</div>

> 🇨🇿 **Česky:** Bloky kanálů pro program KREEKET. Každý blok je jeden soubor
> JSON ve složce `blocks/`. Program si je stáhne tlačítkem **Aktualizovat
> bloky** v knihovně bloků (Dočasný seznam → Načíst blok → Knihovna bloků).
> Nový blok přidá kdokoli – viz [návod níže](#how-to-add-a-block) a hotová
> [šablona](templates/block-template.json).

## Available blocks

| File | Block | Countries |
|------|-------|-----------|
| [international/amateur-calling-simplex.json](blocks/international/amateur-calling-simplex.json) | Amateur calling & popular simplex (2 m / 70 cm) | CEPT |
| [international/iaru-r1-2m-fm-simplex.json](blocks/international/iaru-r1-2m-fm-simplex.json) | 2 m FM simplex grid (IARU Region 1) | CEPT |
| [international/iaru-r1-70cm-fm-simplex.json](blocks/international/iaru-r1-70cm-fm-simplex.json) | 70 cm FM simplex grid (IARU Region 1) | CEPT |
| [international/aprs-iss.json](blocks/international/aprs-iss.json) | APRS & ISS (Europe) | CEPT |
| [international/pmr446.json](blocks/international/pmr446.json) | PMR446 (16 analogue channels) | CEPT |
| [international/cb-27mhz-cept.json](blocks/international/cb-27mhz-cept.json) | CB 27 MHz (40 channels, CEPT) | CEPT |
| [international/marine-vhf.json](blocks/international/marine-vhf.json) | Marine VHF – international simplex channels (listen only) | all |
| [cz/shared-channels-cz.json](blocks/cz/shared-channels-cz.json) | Czech shared channels (VO-R/16/05.2020-6) | CZ |
| [cz/fire-service-hzs-cz.json](blocks/cz/fire-service-hzs-cz.json) | Czech fire service HZS (listen only) | CZ |
| [cz/airport-lkpr-praha.json](blocks/cz/airport-lkpr-praha.json) | Prague airport LKPR – ATC (listen only, with coordinates) | CZ |
| [cz/repeaters-cz-online.json](blocks/cz/repeaters-cz-online.json) | Czech repeaters – **online** (prevadece.smoce.net) | CZ |
| [cz/repeaters-cz-repeaterbook.json](blocks/cz/repeaters-cz-repeaterbook.json) | Repeaters Czech Republic – **online** (RepeaterBook) | CZ |
| [sk/repeaters-sk-repeaterbook.json](blocks/sk/repeaters-sk-repeaterbook.json) | Repeaters Slovakia – **online** (RepeaterBook) | SK |
| [hr/marine-coast-stations-hr.json](blocks/hr/marine-coast-stations-hr.json) | Croatia – marine coast stations (listen only) | HR |

## The block format (`kreeket-block`, version 1)

A block is a UTF-8 JSON object. Minimal example:

```json
{
  "format": "kreeket-block",
  "version": 1,
  "name": "PMR446 (16 analogue channels)",
  "countries": ["CEPT"],
  "author": {"name": "OK1SIM", "contact": "https://github.com/michalsiman"},
  "created": "2026-12-15",
  "updated": "2026-12-15",
  "channels": [
    {"name": "PMR 1", "rx": 446.00625, "mode": "NFM", "rx_only": true}
  ]
}
```

Add `"$schema": "https://raw.githubusercontent.com/michalsiman/kreeket-blocks/main/schema/block.schema.json"`
at the top and editors such as VS Code will offer completion and show errors
while you type.

### Block header

| Field | Required | Meaning |
|-------|:--:|---------|
| `format` | ✔ | Always `"kreeket-block"`. |
| `version` | ✔ | Format version, currently `1`. |
| `name` | ✔ | Block name **in English** (max 80 chars). |
| `description` | | What the channels are for, who may transmit, caveats (max 500). |
| `i18n` | | Translations: `{"cs": {"name": "…", "description": "…"}, "sk": {…}}`. The app shows the user's language and falls back to English. |
| `countries` | ✔ | Where the block applies: `["all"]` = any country; ISO 3166-1 codes `["CZ", "SK"]`; or the groups `EU` and `CEPT`. A comma-separated string `"CZ, SK"` works too. `all` cannot be combined with other codes. |
| `category` | | `amateur`, `repeater`, `pmr`, `cb`, `shared`, `marine`, `aviation`, `emergency`, `weather`, `satellite`, `railway`, `broadcast`, `other` (default). |
| `tags` | | Extra search words, e.g. `["airport", "letiste"]`. |
| `author` | ✔ | `{"name": "…", "contact": "…"}` – name or callsign and **a working contact** (GitHub profile, web page or e-mail) so users can report errors. |
| `created` | ✔ | Date the block was created, `YYYY-MM-DD`. |
| `updated` | ✔ | Date of the last content change, `YYYY-MM-DD` (not earlier than `created`). Update it on every change. |
| `source` | | Where the data comes from (URL, regulation, band plan). Strongly recommended. |
| `license` | | Only if the data has a licence other than the repository's CC0. |
| `channels` | ✔\* | List of channels (see below), max 2000. |
| `dynamic` | ✔\* | Instead of `channels`: an **online block** (see below). |

\* exactly one of `channels` / `dynamic`.

### Channel

| Field | Required | Meaning |
|-------|:--:|---------|
| `name` | ✔ | Channel name (max 40; radios usually show 6–12 characters, diacritics are removed when writing). |
| `rx` | ✔ | Receive frequency **in MHz**, e.g. `145.6125`. |
| `tx` | | Transmit frequency in MHz. Omit for simplex. KREEKET derives the shift (`+`/`−`) or uses split for cross-band. |
| `rx_only` | | `true` = listen only. Transmit is disabled when written to the radio. Use it for PMR on amateur gear, marine, airband, emergency services… Cannot be combined with `tx`. |
| `mode` | | `FM` (default), `NFM`, `WFM`, `AM`, `NAM`, `USB`, `LSB`, `CW`, `DV`, `DMR`, `DN`, `P25`, `NXDN`, `DIG`, `PKT`, `RTTY`. |
| `bandwidth` | | Channel bandwidth in kHz, e.g. `12.5`, `25`, `8.33`. With `FM` a value ≤ 12.5 means narrow FM. |
| `power` | | Watts as a number (`5`), text (`"0.5 W"`, `"500 mW"`) or `min` / `low` / `mid` / `high` / `max`. KREEKET picks the radio's closest level. |
| `tone_tx` | | Tone sent on transmit: CTCSS in Hz (`88.5`) or DCS code (`"D023N"`, `"D754I"` – N normal, I inverted). |
| `tone_rx` | | Tone required to open squelch on receive, same notation. `tone_tx` = `tone_rx` → tone squelch; other combinations become cross mode. |
| `comment` | | Note in English (max 200). |
| `comment_i18n` | | Translated notes: `{"cs": "…", "sk": "…"}`. |
| `lat`, `lon` | | Position of a **fixed** station (WGS84, decimal degrees) – repeaters, airports, coast stations. Both or neither. |
| `locator` | | Maidenhead locator (`JO70fc`) as an alternative to `lat`/`lon`. |
| `location` | | Place name, e.g. `"Praha/Ruzyně (LKPR)"`. |

Coordinates are stored with the channels so KREEKET can later offer
“find repeaters and fixed services near me”. Use them whenever a frequency
belongs to a fixed place.

#### Examples

Repeater with CTCSS, coordinates and power:

```json
{"name": "Repeater", "rx": 145.600, "tx": 145.000, "mode": "FM",
 "bandwidth": 12.5, "tone_tx": 88.5, "power": "high",
 "location": "Hill top", "lat": 50.0870, "lon": 14.4210}
```

Airport tower (listen only, AM, 8.33 kHz channel):

```json
{"name": "LKPR TWR", "rx": 134.560, "mode": "AM", "bandwidth": 8.33,
 "rx_only": true, "location": "Praha/Ruzyně (LKPR)",
 "lat": 50.100833, "lon": 14.26}
```

For airband, use the **published channel numbers** (e.g. `134.560`) as found in
the AIP.

### Online blocks (`dynamic`)

Some lists change often and are maintained elsewhere (repeater databases…).
An online block does not contain channels – it names a **provider built into
KREEKET** and its parameters. The channels are fetched live when the user adds
the block.

```json
"dynamic": {"provider": "repeaterbook", "params": {"country": "Slovakia"}}
```

| Provider | Parameters | Notes |
|----------|-----------|-------|
| `smoce-cz-repeaters` | – | Czech amateur repeaters from the public GPX export of prevadece.smoce.net (with coordinates). |
| `repeaterbook` | `country` (country name as used by RepeaterBook) | Needs the user's personal RepeaterBook token (KREEKET → Settings → Repeaters). |

**Blocks never contain code.** A block only says *which* provider to call with
*which* parameters; the provider itself is reviewed code inside KREEKET. A new
provider (another database or service) therefore needs a new KREEKET release –
open an issue if you know a good source.

## How to add a block

1. Copy [`templates/block-template.json`](templates/block-template.json) to
   `blocks/<country>/<short-name>.json` (lower case, dashes, e.g.
   `blocks/sk/airport-lzib-bratislava.json`). Blocks valid in many countries go
   to `blocks/international/`. The file name is the block's ID and must be
   unique.
2. Fill in the header – especially **`author` with a contact**, `created`,
   `updated`, `countries` and `source` – and the channels.
3. Mark everything the public may not transmit on as `"rx_only": true`.
4. Check it locally (Python 3, no extra packages):

   ```bash
   python tools/kreeket_block.py blocks/sk/airport-lzib-bratislava.json
   ```

5. Try it in KREEKET: **Block library → Block from file…** loads the file
   directly and shows exactly what will be written to the radio.
6. Open a pull request. The automatic check runs the same validator plus the
   JSON Schema; a maintainer reviews the source of the data and merges.

To fix a block, edit it, bump `updated` and open a pull request. Not into JSON?
[Open an issue](../../issues/new?template=block-request.md) with the
frequencies and the source and someone will turn it into a block.

### Rules

- Only data that is **public and legal to receive**. Mark transmit-restricted
  channels `rx_only`.
- Cite the source. Frequencies change – keep `updated` current.
- No personal data of other people (private names, phone numbers, other
  people's callsigns) in names or comments.
- One topic per block; prefer smaller, focused blocks (one airport, one
  service) over huge mixed lists.

## Authors

Maintained by **OK1SIM** with **Claude** (AI by
[Anthropic](https://www.anthropic.com)) as co-author of the schema,
validator and initial blocks – and by everyone who contributes a block.

## Licence

The block data, schema and validator in this repository are released under
[CC0 1.0](LICENSE) (public domain dedication), so anyone can reuse them.
Contributions are accepted under the same terms.
