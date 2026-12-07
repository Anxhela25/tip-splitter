# Tip and Bill Splitter – Notes

## 1. Plan

**What I built:** a one-page browser app (`index.html` with HTML, CSS and JavaScript). You enter a bill amount, a tip % and the number of people, and it shows the tip, the total and the amount per person, rounded to 2 decimals.

**What must work at the end:**
1. Calculate the tip and the total from the bill and the tip %.
2. Split the total per person, rounded to 2 decimals.
3. Quick tip buttons (5%, 10%, 15%, 20%) set the tip and highlight the selected one.
4. Input validation: a negative bill or 0 or fewer people shows an error, never NaN.
5. A Reset button clears all fields and sets the results back to 0.00.

**How I checked:** manual tests in the browser with known inputs and expected results.

## 2. Test Results

| # | Test | Expected | Result |
|---|---|---|---|
| 1 | Bill 100, tip 10%, 1 person | Tip 10.00, total 110.00 | ✅ Pass |
| 2 | Bill 100, tip 10%, 2 people | 55.00 per person | ✅ Pass |
| 3 | Bill 200, click 15% | Tip 30.00, 15% button highlighted | ✅ Pass |
| 4 | Bill -50 | Error message, results 0.00, no NaN | ✅ Pass |
| 5 | People 0 | Error message, results 0.00, no NaN | ✅ Pass |
| 6 | Fill fields, click Reset | Fields empty, results 0.00, no highlight | ✅ Pass |

All 6 tests passed, with no errors in the browser console.

## 3. How I Used AI

- **Choosing the idea:** I asked the AI for 3 small project ideas with clear features and tests, then picked the Tip and Bill Splitter as the safest choice for the time limit.
- **Planning:** the AI helped me write a short plan (what to build, what must work, how to check) before I started coding.
- **Building in steps:** I first asked for a simple version with only the 3 inputs and 3 results. After that worked, I asked for the quick tip buttons, validation and Reset, and told it to keep the existing features working.
- **Checking:** I tested each feature against my plan's expected values instead of trusting the AI's output blindly.
- **Takeaway:** small, clear prompts with exact requirements gave simple, readable code. Building in steps made it easy to find and test each feature.
