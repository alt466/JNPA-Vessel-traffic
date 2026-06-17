# JNPA AIS data source — now with simulation mode and dashboard-ready endpoints

A Node.js service that tracks vessels near JNPA (Nhava Sheva) and serves data
in the exact JSON shape the Port Vessel Traffic Management dashboard widget
expects. It runs in one of two modes, decided automatically:

- **Simulated mode** (default, zero setup): if no real `AISSTREAM_API_KEY` is
  configured, the service runs a built-in simulator — six vessels moving
  along realistic routes through JNPA's anchorages, channel, and berths —
  and feeds it through the exact same parsing code real AIS data uses.
- **Live mode**: once you add a real aisstream.io API key, the service
  connects to the live feed instead. No other code changes needed; the
  output shape is identical either way.

## Files

- `server.js` — the REST API and mode switch (live vs. simulated)
- `ais-parser.js` — parses AIS message shapes into an in-memory vessel store (unit tested)
- `simulator.js` — generates realistic synthetic vessel movement for demo/testing
- `geo.js` — zone classification, berth proximity, lat/lon → dashboard canvas projection
- `widget-adapter.js` — reshapes tracked vessels into the dashboard's exact field names
- `weather.js` — real current weather for JNPA from Open-Meteo (free, no key)
- `generate-sample-timeseries.js` — dumps a real timestamped dataset to a JSON file
- `sample-timeseries.json` — a generated 2-hour example (40 snapshots, 3 simulated minutes apart)

## Endpoints (these five are what the dashboard widget calls directly)

- `GET /vessels` — vessels in the widget's shape (id, name, zone, status, x, y, risk, etc.)
- `GET /berths` — JNPA's real terminals/berths, occupancy derived from current vessel positions
- `GET /resources` — pilots/tugs/mooring teams (static placeholder — not on the AIS broadcast)
- `GET /alerts` — simple rule-based alerts generated from current vessel risk
- `GET /weather` — real live weather for JNPA's coordinates

Plus two utility endpoints:

- `GET /raw/vessels` — the unprocessed AIS-normalized fields (mmsi, lat, lon, speedKn, course, navStatus, destination, eta, draught…), useful later for a 3D layer
- `GET /health` — current mode, connection status, tracked vessel count

## Run it

```
npm install
npm start
```

With no `.env` file, it starts immediately in simulated mode — you'll see six
vessels moving through JNPA's zones toward berths within the first couple of
minutes, no signup required.

To switch to live data later: sign up free at `https://aisstream.io/authenticate`,
generate a key at `https://aisstream.io/apikeys`, copy `.env.example` to `.env`,
paste the key in, and restart. (I can't do this signup step for you — creating
accounts and handling API keys isn't something I do on someone's behalf.)

## What's genuinely real vs. placeholder, so expectations are accurate

- **Real**: vessel movement logic, zone/berth geometry math, and (once you add
  a key) actual AIS positions; weather is real live data from Open-Meteo.
- **Placeholder, clearly marked in the code**: berth "next vessel"/schedule
  (needs JNPA's own berth plan, not derivable from AIS), pilot/tug/mooring
  status (not on the AIS broadcast), and the risk score (a simple stand-in
  rule, not a real risk model).
- **Illustrative, not navigational**: the named zones and berth coordinates in
  `geo.js` are approximate points placed within the real JNPA bounding box for
  demo purposes — not authoritative chart or VTS data.

## What I verified vs. what needs a real network to confirm

I ran the full server locally end-to-end: simulated vessels genuinely move
between calls to `/vessels` (confirmed by polling it twice, ten seconds apart,
and watching x/y change), all five widget endpoints return correctly shaped
JSON, the parser unit tests pass, and `generate-sample-timeseries.js` produces
a real file where a vessel progresses from "Inbound" in the outer anchorage to
"Berthing in Progress" at BMCT-01 over a 2-hour simulated run. The one thing I
could not verify from here is the live aisstream.io connection and the live
Open-Meteo weather call — this sandbox's network only reaches package
registries, so both correctly fall back to their designed "unavailable" states
when tested here (you can see this in `/health` and the weather response).
Once this is hosted somewhere with normal internet access, both should work
as coded — that's the one thing worth double-checking yourself after deploying.
