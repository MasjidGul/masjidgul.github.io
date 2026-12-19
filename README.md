# Masjid Gul — Prayer Times

One-page prayer-times website for **Masjid Gul, 14366 Memorial Dr, Houston, TX 77079**.

Live site: https://masjidgul.github.io/

## What's in this repo

- `index.html` — the whole website: today's prayer times, the next prayer with a countdown, the Jumu'ah box, and the Visit section with the prayer-hall photo.
- `prayer-hall.jpg` — photo of the prayer hall, shown in the Visit section.
- `sitemap.xml` — tells Google the site exists, so it can be indexed in search results.
- `robots.txt` — lets search engines crawl the site, and points them to the sitemap.

## Prayer times

Times are set by the masjid, as posted on its board:

- Fajr 6:15 AM
- Dhuhr 1:00 PM (shown every day, including Fridays)
- Asr 4:15 PM
- Maghrib at Houston sunset exactly — it moves a little each day
- Isha 7:15 PM
- Jumu'ah: khutbah begins at 1:40 PM

The times are fixed in the page and only change when the masjid changes them, except Maghrib, which the page calculates from the sunset at the masjid each day.

## Visitor counting

Visits are counted with GoatCounter (https://masjidgul.goatcounter.com), using the tracking script at the end of `index.html`. Counting started when that script was added, so it does not include visits before then.

## How to change a prayer time

Edit the `POSTED` times near the top of the script in `index.html`, then open a pull request for the change to be reviewed and merged. Changes are made by pull request, not by pushing straight to `main`.
