# Mergington High School Activities

A website for browsing extracurricular activities at Mergington High School.

## Features

- Browse activities as cards or in a calendar
- Search activities and filter by category, difficulty, day, or time
- Group activities by category in the card view
- Switch between light and dark mode
- Use the teacher login to access student registration and removal controls

Activities may include an optional `difficulty` field: `Beginner`,
`Intermediate`, or `Advanced`. Leave it out for activities suitable for all
levels. In the difficulty filter, "All levels" shows only these activities;
"Any difficulty" shows activities regardless of level.

**Known limitation:** Newly initialized teacher accounts cannot currently log
in because their stored passwords use a different format from the one checked
by the login endpoint. This prevents using the registration controls with
those accounts.

## Running the website

The application needs Python and a MongoDB server running on `localhost:27017`.
The development container installs and starts MongoDB automatically. From the
repository root, install the dependencies and start the website:

```bash
pip install -r src/requirements.txt
python -m uvicorn src.app:app --host 0.0.0.0 --port 8000
```

Open [http://localhost:8000](http://localhost:8000). Activity and teacher data
are stored in MongoDB and persist across application restarts. Sample data is
added when the corresponding collections are empty.

## Requesting a change

On the repository's **Issues** tab, choose **New issue** and select the form
that best fits your request. Fill in the required details, create the issue,
and assign it to Copilot if you have permission. Please do not include student
names, email addresses, passwords, or other private information in the issue.

## Development Guide

For detailed setup and development instructions, please refer to our [Development Guide](../docs/how-to-develop.md).
