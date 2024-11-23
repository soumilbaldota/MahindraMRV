# Mahindra Car Review Sentiment Analysis

A standalone, interactive look at **6,361 scraped Mahindra car owner reviews** (6,226 non-empty) from **CarDekho** and **CarWale**, analyzed using **VADER** sentiment analysis.

Built after my professor asked whether he should buy a Mahindra — and since I had never driven a car or held a license, I scraped real owner reviews and analyzed them instead of guessing.

## Files

- `index.html` — Open this in any web browser. Everything is self-contained in one file (no server, Streamlit, or installs needed).
- `cardekho_scraper.py` — The Scrapy spider used to collect CarDekho reviews model by model with XPath selectors.
- `Car_Review_Sentiment_Analysis.ipynb` — The original exploratory Colab notebook.
- `cardekho/` — Scraped CarDekho reviews grouped by model and star rating (4,961 reviews).
- `carwale/` — Scraped CarWale reviews grouped by model and star rating (1,400 reviews, 135 blank text entries).

## What's Inside `index.html`

- **Interactive Model & Site Explorer** — Toggle between Both Sites, CarDekho, and CarWale, and filter by model (or click any row in the comparison table).
- **Star Ratings vs. VADER Sentiment** — Side-by-side distributions comparing scraped star ratings against VADER compound scores (plus a note comparing to the original `app.py` preprocessing).
- **Topic Sentiment Breakdown** — See how owners feel about Mileage, Engine & Power, Looks & Design, Comfort & Space, Safety & Build, Price & Value, Service & Maintenance, Suspension & Brakes, Features & Tech, and Off-Road.
- **Star vs. Text Mismatch Examples** — Shows where VADER disagreed with the scraped star rating.
- **Sample Owner Reviews** — Real positive, neutral, and negative excerpts for whichever model is selected.

## Quick Takeaways

- **Overall sentiment is strongly positive:** 4.43 / 5 average stars and 91.7% positive VADER sentiment across 6,226 non-empty reviews.
- **Why VADER:** No labeled training set required, handles messy internet text (punctuation, CAPS, negations), runs in under a second with zero GPU, and is easy to inspect.
- **Why combine stars + text:** Star averages hide *why* owners complain (e.g., service centers or mileage), and VADER surfaces reviews where the text and rating disagree.
