# Shark Group — de-identified data sample (showcase, v2)

Four real, completed residential plumbing jobs from Shark Group (South East Queensland, Australia), each shown end to end: the property manager's work order, what was done, the invoice lines, the office/technician diary, time on site and photos from the job.

This is a **showcase of individual examples**, not a bulk extract. It shows the shape and richness of the data Shark holds; volumes and full datasets are available under a data licence.

| Case | Job | Photos |
|---|---|---|
| case-01-hot-water-repair | No hot water: thermostat and element replaced, re-attended next day | 4 |
| case-02-stormwater-cctv | Flooding after rain: free quote visit, owner approved CCTV drain inspection | 4 |
| case-03-dishwasher-replacement | Faulty dishwasher: repair costed above replacement, new unit installed | 3 |
| case-04-underground-leak | Leaking underground pipe: same-day excavation and tee fitting replacement | 3 |

## Download
The whole sample as one zip: [download/shark-group-data-sample-v2-showcase.zip](download/shark-group-data-sample-v2-showcase.zip)

## Files per case
- `case.json` — the job record (fields below)
- `photos/` — technician photos from the job (JPEG)

## Fields in case.json
| Field | Meaning |
|---|---|
| work_type | Job category |
| postcode | Property postcode (the only location given) |
| agency_ref | Pseudonym for the real estate agency (AG-xx) |
| received_month | Month the work order arrived (YYYY-MM) |
| days_to_complete | Days from work order to job completion |
| request_text | The work order as written by the property manager, with people and contact details replaced by tags |
| invoice_lines | Items charged: qty, unit price ex GST, line total inc GST (AUD) |
| invoice_total_inc_gst | Invoice total inc GST (AUD) |
| visits | Technician pseudonym (TECH-xx) and minutes on site per visit |
| diary | Office, technician and system notes; `hours_after_work_order` where known, else null |
| diary_note / outcome_note | Short context added when preparing the sample |
| photos | Photo files for the case |

## How it was de-identified
- No names of tenants, owners, property managers, agencies or staff: replaced by tags such as `[TENANT_1]`, `[PROPERTY_MANAGER]`, `[STAFF]`, `[TECHNICIAN]`, or pseudonyms `AG-xx`, `TECH-xx`.
- No phone numbers, emails, street addresses, job, invoice or key numbers: replaced by `[PHONE]`, `[EMAIL]`, `[ADDRESS]`, `[FOLLOW_UP_JOB]`.
- Location is postcode only; dates are month only; diary times are hours after the work order.
- Staff pay and internal commission notes removed. Jobs involving vulnerable people were excluded.
- Photos were checked by eye for faces, number plates, house numbers, documents and personal belongings (cropped where needed), then re-encoded from pixels so no EXIF, GPS or camera data remains.
- No call recordings, vehicle GPS traces or customer documents are included.

## Licence
Provided for evaluation only. Not to be used for model training, redistributed or combined with other data to re-identify anyone without a signed data licence with Shark Group.
