# Pavement Marking Extraction from Satellite/Aerial Imagery  
## Challenge Report — Core Solution, Methodology & Dashboard

---

## 1. Core Solution Concept

**GeoExtract AI** is a web-based system that **detects and extracts pavement markings** (lane lines, crosswalks, symbols, arrows) from **satellite or aerial imagery**. The pipeline:

1. **Ingests** a single aerial/satellite image (e.g. orthophoto, drone, or satellite tile).
2. **Detects** pavement markings using a **hybrid approach**: semantic segmentation (ML) to identify road/sidewalk surfaces, plus **color-based feature detection** (white and yellow) to find markings.
3. **Differentiates** markings from other white/yellow objects (e.g. roofs, vehicles) by **restricting detections to road and sidewalk regions** predicted by the model.
4. **Vectorizes** the resulting binary mask into **polygon geometries** and outputs **GeoJSON** suitable for GIS (e.g. QGIS) and for visualization on an **interactive map dashboard**.

The emphasis is on **explainable, reproducible processing**: image preprocessing → feature detection → classification/restriction → vectorization, with clear separation between ML (road/sidewalk) and image processing (marking color and shape).

---

## 2. Unique Value Proposition

- **Hybrid AI + image processing**: Uses a **CNN-based semantic segmentation model** (SegFormer) to identify “road” and “sidewalk,” then applies **color thresholding** only within those regions. This reduces false positives (e.g. white cars, roofs) compared to color-only methods.
- **Fallback for aerial views**: When the model does not detect road/sidewalk (e.g. oblique or atypical aerial imagery), the system **falls back to color-only detection** so markings can still be extracted.
- **GIS-ready output**: Exported GeoJSON is in a standard format (FeatureCollection with polygon features, optional pixel or geographic coordinates) for use in **QGIS** or other GIS tools.
- **Transparent pipeline**: Each step—preprocessing, inference, masking, morphology, vectorization—is implemented explicitly so the **computational approach** (preprocessing, feature detection, classification) can be described and reproduced.

---

## 3. Key Technologies and Data Used

| Layer | Technology / Data |
|-------|-------------------|
| **Backend** | Python 3.10+, FastAPI, Uvicorn |
| **ML / segmentation** | PyTorch, Hugging Face Transformers; **SegFormer** (e.g. `nvidia/segformer-b0-finetuned-ade-512-512`) fine-tuned on **ADE20k** (semantic classes: Road = 6, Sidewalk = 11) |
| **Image processing** | OpenCV (cv2): HSV color space, thresholding, morphological ops (open/dilate). NumPy for array operations. |
| **Vectorization / GIS** | Rasterio (raster → shapes), Shapely (geometry), GeoPandas (GeoDataFrame → GeoJSON) |
| **Frontend** | React 19, TypeScript, Vite; Leaflet + react-leaflet for map; Tailwind CSS |
| **Data** | **Input**: User-uploaded aerial/satellite imagery (e.g. PNG, JPEG, WebP). **Output**: GeoJSON FeatureCollection of polygon features (class: marking). No pre-curated pavement dataset required for inference; model uses ADE20k classes. |

---

## 4. Methodology — How the System Detects, Differentiates, and Categorizes Pavement Markings

### 4.1 Overview of the Computational Pipeline

```
Uploaded image → Preprocessing → ML road/sidewalk mask → Color marking mask
    → Combine (markings on road) / Fallback (color-only) → Morphology → Vectorize → GeoJSON
```

### 4.2 Image Preprocessing

- **Loading**: Image is loaded in RGB (PIL) and converted to BGR for OpenCV where needed.
- **No resizing for inference**: The SegFormer processor may resize internally; logits are **upsampled back to original image dimensions** (bilinear interpolation) so the road mask aligns pixel-wise with the input.
- **Color space**: For marking detection, the image is converted to **HSV** to separate brightness (V) and hue (H) so white and yellow can be thresholded robustly across lighting.

### 4.3 Feature Detection — Marking Pixels (Color)

- **White markings**: HSV ranges (e.g. H: 0–180, S: 0–60, V: 150–255) to capture lane lines and crosswalks that may be slightly gray or shaded.
- **Yellow markings**: HSV (e.g. H: 12–40, S: 60–255, V: 60–255) for yellow lane lines and symbols.
- **Combined color mask**: Union of white and yellow binary masks (`bitwise_or`). This is the **feature detection** step: “where are potential marking pixels?”

### 4.4 Classification / Differentiation — Restricting to Road and Sidewalk (ML)

- **Semantic segmentation**: A **CNN-based model** (SegFormer) predicts a class per pixel using ADE20k labels.
- **Road mask**: Pixels with class **Road (6)** or **Sidewalk (11)** form a binary road/sidewalk mask.
- **Differentiation**: Final marking mask = **intersection** of (1) color marking mask and (2) road/sidewalk mask. Thus the system **categorizes** detections as “pavement markings” by restricting to **surfaces the model classifies as road or sidewalk**, reducing false positives from roofs, cars, etc.
- **Fallback**: If the intersection has very few pixels (e.g. &lt; 100), the pipeline uses **color-only** mask so that markings can still be extracted when the model does not recognize road (e.g. unusual viewing angle or resolution).

### 4.5 Post-processing and Vectorization

- **Morphology**: Small 3×3 open then dilate to reduce noise and connect nearby marking pixels.
- **Vectorization**: Rasterio `shapes()` is used on the binary mask (with identity transform when no georeference is provided) to get polygon boundaries; each contiguous region of value 255 becomes a polygon. Shapely builds geometries; GeoPandas simplifies (e.g. 1 px tolerance) and exports **GeoJSON FeatureCollection**. Each feature has a property such as `"class": "marking"` (categorization at export).

### 4.6 Summary Table: Detection, Differentiation, Categorization

| Step | Purpose | Technique |
|------|---------|-----------|
| Preprocessing | Align dimensions; prepare color space | Resize logits to image size; RGB → HSV |
| Feature detection | Find candidate marking pixels | HSV thresholding (white + yellow) |
| Classification / differentiation | Keep only markings on road/sidewalk | SegFormer semantic segmentation (classes 6, 11) + AND with color mask |
| Fallback | Handle missing road prediction | Use color-only mask if combined mask too small |
| Categorization (output) | Label for GIS | Single class “marking” in GeoJSON properties; geometry type polygon/multipolygon |
| Vectorization | From raster to features | Rasterio shapes → Shapely → GeoPandas → GeoJSON |

---

## 5. Documentation of Dashboard Functionalities and Analytical Outputs

### 5.1 Dashboard Overview

The **GeoExtract AI** dashboard is an interactive web app that:

- Lets users **upload** aerial/satellite imagery.
- Runs the **detection pipeline** on the server and returns the image plus extracted GeoJSON.
- **Visualizes** the image as a map overlay and the **detected markings as vector layers** (blue outlines).
- Provides **export** of the detections as GeoJSON and **in-app viewing** of the raw JSON.

### 5.2 Main Functionalities

| Functionality | Description |
|---------------|-------------|
| **Upload Imagery** | User selects an image file (e.g. aerial/satellite). File is sent to the backend, stored, and the **detect** API is called with the stored filename. |
| **Detection pipeline** | Backend runs: segment_image (hybrid ML + color) → raster_to_vector → returns GeoJSON + image dimensions + image URL. |
| **Map view** | Leaflet map with **CRS.Simple** for pixel-aligned display. The **uploaded image** is shown as an **ImageOverlay**; **detected polygons** are drawn as a **GeoJSON layer** (blue stroke). Bounds and coordinates are clamped to valid ranges to avoid map errors. |
| **Export GIS Data** | Downloads the current detections as a **GeoJSON file** (e.g. `detections_qgis_ready.geojson`) for use in QGIS or other GIS tools. |
| **View Data** | Opens a modal with the **raw GeoJSON** (pretty-printed) so users can inspect structure and coordinates. |
| **Empty result message** | If the pipeline returns an empty FeatureCollection, the dashboard shows a message that **no pavement markings were detected** and that the JSON is valid but empty. |

### 5.3 Analytical Outputs

- **Visual**: Overlay of **extracted polygon outlines** on the source image (markings as one layer).
- **Tabular/structural**: GeoJSON FeatureCollection; each feature has geometry (polygon/multipolygon) and properties (e.g. `class: "marking"`).
- **Export**: One GeoJSON file per run, suitable for **further analysis or policy mapping** in GIS.

---

## 6. Policy and Architectural Recommendations

### 6.1 Policy

- **Data and privacy**: Run processing on **user-uploaded imagery** or on imagery under appropriate licenses; avoid storing sensitive location data longer than needed.
- **Transparency**: Prefer **documented, open pipelines** (as in this report) so agencies can understand how markings are detected and differentiated (e.g. for audits or compliance).
- **Use cases**: Extracted markings can support **inventory of road assets**, **maintenance prioritization**, **safety audits** (e.g. crosswalk presence), and **integration with road management systems**.

### 6.2 Architecture

- **Modular pipeline**: Keep **preprocessing → inference → masking → vectorization** as separate steps so that swapping the ML model (e.g. a pavement-specific model) or the color rules does not require rewriting the rest.
- **API-first**: Backend exposes **upload** and **detect** endpoints so the same logic can drive the dashboard, scripts, or other clients.
- **GeoJSON standard**: Output GeoJSON with optional **CRS and transform** for future support of georeferenced inputs (e.g. GeoTIFF) and consistent integration with GIS.
- **Fallback behavior**: Retain the **color-only fallback** when the road mask is empty so the system remains useful on diverse aerial/satellite conditions.

---

## 7. Interactive Dashboard, Source Code, and URL

- **Dashboard**: Web UI runs locally (or on a deployed host) after starting backend and frontend (see README). Users interact via browser (upload, map, export, view data).
- **Source code**: Repository contains:
  - **Backend**: `backend/` — FastAPI app, `api/` (upload, detect), `processing/` (inference, vectorize).
  - **Frontend**: `frontend/` — React + Vite app, map and sidebar components, upload modal.
- **Run locally**:
  - Backend: `cd backend && pip install -r requirements.txt` (and install PyTorch + transformers if not in requirements) then `uvicorn main:app --reload`.
  - Frontend: `cd frontend && npm install && npm run dev`.
  - Backend API: typically `http://localhost:8000`; Frontend: typically `http://localhost:5173` (or next available port).
- **URL (if applicable)**: If the app is deployed (e.g. cloud or internal server), the submission may include that URL here.

---

## 8. Sample Output Description

- **Input**: One aerial/satellite image (e.g. parking lot, street segment).
- **Output**: 
  - **GeoJSON**: `{"type":"FeatureCollection","features":[...]}` where each feature has `geometry` (polygon/multipolygon in pixel or geographic coordinates) and `properties: {"class":"marking"}`.
  - **Map**: Same image with blue outlines over detected markings; optional download of GeoJSON and in-app “View Data” for raw JSON.
- **Empty case**: If no markings are found, the JSON is `{"type":"FeatureCollection","features":[]}` and the dashboard shows an explicit “no pavement markings detected” message.

---

*This report describes the core solution concept, unique value, technologies, methodology (preprocessing, feature detection, classification), dashboard functionalities, policy and architectural recommendations, and how to run or deploy the interactive dashboard and source code.*
