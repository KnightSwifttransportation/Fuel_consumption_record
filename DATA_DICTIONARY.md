Data Dictionary

Dataset Overview

The Fuel Consumption Record dataset contains 20,000 truck trip records with 52 features covering vehicle specifications, driver information, route characteristics, environmental conditions, fuel consumption, operational performance, and vehicle monitoring.

1. Trip Information

| Feature | Description |
|---|---|
| trip_id | Unique identifier for each trip |
| trip_date | Date of the trip |
| trip_start_time_local | Local trip starting time |
| truck_id | Unique truck identifier |
| route_id | Route identifier |

2. Truck Information

| Feature | Description |
|---|---|
| truck_type | Type or category of truck |
| engine_displacement_cc | Engine displacement in cubic centimeters |
| truck_age_years | Age of the truck in years |
| max_payload_kg | Maximum payload capacity in kilograms |

3. Driver Information

| Feature | Description |
|---|---|
| driver_id | Unique driver identifier |
| driver_experience_years | Driver's experience in years |
| driver_style | Driving style classification |

4. Route Information

| Feature | Description |
|---|---|
| origin_city | Trip starting city |
| origin_state | Trip starting state |
| destination_city | Trip destination city |
| destination_state | Destination state |
| planned_distance_km | Planned trip distance |
| road_type | Type of road |
| terrain_type | Geographical terrain category |
| average_road_grade_pct | Average road gradient percentage |
| planned_average_speed_kmh | Planned average speed |
| planned_duration_hours | Expected trip duration |

5. Cargo Information

| Feature | Description |
|---|---|
| cargo_weight_kg | Cargo weight in kilograms |
| payload_utilization_pct | Percentage of maximum payload capacity utilized |

6. Traffic and Weather Information

| Feature | Description |
|---|---|
| traffic_level_forecast | Forecasted traffic condition |
| weather_forecast | Forecasted weather condition |
| temperature_forecast_c | Forecasted temperature in Celsius |
| wind_speed_forecast_kmh | Forecasted wind speed |
| precipitation_probability | Probability of precipitation |

7. Fuel Consumption and Cost

| Feature | Description |
|---|---|
| diesel_price_usd_per_liter | Diesel price per liter |
| fuel_consumed_liters | Total fuel consumed during the trip |
| fuel_cost_usd | Total fuel cost in USD |
| fuel_efficiency_l_per_100km | Fuel consumption per 100 kilometers |

8. Actual Trip Performance

| Feature | Description |
|---|---|
| actual_distance_km | Actual distance traveled |
| actual_average_speed_kmh | Actual average driving speed |
| actual_trip_duration_hours | Actual trip duration |
| idle_time_minutes | Total vehicle idle time |
| stop_count_during_trip | Number of stops during the trip |

9. Engine and Vehicle Monitoring

| Feature | Description |
|---|---|
| average_engine_rpm | Average engine revolutions per minute |
| average_engine_temperature_c | Average engine temperature in Celsius |
| odometer_start_km | Odometer reading at trip start |
| odometer_end_km | Odometer reading at trip end |
| average_tire_pressure_psi | Average tire pressure in PSI |
| engine_fault_code_count | Number of engine fault codes |

10. Fuel Tank and Refueling Information

| Feature | Description |
|---|---|
| fuel_tank_capacity_liters | Total fuel tank capacity |
| fuel_level_start_liters | Fuel level at trip start |
| refueled_liters_during_trip | Fuel added during the trip |
| refueling_stop_count | Number of refueling stops |
| fuel_level_end_liters | Fuel level at trip end |

11. Maintenance and Driving Behavior

| Feature | Description |
|---|---|
| days_since_last_service | Days elapsed since last vehicle service |
| brake_events_per_100km | Brake events per 100 kilometers |
| gps_signal_quality | GPS signal quality indicator |

Dataset Summary

- Total Records: 20,000
- Total Features: 52
- Primary Entity: Truck Trip
- Main Applications: Fuel Consumption Prediction, Fuel Cost Analysis, Anomaly Detection, and Fleet Performance Monitoring.
