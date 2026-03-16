# Residential EV Charging Patterns Analysis

## Project Overview
As Electric Vehicles (EVs) gain popularity, apartment buildings are increasingly retrofitting their parking garages with shared charging stations. This project analyzes the EV charging habits of residential tenants using a dataset hosted on Google BigQuery. The objective is to provide apartment building managers with actionable insights into shared charging station usage, helping them mitigate competition for ports and optimize charger availability.

## Dataset
The data is structured in a Google BigQuery database under the `VEHICLES` schema, within a single table named `CHARGING_SESSIONS`. It includes comprehensive details on each charging session, such as:
- **`garage_id`**: Identifier for the garage/building.
- **`user_id`**: Identifier for the individual user.
- **`user_type`**: Type of the station access (`Shared` or `Private`).
- **`start_plugin` / `end_plugout`**: Exact timestamps for session start and end.
- **`start_plugin_hour` / `end_plugout_hour`**: Hour of the day (in military time) the session began and ended.
- **`duration_hours`**: Overall length of the charging session.
- **`el_kwh`**: Amount of electricity consumed (in Kilowatt hours).
- **`month_plugin` / `weekdays_plugin`**: Truncated temporal data indicating the month and day of the week.

## Analysis Performed
The analysis is conducted via SQL queries executed within a Jupyter Notebook environment. The focus is specifically on understanding the behaviors surrounding `Shared` user-type charging stations.

Key inquiries include:

1. **Unique Users per Garage (`unique_users_per_garage`)**
   - Identifies the total number of distinct users utilizing shared stations within each specific garage.
   - **Business Value**: Helps managers understand the adoption rate and physical spread of demand across different buildings.

2. **Peak Charging Times (`most_popular_shared_start_times`)**
   - Extracts the top 10 most popular combinations of weekdays and arrival hours for shared charging sessions.
   - **Business Value**: Assists in spotting peak congestion periods (e.g., Sundays at 5:00 PM, Fridays at 3:00 PM) to potentially implement fair-use policies or off-peak incentives.

3. **High-Duration Charging Users (`long_duration_shared_users`)**
   - Flags individual users whose average charging session duration exceeds 10 hours.
   - **Business Value**: Crucial for identifying "port-hogging" behaviors, giving managers data to communicate with users about freeing up chargers for other tenants.

## Recommended GitHub Repository Names
Depending on your naming preferences, here are a few strong options for naming this repository:
- `residential-ev-charging-patterns`
- `ev-charging-habits-sql`
- `apartment-ev-charging-analysis`
- `shared-ev-charging-insights`

## Technologies Used
- **SQL (Google BigQuery Dialect)**: For data extraction, filtration, grouping, and aggregation.
- **Jupyter Notebook**: For querying the dataset and structuring the descriptive workflow and table visualizations.

## Getting Started
To view the analysis, open the `notebook.ipynb` file in a Jupyter environment (like JupyterLab, VS Code, or Google Colab) or view it natively on GitHub.

---
**Sources:**
- **Data**: [Kaggle - Residential EV charging from apartment buildings](https://www.kaggle.com/datasets/anshtanwar/residential-ev-chargingfrom-apartment-buildings) (CC BY 4.0)
