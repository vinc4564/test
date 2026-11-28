# Book output per country, fiction vs non-fiction, 1974-2025

## Files
- `book_output_by_country_year.csv` - master dataset: country, iso3, year, total_titles, fiction_titles, nonfiction_titles, titles_per_million, population, source (1,581 rows, 136 countries, 1974-2025)
- `fig1_world_output.png` - world new titles per year (top) + fiction/non-fiction stacked (UNESCO UIS UDC, bottom)
- `fig2_top_countries.png` - book output over time, top 14 publishing countries (log scale)
- `fig3_map_per_capita.png` - world map, new titles per million people, latest year per country (log scale)
- `fig4_fiction_share.png` - fiction share of output, 30 largest publishers, latest UNESCO year
- `fig5_fiction_share_decades.png` - fiction share by decade, top 10 publishers (UNESCO UIS UDC)
- `books_interactive.html` - interactive Plotly charts (open in a browser)
- `books_map_interactive.html` - interactive Plotly choropleth map (open in a browser)
- `books_animation.gif` - animated GIF: top-10 country trends + world total growing year by year, 1974-2025

## Data sources
1. UNESCO Institute for Statistics, "Book production: number of titles by UDC classes" (Table IV.5 regional tables, via Internet Archive Wayback Machine). Per country and reference year: total titles split by UDC class. Fiction proxy = UDC class 8 "Literature"; all other classes = non-fiction. Coverage: 119 countries, reference years 1974-1996.
2. Fink-Jensen (2015), IISH/Clio-Infra "Book Titles per Capita" (via Our World in Data grapher new-books-per-million.csv): new titles per million inhabitants per year, 1975-2009, 67 countries; converted to absolute titles with UN/OWID population.
3. Wikipedia "Books published per country per year" (national statistics / UNESCO latest year): latest available year per country, up to 2025, 78 countries.
4. Population: Our World in Data grapher population.csv (HYDE + UN WPP).

## Caveats
- No single official worldwide 50-year series with a fiction/non-fiction split exists; this merges the best open sources (see `source` column).
- The UIS fiction/non-fiction split (UDC classes) is available only up to 1996 in the archived tables; later years are totals only. "Fiction" = UDC 8 literature (includes poetry/drama, excludes linguistics).
- Sources differ in definitions (new titles vs new titles + re-editions; some countries count ISBN registrations). Recent per-country points are each country's latest reported year, so world sums mix reference years.
- World totals in fig. 1 are sums over countries reporting each year (coverage shown as grey bars / dashed line).

## Key findings
- World output grew from ~0.7M new titles/yr in the mid-1970s to ~2.6M in the 2010s-2020s (sum over reporting countries).
- Largest publishers (latest year, absolute): China 470k (2015), United States 339k (2015), United Kingdom 188k (2018), Japan 139k (2017), Indonesia 135k (2020).
- Per-capita leaders (latest year): Iceland (~4,900/million, 2019), Luxembourg (~4,500/million, 2001), United Kingdom (~2,800/million, 2018), Hong Kong (~2,100/million, 2005), Spain (~1,900/million, 2017).
- Fiction (UDC literature) is ~21% of titles worldwide in the UIS period; ranges from ~8-10% (China, US 1970s) to ~37% (South Korea, 1980s). US fiction share rose ~8% -> ~18% (1970s->1990s); China fell ~15% -> ~10%.
