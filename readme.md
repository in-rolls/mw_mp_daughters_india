### Missing Daughters of Indian Politicians? Evidence from the 12th–17th Lok Sabhas

How many sons and daughters do India's MPs report? In the [Lok Sabha](https://sansad.in/ls) biographies, 1,785 MPs report 2,313 sons and 2,131 daughters, or 108.5 sons per 100 daughters. Daughters account for 48.0% of the 4,444 reported children.

For context, a common [birth benchmark](https://www.pewresearch.org/religion/2022/08/23/indias-sex-ratio-at-birth-begins-to-normalize/) is 105 sons per 100 daughters. The denominator matters. At 111 sons per 100 daughters, daughters account for 100/211 of births, compared with 100/205 at the benchmark. That difference is 1.39 daughters per 100 births.

Holding the total of 4,444 children fixed, I get 4,444 × 100/205 − 2,131 = 36.8 fewer daughters than at the benchmark. Holding the number of sons fixed instead gives 2,313/1.05 − 2,131 = 71.9. Neither calculation tells us how many pregnancies ended in abortion. Biographies lack birth histories, and survival and reporting may affect the counts.

Giving each of the 1,615 parents equal weight, I get an average proportion of daughters of .462. A parent with one child now counts as much as a parent with five. The proportion of daughters rises weakly with family size (correlation .109, Table 5). If parents are more likely to have another child after a daughter, the two averages can differ even with the same chance of a girl at every birth.

Resampling whole MPs 10,000 times gives 95% intervals of 102.4–115.0 sons per 100 daughters and .446–.478 for the average parent share. The first includes 105. The second falls below 100/205, but that birth benchmark need not apply to an average across parents. These intervals treat MPs as independent draws and leave uncertainty about missing reports unresolved.

### Data and scripts

Run the [Python notebook](scripts/03_ls_daughters.ipynb) with NumPy, pandas and SciPy from the repository root or the scripts directory. It reads [ls_12.json through ls_17.json](data/lok_sabha/) only. Of 3,196 records covering 1,998 MP IDs, 213 lack both counts, including 204 of 529 in the 12th Lok Sabha. I exclude these records and retain reported zeros.

Tables 1–3 count MPs in each session in which they have complete reports. For the pooled results and Tables 4–5, I use each MP's latest complete entry. The counts and party labels agree across repeated complete entries. Session comparisons describe overlapping groups of MPs. We cannot tell when their children were born or rank these groups against states' birth ratios.

### Key Results

Table 1. Average number of children by Lok Sabha, including MPs reporting zero children

| Lok Sabha | Complete reports | Missing reports | Mean number of children |
|---:|---:|---:|---:|
| 12 | 325 | 204 | 2.82 |
| 13 | 548 | 3 | 2.77 |
| 14 | 554 | 0 | 2.58 |
| 15 | 511 | 0 | 2.51 |
| 16 | 506 | 6 | 2.29 |
| 17 | 539 | 0 | 2.14 |

Table 2. Average proportion of daughters among parents by Lok Sabha

| Lok Sabha | Parents | Mean proportion |
|---:|---:|---:|
| 12 | 297 | .462 |
| 13 | 499 | .464 |
| 14 | 503 | .463 |
| 15 | 468 | .469 |
| 16 | 462 | .469 |
| 17 | 479 | .451 |

Table 3. Sons per daughter by Lok Sabha

|   Lok Sabha |   Number of Sons |   Number of Daughters |   Sex Ratio |
|-----:|---------------:|--------------------:|------------:|
|   12 |            472 |                 444 |    1.06  |
|   13 |            775 |                 742 |    1.04  |
|   14 |            755 |                 676 |    1.12  |
|   15 |            655 |                 630 |    1.04  |
|   16 |            609 |                 552 |    1.10  |
|   17 |            614 |                 538 |    1.14  |

Table 4. Sons per daughter for parties with more than 100 reported children

| Party | Number of Sons | Number of Daughters | Sex Ratio |
|------------|--------------|-------------------|-----------|
| BSP        | 103.0        | 71.0              | 1.45  |
| JD(U)      | 66.0         | 47.0              | 1.40  |
| BJP        | 858.0        | 751.0             | 1.14  |
| CPI(M)     | 74.0         | 67.0              | 1.10  |
| SP         | 80.0         | 75.0              | 1.07  |
| TDP        | 64.0         | 61.0              | 1.05  |
| INC        | 470.0        | 493.0             | 0.95  |
| DMK        | 49.0         | 52.0              | 0.94  |
| AIADMK     | 57.0         | 61.0              | 0.93  |

The average proportion of daughters among BJP parents is .448, compared with .469 among other parents (two-sided t-test, p = .207).

Table 5. Proportion of daughters by number of children

| Number of children | Proportion of daughters | Parents |
|---:|---:|---:|
| 1 | .459 | 194 |
| 2 | .423 | 672 |
| 3 | .466 | 380 |
| 4 | .515 | 200 |
| 5 | .546 | 104 |
| 6 | .571 | 33 |
| 7 | .529 | 17 |
| 8 | .545 | 11 |
| 9 | .667 | 2 |
| 11 | .545 | 1 |
| 12 | .417 | 1 |
