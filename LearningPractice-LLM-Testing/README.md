# Learning Practice: Enhancing Testing with Large Language Models

## Project Overview

**Application:** North Vacation Booking  
**Topic:** AI-Assisted Software Testing

The purpose of this assignment is to use a Large Language Model (LLM) to generate test ideas, evaluate its suggestions, and improve test cases using human judgment.

---

## Step 1: Create Your Own Test Ideas

Before using an LLM, I created five test ideas based on the North Vacation Booking requirements.

| Requirement | Input or Action | Expected Result |
|---|---|---|
| Reservation length | Book a stay for 1 night. | Booking should be accepted. |
| Maximum reservation length | Book a stay for 32 nights. | Application should reject the booking. |
| Guest limit | Enter 13 guests. | Application should display an error. |
| Cleaning fee | Book a 2-night stay for 2 guests. | Total should be $450. |
| Additional guest fee | Book a 2-night stay for 6 guests. | Total should be $500. |

---

## Step 2: Use a General Prompt

### General Prompt

I gave the LLM the following prompt:

```text
Create tests for a vacation booking application.
```

### AI-Generated Response

The LLM generated the following test ideas:

1. Test whether a user can successfully
   create a vacation reservation.

2. Test whether the application rejects
   invalid booking dates.

3. Test whether users can enter different
   numbers of guests.

4. Test whether the booking price is
   calculated correctly.

5. Test whether users can book dates that
   are already unavailable.

6. Test whether the application displays
   error messages when incorrect information
   is entered.

### Response Evaluation

| AI-Generated Idea | Evaluation | Explanation |
|---|---|---|
| Create a reservation. | Useful | Tests the main booking functionality. |
| Reject invalid dates. | Vague | Does not explain which dates are invalid. |
| Enter different guest amounts. | Vague | Does not identify the allowed guest range. |
| Calculate booking price. | Vague | Does not include pricing rules or expected totals. |
| Book unavailable dates. | Useful | Tests date availability requirements. |
| Display error messages. | Useful | Tests invalid booking information. |


## Step 3: Create a Contextual Prompt

I created a more detailed prompt to give the LLM enough information about the application and its requirements.

### Contextual Prompt

```text
Act as an experienced software tester.

Your task is to create 10 test ideas for
the North Vacation Booking application.

Application Requirements:

1. Reservations must be between 1 and
   31 nights.
2. Reservations must include between
   1 and 12 guests.
3. The rental price is $200 per night.
4. Every reservation includes a one-time
   $50 cleaning fee.
5. Each guest over five costs an additional
   $25 per night.
6. Check-in must occur before checkout.
7. Checkout day is not counted as a
   reserved night.
8. All requested nights must be available.
9. Invalid booking information must
   produce an error.
10. Unavailable dates must produce
    an unavailable error.

Use boundary value analysis, negative
testing, and pricing validation.

Create 10 test ideas covering valid
bookings, invalid inputs, date boundaries,
guest limits, pricing, and availability.

For every test include:
- Test case ID
- Requirement being tested
- Input or action
- Expected result

Be specific about expected results.
Show the correct pricing calculations.

Do not invent requirements or assume
behavior that is not described above.

I will review all generated test ideas
and make the final testing decisions.
```

### AI-Generated Response

The LLM generated the following test ideas:

| ID | Test Idea | Expected Result |
|---|---|---|
| AI-01 | Book for 1 night. | Booking accepted. |
| AI-02 | Book for 31 nights. | Booking accepted. |
| AI-03 | Book for 32 nights. | Booking rejected with an error. |
| AI-04 | Enter 0 guests. | Booking rejected with an error. |
| AI-05 | Enter 12 guests. | Booking accepted. |
| AI-06 | Enter 13 guests. | Booking rejected with an error. |
| AI-07 | Book for 2 nights with 5 guests. | Total is $450. |
| AI-08 | Book for 2 nights with 6 guests. | Total is $500. |
| AI-09 | Select a checkout date before check-in. | Booking rejected with an error. |
| AI-10 | Select unavailable dates. | Application displays an unavailable error. |

---

## Step 4: Evaluate the Contextual Response

I reviewed the AI-generated test ideas to determine whether they followed the application requirements.

| AI Idea | Decision | Reason | Required Correction |
|---|---|---|---|
| AI-01 | Accept | Tests the minimum stay requirement. | None. |
| AI-02 | Accept | Tests the maximum valid stay. | None. |
| AI-03 | Accept | Tests an invalid stay length. | None. |
| AI-04 | Accept | Tests the minimum guest boundary. | None. |
| AI-05 | Accept | Tests the maximum valid guest amount. | None. |
| AI-06 | Accept | Tests an invalid guest amount. | None. |
| AI-07 | Accept | Correctly calculates the base price and cleaning fee. | None. |
| AI-08 | Accept | Correctly includes the additional guest fee. | None. |
| AI-09 | Accept | Tests the check-in and checkout date requirement. | None. |
| AI-10 | Accept | Tests the availability requirement. | Ensure the selected dates are actually unavailable. |

### Pricing Verification

I checked the AI's pricing calculations.

**Example 1: Two nights with five guests**

- Nightly price: $200
- Two nights: $400
- Cleaning fee: $50
- Additional guest fee: $0

Total: **$450**

**Example 2: Two nights with six guests**

- Nightly price: $200
- Two nights: $400
- Cleaning fee: $50
- One additional guest: $25 × 2 nights = $50

Total: **$500**

Both calculations are correct.

### Evaluation Summary

The contextual response was more useful because it included specific inputs, boundary values, and expected results. All ten ideas were supported by the application requirements.

One limitation is that the test ideas do not cover every possible scenario, such as missing dates or the checkout date not being counted as a reserved night. Additional tests are still needed.

---

## Step 5: Compare the Prompts

### Which prompt produced more useful test ideas?

The contextual prompt produced more useful test ideas because it included the application's requirements and clearly explained what information each test should contain.

### How did adding requirements change the response?

Adding requirements made the AI's response more specific. Instead of simply suggesting that I test pricing or guest amounts, it provided exact values and expected results.

### One weakness found in the general response

The general response was too vague. For example, it suggested testing booking prices without explaining the nightly rate, cleaning fee, or additional guest charges.

### One weakness remaining in the contextual response

The contextual response did not cover every possible scenario. For example, it did not specifically test missing dates or verify that checkout day is excluded from the reserved nights.

### One test idea the LLM suggested that I had not considered

Testing whether unavailable dates produce an unavailable error was an idea that I had not included in my original five test ideas.

### One test idea I created that the LLM missed

I initially considered testing a 1-night reservation specifically to verify the minimum reservation requirement.

---

## Step 6: Create the Final Test Cases

After reviewing my own ideas and the AI-generated suggestions, I selected and improved the following test cases.

| Test ID | Requirement | Preconditions | Inputs or Actions | Expected Result | Source |
|---|---|---|---|---|---|
| TC-01 | Minimum stay | Dates available. | Book for 1 night with 2 guests. | Booking accepted; total $250. | Human-generated |
| TC-02 | Maximum stay | Dates available. | Book for 31 nights with 2 guests. | Booking accepted; total $6,250. | AI-generated and verified |
| TC-03 | Invalid stay | Booking form available. | Book for 32 nights. | Booking rejected with an error. | AI-generated and verified |
| TC-04 | Guest minimum | Booking form available. | Enter 0 guests. | Booking rejected with an error. | AI-generated and verified |
| TC-05 | Guest maximum | Dates available. | Book for 2 nights with 12 guests. | Booking accepted; total $850. | AI-generated and verified |
| TC-06 | Additional guest fee | Dates available. | Book for 2 nights with 6 guests. | Booking accepted; total $500. | Human-generated |
| TC-07 | Date validation | Booking form available. | Select checkout before check-in. | Booking rejected with an error. | AI-generated and revised |
| TC-08 | Date availability | Dates known to be unavailable. | Request an unavailable date range. | Application displays an unavailable error. | AI-generated and verified |

### Additional Pricing Verification

**TC-01: One night, two guests**

$200 + $50 cleaning fee = **$250**

**TC-02: Thirty-one nights, two guests**

(31 × $200) + $50 = **$6,250**

**TC-05: Two nights, twelve guests**

- Base price: 2 × $200 = $400
- Additional guests: 7 × $25 × 2 = $350
- Cleaning fee: $50

Total: **$800**

Correction: The expected total for TC-05 is **$800**, not $850.

All test cases were reviewed against the stated requirements. The expected results describe what should happen; actual execution results would need to be recorded separately.

---

## Step 7: Reflection on Human and AI Responsibilities

### 1. What did the LLM help you complete more quickly?

The LLM helped me generate test ideas quickly and organize them into test cases. It also helped identify boundary values and different scenarios that could be tested.

### 2. What information did the LLM misunderstand, overlook, or invent?

The general prompt did not provide enough detail about the booking requirements. Its suggestions were vague and did not include exact pricing calculations or guest limits. The contextual response also overlooked some scenarios, including missing dates and checkout date handling.

### 3. What knowledge did you need to evaluate its response?

I needed to understand the booking requirements, including reservation limits, guest limits, pricing rules, and date validation. I also needed to perform the pricing calculations myself to verify the AI's answers.

### 4. What could happen if a tester used the response without reviewing it?

A tester could create incorrect test cases, overlook important requirements, or accept incorrect expected results. This could allow defects to go undetected and lead to inaccurate testing.

### 5. Which testing decisions should remain the responsibility of the tester?

The tester should remain responsible for reviewing AI-generated ideas, verifying expected results, identifying missing requirements, correcting mistakes, and deciding which test cases should be included. AI can assist with testing, but it should not replace human judgment.

---

## Conclusion

This assignment helped me understand how large language models can assist with software testing. I learned that a general prompt usually produces broad suggestions, while a detailed prompt provides more accurate and useful test ideas.

I also learned that AI-generated results should never be accepted without review. By checking the application requirements, verifying pricing calculations, and evaluating boundary values, I was able to improve the test cases.

Overall, AI can make test design faster, but human judgment is still necessary to ensure that tests are accurate, complete, and useful.
