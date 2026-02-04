# Automatic Pavement Marking Extraction System

This project is a GIS-based web application that detects and extracts pavement markings (lane lines, crosswalks, arrows) from aerial imagery.

**Challenge report (methodology, dashboard, recommendations):** see **[REPORT.md](./REPORT.md)** for core solution concept, unique value, technologies, methodology (preprocessing, feature detection, classification), dashboard documentation, policy/architectural recommendations, and sample output.

## Project Structure
- `backend/`: FastAPI application for image processing and vectorization.
- `frontend/`: React + Vite application for the dashboard and map visualization.

## Prerequisites
- Node.js (v18+)
- Python (v3.10+)

## Setup Instructions

### Backend
1. Navigate to the `backend` directory.
   ```bash
   cd backend
   ```
2. Create a virtual environment and activate it.
   ```bash
   python -m venv venv
   # Windows:
   venv\Scripts\activate
   # Mac/Linux:
   source venv/bin/activate
   ```
3. Install dependencies.
   ```bash
   pip install -r requirements.txt
   ```
4. Run the server.
   ```bash
   uvicorn main:app --reload
   ```
   The API will be available at `http://localhost:8000`.

### Frontend
1. Navigate to the `frontend` directory.
   ```bash
   cd frontend
   ```
2. (Optional) Copy `frontend/.env.example` to `.env` and set `VITE_API_URL` if the API is not at `http://localhost:8000` (e.g. for production).
3. Install dependencies.
   ```bash
   npm install
   ```
4. Run the development server.
   ```bash
   npm run dev
   ```
   Access the dashboard at `http://localhost:5173` (or the port Vite shows).

## Troubleshooting

### "Network Error" when uploading or detecting?
- The frontend cannot reach the backend. **Start the backend first** in a separate terminal:
  ```bash
  cd backend
  venv\Scripts\activate    # Windows
  uvicorn main:app --reload --host 0.0.0.0
  ```
- Check that the API is up: open **http://localhost:8000/api/health** in your browser. You should see `{"status":"ok"}`.
- If the backend runs on a different port or machine, set `VITE_API_URL` in `frontend/.env` (e.g. `VITE_API_URL=http://localhost:8000`).

### Frontend not loading?
- Make sure you have run `npm install` and `npm run dev` in the `frontend` folder.
- If you see a blank page, check the browser console (F12) for errors. We have applied a fix for React 19 type compatibility.

### Pip install "stops" or times out?
- This is common on Windows when downloading large GIS packages like `rasterio` or `opencv`.
- **Solution**: Simply run `pip install -r requirements.txt` again. Pip will resume from where it left off using cached files.

### GeoJSON not showing on map?
- Ensure the Backend is running at `http://localhost:8000`.
- **Test connection**: Open `http://localhost:8000/api/health` in your browser. If it says `{"status":"ok"}`, the backend is working.
- The current detection is based on color thresholding (heuristic AI). Make sure your image has clear, high-contrast pavement markings.

## How to Verify Both are Running
1. **Backend**: Open `http://localhost:8000/api/health`. You should see `{"status":"ok"}`.
2. **Frontend**: Open `http://localhost:5173`. You should see the GeoExtract AI dashboard.

