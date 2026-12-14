# Data

The data files are not stored in this repository. To run the notebooks, put these files in this folder:

| File | Used by | What it is |
|---|---|---|
| `Airbnb_Listing_Data.csv` | `01_data_cleaning.ipynb` | Raw NYC listings export |
| `Airbnb_Cleaned_Listing_Data.xlsx` | notebooks 02–04 | Cleaned listings used for modeling |

**Source:** [Inside Airbnb](https://insideairbnb.com/get-the-data/), New York City snapshot from September 14–15, 2026 (29,918 listings, 90 variables). Inside Airbnb data is shared under the Creative Commons Attribution 4.0 license.

## Key columns

| Column | Meaning |
|---|---|
| `price_quote_price_per_night` | Nightly price (the modeling target, renamed `price`) |
| `latitude`, `longitude` | Listing location, used to compute distance to Midtown |
| `room_type` | Entire home/apt, private room, hotel room or shared room |
| `minimum_nights` | Minimum stay; under 30 nights is coded as a short stay |
| `accommodates`, `beds`, `bathrooms` | Listing size |
| `amenity_count`, `amenities_list` | Number of amenities and the full list (used for `pets_allowed`) |
