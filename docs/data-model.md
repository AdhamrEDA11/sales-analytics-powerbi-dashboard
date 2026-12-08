# The data model

The report runs on a star schema built inside Power BI Desktop: one fact table, five
dimensions, and a measures-only table. Seven tables in total.

Everything on this page was read from the report definition inside `Salesdepi.pbix`
(`Report/definition/pages/*/page.json` and the `visual.json` files under each page) and
from the model view screenshot, [`images/06-powerbi-model.png`](../images/06-powerbi-model.png).
The `.pbix` itself is not in this repository; see the README for where it lives.

## Tables

### factSales (fact)

One row per order line. Eighteen columns:

| Column | Column |
| --- | --- |
| OrderDetailID | OrderID |
| ProductID | CustomerID |
| SalesPersonID | TerritoryID |
| ShipMethodID | StatusID |
| OrderDate | DueDate |
| ShipDate | OrderQty |
| UnitPrice | LineTotal |
| TotalDue | TaxAmt |
| Freight | OnlineOrderFlag |

### Dimproduct (dimension)

| Column | Holds |
| --- | --- |
| ProductID | the key the fact table points at |
| Product | product name, for example Mountain-200 Black, 46 |
| ProductCategory | Bikes, Components, Clothing, Accessories |
| ProductSubCategory | Road Bikes, Mountain Bikes, Touring Bikes, Jerseys, Frames and the rest |

### Dimteritory (dimension)

Spelled as it is in the model.

| Column | Holds |
| --- | --- |
| TerritoryID | key |
| Territory | Canada, Northwest, France, United Kingdom, Germany, Australia, Southwest, Central |
| TerritoryGroup | the larger grouping the map and the donut group by |

### Dimstatus (dimension)

| Column | Holds |
| --- | --- |
| StatusID | key |
| Status | Shipped, Approved, In process, Cancelled, Rejected, Backordered |

### DimShepmethod (dimension)

| Column | Holds |
| --- | --- |
| ShipMethodID | key |
| ShipMethod | the shipping method used on the order |

### Calender_table (date dimension)

Spelled as it is in the model.

| Column | Holds |
| --- | --- |
| Date | the date key, related to the fact table's dates |
| Day Name | Monday, Tuesday and so on |
| Month | month number |
| Month Name | month label used on the trend axes |
| Qtr Year | quarter label used on the quarter axis |

### measure_Sales

A measures-only table. It holds no rows and no columns of data; it is where the report's
DAX measures live so they sit in one place. Nineteen of them are used by the report pages;
they are listed in [`measures.md`](measures.md).

## Relationships

As drawn in the model view, each dimension connects one-to-many into `factSales`:

```
Dimproduct      1 ──── *  factSales
Dimteritory     1 ──── *  factSales
Dimstatus       1 ──── *  factSales
DimShepmethod   1 ──── *  factSales
Calender_table  1 ──── *  factSales
```

`measure_Sales` has no relationship. It exists to hold the measures.

## Why the model looks like this

Two things in the report depend on the shape of the model rather than on a single visual:

- **Filtering.** Seven slicers sit on every report page: Year, Quarter, Month, Product
  Category, Territory, Status and Ship Method. They only behave consistently because each
  one filters a dimension that reaches the fact table by a single path.
- **Comparisons.** Sales LY, Sales PY, Growth %, YTD and QTD all need a proper date table
  rather than dates read off the fact rows. `Calender_table` is that table, and
  `Date today` is the measure the time-based cards read from.

## What is not in this repository

The `.pbix` file: the model above, the nineteen measure definitions and the page layout all
live inside it. What is here is the structure written out, the measures named, and the
screenshots of the pages as they run.
