[![The cover of the Sales Analytics case study](images/00-cover.png)](docs/case-study.pdf)

**[Read the case study (PDF)](docs/case-study.pdf)** · 12 pages, with the model, the numbers and the limits

# Sales Analytics

A five-page Power BI report over a sales extract: 1,465 orders, 85,866 units and 250 products, spread across eight territories and six order statuses. One fact table and five dimensions behind it, nineteen DAX measures driving the cards, and a dark executive theme applied across every page.

![The overview page of the five-page report.](images/01-overview.png)

*The overview page of the five-page report.*

**Dashboard PDF:** [`dashboard/Sales-Analytics-Dashboard.pdf`](dashboard/Sales-Analytics-Dashboard.pdf) · Static PDF of the 5-page Power BI report, exported 11 December 2026.


**The question.** How much is selling and where, which products carry the revenue, and how do the orders themselves behave from approval to shipping?

**What it found.**
- Bikes are $24.23M of the $30.09M total, 80.54%, and two territories, Canada and Northwest, carry more than half of it.
- Only a quarter of the 1,465 orders have shipped, with 137 cancelled and 117 rejected.

**Running it.** The report is a Power BI file that is not published here; the theme is in `theme/`, the measures and page notes are in the README, and the screenshots are the pages as built.

## At a glance

| | |
| --- | --- |
| **Sales** | $30.09M across 1,465 orders |
| **Units** | 85,866 |
| **Products** | 250, in four categories |
| **Territories** | 8, from Canada at 35.20% to Central at 0.11% |
| **Model** | 7 tables: one fact, five dimensions and a measures table |
| **Measures** | 19 DAX measures used by the pages, and more in the measures table |

## What is in this repository

```
README.md                      this file
images/00-cover.png            the cover of the case study
images/01-overview.png         the overview page
images/02-sales-analysis.png   sales over time, against last year and last quarter
images/03-product-performance.png  categories, sub-categories and the top ten products
images/04-territory-performance.png  territories, groups and the map
images/05-orders-and-operations.png  order status, shipping and delivery
images/06-powerbi-model.png    the model view: tables, columns and relationships
images/07-cover.png            the landing page the report opens on
docs/data-model.md             the star schema, table by table
docs/measures.md               the measures, and which page uses which
docs/case-study.pdf            the written case study (12 pages)
theme/                         the Power BI theme JSON the report uses
```

The Power BI file itself (13.5 MB) is not in this repository. It lives in the project's Drive folder, and `docs/case-study.pdf` describes how the report is put together.

## The question

The report answers three questions in order: how much is selling and where, which products carry the revenue, and how the orders themselves behave from approval to shipping.

The report opens on a landing page with a single **Sign in** button. Behind it, five pages share the same frame: a title bar with the report date, the five page tabs down the left, a filter panel with seven slicers, and a log-out button at the bottom.

## How it is built

### The pages

| Page | What it answers |
| --- | --- |
| Overview | The whole picture in one screen: five cards, the sales trend, the category split, order status and the territory ranking |
| Sales Analysis | Sales by month and quarter, this year against last, and the growth line |
| Product Performance | Which categories and sub-categories carry the revenue, and the top ten products |
| Territory Performance | Revenue by territory and territory group, with the map and a summary table |
| Orders & Operations | Order status, quantity and freight by month, and delivery performance |

The slicers are the same seven on every page: Year, Quarter, Month, Product Category, Territory, Status and Ship Method. Every screenshot in this repository was taken with all seven set to **All**, so the numbers are the whole dataset rather than a slice of it.

### The model

Seven tables: `factSales` with eighteen columns, `Dimproduct`, `Dimteritory`, `Dimstatus`, `DimShepmethod`, `Calender_table` and the measures-only `measure_Sales`. Each dimension joins one-to-many into the fact table; the measures table has no relationship.

[`docs/data-model.md`](docs/data-model.md) lists every column and the relationships, and [`docs/measures.md`](docs/measures.md) names the measures and the page each one appears on. Both were read from the report definition inside the `.pbix` and from the model view screenshot, not from memory.

### The theme

`theme/sales-performance-dark-executive.json` is the theme JSON the report loads: a deep navy background (`#061A2F`), card surfaces at `#08243F`, a blue-led eight-colour palette starting at `#2196F3`, and Segoe UI Semibold for the callouts, titles and headers. It sets the card background, the 8-pixel corner radius, the border colour and the label styles once, so every visual on every page follows it.

## What the numbers show

**The revenue is concentrated.** Bikes are $24.23M of the $30.09M total, 80.54%. Components add $4.85M (16.12%), clothing $741,654.79 (2.47%) and accessories $260,626.72 (0.87%). The four categories add up to the total exactly.

**Two territories carry more than half.** Canada is $10,591,829.81 (35.20%) and Northwest $6,152,663.51 (20.45%). France ($4,607,537.93, 15.31%) follows, and the top five together are 91.91% on the table's total row. The fourth row, United Kingdom, is partly cut off by the table edge in `images/04-territory-performance.png`, but its figures can still be read there: $4,279,008.82, 14.22% (about $4.3M on the overview chart). Central is $33,863.29, 0.11% of the total.

**Order status is spread across six states.** Of 1,465 orders, the status donut labels approved 396 (27.03%), in process 392 (26.76%), shipped 374 (25.53%), cancelled 137 (9.35%), rejected 117 (7.99%) and backordered 49 (3.34%). Those six add up to 1,465, and only a quarter of them have shipped.

**Products are long-tailed.** 250 products share $30.09M, an average of $120.35K each. The table headed "Top 10 SubCategory by Sales" actually lists individual products. Only five rows show before the scroll, and they add to $3,674,514.69 over 2,786 units; the table's own total row, which counts the rows hidden below the scroll, reads $8,673,299.72 over 6,561 units. The page gives no sub-category split of that figure.

**The numbers hold together.** Average order value on the Territory page reads 20.54K; $30,086,493.55 divided by 1,465 orders is 20,537. Average sales per product reads 120.35K; $30,086,493.55 divided by 250 products is 120,346. The cards are consistent with the tables underneath them.

## Reproducing it

The report is a Power BI Desktop file, so rebuilding it needs the same extract and three files that are in this repository: [`docs/data-model.md`](docs/data-model.md) for the tables and relationships, [`docs/measures.md`](docs/measures.md) for the measures and where each one sits, and `theme/sales-performance-dark-executive.json` for the look. The screenshots in `images/` are the reference for how each page is laid out.

## Limitations

- **One figure to read carefully.** Orders & Operations reports an average delivery of 7.00 days and 100.00% on time. The fact table holds an order date, a due date and a ship date, but no delivered date, so the on-time figure is measured against the due date rather than against when an order actually arrived. It is worth knowing before quoting the 100%.
- **No published dataset.** The report was built in Power BI Desktop; there is no published dataset or scheduled refresh.
- **The screenshots are the record.** Every figure here was read off them, taken on 9 September 2026 with the report date of that day, so the numbers are as of that extract.
- **One partly clipped row.** The United Kingdom row in the territory table is cut off at the table edge in `images/04-territory-performance.png`. The figures that show ($4,279,008.82 and 14.22%) are read from that partly visible row, so check them against the report before quoting them elsewhere.

## Where the numbers come from

Every figure on this page and in the case study was read off the report screenshots in `images/`, taken on 9 September 2026 with the report date of that day and every slicer set to All. Nothing is estimated, recomputed from a different source, or rounded up to a nicer number. Where a table shows a long decimal, that is what the report shows.

---

Adham Reda · data analyst · built in Power BI Desktop

---

Code in this repository is [MIT licensed](LICENSE). The written documents and images are © 2026 Adham Reda.
