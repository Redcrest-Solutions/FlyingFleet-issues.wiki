For performance reasons Flying Fleet uses 2 main caches:
- Flights movements
- Members

However flights movements can take up a lot of memory and therefore we limit the number of entries in memory by defining a range of 2 years time. If a report is outside of this range the database is directly accessed and therefore the performances are much slower.

In case data is modified outside of the software, a cache clearing is required, to do so, use the System => Diagnostic page which has a clear cache button at the bottom.

<!-- {"keywords": ["cache"], "category": "technical" } -->