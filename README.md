# E-Commerce Sales Analysis

[Read the executed notebook](E_Commerce_Sales_Analysis.ipynb) · [Run on Kaggle](https://www.kaggle.com/code/mohamed1970/e-commerce-sales-what-drove-november-growth) · [Mohamed Farouk](https://mfarouk2012-cell.github.io/#ecommerce)

**Should a fulfillment team prepare for larger baskets or more orders?** In November 2011 this retailer processed 746 more orders than in October. Both months had 26 active sales dates. Daily volume rose from 77 to 106 orders while the average basket fell by 4.0%.

## What changed?

| Merchandise metric | October | November |
|---|---:|---:|
| Orders | 2,005 | 2,751 |
| Average order value | £551.95 | £529.90 |
| Median order value | £313.48 | £298.78 |
| Posted credits | £43,992.16 | £25,010.54 |
| Net merchandise value | £1,062,674.37 | £1,432,731.70 |

The **£370,057.33** increase breaks down into three contributions.

| Driver | Contribution |
|---|---:|
| Additional orders | +£403,529.59 |
| Lower average order value | −£52,453.88 |
| Lower posted credits | +£18,981.62 |

The calculation splits the interaction between order count and basket value equally. Credits are recorded when posted and may relate to earlier sales. Removing identical invoice lines changes net growth from 34.8% to 34.4%.

**Operational follow-up.** Check hourly order arrivals, items per order and dispatch delays before adding packing shifts. A single autumn cannot establish whether the increase will persist.

## Reproduce the analysis

Install the dependencies with `python -m pip install jupyterlab pandas numpy matplotlib openpyxl`. Open the notebook in JupyterLab and run the cells in order. The first cell downloads the original workbook from UCI. For offline use, place [online+retail.zip](https://archive.ics.uci.edu/static/public/352/online+retail.zip) in the working directory.

The analysis covers January through November 2011 and uses stock codes starting with five digits as a merchandise proxy. This excludes some adjustments and atypical items. The figures measure merchandise value before operating costs.

**Source** · Chen, D. (2015). [Online Retail](https://doi.org/10.24432/C5BW33). UCI Machine Learning Repository. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The notebook filters and aggregates the original invoice lines.
