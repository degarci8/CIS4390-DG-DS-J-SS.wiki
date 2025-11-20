This page defines the structure, rules, and validation logic for the Client Intake Submission API, which is used to populate the real-time nutrition plan generator. 

#API Endpoint

POST /api/intake/submit

Accepts a JSON body that must conform to our official intake schema...

***

JSON Schema

Full schema is located in /docs/intake-schema.json

***

# Validation Rules

The following fields **must be** provided before the intake submission is accepted:

* name
* email
* age
* gender
* height_cm
* weight_kg
* activity_level
* exercise_days_per_week
* exercise_minutes_per_session
* primary_goal

# Email Format

* Must match standard email format
* Backend must reject invalid emails

# Age Range

* Must be between 13 and 120

# Numeric Bounds

* height_cm: 50 - 300
* weight_kg: 20 - 500
* body_fat_percent: 1 - 70
* exercise_days_per_week: 0 - 7
* exercise_minutes_per_sesson: 0 - 300
* goal_weight_kg: 20 - 500

# Enumerations

Use one of the allowed values for:

* gender
* body_type
* activity_level
* primary_goal

Backend should reject values outside these enums.

# Time Fields 

* wake_time and bed_time must match HH:MM format

# Text Field Length

* Strings must be less than or equal to 500 characters unless otherwise specified.

# Security Validations

* All strings must be sanitized to prevent XSS injection.
* Arrays must max out at 50 elements.
* Reject payloads over 50 KB.
* Reject unknown fields.
* Reject any fields containing HTML or scripting.

