# Raymond Weil Watch Catalogue Scraper

Scrapes the full watch catalogue from the [Raymond Weil website](https://www.raymond-weil.com/en/) into a clean, analysis-ready CSV.

## How it works

1. **Selenium** opens the catalogue, accepts the cookie banner and scrolls until every product is loaded.
2. **BeautifulSoup** collects each product's title and link from the listing page.
3. **requests + BeautifulSoup** visit every product page and extract its specifications and description.
4. The results are written to `raymond_weil_project.csv`.

## Output (`raymond_weil_project.csv`)

One row per watch. Columns include reference number, product URL, type (men's/ladies'), collection, model, price, image URL, case shape and material, bezel, water resistance and full description.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook Scraping.ipynb
```

You need Google Chrome installed. Selenium 4 downloads a matching ChromeDriver automatically.

## Notes

- Website layouts change. If a field comes back empty, update its CSS selector.
- Please respect the site's terms of service and keep the request rate low.
- An earlier version of this scraper lived in `Scriping-rcp`, which is now archived.

## License

Code: [MIT](LICENSE). The scraped product data belongs to Raymond Weil.
