# 1. Purpose of This Document

This page consolidates all findings from Peak Fitness interviews and defines the measurable success metrics for the Real-Time Nutrition Plan Generator system.

This documentation supports Issue #2 and will guide design decisions, workflow simplification, and automation goals.


***

# 2. Summary of Interview Insights

# 2.1 Pain Points

From interviews with Peak Fitness staff:

* Too much manual rewriting of nutrition plans for each client.
* Coaches recalculate macros and calories manually, which can be time-consuming and error prone.
* Intake information is spread across multiple PDFs, making it hard to extract structured data.
* No automated way to filter foods based on allergies, dislikes, or restrictions.
* Coaches spend unnecessary time copy/pasting meal plans into emails or PDF templates.
* Intake data is not immediately available. Delays can be 24-48 hours.
* Manual data entry increases chances of mistakes or missed fields.
* No unified dashboard to review a draft plan. Coach must jump between tools.

***

# 3. Manual Steps Identified

These are the steps coaches currently perform manually, which the new system aims to eliminate or reduce:

1. Reading PDF intake forms and extracting height, weight, activity level, goals, allergies, etc.
2. Calculating macro targets based on formulas.
3. Selecting foods that match the client's likes/dislikes and restrictions.
4. Building meals manually in a Word/Excel template.
5. Revising plans when clients request changes.
6. Compiling plan into a PDF manually.
7. Emailing the plan and tracking whether it was reviewed.

***

# 4. Time-Saving Targets

| Task                              | Current Time | Target Time After System | Improvement     |
| --------------------------------- | ------------ | ------------------------ | --------------- |
| Intake → Initial Draft Generation | 45–90 mins   | **< 2 minutes**          | 95% reduction   |
| Coach Review/Edit                 | 20–40 mins   | **5–10 mins**            | 70% reduction   |
| PDF Creation                      | 10 mins      | **Instant**              | 100% automation |
| Email Notification                | Manual       | **Automated**            | 100% automation |

Total estimated time saved per client: From ~90-120 minutes --> 10-15 minutes

***

# 5. Success Metrics (KPIs)
These measurable outcomes define what "success" looks like for the capstone project.

# System Performance KPIs
* Draft plan generates in less than or equal to 2 minutes after form submission.
* PDF Exports in less than or equal to 30 seconds.
* UI loads in less than or equal to 3 seconds on average.

# Accuracy KPIs
* Macro-calculation accuracy greater than or equal to 95% compared to coach manual calculations.
* Food restriction compliance 100% (no allergens / disliked foods)
* Calorie totals within ±50 calories of expected calculations.

# Workflow Efficiency KPIs
* Coach editing time reduced by greater than or equal to 70%.
* Overall plan creation reduced by greater than or qualitatively to 85%.
* Revisions required per client less than or equal to 1 on average.

# User Experience KPIs
* Coaches report 8/10 satisfaction with editor.
* Clients report 8/10 clarity on final PDF plan
* 0 Critical usability issues during pilot.

***

#6 Related Links
 
* Business Requirements Inteviews:
* High-Level Flow Design:
* Core Nutrition Formulas:
* Issue Reference: https://github.com/degarci8/CIS4390-DG-DS-J-SS/issues/12