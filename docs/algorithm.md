# Experimental scoring algorithm

The original `analyze()` function calculates R = S + 2A + 1.5(10-H) + (10-Q) + (10-E) + 1.5F + 3(10-P) + U, where S is the sum of selected symptom intensities (16 symptoms, 1–5 each), A anxiety, H mood, Q sleep, E energy, F functional impairment, P self-reported safety, and U the coded substance-use value. Categories: R < 35 low; 35 <= R < 65 moderate; R >= 65 high. These are unvalidated experimental categories, not clinical risk estimates.

Separate alerts: safety equals 0; hopelessness intensity >= 4; functional impairment >= 8; adherence equals 2. Alerts do not necessarily override the score category. Symptom grouping sums anxiety-related and depressive-related items; thresholds are 12 and 8 respectively. Occupational context flag uses nonempty work stress and anxiety symptom sum >= 8. Trends compare mood, anxiety, sleep, energy and functioning against a previous record. No statistical learning or clinical calibration is implemented.
