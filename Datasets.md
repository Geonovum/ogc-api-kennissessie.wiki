This instructional sample implementation comes with sample data from the Dutch municipality [Amstelveen](https://amstelveen.nl), taken from their [Open Data portal](https://data.amstelveen.nl).

* NAP Bemchmarks
* Municipal border Amstelveen
* Energy Labels
* Neighborhood boundaries of Amstelveen
* Room-by-Room Rental
* Solar panel inventory

These datasets were chosen because of their geometry type, amount of records, data content - to highlight features of the OGC API Feature (OAPIF) specification.

## Dataset location

The root of the repo has a folder named `data` that will host all data for both API Features and API Processes (and in the future API-Records). Within `data`, the folder `datasets` hosts the geojson files and their associated metadata (as sidecars).

<img width="189" height="90" alt="Screenshot 2025-09-21 at 10 43 08" src="https://github.com/user-attachments/assets/33cb7684-e83b-422b-a8c7-82f3b2d75d63" />


> The `data` folder is NOT copied to the Docker image!

## Sidecar file
Each `geojson` file as a sidecar file, as a yml file, containing metadata for the geojson file. 

The sidecar files contain `title`, `description`, `keywords` for use in the html interface exposed by OAPIF. As well as the storage crs (remember that geojson does not contain a crs attribute, as it defaults to WGS84 (urn:ogc:def:crs:OGC::CRS84).
Further more a `schema` definition and list of `queryables`

<img width="722" height="923" alt="Screenshot 2025-09-21 at 10 43 33" src="https://github.com/user-attachments/assets/397c1822-4fc1-49e6-b2d5-9a510a4f0f5e" />

The sidecar file is made manually.


 
 