# NYC Parking Tickets (2025)

An exploration of 2025 New York City parking and camera violations: which violations bring in the most fine money, which agencies issue them, and when during the day the tickets are written.

**Live app:** [nyctickets.streamlit.app](https://nyctickets-m9zzubhvtdwhcravvmqxvp.streamlit.app/)

## What it does

- **Data pull:** downloads 2025 tickets from NYC Open Data's [Open Parking and Camera Violations](https://data.cityofnewyork.us/d/nc67-uf89) dataset (`nc67-uf89`) through the Socrata API. It fetches them in batches of 50,000 and saves them to `socrata_data.csv`.
- **Analysis (`main.ipynb`):** uses Polars to total fines and penalties by issuing agency, rank the top violations by total fine amount, and chart total fines by hour of day.
- **Dashboard (`app.py`):** a Streamlit app. You pick a license-plate state and the number of violations, and it shows a horizontal bar chart of the top violations by total fine amount. Each bar is colored by issuing agency and labeled with its dollar total and ticket count. The table behind the chart is available too.

## Tech stack

Python 3.13 · Polars · pandas · Matplotlib · Streamlit · sodapy · uv

## Project structure

```
app.py              Streamlit dashboard
main.ipynb          Data download and exploratory analysis
socrata_data.csv    2025 ticket data (150,000 rows)
pyproject.toml      Dependencies (managed with uv)
```

## Run locally

```bash
git clone https://github.com/russvanfossen/nyc_tickets
cd nyc_tickets
uv sync
uv run streamlit run app.py
```

You only need the following to refresh the data. Get a Socrata app token from [NYC Open Data](https://data.cityofnewyork.us/), put it in a `.env` file as `TOKEN2=<your token>`, and then run the download cell in `main.ipynb`.

## Data source

NYC Department of Finance, *Open Parking and Camera Violations*, via [NYC Open Data](https://opendata.cityofnewyork.us/).
