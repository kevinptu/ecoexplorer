# EcoExplorer

EcoExplorer combines Google Earth Engine scripts for pulling site information on climate, soils and vegetation with a Streamlit uploader for Earth Engine assets.

- [NLCD script](gee/EcoExplorer_NLCD.js) explores National Land Cover Database data. Set the input asset locations for your project before running.
- [RAP script](gee/EcoExplorer_RAP.js) explores Rangeland Analysis Platform data. Review its configured datasets and project assets.
- [Streamlit uploader](app.py) is the existing deployment entry point. [Public uploader variant](app_public.py) contains the public asset destination configuration.

Paste a GEE script into the Earth Engine Code Editor and run it under an authorized project. For the uploader, install dependencies with `pip install -r requirements.txt`, configure Earth Engine authentication and access to the upload destination, and run `streamlit run app.py` or `streamlit run app_public.py`. Keep service-account credentials outside the repository.
