# Scoring rubric

## Points

Each requirement earns:

| Status  | Must-have | Nice-to-have |
|---------|-----------|--------------|
| met     | 1.0       | 1.0          |
| partial | 0.5       | 0.5          |
| missing | 0         | 0            |

Then compute:

```
must_pct = must-have points / number of must-haves
nice_pct = nice-to-have points / number of nice-to-haves   (use 0 if there are none)
fit_score = round(100 * (0.8 * must_pct + 0.2 * nice_pct))
```

If there are no nice-to-haves, use `fit_score = round(100 * must_pct)`.

## Recommendation

| Condition                                       | Recommendation |
|-------------------------------------------------|----------------|
| fit_score >= 75 and no must-have is missing     | shortlist      |
| fit_score >= 50, or only one must-have missing  | maybe          |
| otherwise                                       | reject         |

A **missing** must-have caps the recommendation at **maybe**, even when the score is high.

## Confidence

- **high**: the resume text is clean and the job description is specific.
- **medium**: some requirements are vague, or the resume is short.
- **low**: a generic job description was used, or the text extraction was poor.

## Example

Role: Backend Developer. Must-haves: Python, REST APIs, SQL, Git. Nice-to-haves: Docker, AWS.

| Requirement | Type | Status  | Points |
|-------------|------|---------|--------|
| Python      | must | met     | 1      |
| REST APIs   | must | met     | 1      |
| SQL         | must | partial | 0.5    |
| Git         | must | met     | 1      |
| Docker      | nice | met     | 1      |
| AWS         | nice | missing | 0      |

The calculation:

- must_pct = 3.5 / 4 = 0.875
- nice_pct = 1 / 2 = 0.5
- fit_score = round(100 × (0.8 × 0.875 + 0.2 × 0.5)) = round(80.0) = **80**

No must-have is missing, so the recommendation is **shortlist**.
