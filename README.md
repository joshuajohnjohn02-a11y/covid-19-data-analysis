COVID-19 Global Data Analysis
A Python data analytics project exploring global COVID-19 case, death, and
recovery trends from public time-series data — including wave detection,
case fatality rate tracking, and a look at where the data itself gets
unreliable.
Overview


Objective
Identify pandemic waves, track fatality trends, and quantify reporting gaps in global COVID-19 data
Data source
JHU CSSE COVID-19 dataset, via datahub.io
Time range
Jan 22, 2020 – Apr 16, 2022 (816 days)
Tools
Python, pandas, NumPy, Matplotlib, SciPy
Type
Time-series analysis, trend detection, data cleaning
Key Findings
504M confirmed cases and 6.2M deaths recorded globally by the end
of the dataset, an overall case fatality rate of 1.23%.
5 distinct pandemic waves detected algorithmically (peak-finding on
the 7-day rolling average of new cases): winter 2020, spring 2021, the
Delta wave (Aug 2021), and a massive Omicron spike in Jan 2022 that
dwarfed every prior wave — peaking at 3.4M new cases/day.
The case fatality rate declined steadily over time as testing expanded,
vaccines rolled out, and later variants proved less lethal.
Data quality note: global recovery reporting collapses to zero after
Aug 4, 2021, because most countries stopped publishing recovery counts —
not because recoveries stopped. This is flagged explicitly in the
analysis rather than silently plotted.
