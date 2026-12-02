# Bus Punctuality Tracker

Data Centric Programming Assignment 2026 — [Assignment Brief](PROJECT_BRIEF.md)

**Status:** Data collection is complete. The findings cover 20 trips recorded from 19 November to 2 December 2026.

# Questions

1. How many minutes do I wait for the bus on average?
2. How often does the bus arrive later than scheduled?
3. Does the average waiting time differ between rainy and dry weather?
4. How much does my average time on the bus vary between morning, afternoon, and evening trips?

# Data Dictionary

Each row describes one trip I took on route 111 (Athboy–Dublin). The dataset contains nine columns and 20 trips.

| Column | Type | Units / allowed values | How it is recorded |
|--------|------|------------------------|--------------------|
| `date` | Date | `YYYY-MM-DD` | Record the local date of the trip on the day it happens. |
| `direction` | Category | `Athboy to Dublin`, `Dublin to Athboy` | Record the direction of travel on route 111. |
| `stop_name` | Category | `Victorine Abbey`, `Dalymount` | Record `Victorine Abbey` when travelling towards Dublin for university, or `Dalymount` when travelling back towards Athboy. |
| `scheduled_arrival` | Time | Local time, `HH:MM`, 24-hour clock | Before the bus arrives, write down the published arrival time for that stop and service. Do not use a live prediction. |
| `actual_arrival` | Time | Local time, `HH:MM`, 24-hour clock | Read my phone clock when the bus stops for boarding and record the time to the minute. |
| `time_of_day` | Category | `morning`, `afternoon`, `evening` | Classify the scheduled time: before 12:00 = morning; 12:00–16:59 = afternoon; 17:00–23:59 = evening. |
| `destination_arrival` | Time | Local time, `HH:MM`, 24-hour clock | Read my phone clock when the bus reaches the destination stop where I get off and record the time to the minute. |
| `wait_time` | Integer | Minutes, zero or greater | Measure the elapsed time from when I reach the boarding stop until the bus stops for boarding, using my phone clock or stopwatch, and record it to the nearest minute. |
| `weather` | Category | `rain`, `dry` | Record `rain` if it rains at any point during the wait. Otherwise record `dry`. |

`delay_minutes` is calculated during analysis by subtracting the scheduled arrival time from the actual arrival time. The CSV stores the two arrival times. A positive delay means late, zero means on time to the nearest minute, and a negative delay means early. Waiting time starts when I reach the stop, regardless of the timetable. The delay calculation assumes both arrival times fall on the same calendar day. I will note any exceptions in the collection diary.

All nine fields are required for every trip. If any field is blank, the import stops before saving trips. A waiting time of zero minutes is valid.

The same time-of-day boundaries apply to every observation.

# Description of the project

I track how long I wait for route 111 (Athboy–Dublin), how often it arrives late, and how long I spend on the bus. I board at Victorine Abbey towards Dublin for university and at Dalymount on the way back towards Athboy. I record the scheduled and actual arrival times at my boarding stop, how long I wait, the weather during the wait, and when I reach my destination stop.

I recorded each trip by hand on the day I took it, then entered it in `data/bus_trips.csv`. Each trip has its own row, including when I made two trips on the same day. The Git commit history records the earlier additions by collection day. The dataset covers morning, afternoon, and evening trips and meets the assignment minimum of 20 observations.

The collection diary below includes photos of the stop timetables and a screenshot of my manual notes.

The Python application stores the trips in a local MySQL database through XAMPP. The terminal menu lets users import the CSV, view trips, filter by any of the nine columns, read a pandas report, and open four Matplotlib charts.

# Instructions for use

Start **MySQL Database** in XAMPP. Set up the project's virtual environment from the project directory:

```sh
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
```

Import [data/schema.sql](data/schema.sql) in phpMyAdmin to create the `bus_tracker` database and its `bus_trips` table. Run `.venv/bin/python main.py` to open the menu.

- **1** imports observations from `data/bus_trips.csv`.
- **2** shows all stored trips.
- **3** opens a submenu for filtering trips by any of the nine columns.
- **4** prints the report for all stored trips.
- **5** opens the four charts and returns to the menu when the chart windows close.
- **0** exits the program.

The script checks the entire CSV before inserting any trips. If a row is invalid, the import stops. It skips any row whose nine values match a stored trip, then reports how many trips it added. If you correct a row already in the database, the script inserts the corrected row as a new trip.

The script connects to `127.0.0.1:3306` using the local XAMPP `root` account with an empty password. The connection settings are in `database.py`.

## SQL queries

After importing the trips, open the SQL tab in phpMyAdmin and run [data/queries.sql](data/queries.sql). The queries report the overall average wait, the count and percentage of late buses, the average wait by weather, and the average ride duration by time of day.

The late-arrival query compares times within the same calendar day. A trip whose scheduled and actual arrival fall on opposite sides of midnight needs a date-aware comparison.

## Python analysis

After importing the CSV, choose **4** in the menu. The report uses pandas to calculate the average wait, the share of buses that arrived late, and the average wait and trip count for each weather category. As with the SQL queries, the delay calculation assumes both arrival times fall on the same calendar day.

The report also compares average time on the bus for morning, afternoon, and evening trips. Ride duration is `destination_arrival` minus `actual_arrival` in minutes, with both times on the same calendar day. The comparison uses the scheduled `time_of_day` of each trip.

Choose **5** in the menu to open four charts showing average wait by weather, waiting time by trip, arrival punctuality, and average ride duration by time of day. The waiting-time scatter plot shows one point per trip and groups trips from the same date in a column. A dashed line shows the average across all trips. After adding observations, choose **1** to import the CSV again so the new trips appear in the charts.

# How it works:

Current workflow:

1. Record trips manually in the CSV.
2. Check the CSV before importing it into MySQL through XAMPP. The import checks dates, times, required fields, categories, and waiting times. It also checks that each boarding stop matches the recorded direction and skips exact duplicates.
3. Use SQL filtering, grouping, ordering, averages, and counts to summarise trips.
4. Use pandas to calculate arrival delays, average waiting time, and the count and percentage of late buses. Compare average waiting times in `rain` and `dry` weather and average ride durations across the three times of day.
5. Show labelled matplotlib charts for waiting times over time, average wait by weather, punctuality, and average ride duration by time of day. Include sample counts for each summary.

# Findings

These results cover **20 trips across ten travel days**, from 19 November to 2 December 2026.

1. **Average wait.** I waited **8.70 minutes** on average. Individual waits ranged from **3 to 21 minutes**. The longest wait was at Dalymount on 1 December.
2. **Punctuality.** **16 of 20 buses (80%)** arrived later than the posted time. Three arrived early and one arrived on time.
3. **Weather and waiting.** I waited **9.50 minutes in rain** (4 trips) and **8.50 minutes in dry weather** (16 trips). The difference was **1.00 minute**. The groups are small and uneven, so this sample cannot show whether rain itself causes longer waits.
4. **Time on the bus.** Morning trips averaged **54.92 minutes** (12 trips), afternoon trips **63.67 minutes** (6 trips), and evening trips **74.00 minutes** (2 trips). The evening average was **19.08 minutes** higher than the morning average. Both evening trips were in the return direction, so the comparison mixes time of day and direction.

These figures describe the buses I caught. My waiting time also depends on when I reach the stop, which is why the analysis treats waiting time and lateness as separate measures.

## Collection diary and photos

- **2026-11-19:** First observation: the bus was scheduled to arrive at Victorine Abbey towards Dublin at 13:08 and actually arrived at 13:10. I waited 11 minutes in rain and reached my destination at 14:01. This is an afternoon trip. Added `destination_arrival`, `wait_time`, and `weather`; arrival delays will be calculated during analysis rather than stored in the CSV.
- **2026-12-02:** I recorded the final two trips. The return bus reached Dalymount at its scheduled time of 11:27. I had arrived at 11:23, so I still waited four minutes.

I photographed the posted timetables at both boarding stops. I use these signs to look up the scheduled times for route 111.

![Posted timetable at Victorine Abbey](docs/images/victorine-abbey.jpg)

*Victorine Abbey — route 111 towards Dublin (Busáras).*

![Posted timetable at Dalymount](docs/images/dalymont.jpg)

*Dalymount — route 111 towards Athboy.*

![Phone notes with four bus trips recorded on 19 and 20 November 2026](docs/images/data%20collection.jpg)

*My manual trip notes. Each line shows when I reached the stop, when the bus arrived, and when I reached my destination.*

![Leap Card transaction history showing Bus Éireann journeys on 26 and 27 November 2026](docs/images/data%20proof.jpg)

*The four Bus Éireann transaction times match the boarding times I recorded for 26 and 27 November. This screenshot is a cross-check for my manual observations.*

# List of files in the project

| File | Purpose | Source |
|------|---------|--------|
| `README.md` | Project documentation, results, and reflections | Based on the provided template |
| `PROJECT_BRIEF.md` | Assignment requirements | Provided assignment brief |
| `data/bus_trips.csv` | CSV headers and manually recorded bus observations | Own observations |
| `data/schema.sql` | SQL script to create the database and trips table | Project database schema |
| `data/queries.sql` | SQL summaries for all four research questions | Project analysis queries |
| `main.py` | Runs the terminal menu, imports the CSV, and filters trips | Project application code |
| `database.py` | Connects to XAMPP, loads trips and calculates shared summaries for the report and charts | Project database and analysis code |
| `analysis.py` | Text summaries of waiting times, punctuality, waiting times by weather, and ride duration by time of day | Project analysis code |
| `charts.py` | Matplotlib charts of waiting times, waiting times by weather, punctuality, and ride duration by time of day | Project chart code |
| `requirements.txt` | Python packages needed to run the project | Project dependencies |
| `data/route_111_timetable.txt` | Timetable reference for both boarding stops | Transcribed from the posted timetables |
| `docs/images/` | Timetable photos, trip notes, and a Leap Card transaction screenshot | Own photos, notes, and screenshot |

# References

- [Assignment brief](PROJECT_BRIEF.md) and the README template.
- Bus Éireann route 111 timetables posted at Victorine Abbey and Dalymount. See the [transcribed timetable](data/route_111_timetable.txt).

# What I am most proud of in the assignment

The terminal menu brings the project together. I can filter down to a single travel day, look at the individual trips, then open the report and charts to see how those trips fit into the wider results. On the waiting-time chart, every trip has a point and the dashed line shows the overall average.

# What I learned

I learned how to take a trip from a note on my phone to a row in MySQL. The CSV stores values as text, so I had to check each row and convert dates, times, and waiting minutes before inserting it. I also learned how to check for duplicate rows so I can import the same file again as I add trips.

Keeping the same order in my notes (when I reached the stop, when the bus arrived, and when I got off) made it easier to enter the data and work out my wait. In pandas, I learned to filter a DataFrame by a column and use `groupby()` to compare trips by weather or time of day. I can now use the menu to check the individual trips behind an average.
