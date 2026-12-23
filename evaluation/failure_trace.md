# RAG Study Assistant — Failure Trace

## Observed issues

### Q02 — Missing inline citation

- **Observation:** The answer correctly explains list.pop(), but no inline citation was detected.
- **Likely cause:** The generation prompt did not consistently enforce citation placement.
- **Impact:** The answer is difficult to verify against its source.
- **Recommended improvement:** Require at least one supporting source label for every factual answer.

### Q04 — Over-generation

- **Observation:** The answer includes additional details about break, continue, return values, and exception handling.
- **Likely cause:** The model generated related information beyond what was necessary to answer the question.
- **Impact:** The response becomes longer and may include claims that are not adequately supported by retrieved passages.
- **Recommended improvement:** Use a concise answer format and verify each factual claim against its cited passage.

### Q06 — Missing inline citation

- **Observation:** The answer explains enumerate() correctly, but no inline citation was detected.
- **Likely cause:** Citation placement was not consistently followed during generation.
- **Impact:** The user cannot easily identify the evidence supporting the answer.
- **Recommended improvement:** Add an automated check that flags answerable responses without inline citations.

### Q10 — Context formatting leakage

- **Observation:** The generated response included section and passage formatting within the answer.
- **Likely cause:** The model reproduced parts of the structured retrieval context instead of producing only a clean explanation.
- **Impact:** The response is less readable, even though its main stack and queue explanation is mostly correct.
- **Recommended improvement:** Separate answer generation from source formatting and validate the final answer before displaying it.

### Q12 — Missing inline citation

- **Observation:** The answer explains set uniqueness and related behavior, but no inline citation was detected.
- **Likely cause:** The model did not consistently attach source labels to factual claims.
- **Impact:** The answer lacks directly traceable evidence.
- **Recommended improvement:** Require citations for factual claims and check whether each citation supports the associated statement.

## Evaluation note

These observations are based on the current final-test outputs. They are documented as limitations and improvement opportunities; the final-test questions were not used for further tuning.
