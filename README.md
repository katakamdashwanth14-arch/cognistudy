# CogniStudy | AI Study Planner

CogniStudy turns syllabus text into a study plan. The browser interface connects to a Flask API with SQLite storage.

## Planning logic

In `cafai project/AI_Study_Planner/backend/ai_engine.py`, start with `process_syllabus_and_plan`. The module also contains A* path search, constraint-based scheduling, a fatigue-based study decision and a Bayesian mastery update. Check the Flask routes in `app.py` to see which functions each action calls.

## Local setup

From the repository root, start the API in one terminal.

```sh
cd "cafai project/AI_Study_Planner/backend"
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python app.py
```

In a second terminal at the repository root, run

```sh
python3 -m http.server 8000 --bind 127.0.0.1 --directory "cafai project/AI_Study_Planner"
```

Open http://localhost:8000 with the API running on port 5001. Use a test account and sample syllabus.
