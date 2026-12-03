# DS 422 Geocomputation – Final Project Proposal

**Name: Izack**

**Date:**

------------------------------------------------------------------------

Fill this out before you start on your analysis. Write your answers under each question. A few sentences is fine for most of them. Be specific, though: "I'll look at land use" is too vague, but "I'll compare sugar land change across Maui from 2001 to 2021" is better.

Download this file and add it to your DS422 Repository, then edit right in the github browser.

------------------------------------------------------------------------

## 1. My research question

What do you want to find out? Phrase it as a question. Mention the place and time period if they are relevant.

<!-- Write your answer below this line -->

1.  Where is Aloha Harvest food being picked up across Oʻahu from 2008 to September 2026, and which communities see the most and least pickup activity? Using OSM data, where are potential food donors near current pickup locations?

------------------------------------------------------------------------

## 2. The dataset(s) I will use to approach my research question

List each dataset and where it comes from (agency, website, link). Note the format (shapefile, raster, CSV with coordinates, etc.) and the spatial and temporal coverage if you know it.

<!-- Write your answer below this line -->

Aloha Harvest [[Data:\\\\](Data:){.uri}](%5BData:%5D(Data:)%7B.uri%7D){.uri} coded_data_2008_sep_2026.csv

data aggregated from 2008-2026

Contains billing address, zip code

Food shops and amenities -\> OpenStreetMap

------------------------------------------------------------------------

## 3. The specific geocomputation techniques I will use to answer my research question

What methods will you actually run? For example, image segmentation, spatial statistics, time series analysis etc.

<!-- Write your answer below this line -->

1.  Geocoding: convert pickup addresses to coordinates with the Census Geocoder, retrying failed addresses with OSM

2.  OSM data extraction: query food-related shops and amenities across a grid of bounding boxes covering Oʻahu

------------------------------------------------------------------------

## 4. 3-5 peer-reviewed publications or news articles surrounding my research question

Give the link below. Add a sentence or two on why each source is relevant to your project.

1.  FoodRL (arXiv, 2026) — reinforcement-learning and genetic-algorithm ensembling of forecast models for in-kind donation forecasting; good for the "novel methods" angle and has a clean related-work section covering the classical literature (ARIMA/ETS/SVR studies).<https://arxiv.org/pdf/2511.04865>

2.  Ghandour, Krishnaswamy & Loukili — "Estimating surplus food supply for food rescue and delivery" — closest direct analog: OzHarvest (Sydney) donation forecasting using MLR, structural equation modeling, and neural nets. Very relevant as a comparable-scale rescue nonprofit study.<https://www.sciencedirect.com/science/article/abs/pii/S0038012116300453>

3.  "Forecasting Donated Food Supply in Food Bank Logistics Using a Hybrid Methodology" — ARIMA + NNAR hybrid, walk-forward validation methodology worth replicating.<https://www.researchgate.net/publication/364337065>

4.  "Forecasting Donated Food Supply in Food Bank Logistics Using a Hybrid Methodology" — ARIMA + NNAR hybrid, walk-forward validation methodology worth replicating.<https://www.researchgate.net/publication/364337065>

5.  GMM clustering paper (arXiv 2202.01347) — donor clustering by reliability/quantity/wastage before demand modeling; useful for the donor-segmentation step.<https://arxiv.org/pdf/2202.01347>

------------------------------------------------------------------------
