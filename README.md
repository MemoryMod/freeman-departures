# freeman-departures

A one-page live transit board for the B32 stops at McGuinness Blvd & Freeman St in Greenpoint:

- Live B32 bus positions on a neighborhood map, with arrival times at the McGuinness Blvd & Freeman St stops
- Next G trains at Greenpoint Av and next 7 trains at Vernon Blvd–Jackson Av
- G and 7 service status from MTA alerts
- A "wait for the bus or walk to the G" call at the top

## Setup

Drag the house pin on the map to your building; its position is saved only in your browser.


Live bus data needs a free MTA Bus Time API key: request one at https://register.developer.obanyc.com/, then paste it under **Settings** on the page. The key is saved only in your browser's local storage, never in this repository.

To set up another phone or browser without typing the key, tap **Copy setup link** under Settings and send that link. Opening it once saves the key there. The link contains the key, so share it only with people you trust.

Subway times and alerts come from the MTA's public GTFS-Realtime feeds and need no key.

## Data

- MTA Bus Time SIRI API (JSONP)
- MTA GTFS-Realtime subway feeds (`api-endpoint.mta.info`)
- Map: MapLibre GL with OpenFreeMap tiles (no key needed), © OpenMapTiles, © OpenStreetMap contributors
