# Beneath the Sheds

[**Explore the interactive atlas →**](https://sisiissisi.github.io/beneath-the-sheds/)

A sidewalk shed is a temporary roof that protects pedestrians during building work. Walking through Manhattan, you might pass several sheds on one block or walk under the same one for years. **Do districts with more permits per square kilometer also have a larger share of older permits?**

I combined street photography with **2,888 active Manhattan sidewalk shed permits** from the New York City Department of Buildings (DOB) on December 4, 2026.

## Explore the map

- [Manhattan](https://sisiissisi.github.io/beneath-the-sheds/#manhattan) — Search for an address or select a blue dot to see a permit’s age, location, and job details.
- [Permit Atlas](https://sisiissisi.github.io/beneath-the-sheds/#atlas) — Switch between density and longevity to compare Manhattan’s 12 community districts.
- [Spatial Research](https://sisiissisi.github.io/beneath-the-sheds/#research) — Change the age threshold from three to five years and select a point on the scatterplot to open its district map.
- [Community](https://sisiissisi.github.io/beneath-the-sheds/#community) — Browse approved photos or contribute a photo or comment for a specific permit. Contributions are reviewed before publication.

## What I found

| Question | Finding |
| --- | --- |
| Where were permits most concentrated? | MN 08 had the most permits (392). MN 05 had fewer (373) but the highest density (91.74 permits/km²). |
| Where were older permits most common? | MN 12 had the highest share aged three years or more (21.6%). At five years, MN 11 led (10.9%). |
| How did density relate to age? | Districts with higher permit density tended to have a **smaller** share of older permits. Pearson’s *r* was −0.7483 at three years and −0.7170 at five years. |

The map includes all 2,888 records. District comparisons use 2,886 because two records had DOB codes outside the 12 standard districts. Several permits can refer to one shed, and permit age alone cannot establish how long a structure stood. This snapshot cannot show trends or explain what caused the differences.

## Data and methods

I used Python, pandas, and GeoPandas to calculate district areas, permit density, and age distributions. [The methods page](https://sisiissisi.github.io/beneath-the-sheds/#methods) explains the spatial checks and how I handled district boundaries.

- [NYC Department of Buildings — Active Sidewalk Shed Permits](https://www.nyc.gov/assets/buildings/html/sidewalk-shed-map.html)
- [NYC Department of City Planning — Community Districts](https://data.cityofnewyork.us/d/5crt-au7u)
- [NYC Office of Technology and Innovation — Street Centerline](https://data.cityofnewyork.us/d/inkn-q76z)

## Website

[`index.html`](./index.html) contains the HTML, CSS, JavaScript, and the permit snapshot. GitHub Pages hosts the site. Supabase stores community contributions separately from the permit data. I used OpenAI Codex to help build and refine the interactive maps and interface.
