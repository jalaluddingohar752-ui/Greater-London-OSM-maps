# Greater-London-OSM-maps
This repository contains high-fidelity OpenStreetMap (OSM) data layers and processed maps covering the Greater London area. The dataset includes detailed vector layers for administrative boundaries, transportation networks, and urban land use, specifically optimized for urban planning and spatial analysis.
Technical Workflow
The creation of these maps involved a hybrid cloud-to-desktop pipeline:

Data Acquisition: Leveraged Google Earth Engine (GEE) to filter and export large-scale OSM datasets and satellite-derived indices. This allowed for precise temporal filtering and efficient handling of the Greater London spatial extent.

Map Processing: All vector styling, topology cleaning, and cartographic rendering were performed in QGIS.

Coordinate System: Data is projected in EPSG:4326 (WGS 84) for web compatibility, with styling optimized for EPSG:27700 (British National Grid) for local accuracy.
