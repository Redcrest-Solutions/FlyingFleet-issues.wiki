## Description
Base overview allows to quickly see what is the latest status of an airport, seeing which external aircraft landed but never departed or home base aircraft which never came back. Allows also quick check of the reservation status (like not returned aircraft) for those airports which have the charter module.

## What it is not
This page is not meant to check the quality of the entries, only the latest entries. To check the quality of the moment or aircraft log entries, use the corresponding quality check functions.

## Logic
1) Gets all the movements in the last 2 months
2) Group by call sign and take the first entry (sorted by date descending and by entry type)
3) Check if a movement has been done for a charter aircraft without reservation
4) Check if ended reservations have been marked as returned
5) Check if not home based aircraft arrived more than 8 hours ago and did not departed
6) Check if home base aircraft arrived but is missing a departure / circuit entry before that

The page auto-refreshes every 30 sec, allowing to be used as status panel for a continuous overview.

<!-- {"keywords": ["base","overview","handling"], "category": "operations" } -->