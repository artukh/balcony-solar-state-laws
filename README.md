# Can I Use Balcony Solar in My State? (2027)

A small static tool and an open dataset of balcony (plug-in) solar laws for all 50 US states and the District of Columbia. Pick a state to see its status, effective date, wattage cap and utility notification rule, then follow the link to the full state guide on [isbalconysolarlegal.com](https://isbalconysolarlegal.com/).

The page is plain HTML, CSS and JavaScript. There is no build step. It reads `data/states.json` with `fetch`, so open it through a web server (for example GitHub Pages or `python3 -m http.server`) rather than as a local file.

## What the dataset contains

`data/states.json` and `data/states.csv` hold the same 51 rows. Last updated: 2026-12-29.

| Field | Meaning |
| --- | --- |
| `name` | State name |
| `code` | Two-letter postal code |
| `slug` | URL slug used on isbalconysolarlegal.com |
| `status` | Status label exactly as shown on the site: "In effect", "Signed, not in effect yet" or "No exemption yet" |
| `status_code` | Machine key for the status: `in_effect`, `scheduled` or `no_exemption` |
| `law` | Bill or act name, or null |
| `effective_date` | Effective date as stated on the site, or null |
| `wattage_cap_w` | Wattage cap in watts, or null |
| `utility_notification` | Utility notification rule, only where the state page states one, otherwise null |
| `summary` | One-sentence plain summary |
| `source_url` | The state page on isbalconysolarlegal.com |
| `last_updated` | CSV only: 2026-12-29 (in the JSON this is a top-level field) |

A null or blank value means the source page does not state that field. It does not mean the answer is "no". New York is "No exemption yet" because the governor vetoed the SUNNY Act on December 19, 2026.

## States

| State | Status | Effective date | Wattage cap |
| --- | --- | --- | --- |
| [Alabama](https://isbalconysolarlegal.com/states/alabama/) | No exemption yet |  |  |
| [Alaska](https://isbalconysolarlegal.com/states/alaska/) | No exemption yet |  |  |
| [Arizona](https://isbalconysolarlegal.com/states/arizona/) | No exemption yet |  |  |
| [Arkansas](https://isbalconysolarlegal.com/states/arkansas/) | No exemption yet |  |  |
| [California](https://isbalconysolarlegal.com/states/california/) | Signed, not in effect yet | January 1, 2027 | 1,200 W |
| [Colorado](https://isbalconysolarlegal.com/states/colorado/) | In effect | August 12, 2026 (some parts January 1, 2027) | 1,920 W |
| [Connecticut](https://isbalconysolarlegal.com/states/connecticut/) | In effect | October 1, 2026 | 1,200 W |
| [Delaware](https://isbalconysolarlegal.com/states/delaware/) | No exemption yet |  |  |
| [District of Columbia](https://isbalconysolarlegal.com/states/district-of-columbia/) | No exemption yet |  |  |
| [Florida](https://isbalconysolarlegal.com/states/florida/) | No exemption yet |  |  |
| [Georgia](https://isbalconysolarlegal.com/states/georgia/) | No exemption yet |  |  |
| [Hawaii](https://isbalconysolarlegal.com/states/hawaii/) | No exemption yet |  |  |
| [Idaho](https://isbalconysolarlegal.com/states/idaho/) | No exemption yet |  |  |
| [Illinois](https://isbalconysolarlegal.com/states/illinois/) | No exemption yet |  |  |
| [Indiana](https://isbalconysolarlegal.com/states/indiana/) | No exemption yet |  |  |
| [Iowa](https://isbalconysolarlegal.com/states/iowa/) | No exemption yet |  |  |
| [Kansas](https://isbalconysolarlegal.com/states/kansas/) | No exemption yet |  |  |
| [Kentucky](https://isbalconysolarlegal.com/states/kentucky/) | No exemption yet |  |  |
| [Louisiana](https://isbalconysolarlegal.com/states/louisiana/) | No exemption yet |  |  |
| [Maine](https://isbalconysolarlegal.com/states/maine/) | In effect | July 29, 2026 | 1,200 W |
| [Maryland](https://isbalconysolarlegal.com/states/maryland/) | In effect | July 1, 2026 | 1,200 W |
| [Massachusetts](https://isbalconysolarlegal.com/states/massachusetts/) | No exemption yet |  |  |
| [Michigan](https://isbalconysolarlegal.com/states/michigan/) | No exemption yet |  |  |
| [Minnesota](https://isbalconysolarlegal.com/states/minnesota/) | No exemption yet |  |  |
| [Mississippi](https://isbalconysolarlegal.com/states/mississippi/) | No exemption yet |  |  |
| [Missouri](https://isbalconysolarlegal.com/states/missouri/) | No exemption yet |  |  |
| [Montana](https://isbalconysolarlegal.com/states/montana/) | No exemption yet |  |  |
| [Nebraska](https://isbalconysolarlegal.com/states/nebraska/) | No exemption yet |  |  |
| [Nevada](https://isbalconysolarlegal.com/states/nevada/) | No exemption yet |  |  |
| [New Hampshire](https://isbalconysolarlegal.com/states/new-hampshire/) | Signed, not in effect yet | January 1, 2027 | 1,200 W |
| [New Jersey](https://isbalconysolarlegal.com/states/new-jersey/) | Signed, not in effect yet | March 1, 2027 | 1,200 W |
| [New Mexico](https://isbalconysolarlegal.com/states/new-mexico/) | No exemption yet |  |  |
| [New York](https://isbalconysolarlegal.com/states/new-york/) | No exemption yet | Not law (vetoed) |  |
| [North Carolina](https://isbalconysolarlegal.com/states/north-carolina/) | No exemption yet |  |  |
| [North Dakota](https://isbalconysolarlegal.com/states/north-dakota/) | No exemption yet |  |  |
| [Ohio](https://isbalconysolarlegal.com/states/ohio/) | No exemption yet |  |  |
| [Oklahoma](https://isbalconysolarlegal.com/states/oklahoma/) | No exemption yet |  |  |
| [Oregon](https://isbalconysolarlegal.com/states/oregon/) | No exemption yet |  |  |
| [Pennsylvania](https://isbalconysolarlegal.com/states/pennsylvania/) | No exemption yet |  |  |
| [Rhode Island](https://isbalconysolarlegal.com/states/rhode-island/) | No exemption yet |  |  |
| [South Carolina](https://isbalconysolarlegal.com/states/south-carolina/) | No exemption yet |  |  |
| [South Dakota](https://isbalconysolarlegal.com/states/south-dakota/) | No exemption yet |  |  |
| [Tennessee](https://isbalconysolarlegal.com/states/tennessee/) | No exemption yet |  |  |
| [Texas](https://isbalconysolarlegal.com/states/texas/) | No exemption yet |  |  |
| [Utah](https://isbalconysolarlegal.com/states/utah/) | In effect | May 7, 2025 | 1,200 W |
| [Vermont](https://isbalconysolarlegal.com/states/vermont/) | In effect | July 1, 2026 | 1,200 W |
| [Virginia](https://isbalconysolarlegal.com/states/virginia/) | Signed, not in effect yet | January 1, 2027 | 1,200 W |
| [Washington](https://isbalconysolarlegal.com/states/washington/) | No exemption yet |  |  |
| [West Virginia](https://isbalconysolarlegal.com/states/west-virginia/) | No exemption yet |  |  |
| [Wisconsin](https://isbalconysolarlegal.com/states/wisconsin/) | No exemption yet |  |  |
| [Wyoming](https://isbalconysolarlegal.com/states/wyoming/) | No exemption yet |  |  |

## How to use the JSON and CSV

- Load `data/states.json` in JavaScript with `fetch('data/states.json').then(r => r.json())`. The rows are in the `states` array.
- In Python: `import json; data = json.load(open('data/states.json')); rows = data['states']`, or `pandas.read_csv('data/states.csv')`.
- In a spreadsheet, open `data/states.csv` directly. It is UTF-8 with a header row.
- Please link each reused row back to its `source_url`.

## License

The dataset and this page are released under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may share and adapt them, including commercially, if you give credit to isbalconysolarlegal.com and link to the source.

## Credits

- Data and state guides: [isbalconysolarlegal.com](https://isbalconysolarlegal.com/)
- National overview: [Is balcony solar legal?](https://isbalconysolarlegal.com/is-balcony-solar-legal/)
- Kit comparison: [Best balcony solar kits](https://isbalconysolarlegal.com/best-balcony-solar-kits/)
- Author: Alexandr Artukh

General information, not legal or electrical advice.
