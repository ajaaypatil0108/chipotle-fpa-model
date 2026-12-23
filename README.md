# Why did Chipotle sell less than expected in 2025?

**A three-statement financial model and FP&A case study of Chipotle (CMG)**

**[View the project website →](https://ajaaypatil0108.github.io/chipotle-fpa-model/)**

In 2025, Chipotle sold $11.93B. That is $828M less than the target I set using its own forecast. New restaurants were not the problem: it opened 334, and I expected 330. The real reason is that restaurants already open sold 1.7% less than the year before. I expected them to sell 4% more.

To find out why, I built an Excel model by hand from Chipotle’s 2025 annual report (Form 10-K). It connects the company’s profit, its cash, and what it owns and owes. I can also switch between a bad, normal and good future to see what sales and profit could look like in 2027. The project also has a Power BI dashboard and a written FP&A memo.

![Case study cover: Why did Chipotle sell less than expected in 2025? Answer: each restaurant sold less.](docs/img/og-why-2025.png)

## Key points

| | |
|---|---|
| **−$828M** | Less in sales than I expected in 2025 (6.5% below my target) |
| **−$699M** | Of that gap, the part from existing restaurants selling less. Their sales fell 1.7%, and I expected 4% growth. Other reasons cost $135M, and extra restaurants added $7M |
| **$16 of every $100** | Left from sales after running costs (16.2% operating margin). I expected $16.50 |
| **$14.38B** | My sales estimate for 2027 if things go normally, with $1.75B of profit |
| **$2.43B** | Spent buying back its own shares in 2025. That is 1.7 times the $1.45B of spare cash it made (free cash flow) |

**Why did I expect 4% growth?** In February 2025, Chipotle forecast low to mid-single-digit growth at existing restaurants. They had grown 7.4% in 2024, so I used 4%, toward the higher end. Even if I had assumed no growth, 2025 sales would still have been $338M short.

<p align="center"><img src="docs/img/slide-05.png" width="49%" alt="Where the 2025 sales gap came from"> <img src="docs/img/slide-07.png" width="49%" alt="Three possible futures for 2027"></p>

## What's in this repository

| File | What it is |
|---|---|
| [`reports/Chipotle_FPA_Case_Study_Ajay_Patil.pdf`](reports/Chipotle_FPA_Case_Study_Ajay_Patil.pdf) | **Start here.** The whole story in 11 simple pages |
| [`reports/Chipotle_FPA_Memo.pdf`](reports/Chipotle_FPA_Memo.pdf) | A 4-page written report (FP&A memo) in plain language |
| [`model/Chipotle_3_Statement_Model.xlsx`](model/Chipotle_3_Statement_Model.xlsx) | The Excel model: past results, my assumptions, the forecast and the 2025 comparison |
| [`powerbi/Chipotle_FPA_Dashboard.pbix`](powerbi/Chipotle_FPA_Dashboard.pbix) | Power BI dashboard with 8 DAX measures (opens in Power BI Desktop) |
| [`docs/`](docs/) | The files behind the project website |

## How the model works

1. **Start with real numbers.** Three years of results (2023–2025) from Chipotle's annual report.
2. **Estimate sales.** Number of restaurants × sales at each one. Most costs are then set as a share of sales.
3. **Connect everything.** Profit, cash, and what the company owns and owes are linked (the three financial statements). Change one input, and everything else updates. Both sides of the balance sheet match in every year.
4. **Flip the switch.** One cell on the Assumptions tab changes the whole forecast: 1 = normal (Base), 2 = good (Bull), 3 = bad (Bear).
5. **Compare and explain.** The Variance tab compares 2025 with my target and shows the reason for each part of the gap.

**Where the numbers come from:** for 2026, the 345 new restaurants, flat sales at existing restaurants and 25% tax rate are based on Chipotle's February 2026 forecast. The 2027 numbers, building costs, buybacks and running costs are my own estimates. To keep it simple, long-term leases, investments and other long-term items stay at 2025 levels, and I did not estimate earnings per share.

## Sources

- [Chipotle 2025 annual report (Form 10-K)](https://www.sec.gov/Archives/edgar/data/1058090/000105809026000009/cmg-20251231.htm)
- [Full-year 2025 results and 2026 forecast](https://newsroom.chipotle.com/2026-02-03-CHIPOTLE-ANNOUNCES-FOURTH-QUARTER-AND-FULL-YEAR-2025-RESULTS) (Feb 3, 2026)
- [2025 forecast (Form 8-K, exhibit 99.1)](https://www.sec.gov/Archives/edgar/data/1058090/000105809025000008/cmg-20250204xex991.htm) (Feb 4, 2025)

---

**Ajay Patil** · MS Finance, The University of Texas at Dallas

*Independent analysis of public information for educational purposes; not investment advice and not affiliated with Chipotle.*
