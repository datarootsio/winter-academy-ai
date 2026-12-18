# World Countries & Lifestyle Trivia Dataset

Two clean, analysis-ready CSVs covering **195 sovereign countries** across wellbeing, economy, food & drink, health, tech, travel, climate, energy, and cultural trivia.

## Files

- **`countries.csv`** (195 rows × 69 columns) — Latest available snapshot per country (mostly 2022–2026). 178 of 195 countries have 55+ columns populated.
- **`countries_history.csv`** (5,070 rows × 20 columns) — Annual time series (`2000–2025`) for 16 core indicators (`population`, `happiness_score`, `life_expectancy_years`, `gdp_per_capita_ppp_usd`, `annual_working_hours`, `internet_users_pct`, `co2_per_capita_tonnes`, `renewables_electricity_pct`, `solar_electricity_pct`, `wind_electricity_pct`, `median_age`, `urban_pop_pct`, `daily_calories_kcal`, `meat_kg_per_capita`, `tourist_arrivals`, `avg_temp_c`).

---

## Columns in `countries.csv`

### Identity & Geography
- `iso3`, `country`, `flag`, `capital`, `region`, `subregion` — Country identifiers & geography (`mledoze/countries`)
- `latitude`, `longitude`, `area_km2`, `landlocked` — Location, area (km²), landlocked flag
- `bordering_countries`, `official_languages` — Number of land neighbors and official languages
- `population`, `population_density_per_km2`, `urban_pop_pct`, `median_age`, `fertility_rate` — Demographics (OWID / UN)

### Wellbeing, Work & Wealth
- `happiness_score` — World Happiness Report Cantril ladder, 0–10 (OWID / WHR, up to 2025)
- `life_expectancy_years` — Life expectancy at birth, years (OWID / UN)
- `gdp_per_capita_ppp_usd` — GDP per capita, PPP constant international $ (OWID / World Bank)
- `annual_working_hours` — Average annual hours worked per worker (OWID / Penn World Table, 129 countries)
- `gini_index` — Income inequality, 0–100 scale (OWID / World Bank PIP)
- `tax_revenue_pct_gdp` — Tax revenue as % of GDP (OWID / UNU-WIDER)
- `hdi` — Human Development Index, 0–1 (OWID / UNDP)
- `democracy_index` — Electoral democracy index, 0–1 (OWID / V-Dem)
- `interpersonal_trust_pct` — % saying "most people can be trusted" (OWID / World Values Survey, 112 countries)
- `mean_years_schooling` — Average years of schooling (OWID / Barro-Lee & UNESCO)
- `rd_spending_pct_gdp` — R&D expenditure as % of GDP (OWID / UNESCO)
- `health_spending_per_capita_ppp` — Current health expenditure per capita, PPP international $ (OWID / World Bank)

### Food, Drink & Health Trivia
- `daily_calories_kcal` — Daily food supply in kcal/person/day (OWID / FAO, 2024)
- `diet_sugar_kcal`, `diet_meat_kcal`, `diet_dairy_eggs_kcal`, `diet_fruit_veg_kcal`, `diet_cereals_kcal`, `diet_oils_fats_kcal` — Daily kcal/person by food group (OWID / FAO, 2024)
- `meat_kg_per_capita`, `beef_kg_per_capita`, `pork_kg_per_capita`, `poultry_kg_per_capita`, `seafood_kg_per_capita` — Annual supply in kg/person/year (OWID / FAO, 2024)
- `alcohol_total_litres` — Total pure alcohol consumed, litres/person 15+/yr (OWID / WHO)
- `beer_litres_pure_alcohol`, `wine_litres_pure_alcohol`, `spirits_litres_pure_alcohol` — Recorded consumption in litres of pure alcohol/person 15+/yr (OWID / WHO, 2022)
- `food_budget_share_pct` — Share of household expenditure spent on food, % (OWID / USDA, 103 countries)
- `obesity_rate_pct`, `smoking_rate_pct` — Share of adults with BMI ≥ 30 / who smoke, % (OWID / WHO, 2024)
- `avg_male_height_cm`, `avg_female_height_cm` — Average adult height in cm, latest 1996 birth cohort (OWID / NCD-RisC)

### Tech, Travel, Prices & Culture
- `internet_users_pct` — Share of population using the internet, % (OWID / World Bank)
- `broadband_per_100`, `mobile_subs_per_100` — Subscriptions per 100 people (OWID / World Bank)
- `tourist_arrivals`, `tourists_per_resident` — Annual overnight international arrivals & ratio to population (OWID / UN Tourism)
- `air_passengers_per_capita` — Annual air passengers carried by country-registered carriers per resident (OWID / World Bank)
- `vehicles_per_1000` — Registered motor vehicles per 1,000 people (OWID / WHO)
- `big_mac_price_usd` — Price of a Big Mac in USD (The Economist Big Mac Index, 2026, 72 countries)
- `nobel_prizes`, `nobel_prizes_per_million` — All-time individual Nobel laureates by modern country of birth & per million residents (Official Nobel Prize API)

### Climate, Nature & Energy
- `avg_temp_c` — Annual average surface temperature in °C, 2025 (OWID / Copernicus ERA5)
- `temp_seasonal_swing_c` — Warmest month minus coldest month in °C, 2025 (OWID / Copernicus ERA5)
- `annual_rainfall_mm` — Annual total precipitation in mm, 2025 (OWID / Copernicus)
- `forest_area_pct` — Forest area as % of total land area (OWID / FAO)
- `co2_per_capita_tonnes` — Territorial CO₂ emissions per capita, tonnes/yr (OWID / Global Carbon Project)
- `renewables_electricity_pct`, `solar_electricity_pct`, `wind_electricity_pct`, `nuclear_electricity_pct` — Share of electricity generation, % (OWID / Ember)
