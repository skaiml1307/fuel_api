# Fuel Route Optimization API

A backend system built with **Django REST Framework** and **OpenRouteService** for calculating optimal fuel stops along a driving route in the USA.  
It uses a provided dataset of fuel prices and vehicle specifications to determine cost‑effective stops and total fuel cost.

---

## Features
- **Routing**
  - Accepts start and finish coordinates (longitude, latitude)
  - Fetches driving route using OpenRouteService
- **Fuel Optimization**
  - Calculates distance, gallons needed, and number of stops
  - Selects cheapest fuel stations from dataset
- **Cost Calculation**
  - Computes total fuel cost (10 mpg assumption, 500‑mile range)
- **API Response**
  - Returns route summary, fuel stops, total cost, and raw map JSON

---

## Tech Stack
- Django (backend framework)
- Django REST Framework (API layer)
- SQLite (database)
- OpenRouteService (routing API)
- Python Requests (API calls)

---

## Setup Instructions (Windows)

1. **Clone the repository**
   ```powershell
   git clone <your-repo-url>
   cd fuel_api
2. **Create virtual environment**
    ```powershell
    python -m venv .venv
    .venv\Scripts\activate
3. **Install dependencies**
   ```powershell
   pip install -r requirements.txt
4. **Run migrations**
    ```powershell
    python manage.py migrate
5. **Load fuel price data**
    ```powershell
    python manage.py loaddata fuel_prices.json
    #(or use the custom management command if provided)
6. **Run the server**
    ```powershell
    python manage.py runserver
7. **Test in Postman**
# Import FuelAPI.postman_collection.json into Postman
# Example request:
GET http://127.0.0.1:8000/api/route/?start=-74.006,40.7128&finish=-118.2437,34.0522

### Roles
This API is open for testing and does not enforce role‑based access.
Future extensions may add roles for Admin, Analyst, and Viewer.

#### API Endpoints
Routing & Fuel Stops

GET /api/route/?start=<lon,lat>&finish=<lon,lat>  
Returns route summary, fuel stops, total cost, and map data.

##### Notes
- Vehicle range is fixed at 500 miles.
- Fuel efficiency is fixed at 10 mpg.
- Fuel stops are chosen globally by cheapest price (simplified).
- OpenRouteService API key must be valid and set in views.py.