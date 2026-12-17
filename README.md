# ResQme – Backend (Rule-based DSS + FastAPI)

**A deterministic decision support engine that identifies a medical emergency from a free-text Hebrew description and returns structured first-aid guidance. When confidence is low, it returns a clarifying question instead of a diagnosis.**

ResQme is an Industrial Engineering & Management capstone project at Afeka College of Engineering (2025–26).

- **Live prototype:** https://resqmefront.netlify.app/
- **Frontend:** https://github.com/AvivBachana/ResqMeFront

## How the engine decides

```
Hebrew text → normalize → detect phrases (exact / fuzzy / phonetic, with negation handling)
            → score 6 conditions with weighted rules → decide or ask a clarifying question
```

- **Normalize:** remove diacritics, unify final letters, strip punctuation.
- **Detect phrases:** match against a 1,034-entry dictionary with `rapidfuzz` (similarity thresholds 82, or 90 for short phrases) plus a Hebrew phonetic match (threshold 88). A symptom that is explicitly negated is not counted.
- **Score:** each condition gets a weighted sum over 39 decision rules.
- **Decide:** confidence is *uncertain* if the best score is below 3, *low* if the margin to the runner-up is below 1, *high* if the score is at least 7 and the margin at least 2. Uncertain or low confidence triggers the clarification layer.

**Why rules and not a learned model?** In a weighted comparison (safety & explainability 35%, independence from labeled data 30%, simplicity 20%, development time 15%), the rule-based engine scored 4.70 vs. 2.45 (hybrid) and 1.65 (learned model). Every output can be traced back to a rule.

## Knowledge base

`dss.xlsx` is the source of truth: dictionary, parameters, rules, scoring, instructions (including a "what not to do" action per condition) and test cases. Six conditions: G01 cardiac arrest, G02 heart attack, G03 stroke, G04 choking, G05 massive bleeding, G06 epileptic seizure.

## API

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/health` | Health check |
| POST | `/analyze-text` | `{"text": "..."}` → condition, urgency, confidence, instructions, warnings, clarification |
| POST | `/clarify` | Re-analyze with the answer to a clarifying question |
| POST | `/analyze-audio` | Hebrew speech-to-text, then the same pipeline (optional, see below) |

## Results

| Suite | Tests | Passed | Pass rate |
| --- | --- | --- | --- |
| Regression | 153 | 153 | 100.0% |
| Challenge benchmark | 100 | 78 | 78.0% |
| Combined | 253 | 231 | 91.3% |

Average response time 0.11 s (max 0.21 s). The main weakness found is vocabulary coverage for unusual phrasing, plus one confident misclassification (a stroke description classified as cardiac arrest), which defines the next hardening step. This is engineering validation, not clinical validation.

## Run locally

```bash
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8000
```

Voice input is optional and was kept out of the formal validation. To enable `/analyze-audio`:

```bash
pip install -r requirements-audio.txt
```

## Team

Aviv Bachana and Liel Mashkovitch, supervised by Dr. Adi Fux.

> ResQme is an academic prototype and has not been clinically validated. In a real emergency in Israel, call MDA at 101.
