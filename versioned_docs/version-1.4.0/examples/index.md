---
title: "Worked examples"
sidebar_label: "Overview"
sidebar_position: 0
description: "Real public datasets mapped to NGSI-LD end to end, each example adding one idea to the ones before it."
keywords: ["NGSI-LD", "worked example", "Smart Data Models", "data transformation"]
---

# Worked examples

Each example maps one real public dataset from beginning to end: where the data comes from, the mapping that shapes it, the command that runs it, and the entities that come out. The order is a reading order, so each one builds on the ones before it.

The mappings, manifests, and schemas themselves live in [vela-tools/cassiopeia-examples](https://github.com/vela-tools/cassiopeia-examples), where a runner executes every example and checks its output against what its page claims.

**[JSON field mapping](./01-json-field-mapping/index.md)** → `ChemicalElement`

Map a JSON array to ChemicalElement entities and keep each copied field in its JSON type.

**[ID collisions](./02-json-id-collision/index.md)** → `City`

See how a weak city ID merges records, then add a geohash from the coordinates.

**[GeoJSON Smart Data Model](./03-geojson-smart-data-model/index.md)** → `OffStreetParking`

Map GeoJSON to OffStreetParking and validate it against the published schema.

**[CSV conditionals](./04-csv-conditionals/index.md)** → `BikeHireDockingStation`

Read a semicolon-delimited CSV, translate codes, and build an address object.

**[Attribute guards](./05-geojson-attribute-guards/index.md)** → `OffStreetParking`

Combine conditional values with constants and omit invalid source values.

**[Messy CSV headers](./06-csv-messy-headers/index.md)** → `MonthlyPrecipitationObserved`

Address unusual Latin-1 CSV headers and parse comma decimals.

**[observedAt observations](./07-csv-observed-at/index.md)** → `GoldPriceObserved`

Keep monthly measurements under one entity ID with observedAt.

**[LanguageProperty](./08-json-language-property/index.md)** → `Region`

Build a LanguageProperty and read a hyphenated source key.

**[Manifests](./09-csv-manifest/index.md)** → `Airport` `Airline`

Use a manifest to map two headerless CSV files in one run.

**[JSON relationships](./10-json-relationships/index.md)** → `Region` `Subregion` `Country` `State`

Connect region, subregion, country, and state entities.

**[CSV relationship graph](./11-csv-relationship-graph/index.md)** → `Flight` `Airport` `Airline` `AircraftModel` `Country`

Link routes, airports, airlines, aircraft models, and countries.

**[ListRelationship](./12-csv-list-relationship/index.md)** → `Flight` `Airport` `Airline` `AircraftModel` `Country`

Use a ListRelationship when one route has several aircraft models.

**[Entities per item](./13-json-synthetic-entities/index.md)** → `Mountain` `Country`

Create country entities from a mountain's country field.

**[XML unit codes](./14-xml-unit-code/index.md)** → `WeatherObserved`

Map XML measurements with unitCode and observedAt.

**[Shapefile enums](./15-shapefile-enum-decoding/index.md)** → `Port`

Read a zipped shapefile and decode its coded columns.

**[KMZ namespacing](./16-kmz-folder-namespacing/index.md)** → `ParkPointOfInterest`

Package a KML as a KMZ, namespace its records by folder, and pass placemark geometry through.

**[KML collections](./17-kml-folder-collections/index.md)** → `CitiBikeStation` `BikeRentalShop` `Sightseeing` `PublicRestroom`

Route four KML folders to four mappings.

**[GRIB1 derived values](./18-grib1-derived-values/index.md)** → `WeatherObserved`

Derive weather values from GRIB1 components.

**[GRIB2 byte ranges](./19-grib2-byte-range/index.md)** → `WeatherObserved`

Fetch selected GRIB2 fields by byte range.

**[Local @context](./20-csv-at-context/index.md)** → `ExoPlanet` `Star`

Define a JSON-LD context for an invented model, and materialise its host star as a second entity.

**[JSON datasetId](./21-json-dataset-id/index.md)** → `WeatherForecast`

Keep forecasts from several models under one attribute.

**[Temporal to broker](./22-csv-broker-temporal/index.md)** → `TropicalCyclone`

Fold a track and deliver it to Scorpio.

**[Scheduling](./23-json-scheduling/index.md)** → `AirQualityObserved`

Poll a sensor feed and upsert entities on a schedule.

**[ListProperty](./24-json-list-property/index.md)** → `BicycleCounter`

Store hourly counts in an ordered ListProperty.

**[JsonProperty](./25-geojson-json-property/index.md)** → `WeatherAlert`

Keep an alert's changing parameters object in a JsonProperty.

**[VocabProperty](./26-csv-vocab-property/index.md)** → `UrbanMobilityPoint`

Turn an OpenStreetMap tag into a VocabProperty IRI.

**[Custom schemas](./27-csv-custom-schema/index.md)** → `ExoPlanet` `Star`

Validate two invented models against two local JSON Schemas in one run.

**[Advanced schema validation](./28-json-advanced-schema/index.md)** → `FoodProduct`

Validate wrappers and metadata in normalized output.

**[Multi-attribute relationships](./29-csv-multi-attribute-relationship/index.md)** → `Flight` `Airport` `Airline` `AircraftModel` `Country`

Give a Flight one servesAirport name for its departure and arrival airports, distinguished by datasetId.

**[Nested relationships](./30-csv-nested-relationship/index.md)** → `Movie`

Give a Movie's hasLeadActor relationship a nested playsCharacter relationship and a billingOrder property.

**[Geometry conversion](./31-geojson-geometry-conversion/index.md)** → `Region`

Demote an administrative region's MultiPolygon to the largest Polygon and derive a map-pin centroid beside it.

**[Nested collections](./32-json-nested-collections/index.md)** → `AirQualityMonitoringSite` `AirQualityIndexObserved`

Map records nested several arrays deep, each reading what encloses it.

**[NetCDF grid subset](./33-netcdf-grid-subset/index.md)** → `AirQualityForecast`

Fetch a NetCDF forecast subset and convert molar concentrations.

**[Station time series](./34-netcdf-station-time-series/index.md)** → `WeatherObserved`

Map CF station time series from ERDDAP to one observed entity per buoy.

**[Masked cells](./35-netcdf-masked-cells/index.md)** → `SeaConditions`

Map only the sea cells of a land-masked NetCDF grid.

**[GeoPackage](./36-geopackage-lau-municipalities/index.md)** → `LocalAdministrativeUnit`

Reproject a GeoPackage from EPSG:3035 and map its municipalities.

**[GeoPackage tables](./37-geopackage-multiple-tables/index.md)** → `FederalState` `District` `Municipality`

Route three GeoPackage tables to three mappings and link them.

**[Input options](./38-csv-input-options/index.md)** → `AirQualityObserved`

Fetch a keyed CSV export and a stacked-header table, then query both on a broker.

**[URN and IRI](./39-geojson-urn-identifier/index.md)** → `Dataset`

Read a WMO URN, a DOI, and a list of vocabulary IRIs as validated values.

**[Embedded JSON text](./40-json-embedded-text/index.md)** → `SpeciesObservation`

Decode a JSON object stored as text inside each record into a JsonProperty.

**[Scopes](./41-json-entity-scope/index.md)** → `WaterLevelStation`

Give each water-level station one scope per observing network it belongs to, and one for the Great Lakes.

**[Roadworks geometry](./42-geojson-geometry-collection/index.md)** → `RoadWork`

Keep Berlin's point-and-line roadworks as a GeometryCollection, and read Munich's in WGS 84 with the time its server answered.

**[SensorThings latest](./43-sensorthings-latest-read/index.md)** → `WaterObserved`

Read the newest water level and discharge of every river gauge from a SensorThings server.

**[SensorThings range](./44-sensorthings-range-read/index.md)** → `WaterObserved`

Read six hours of river gauge readings and write each gauge as a series of instances.

**[SensorThings reading keys](./45-sensorthings-reading-keys/index.md)** → `WaterObserved`

Read gauges that serve each property twice and pick each gauge's finest reading.

**[SensorThings incremental](./46-sensorthings-incremental-broker/index.md)** → `WaterObserved`

Read each new river gauge reading once, every five minutes, into a broker's temporal API.

**[SensorThings inventory](./47-sensorthings-station-inventory/index.md)** → `Device`

Write every Thing of a SensorThings server as a Device, those without data streams included.

**[SensorThings locations](./48-sensorthings-multiple-locations/index.md)** → `PointOfInterest`

Map air quality stations whose place is served twice, as a point and as a postal address.

**[SensorThings MultiDatastreams](./49-sensorthings-multidatastreams/index.md)** → `WeatherObserved`

Read a weather station whose wind speed and gust are measured together, beside its other readings.

**[SensorThings historical locations](./50-sensorthings-historical-locations/index.md)** → `TrafficFlowObserved`

Read a counting station's daily counts with the places it was recorded at, as a track.

**[SensorThings end to end](./51-sensorthings-taiwan-end-to-end/index.md)** → `AirQualityObserved` `WeatherObserved` `WaterObserved` `FloodMonitoring`

Read five live SensorThings services incrementally into one broker every fifteen minutes.

**[NGSI-v2 current read](./52-ngsi-v2-current-read/index.md)** → `WeatherObserved`

Read the weather stations of two cities' NGSI-v2 brokers into files through one mapping.

**[NGSI-v2 mirror](./53-ngsi-v2-broker-mirror/index.md)** → `AirQualityObserved` `NoiseLevelObserved`

Mirror a city's air quality and noise stations from its NGSI-v2 broker into an NGSI-LD broker every five minutes.

**[NGSI-v2 scaffold](./54-ngsi-v2-scaffolded-mappings/index.md)** → `WeatherObserved` `AirQualityObserved` `NoiseLevelObserved`

Let Cassiopeia write the mappings of three of a broker's entity types, review its notes, and run them.

**[NGSI-v2 history](./55-ngsi-v2-temporal-history/index.md)** → `NoiseLevelObserved`

Keep every reading of a city's noise stations from its NGSI-v2 broker in an NGSI-LD broker's temporal API, every five minutes.

**[NGSI-v2 relationship](./56-ngsi-v2-relationship/index.md)** → `WasteContainer` `WasteContainerModel`

Read a city's waste containers and their models from its NGSI-v2 broker, and write a relationship between them that resolves.
