# AI Code Review Assignment (Python)

## Candidate
- Name: Saron Yitbareck Tigabu
- Approximate time spent:

---

# Task 1 — Average Order Value

## 1) Code Review Findings
### Critical bugs
- The function divides the total value of non-cancelled orders by the total number of orders, including cancelled ones, resulting in an incorrect average when cancelled orders are present.

- The function may raise a ZeroDivisionError when the input list is empty or when all orders are cancelled.

### Edge cases & risks
- Empty input list (orders = [])
- All orders having a status of "cancelled"
- Missing "status" or "amount" keys in an order dictionary
- Non-numeric or unexpected values for "amount"

### Code quality / design issues
- The count variable is computed before filtering valid orders, making the logic misleading.
- The function assumes well-formed input without defensive checks, which increases runtime risk.

## 2) Proposed Fixes / Improvements
### Summary of changes
- Track the count of non-cancelled orders only
- Checked against division by zero when no valid orders exist
- Use safe dictionary access to reduce runtime errors

### Corrected code
See `correct_task1.py`

> Note: The original AI-generated code is preserved in `task1.py`.

 ### Testing Considerations
If you were to test this function, what areas or scenarios would you focus on, and why?

- A mix of cancelled and non-cancelled orders to verify correct averaging

- All orders cancelled to confirm safe handling of zero valid orders

- Empty input to ensure no exceptions are raised

- A single valid order to validate basic correctness

## 3) Explanation Review & Rewrite
### AI-generated explanation (original)
> This function calculates average order value by summing the amounts of all non-cancelled orders and dividing by the number of orders. It correctly excludes cancelled orders from the calculation.

### Issues in original explanation
- The explanation claims cancelled orders are excluded from the calculation, but the original code still includes them in the divisor.

- It fails to mention how the function behaves when no valid orders exist.

### Rewritten explanation
- This function calculates the average order value by summing the amounts of all non-cancelled orders and dividing by the number of non-cancelled orders. If there are no valid orders, the function safely returns 0 instead of raising an error.

## 4) Final Judgment
- Decision: Request Changes
- Justification: The original implementation contains a correctness bug that produces inaccurate averages and can raise runtime errors in common edge cases.
- Confidence & unknowns: High confidence in the identified issues and fixes. Assumes order data is provided as dictionaries with numeric amounts.

---

# Task 2 — Count Valid Emails

## 1) Code Review Findings
### Critical bugs
- The function treats any value containing "@" as a valid email, which allows clearly invalid inputs (e.g. "@", "test@", "@example").

- The function may raise a TypeError when encountering non-string values in the input list.

### Edge cases & risks
- Non-string entries (e.g. None, integers)
- Empty strings
- Strings containing "@" but not representing valid email formats
- Mixed-type input lists

### Code quality / design issues
- The validation logic is overly simplistic relative to the function’s stated purpose.
- The function implicitly assumes all inputs are strings.

## 2) Proposed Fixes / Improvements
### Summary of changes
- Add a basic type check to ensure values are strings
- Strengthen validation minimally by requiring both "@" and "."

### Corrected code
See `correct_task2.py`

> Note: The original AI-generated code is preserved in `task2.py`. 


### Testing Considerations
If you were to test this function, what areas or scenarios would you focus on, and why?

- Valid email-like strings (e.g. user@example.com)
- Invalid strings containing "@" only
- Non-string values such as None or numbers
- Empty input lists to confirm safe handling

## 3) Explanation Review & Rewrite
### AI-generated explanation (original)
> This function counts the number of valid email addresses in the input list. It safely ignores invalid entries and handles empty input correctly.

### Issues in original explanation
- The function does not actually validate email addresses; it only checks for the presence of "@".

- It does not safely ignore invalid entries, as non-string values can cause runtime errors.

- The explanation overstates the correctness and safety of the implementation.

### Rewritten explanation
- This function counts the number of email-like strings in the input list by applying a basic format check. It ignores non-string values and performs a minimal validation by requiring the presence of both "@" and ".".

## 4) Final Judgment
- Decision: Request Changes
- Justification: The original implementation is overly permissive and can misclassify invalid inputs or raise runtime errors.

- Confidence & unknowns: High confidence in identified issues. Full email validation is intentionally out of scope.

---

# Task 3 — Aggregate Valid Measurements

## 1) Code Review Findings
### Critical bugs
- The function divides by the total number of input values instead of the number of valid measurements, producing incorrect averages.

- The function may raise a ZeroDivisionError when the input list is empty.

- Calling float(v) without error handling can raise exceptions for invalid non-None values.

### Edge cases & risks
- Empty input list
- All values being None
- Non-numeric values such as strings or objects
- Mixed valid and invalid input types

### Code quality / design issues
- The count variable is calculated before filtering valid measurements.
- The function assumes all non-None values are convertible to float.
- Error handling is missing despite claims of safety in the explanation.

## 2) Proposed Fixes / Improvements
### Summary of changes

- Track only successfully converted numeric values
- Add exception handling for invalid inputs
- Guard against division by zero when no valid measurements exist

### Corrected code
See `correct_task3.py`

> Note: The original AI-generated code is preserved in `task3.py`.

### Testing Considerations
If you were to test this function, what areas or scenarios would you focus on, and why?

- Empty input lists
- Lists containing only None
- Mixed numeric and non-numeric values
- Valid numeric strings (e.g. "3.5")
- Single valid measuremen

## 3) Explanation Review & Rewrite
### AI-generated explanation (original)
> This function calculates the average of valid measurements by ignoring missing values (None) and averaging the remaining values. It safely handles mixed input types and ensures an accurate average

### Issues in original explanation
- The original code does not exclude None values from the divisor.

- It does not safely handle mixed input types and may raise runtime exceptions.

- The explanation overstates correctness and safety.

### Rewritten explanation
- This function calculates the average of valid numeric measurements by ignoring None values and any inputs that cannot be converted to numbers. It averages only successfully parsed numeric values and safely returns 0 when no valid measurements are present.

## 4) Final Judgment
- Decision: Request Changes 
- Justification: The original implementation produces incorrect averages and can fail on common edge cases, directly contradicting its explanation.
- Confidence & unknowns: High confidence in identified issues and fixes. Assumes returning 0 for no valid measurements is acceptable for this context.
