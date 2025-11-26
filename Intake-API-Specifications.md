# Client Intake Submission API Documentation

***

This page defines the structure, rules, and validation logic for the Client Intake Submission API, which is used to populate the real-time nutrition plan generator.

# API Endpoint

* POST /api/intake/submit
* Accepts a JSON body that must conform to the official intake schema.

# JSON Schema
* Full schema is located in /docs/intake-schema.json

***

# Validation Rules

The following fields must be provided before the intake submission is accepted:

* first_name (string, minLength 1)
* last_name (string, minLength 1)
* email (string, valid email format)
* date_of_birth (string, valid date)
* phone_number (string, optional, formatted as XXX-XXX-XXXX)
* address (string, optional)
* gender (string, enum: Male, Female, Non-Binary, Prefer not to say)
* emergency_contact (string, optional)
* activity_type (string, enum: Sedentary Adult, Exercising Adult, Competitive Athlete, Growing Teenage Athlete, Adult Building Muscle, Athlete Restricting Calories)
* work_activity_level (string, enum: Sedentary, Moderately Active, Active, Very Active)
* wake_time (string, pattern ^\d{1,2}:\d{2}$)
* bed_time (string, pattern ^\d{1,2}:\d{2}$)
* smokes_per_day (integer, ≥ 0)
* alcohol_per_day (string, optional)
* medical_conditions (array of strings, allowed values: Heart Disease, Liver Disease, Pancreatic Disease, Anemia, Kidney Disease, Lactation, Hypoglycemia, Diabetes, Hypertension, None, Other)
* injuries_surgeries (string, optional)
* medications_supplements (string, optional)
* currently_exercising (boolean)
* exercise_routine (string, required if currently_exercising = true)
* food_intake_24h (string, required)
* favorite_foods (array of strings)
* disliked_foods (array of strings)
* food_allergies (array of strings, allowed values: Milk, Eggs, Peanuts, Tree nuts, Soy, Wheat, Fish, Shellfish, Sesame, Lactose, Gluten, Histamine, None, Other)
* dietary_preferences (array of strings, allowed values: Vegetarian, Vegan, Gluten-Free, Pescatarian, Gluten-Free/Celiac, Dairy-Free, Keto, Paleo, Kosher, Halal, Low-Carb, Low-Sugar, Low-Sodium, Diabetes Diet, None, Other)
* body_type (string, enum: I can eat practically anything and do not gain weight, I can lose or gain weight by adjusting activity, I find it difficult to lose weight, gain easily)
* primary_goal (string, enum: Weight Loss, Maintain / Improve Eating Habits, Gain Weight, Other)
* goal_weight (number, optional)
* goal_timeline (string, optional)
* previous_nutrition_program (object with: has_had_program boolean, provider string, description string, results string)
* past_challenges (string, optional)
* preferred_plan_type (string, enum: One day repeating, Three-day revolving, Seven individual days)
* height_cm (number, 50–300)
* weight_kg (number, 20–500)
* body_fat_percent (number, 1–70, optional)
* body_fat_test (object with: tested boolean, method enum: Calipers, Bioelectrical Impedance, Hydrostatic Weighing, Bod Pod, BMI, Waist Circumference, None, Other, date string, optional)

***

# General Rules
* Email format: must match standard email format; backend rejects invalid emails.
* Numeric bounds: enforce minimum/maximum for height, weight, body fat, exercise days/minutes, goal weight.
* Enumerations: backend must reject any value outside the allowed enum values.
* Time fields: wake_time and bed_time must match HH:MM format.
* Text field length: max 500 characters unless otherwise specified.
* Security: sanitize all strings to prevent XSS injection. Arrays max 50 elements. Reject payloads over 50 KB. Reject unknown fields. Reject any fields containing HTML or scripting.