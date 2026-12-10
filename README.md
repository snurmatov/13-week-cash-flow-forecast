# 13-week cash flow forecast (Excel)

A direct-method weekly cash forecast for Polder Seeds B.V., the fictional seeds distributor from [fpa-budget-vs-actual](https://github.com/snurmatov/fpa-budget-vs-actual), built in Excel with live formulas throughout. All data is synthetic.

## Business question
The spring sowing season (January to March) brings the year's highest sales, but customers pay on long seasonal terms while growers, payroll, VAT and a new seed-cleaning line must be paid on time. Will the company need its revolving credit facility (RCF), and does the bank's liquidity covenant hold if the season goes badly?

![Summary, Base scenario](images/summary.png)

## How the model works
| Sheet | What it does |
|---|---|
| `Inputs` | Settings, scenario switch, customer collection profile, payroll, rent, weekly sales, grower instalments and a table of dated one-off items (VAT, tax, insurance, capex, term loan) |
| `Opening_Balances` | 13 customer invoices and 9 supplier invoices outstanding at the start of week 1, each with an expected payment week |
| `Cash_Flow` | 13 weekly columns: receipts, operating payments, operating cash flow, investing and financing, then cash and liquidity |
| `Summary` | Key figures and a weekly liquidity chart for the active scenario |
| `Variance` | Week 1 forecast against actual, with an explanation for each gap, as used in a weekly cash review |

Mechanics worth noting:
- Collections from new sales follow a three-bucket profile (30% after 4 weeks, 50% after 8, 20% after 12), shifted by the scenario's payment delay.
- Payroll, payroll tax and rent weeks are found from the calendar (the 25th, month end and the 1st), so moving the start date moves every payment correctly.
- Dated items are pulled into the right week with `SUMIFS` on date, direction and category.
- When cash falls below the €750k floor, the RCF is drawn automatically up to its €3.0m limit, and repaid once cash recovers. Interest is charged on the previous week's balance, so the model has no circular references.
- Each week is tested against the covenant (cash plus undrawn RCF of at least €2.0m) and against the minimum cash floor.

![Cash flow sheet](images/cash_flow.png)

## Results
| Scenario | Assumptions | Peak RCF drawn | Lowest headroom | Covenant |
|---|---|---|---|---|
| Base | Plan | €0.53m (week 6) | €3.22m | Holds |
| Upside | Sales +5% | €0.52m (week 6) | €3.23m | Holds |
| Downside | Sales −15%, customers pay 2 weeks late | €2.03m (week 13) | €1.72m | Breached in weeks 10 and 13 |

Even in the Base case, operating cash flow over the quarter is negative (−€0.3m), because receivables build up during the peak season. In the Downside case the RCF climbs to two thirds of its limit and headroom falls below the covenant twice.

![Summary, Downside scenario](images/summary_downside.png)

## Recommended actions for the Downside case
1. Move the €300k final payment for the seed-cleaning line from March into April.
2. Agree with growers to split the €800k week-10 instalment across two months.
3. Ask the bank early for a covenant waiver or a temporary limit increase, using this forecast as evidence.
4. Chase the largest overdue receivables weekly, starting with customers in Iberia.

## How to use
1. Open `Polder_Seeds_13_week_cash_flow.xlsx` and choose a scenario on `Inputs!B15` (1 Base, 2 Downside, 3 Upside).
2. Change any blue input and the whole workbook recalculates.
3. Each week, enter actuals on `Variance`, explain the gaps and roll the forecast forward.

Colour code: blue text for inputs, black for formulas, green for links to other sheets, yellow fill for key levers.

## Checks
The workbook recalculates with no formula errors across 605 formulas. Weekly closing cash, RCF balance and headroom were reproduced independently in Python for all three scenarios and match to the euro.

Tools: Excel (SUMIFS, INDEX, EOMONTH, data validation, scenario switch, charts).
