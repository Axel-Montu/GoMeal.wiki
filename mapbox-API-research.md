Routing & map API research — drawing a walking route between two points

Deliverable of the research task. [GH issue #47](Axel-Montu/GoMeal#47)
Checked against live endpoints on 27/08/2026.

🔴 **Mapbox is out.** Its API requires a payment method once the account is
created. Decision taken on 27/08/2026 with @ABaptz and @Axel-Montu: we use
**MapLibre GL JS + OpenFreeMap tiles + OpenRouteService**. Nothing below needs
a card. The Mapbox findings are kept in the page history.

---

## The short version

Two different products are involved:

| | Product | What it does | Where it runs |
|---|---|---|---|
| **1** | **OpenRouteService** | Computes the route. Returns GeoJSON. Draws nothing | Server |
| **2** | **MapLibre GL JS** | Displays a map. Computes nothing | Browser |

The first one gives you a line, the second one draws it. MapLibre needs map
tiles to paint: **OpenFreeMap** serves them, with no account and no key.

---

## 1. Which product calculates, which one displays?

**OpenRouteService** is a plain HTTP endpoint. You give it two coordinates, it
gives you back a distance, a duration, and the shape of the path. It has no
visual output whatsoever.

**MapLibre GL JS** is a JavaScript library that renders a map in the browser. It
knows nothing about routing — you hand it a shape, it paints it. It is a fork of
Mapbox GL JS v1, so most Mapbox tutorials apply by replacing `mapboxgl` with
`maplibregl`.

**OpenFreeMap** is the tile server MapLibre reads from. A style URL, nothing to
sign up for.

A **static image API** — a flat PNG with the route burned into it, no
JavaScript — is not used in the scope of GoMeal v1. It would be useful in a
future version if the map ever needs to work in an email or a PDF.

## 2. What do we send, and in which order?

```
GET https://api.openrouteservice.org/v2/directions/foot-walking
    ?api_key=xxxxx
    &start={start_lon},{start_lat}
    &end={end_lon},{end_lat}
```

| Part | Value | what is the default one (we don't use it) |
|---|---|---|
| profile | `foot-walking` | none — the profile is in the path |
| `start` / `end` | `lon,lat` | see the warning below |
| `preference` | left out | `recommended` — fine for walking |

Other profiles exist: `foot-hiking`, `cycling-regular`, `driving-car`.
`cycling-regular` is the one a cycling story would need, if we ever open one.

🔴 **Longitude first.** OpenRouteService wants `lon,lat`, unlike
`navigator.geolocation` (the browser one, which does it the other way — it hands
us `coords.latitude` first).

## 3. What comes back, and what do we keep?

The response is a GeoJSON FeatureCollection, not a `routes` array:

```json
{
  "features": [
    {
      "type": "Feature",
      "properties": {
        "summary": { "distance": 842.3, "duration": 611.7 }
      },
      "geometry": {
        "type": "LineString",
        "coordinates": [[2.3776, 48.8646], [2.3781, 48.8642]]
      }
    }
  ]
}
```

Three fields matter:

- **`distance`** : metres, as a float.
- **`duration`** : **seconds**, as a float. `611.7` is 10.2 minutes. Round up
  when displaying: a user told "10 min" who takes 11 has been lied to.
- **`geometry`** : already a GeoJSON `LineString`. It goes straight into
  MapLibre with no conversion.

⚠️ **Confirm the exact path of `summary` in the playground before coding** —
the response also carries per-segment figures under `properties.segments`, and
for a two-point trip they hold the same numbers. Log one real response the first
time.

## 4. What does it cost, and which key?

| Product | Free | We consume |
|---|---|---|
| OpenRouteService Directions | 2,000 requests/day, 40/minute | 1 per confirmed match |
| OpenFreeMap tiles | no published limit, no key | 1 map load per itinerary screen |
| MapLibre GL JS | open source | — |

**An account is mandatory for OpenRouteService. A payment card is not.** The
signup form asks for name, use cases, email, password and a captcha — or GitHub
sign-in. One account and one key per person: duplicate accounts are removed, so
each of us creates their own rather than sharing a key.

Sign up: https://account.heigit.org/signup

The key goes through `ENV.fetch("ORS_API_KEY")` — value in `.env` locally and in
the Heroku config vars, name in `.env.example`.

⚠️ `.env.example` cannot be committed as things stand: `.gitignore` line 37 is
`.env*`, which matches it too. Add `!.env.example` first.

## 5. Should the call happen on the server or in the browser?

**On the server.** The map is drawn in the browser, the route is computed in
Rails.

1. `duration` and `distance` are needed server-side by #29 (walk there and back)
   and #39 (ranking restaurants by distance).
2. A value computed in the browser is not available to the server. Computing it
   in both places allows the two to diverge.
3. A server-side call can be stubbed in RSpec. A `fetch` requires a
   browser-driven test.

Cost: one server round-trip before first render.

The proof below calls it from the browser on purpose — it is a throwaway that
tests the API, not the architecture.

## 6. What fails silently?

None of these raise an error.

| Symptom | Cause | Fix |
|---|---|---|
| Route drawn in the wrong part of the world | `lat,lon` sent instead of `lon,lat` | swap the order at the call site |
| Blank space where the map should be | container has no CSS height | set the height in a `.scss` file |
| Map loads keep running after leaving the page | Turbo kept the old map alive | `map.remove()` in `disconnect()` |
| `features[0]` is undefined | no walking route between the points | test the array before reading it |
| Markers and controls misplaced | MapLibre stylesheet not loaded | add the `maplibre-gl.css` link |

🔴 **Do not use the OSRM demo server** as a routing fallback.
`router.project-osrm.org` **ignores the profile**. Tested on 27/08/2026 with the
same pair of coordinates:

| Profile requested | Distance | Duration | Implied speed |
|---|---|---|---|
| `foot` | 1921 m | 339 s | 20.4 km/h |
| `walking` | 1921 m | 339 s | 20.4 km/h |
| `driving` | 1921 m | 339 s | 20.4 km/h |
| `bike` | 1921 m | 339 s | 20.4 km/h |

Four profiles, one answer, at car speed. It returns `"code": "Ok"` every time.

---

## The proof

Two hardcoded points, one route drawn between them. Throwaway: own branch, never
merged.

**`config/importmap.rb`**

```ruby
pin "maplibre-gl", to: "https://cdn.jsdelivr.net/npm/maplibre-gl@5/+esm"
```

Serves MapLibre GL JS **5.24.0** as an ES module, 1.05 MB uncompressed.

**`app/views/layouts/application.html.erb`** — the stylesheet, in `<head>`:

```erb
<link rel="stylesheet"
      href="https://cdn.jsdelivr.net/npm/maplibre-gl@5/dist/maplibre-gl.css">
```

**`app/views/pages/map_test.html.erb`**

```erb
<div data-controller="route-proof"
     data-route-proof-api-key-value="<%= ENV.fetch("ORS_API_KEY") %>"
     class="route-proof"></div>
```

**`app/assets/stylesheets/components/_route_proof.scss`**

```scss
.route-proof {
  height: 60vh;
}
```

**`app/javascript/controllers/route_proof_controller.js`**

```javascript
import { Controller } from "@hotwired/stimulus"
import maplibregl from "maplibre-gl"

// Two hardcoded points in the 11th arrondissement. Approximate on purpose:
// the proof is that a street-following line appears, not that the pins are
// surveyed to the metre.
const START = [2.3776, 48.8646]   // longitude first
const FINISH = [2.3806, 48.8530]

export default class extends Controller {
  static values = { apiKey: String }

  connect() {
    // 1. No token to set: OpenFreeMap tiles need no account
    this.map = new maplibregl.Map({
      container: this.element,
      style: "https://tiles.openfreemap.org/styles/liberty"
    })

    // 2. Ask for the walking route once the map is ready
    this.map.on("load", () => this.#drawRoute())
  }

  disconnect() {
    // 3. Never leave a map behind on Turbo navigation
    this.map.remove()
  }

  #drawRoute() {
    const url = `https://api.openrouteservice.org/v2/directions/foot-walking` +
                `?api_key=${this.apiKeyValue}` +
                `&start=${START.join(",")}&end=${FINISH.join(",")}`

    fetch(url)
      .then((response) => response.json())
      .then((data) => {
        // 4. No feature means no route — never assume there is one
        const route = data.features && data.features[0]
        if (!route) {
          console.error("No walking route")
          return
        }

        // 5. Log the real payload once, to confirm where summary sits
        console.log(route.properties)

        const summary = route.properties.summary
        console.log(`${Math.ceil(summary.duration / 60)} min, ` +
                    `${Math.round(summary.distance)} m`)

        // 6. The feature is already GeoJSON — feed it in as a source
        this.map.addSource("route", { type: "geojson", data: route })

        // 7. Paint that source as a line
        this.map.addLayer({
          id: "route",
          type: "line",
          source: "route",
          paint: { "line-width": 5, "line-color": "#ef7308" }
        })

        // 8. Drop a marker at each end
        new maplibregl.Marker().setLngLat(START).addTo(this.map)
        new maplibregl.Marker().setLngLat(FINISH).addTo(this.map)

        // 9. Frame both points, with room so neither touches an edge
        const bounds = new maplibregl.LngLatBounds(START, FINISH)
        this.map.fitBounds(bounds, { padding: 60 })
      })
  }
}
```

**Pass condition**: the line follows streets and turns corners. A straight line
between the two markers means the route was not drawn.

⚠️ The key sits in the page here because the browser makes the call. In the real
US the call moves to Rails (section 5) and the key never reaches the browser.

---

## Sources

- [OpenRouteService docs](https://giscience.github.io/openrouteservice/) — endpoint, profiles, response
- [OpenRouteService playground](https://openrouteservice.org/dev/#/api-docs) — test a request, read the real response
- [MapLibre GL JS](https://maplibre.org/maplibre-gl-js/docs/) — v5.24.0, map setup
- [OpenFreeMap](https://openfreemap.org/) — tile styles, no key
- Plans and quotas read on 27/08/2026

*v02 — 27/08/2026*
