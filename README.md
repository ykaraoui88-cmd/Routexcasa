# ROUTEX — Independent Delivery Operations Platform

ROUTEX is a standalone multi-company product. It is not owned by or hard-wired to any delivery company.
Each company has its own tenant, users, API credentials and shipments. A courier can be assigned shipments by one or more companies according to company permissions.

## Included
- `mobile/`: Expo React Native courier app (Android/iOS source).
- `server/`: Node.js + Express REST API, JWT auth, tenant-scoped shipment endpoints.
- `server/prisma/schema.prisma`: PostgreSQL data model with company isolation.
- `docker-compose.yml`: local PostgreSQL.
- Integration adapter interface for delivery-company APIs.
- Shipment scan/manual entry, route ordering, GO/navigation, delivered and deferred (`Reporté`) flows.

## Important status
This is a development scaffold/source project, not a compiled APK/IPA and not a production deployment.
No delivery-company API credentials or specifications were supplied, so integrations are adapter placeholders. Scanning a barcode can identify a parcel code; it cannot magically retrieve a customer's name/address without an authorized company API, webhook or data import.
Route ordering in this MVP is a nearest-neighbour estimate using coordinates, not a traffic-aware road-routing engine. Production routing should use a routing provider (OSRM/GraphHopper/Google Routes) and geocoding.
Before commercial launch: security review, privacy policy, data-processing agreements, tests, backups, monitoring, EAS builds, Play Store/App Store accounts and company API approvals are required.

## Start the backend
1. Install Node.js 20+ and Docker.
2. `docker compose up -d`
3. `cd server && cp .env.example .env`
4. `npm install`
5. `npx prisma generate && npx prisma migrate dev --name init`
6. `npm run dev`

The API listens on `http://localhost:4000`. For a physical phone, set `EXPO_PUBLIC_API_URL` to your computer's LAN IP, not localhost.

## Start mobile
1. `cd mobile && npm install`
2. `npx expo start`
3. Open with Expo Go or build with EAS after configuring app identifiers.

## Initial account
Register the first company admin through `POST /auth/register-company`.
Then create courier accounts through `POST /auth/create-courier` while authenticated as that company admin.


## Casablanca maps update (development)
- Mobile app now includes a Casablanca-first map screen with street/address search.
- Map tiles are currently streamed from OpenStreetMap and therefore require internet.
- Address lookup is proxied through `/geo/search` using Nominatim for low-volume development only.
- This is NOT yet a complete offline map of every Moroccan street. Production requires a compliant tile/geocoding provider or self-hosted OSM infrastructure, local map packages (e.g. MBTiles/PMTiles), caching, and field validation street-by-street.
- Public Nominatim and public OSM tile servers have usage policies and must not be treated as an unrestricted production backend.


## Casablanca offline data preparation
See `maps/casablanca/README.md` and run `maps/casablanca/build-casablanca.sh` to create a dated Casablanca OSM extract. Offline mobile tiles are not yet integrated; the app reports this honestly rather than claiming offline coverage.


## Offline map integration update
The mobile map screen now uses MapLibre and includes an offline-region download flow for Casablanca
(bounds approx. -7.80,33.45 to -7.35,33.72; zoom 9–16). Configure
`EXPO_PUBLIC_MAP_STYLE_URL` with a licensed MapLibre style/tile source or ROUTEX-hosted tile server.
The offline pack is not pre-populated in this source ZIP: it is downloaded on-device from that
configured provider. Do not use public OpenStreetMap standard tile servers for bulk/offline downloads.
A native EAS development/production build is required; Expo Go alone is not sufficient for this
native MapLibre integration. The offline download must be tested on real devices before launch.
