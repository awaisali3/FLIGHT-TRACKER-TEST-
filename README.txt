========================================================================
AeroPulse - Minimalist Live Flight Tracker
========================================================================

A clean, modern, real-time flight tracking application built with Node.js, Express, Leaflet.js, and the OpenSky Network API.

Designed with a soft sky-blue aesthetic, pill search interface, and comprehensive flight telemetry including departure/arrival details, countdown timers, aircraft specs, and passenger manifest data.


------------------------------------------------------------------------
FEATURES
------------------------------------------------------------------------

- LIVE ADS-B FLIGHT DATA: Connects directly to the OpenSky Network API to stream real transponder signals from commercial flights in the air right now worldwide.
- DUAL TELEMETRY ENGINE: Includes a built-in geodesic physics simulation mode with Server-Sent Events (SSE) for zero-latency testing offline or under API rate limits.
- COMPLETE FLIGHT INFORMATION:
  * Departure & Destination: Origin/destination airport IATA codes, cities, gates, and terminals.
  * Arrival Time & Progress: Estimated vs. scheduled arrival timestamps, live speed, altitude, and countdown timers.
  * Date: Flight date tracking and timezone alignment.
  * Aircraft Specifications: Plane models (Boeing 787-9 Dreamliner, Airbus A350-1000, Airbus A380-800), tail numbers, cruise speed, and max altitude.
  * Passenger Manifest: Interactive seating class distribution (First, Business, Economy) and passenger directory modal.
- MINIMAL SKY-BLUE AESTHETIC: Styled with a soft ice-blue radial gradient canvas, blue circle hero branding, pill search bar ("Enter flight number e.g., AA123"), interactive quick flight chips, and custom airplane map markers.
- FULLY SMARTPHONE RESPONSIVE: Optimized for iOS Safari and Android Chrome with dynamic viewport height (100dvh), stacked mobile dashboards, and touch-friendly controls.
- NETLIFY READY: Bundled with netlify.toml and functions/server.js (Express wrapped with serverless-http) for instant 1-click Netlify deployment.


------------------------------------------------------------------------
TECH STACK
------------------------------------------------------------------------

- Backend: Node.js, Express.js, Server-Sent Events (SSE), serverless-http
- Frontend: HTML5, Vanilla CSS3 (Custom Design System), JavaScript (ES6+)
- Map & Radar: Leaflet.js with CartoDB Voyager tiles and custom SVG aircraft markers
- Live Flight API: OpenSky Network REST & State Vectors API


------------------------------------------------------------------------
QUICK START (LOCAL SETUP)
------------------------------------------------------------------------

1. Install Dependencies:
   npm install

2. Start the Node.js Server:
   npm start

3. Open in Browser:
   Navigate to http://localhost:3000 to view the live radar tracker!






------------------------------------------------------------------------
LICENSE
------------------------------------------------------------------------

Distributed under the ISC License. Free for open-source and commercial use.
