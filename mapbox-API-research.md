# Mapbox research — drawing a walking route between two points
	
> 	Deliverable of the research task. [GH issue #47](Axel-Montu/GoMeal#47)
> 	
>	
> 	Checked against the Mapbox docs on 27/08/2026. 
	
	---
	
	## The short version
	
	Two different Mapbox products are involved:
	
	| | Product | What it does | Where it runs |
	|---|---|---|---|
	| **1** | **Directions API** | Computes the route. Returns JSON. Draws nothing | Server |
	| **2** | **Mapbox GL JS** | Displays a map. Computes nothing | Browser |
	
	 The first one gives you a line, the second one draws it.
	
	---
	
	## 1. Which product calculates, which one displays?
	
	**Directions API** is a plain HTTP endpoint. You give it two coordinates, it
	gives you back a distance, a duration, and the shape of the path. It has no
	visual output whatsoever.
	
	**Mapbox GL JS** is a JavaScript library that renders a map in the browser. It
	knows nothing about routing — you hand it a shape, it paints it.
	
	A third product, the **Static Images API**, returns a flat PNG with the route
	burned into it. No JavaScript at all. We are not using it in the scope of GoMeal v1, it would be useful in a future version if the map ever needs to work in an email or a PDF.
	
	## 2. What do we send, and in which order?
	
	```
	GET https://api.mapbox.com/directions/v5/mapbox/walking/
	    {start_lon},{start_lat};{end_lon},{end_lat}
	    ?geometries=geojson
	    &overview=full
	    &access_token=pk.xxxxx
	```
	
	| Part | Value | what is the default one (we don't use it)|
	|---|---|---|
	| profile | `mapbox/walking` | `driving` |
	| coordinates | `lon,lat` pairs joined by `;` | see the warning below |
	| `geometries` | `geojson` | `polyline` |
	| `overview` | `full` | the default `simplified` cuts corners  |
	
	🔴**Longitude first.** Mapbox wants `lon,lat`. Almost everything else says
`lat,lon` — including `navigator.geolocation` (the browser one).
	
	## 3. What comes back, and what do we keep?
	
	```json
	{
	  "code": "Ok",
	  "routes": [
	    {
	      "distance": 842.3,
	      "duration": 611.7,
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
	- **`geometry`** : already a GeoJSON `LineString`. It goes straight into GL JS
	  with no conversion.
	
	
	
	🔴 **`code` is not the HTTP status.** A request that finds no walking path
	returns **HTTP 200** with `"code": "NoRoute"` and an empty `routes` array.
	Checking `response.ok` is not enough — `routes[0]` then blows up on `nil`. The
	other values worth handling are `NoSegment` (a coordinate is nowhere near a
	walkable road) and `InvalidInput`.
	
	## 4. What does it cost, and which token?
	
	| Product | Free per month | We consume |
	|---|---|---|
	| Directions API | 100,000 requests | 1 per confirmed match |
	| GL JS map loads | 50,000 loads | 1 per itinerary screen shown |
	
	
	
	**An account and a payment card are mandatory. A card is not**
	
	
	**`config/importmap.rb`**
	
	```ruby
	pin "mapbox-gl", to: "https://cdn.jsdelivr.net/npm/mapbox-gl@3/+esm"
	```
	
	**`app/views/layouts/application.html.erb`** — the stylesheet, in `<head>`:
	
	```erb
	<link rel="stylesheet"
	      href="https://api.mapbox.com/mapbox-gl-js/v3.29.0/mapbox-gl.css">
	```
	
	**`app/views/pages/map_test.html.erb`**
	
	```erb
	<div data-controller="route-proof"
	     data-route-proof-api-key-value="<%= ENV.fetch("MAPBOX_API_KEY") %>"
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
	import mapboxgl from "mapbox-gl"
	
	// Two hardcoded points in the 11th arrondissement. Approximate on purpose:
	// the proof is that a street-following line appears, not that the pins are
	// surveyed to the metre.
	const START = [2.3776, 48.8646]   // longitude first
	const FINISH = [2.3806, 48.8530]
	
	export default class extends Controller {
	  static values = { apiKey: String }
	
	  connect() {
	    // 1. Hand the token to the library
	    mapboxgl.accessToken = this.apiKeyValue
	
	    // 2. Build the map inside this element
	    this.map = new mapboxgl.Map({
	      container: this.element,
	      style: "mapbox://styles/mapbox/streets-v12"
	    })
	
	    // 3. Ask Mapbox for the walking route, then draw it
	    this.map.on("load", () => this.#drawRoute())
	  }
	
	  disconnect() {
	    // 4. Never leave a map behind on Turbo navigation
	    this.map.remove()
	  }
	
	  #drawRoute() {
	    const points = `${START.join(",")};${FINISH.join(",")}`
	    const url = `https://api.mapbox.com/directions/v5/mapbox/walking/` +
	                `${points}?geometries=geojson&overview=full` +
	                `&access_token=${this.apiKeyValue}`
	
	    fetch(url)
	      .then((response) => response.json())
	      .then((data) => {
	        // 5. HTTP 200 is not success — read the payload's own code
	        if (data.code !== "Ok") {
	          console.error("No walking route:", data.code)
	          return
	        }
	
	        const route = data.routes[0]
	        console.log(`${Math.ceil(route.duration / 60)} min, ` +
	                    `${Math.round(route.distance)} m`)
	
	        // 6. The geometry is already GeoJSON — feed it in as a source
	        this.map.addSource("route", {
	          type: "geojson",
	          data: { type: "Feature", geometry: route.geometry }
	        })
	
	        // 7. Paint that source as a line
	        this.map.addLayer({
	          id: "route",
	          type: "line",
	          source: "route",
	          paint: { "line-width": 5, "line-color": "#f4633a" }
	        })
	
	        // 8. Drop a marker at each end
	        new mapboxgl.Marker().setLngLat(START).addTo(this.map)
	        new mapboxgl.Marker().setLngLat(FINISH).addTo(this.map)
	
	        // 9. Frame both points, with room so neither touches an edge
	        const bounds = new mapboxgl.LngLatBounds(START, FINISH)
	        this.map.fitBounds(bounds, { padding: 60 })
	      })
	  }
	}
	```

	
	---
	
	## Sources
	
	- [Directions API](https://docs.mapbox.com/api/navigation/directions/) — endpoint, parameters, response, limits
	- [Mapbox GL JS](https://docs.mapbox.com/mapbox-gl-js/guides/) — v3.29.0, CDN URLs, map setup
	- [Pricing](https://www.mapbox.com/pricing) — free tiers, read 27/08/2026
	
	*v01 — 27/08/2026*
