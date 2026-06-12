# experimental-yfinanceupdates
Details about my first AWS pipeline, the resulting dashboard of which can be viewed at https://aryas-stock-dashboard.duckdns.org/public-dashboards/44b4de999f1445238273b369af6de5a6!

Created to deliver daily updates about the volatility and movement of multiple stocks in a portfolio, I used four Lambda functions and one Glue job, not necessarily in that order: 

1) Lambda: I created a function to extract daily Yahoo Finance updates for stocks and read them into a CSV file.
2) Lambda: I concatenated those CSVs into one (for each stock respectively)
3) Glue: I dropped duplicates and nullv alues and calculaed the range in the stocks' highest and lowest value. during the day
4) Lambda: Analyzed the stocks in further detail using simple moving averages, RSI, and ATRs. I aim to create more complex datasets by usng modelling here, and even predictive analysis.
5) Lambda: I commited these values to Grafana in a JSON format, using Lambda as a datasource.

Some of this code was sourced from StackOverflow: 
https://stackoverflow.com/questions/38154040/save-dataframe-to-csv-directly-to-s3-python#content
