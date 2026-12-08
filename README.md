# Supermarket transaction segmentation

![Scatter plot of the four K-means clusters](cluster_scatter.png)

The notebook groups 1,000 supermarket transactions into four clusters. The largest-basket group by average quantity contained 251 transactions, averaging **8.12 items** and **674.33 in sales per transaction**. Another group averaged 7.59 items but only 268.86 in sales, illustrating how unit price distinguishes baskets of similar size.

The analysis standardizes the inputs, explores cluster counts with the elbow method, and summarizes each group by unit price, quantity, total, and rating. Each observation represents an invoice.

Run [the notebook](Super_market_prediction.ipynb) alongside [supermarket.csv](supermarket.csv) with matplotlib and scikit-learn installed.
