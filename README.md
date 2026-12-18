# EcoExplorer

EcoExplorer summarizes climate, vegetation, productivity, soils, and terrain for a user-defined area. It includes two Google Earth Engine scripts and a Streamlit uploader for bringing existing boundaries into Earth Engine.

## How the analysis works

1. **Choose an area and a reference year.** Draw a boundary on the map or select a saved Earth Engine polygon. The scripts clip gridded inputs to the area and use five-year summaries for climate and RAP vegetation. Annual charts provide longer context for temperature, precipitation, and herbaceous productivity.
2. **Describe vegetation and growing conditions.** TerraClimate provides temperature, precipitation, and actual and potential evapotranspiration. The app reports precipitation divided by potential evapotranspiration as an aridity index. Rangeland Analysis Platform (RAP) maps estimate cover of annual grasses and forbs, perennial grasses and forbs, shrubs, trees, litter, and bare ground. SoilGrids provides shallow soil carbon and texture indicators, and ALOS elevation data provide slope.
3. **Compare herbaceous production with a climate-based potential.** The reported actual net primary production (NPP) combines RAP estimates for annual and perennial grasses and forbs. Potential NPP is the lower of two empirical estimates, one based on mean annual temperature and one based on mean annual precipitation. The app counts only positive differences between potential and actual NPP and applies a fixed 20% factor to that difference for its potential additional soil-carbon estimate. This is a screening estimate based on a modeled productivity gap and an assumed conversion factor. It should not be interpreted as a measured sequestration rate or a prediction of the effect of a specific management practice.
4. **Screen the area by tree cover.** The tree-cover threshold identifies pixels above the selected percentage and estimates the acreage remaining after those pixels are excluded. With vector downloads enabled, the included area can be downloaded as KML, shapefile, or GeoJSON. The threshold describes the area screen. Regional climate and vegetation summaries describe the selected boundary.

## Which script to use

- [EcoExplorer NLCD](gee/EcoExplorer_NLCD.js) uses the National Land Cover Database tree canopy cover product for tree-cover screening. Its herbaceous productivity and vegetation composition still come from RAP.
- [EcoExplorer RAP](gee/EcoExplorer_RAP.js) uses the same five-year RAP tree-cover estimate for tree-cover statistics and screening. Both scripts use RAP for the other vegetation summaries.

Tree-cover layers can differ in coverage and values. Record the script, reference year, and threshold when comparing acreage across runs.

## Run EcoExplorer

1. Open the selected script in the Google Earth Engine Code Editor using an Earth Engine-enabled project. Review access to the configured datasets and saved polygon folder.
2. Draw or select a polygon, choose the year and tree-cover threshold, then run the analysis. Review the summary, charts, and optional map layers.
3. Enable vector downloads if you need the screened boundary for another GIS workflow.

### Upload an existing boundary

Install the dependencies with `pip install -r requirements.txt`. Configure Earth Engine credentials and write access to your intended asset folder, then start the [Streamlit uploader](app.py) with `streamlit run app.py`. The [public-destination variant](app_public.py) can be run with `streamlit run app_public.py`.

Upload a zipped shapefile, GeoJSON, or KML. The uploader creates an Earth Engine vector asset. Refresh EcoExplorer to see the boundary when the uploader and Earth Engine script use the same asset folder. Review the destination and its access settings before uploading a boundary, and keep service-account credentials outside the repository.
