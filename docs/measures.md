# The measures

The report's DAX lives in one measures-only table, `measure_Sales`. The expressions are
inside `Salesdepi.pbix` and are not reproduced here; what follows is the list of measures
and where each one is used, read from the report definition.

## The nineteen measures the pages use

Read from the `visual.json` files under each page of the report definition, so this is the
list the pages actually reference, not a guess.

| Measure | Used on |
| --- | --- |
| Total Sales | Overview, Sales Analysis, Product Performance, Territory Performance, Orders & Operations |
| Total Orders | Overview, Sales Analysis, Product Performance, Territory Performance, Orders & Operations |
| Total Quantity | Overview, Product Performance, Territory Performance, Orders & Operations |
| Growth % | Overview, Sales Analysis, Product Performance, Territory Performance |
| Date today | Overview, Sales Analysis, Product Performance, Territory Performance, Orders & Operations |
| Total Freight | Overview, Territory Performance, Orders & Operations |
| Total Tax | Overview, Territory Performance, Orders & Operations |
| Average Sales per Product | Overview, Product Performance, Territory Performance |
| Sales LY | Overview, Sales Analysis, Product Performance |
| Sales % | Overview, Product Performance |
| QTD Sales | Overview, Sales Analysis |
| Number of Products | Product Performance, Orders & Operations |
| Top Product | Product Performance, Orders & Operations |
| Average Order Value | Territory Performance, Orders & Operations |
| YTD Sales | Sales Analysis |
| Average Monthly Sales | Sales Analysis |
| Avg Delivery Days | Orders & Operations |
| On-Time Delivery % | Orders & Operations |
| % of Total Sales | Territory Performance |

## More in the measure table

The model view ([`images/06-powerbi-model.png`](../images/06-powerbi-model.png)) shows the
rest of `measure_Sales`. Beyond the nineteen above it holds at least:

`Diff`, `Late Orders`, `Late Orders %`, `Online Orders %`, `RTL`, `Sales Growth %`,
`Sales PY`, `Sales_by_order_date`, `SPL`.

They are named here because they are in the file. The five report pages do not reference
them.

## One arithmetic check on the cards

The Average Order Value card reads 20.54K while Total Sales reads 30,086,493.55 and Total
Orders reads 1,465. Dividing one by the other gives 20,537, which is the number the card
shows. That is the only measure relationship the screenshots let me verify by arithmetic;
the rest of the definitions sit inside the `.pbix` and are not reproduced here.
