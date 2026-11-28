# Eigenvectors of a two-route shuttle system

## What does an eigenvalue predict?

Suppose 768 people take one of two campus bus routes every weekday. In a simple model, three quarters of route A's passengers travel on A again the next day. Half of route B's passengers switch to A. These are illustrative probabilities.

Write the counts as a column, in the order A, B. Read a column of the transfer matrix as the distribution of tomorrow's passengers from one starting route.

| Tomorrow's route | From A today | From B today |
| --- | ---: | ---: |
| A | 3/4 | 1/2 |
| B | 1/4 | 1/2 |

Each column sums to one, so multiplication preserves the total passenger count. For example, starting from (768, 0), we get (576, 192) after one day.

**தமிழில் ஒரு குறிப்பு.** முதல் நிரல் இன்று A வழியில் செல்லும் பயணிகளைக் குறிக்கிறது. அவர்களில் நான்கில் மூன்று பங்கு நாளையும் A வழியில் செல்வார்கள். மீதமுள்ளவர்கள் B வழியில் செல்வார்கள்.

### Two directions, two eigenvalues

Call the matrix M. Its characteristic polynomial is

    det(M − λI) = (3/4 − λ)(1/2 − λ) − (1/2)(1/4)
                = λ² − (5/4)λ + 1/4
                = (λ − 1)(λ − 1/4).

- For eigenvalue **1**, multiplying the column (2, 1) by M returns (2, 1). The stationary split is two passengers on A for every one on B. At a total of 768 this gives (512, 256).
- For eigenvalue **1/4**, multiplying (1, −1) by M returns (1/4, −1/4). This direction changes the balance while leaving the total unchanged.

Starting entirely on A gives the stationary column plus a difference: (768, 0) = (512, 256) + 256(1, −1). After n days the first vector is unchanged and the difference has been multiplied by (1/4)ⁿ. Consequently A has 512 + 256(1/4)ⁿ passengers in expectation.

| Day | Expected count on A | Expected count on B | Difference between A and its stationary count |
| ---: | ---: | ---: | ---: |
| 0 | 768 | 0 | 256 |
| 1 | 576 | 192 | 64 |
| 2 | 528 | 240 | 16 |
| 3 | 516 | 252 | 4 |

### Check your understanding

1. Suppose 384 passengers start on each route. Predict the counts after two days.
2. For that starting split, on which day is A first within **two** of its stationary count? Include equality.
3. Another student finds a stationary split of (384, 384) by treating the **rows** as starting routes. How can you check that answer in one multiplication?

<details><summary>Open the worked answers</summary>

1. The initial deviation on A is 384 − 512 = −128. After two days it is −128/16 = −8. The expected counts are (504, 264).
2. The absolute deviation runs through 128, 32, 8, 2. The first qualifying day is day 3.
3. Multiplying M by (384, 384) gives (480, 288). The original pair is not stationary. The columns are labelled by the starting route. Whichever convention you choose, the orientation of the population vector must agree with the transition matrix.

</details>

For another starting count, use the [two-route calculator](https://lmo0317.github.io/modumath-probability-lab/shuttle-split/) or replace 256 in the worked formula with your initial count on A minus 512. At later times the model may give fractional answers because it predicts averages over repeated days.

Original notes and examples by ModuMath.
