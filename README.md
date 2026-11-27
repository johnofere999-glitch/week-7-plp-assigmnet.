# Week 7 Assignment: My Notes & The Report Builder

- `my_notes.py`: Writes, appends, reads, and counts lines in a text note file using `with open(...)`.
- `my_notes.txt`: Text file containing the four notes written and appended by `my_notes.py`.
- `report_builder.py`: Reads learner scores from `hubs.csv` with `csv.DictReader`, handles missing files safely, and writes summary metrics to `report.txt`.
- `hubs.csv`: Input CSV dataset listing learner names, hubs, and scores.
- `report.txt`: Generated summary report showing total learners, passed count, failed count, and average score.

Changing `"a"` to `"w"` in `my_notes.py` would overwrite `my_notes.txt` instead of appending to it, erasing the first three notes and leaving only `"I added this later\n"` in the file.
