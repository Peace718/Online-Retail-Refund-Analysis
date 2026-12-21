# Assessing the Financial Impact and Drivers of Revenue Loss Through E-Commerce Refunds and Credit Notes

### How Much of an Online Retailer's Sales Value Goes Back as Refunds?

*A Power BI analysis of 1,033,036 cleaned transactions from a UK online giftware retailer, 1 December 2009 to 9 December 2011. Completed as an individual project in the 3MTT mentorship programme (Deep_Tech/WESOnline).*

![Cover page](images/cover_page.png)

---

## At a Glance

| Question | Answer |
|---|---|
| How much was sold? | **£19,642,692** in product sales |
| How much went back as refunds? | **£716,426**, through 7,405 credit notes |
| What share of sales is that? | **3.65%**, or about £3.65 back for every £100 sold |
| What distorts the picture? | **Two huge orders cancelled within 16 and 12 minutes.** Their cancellations total **£245,653**, which is **34%** of all refunds |
| What is the refund rate without them? | **2.43%** |
| Which countries have the highest refund rates? | **Spain 13.25%, Denmark 6.03%, France 5.68%**. In each, one customer makes up most of the refunds |

---

## Business Problem and Business Question

**Problem.** An online retailer issues a credit note whenever a sale is cancelled or goods are returned. Each one reduces the sales the company keeps. The retailer does not know how much value goes back this way, which products and customers cause it, or which months are worst. Without this, it cannot decide where to investigate or what to fix.

**Question.** What share of sales value is refunded through credit notes, and which products, customers, countries and months account for most of it?

---

## Dataset and Tools

- **Dataset:** [Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii), UCI Machine Learning Repository. A UK online giftware retailer with no physical shops, where many customers are wholesalers.
- **Size:** 1,067,371 rows and 8 columns (Invoice, StockCode, Description, Quantity, InvoiceDate, Price, Customer ID, Country), split across two Excel sheets.
- **Tools:** Microsoft Excel, Power Query, Power BI Desktop, DAX.

---

## Data Preparation and Cleaning

All cleaning was done in Power Query. The raw Excel file was not changed.

**Rows:** 1,067,371 raw → 1,044,848 after removing the overlap → **1,033,036** after removing duplicates.

| Issue | Size | What I did |
|---|---|---|
| The two sheets overlap on 1 to 9 Dec 2010 | 22,523 rows | Removed from the first sheet |
| Exact duplicate rows | 11,812 rows | Removed |
| Same product written two ways (`85123a`, `85123A`) | | Trimmed and upper-cased. One product name per stock code, taken from sale and refund rows only |
| Missing Customer ID | 235,151 rows | Kept as "Unknown", because they are real sales |
| Missing Description | 4,275 rows | Labelled "NO DESCRIPTION". All are non-sale rows |
| "C" invoices that are fees or manual entries, not product returns | 1,190 rows, £745,625 | Classed as "Other", not refunds |
| Stock write-offs and accounting adjustments | 3,393 and 6 rows | Classed as "Other" |
| Two very large orders cancelled within minutes | 4 lines | Flagged and reported separately |

**Every row is classified with Power Query rules.** A "real product" has a stock code that starts with 5 digits.

```
Row Type =
if not [Is Product Code] then "Other"
else if Text.StartsWith([Invoice], "C") and [Quantity] < 0 and [Price] > 0 then "Customer Refund"
else if not Text.StartsWith([Invoice], "C") and [Quantity] > 0 and [Price] > 0 then "Sale"
else "Other"

Large Order Flag =
if [Row Type] <> "Other" and Number.Abs([Line Value]) >= 50000 then "Yes" else "No"
```

| Row Type | Rows | Value |
|---|---|---|
| Sale | 1,003,214 | £19,642,692 |
| Customer Refund | 17,914 | -£716,426 |
| Other | 11,908 | -£70,732 |

**Minimum-sales cut-offs.** Two tables hide products with sales under £5,000 and countries under £50,000, because one small refund can make a tiny item's rate look huge. The cut-offs are my choice, not averages. £5,000+ keeps 895 products (76.7% of sales). £50,000+ keeps 11 countries (97.9% of sales).

---

## Data Model

A star schema with `Transactions` as the fact table and three lookup tables.

![Data model](images/datamodel.png)

- `Dim_Date[Date]` → `Transactions[Invoice Date Only]`
- `Dim_Product[StockCode]` → `Transactions[StockCode]`
- `Dim_Customer[Customer ID]` → `Transactions[Customer ID]`

All three are one-to-many with a single filter direction.

---

## Key DAX Measures

```DAX
Total Sales = CALCULATE ( SUM ( Transactions[Line Value] ), Transactions[Row Type] = "Sale" )

Total Refunds = CALCULATE ( -SUM ( Transactions[Line Value] ), Transactions[Row Type] = "Customer Refund" )

Refund Rate = DIVIDE ( [Total Refunds], [Total Sales] )

Refund Rate Excluding Large Orders =
DIVIDE (
    CALCULATE ( [Total Refunds], Transactions[Large Order Flag] = "No" ),
    CALCULATE ( [Total Sales],   Transactions[Large Order Flag] = "No" )
)

Top 10 Customer Share =
VAR Top10 =
    TOPN ( 10,
        FILTER ( ALL ( Dim_Customer[Customer ID] ), Dim_Customer[Customer ID] <> "Unknown" ),
        [Total Refunds] )
RETURN DIVIDE ( CALCULATE ( [Total Refunds], Top10 ), [Total Refunds] )

Top Customer Share of Refunds =
VAR T1 = TOPN ( 1, FILTER ( VALUES ( Dim_Customer[Customer ID] ), Dim_Customer[Customer ID] <> "Unknown" ), [Total Refunds] )
RETURN DIVIDE ( CALCULATE ( [Total Refunds], T1 ), [Total Refunds] )
```

---

## The Report

**Executive Overview.** Five KPIs, the monthly refund chart, and the four lines of the two large orders and their cancellations.

![Executive Overview](images/executive_overview.png)

**Refund Drivers.** Top 10 products, customers and countries by refund value, plus refund rate tables. This page leaves out the two large orders.

![Refund Drivers](images/refund_drivers.png)

**Country Deep-Dive.** The top 3 refunded products in the 5 countries with the most refunds, the largest credit notes in Spain, Denmark and France, and the customer who drives each country's refunds.

![Country Deep-Dive](images/country_deep_dive.png)

**Recommendations and Next Steps.**

![Recommendations and Next Steps](images/recommendations.png)

**Data Notes.** The reconciliation matrix, definitions, cleaning log and limitations.

![Data Notes](images/data_notes.png)

---

## Key Findings

1. **3.65% of sales value went back as refunds:** £716,426 of £19,642,692, through 7,405 credit notes.
2. **Two huge orders are 34% of all refunds.** Invoice 541431 (customer 12346, £77,184) was cancelled 16 minutes later on 18 Jan 2011. Invoice 581483 (customer 16446, £168,470) was cancelled 12 minutes later on 9 Dec 2011. Their cancellations total £245,653.
3. **Without them, the refund rate is 2.43%** (£470,773 refunded on about £19.4M of sales). The rate is highest in Apr 2011 (6.46%) and May 2010 (5.78%). Oct 2011 has the most refund value (£41,613), but a lower rate (3.77%), because sales were high that month.
4. **Refunds are spread across many products.** The top 10 make up only 14.99% of refund value. Refund rate tells a different story: among products with £5,000+ in sales, PANTRY CHOPPING BOARD has the highest rate (81.84%).
5. **A few customers get a big share.** The top 10 customers make up 28.08% of refund value. The largest, customer 15749, accounts for £22,998.
6. **Country rates are driven by single customers.** The highest rates are Spain 13.25%, Denmark 6.03% and France 5.68%. One customer makes up most of the refunds in each: customer 12454 in Spain (95.4%), 13902 in Denmark (89.7%) and 14277 in France (72.7%).
7. **About £746K of "C" invoices are not customer refunds.** They are 1,190 fee and manual-entry rows. Counting them as refunds would be more than double the refund total (£716,426 to £1,462,051).

---

## Recommendations

In priority order.

1. **Check the very large orders.** Ask whether the two cancelled orders were mistakes or tests, and ask a manager to approve any order of £50,000 or more.
2. **Find out why some products are refunded so often.** Check PANTRY CHOPPING BOARD, SMALL FAIRY CAKE FRIDGE MAGNETS and WHITE CHERRY LIGHTS for damage, unclear descriptions and weak packaging.
3. **Talk to the customers who get the most refunds.** The top 10 gets 28% of refund money. Ask why, and agree on clear rules for returns.
4. **Check the biggest credit notes in Spain, Denmark and France.** Ask those customers why they cancelled.
5. **Write down why every refund happens.** Add a reason and the original invoice number to every credit note, and mark fees separately.

**How we will know it worked:** the refund rate stays below 3.65% and every credit note has a reason. Check again in 3 months.

---

## Challenges and Lessons Learned

- **A cut-off changed the finding.** My first country table used £100,000 as the minimum sales and showed France as the highest rate. Spain (sales £97,767, rate 13.25%) was left out by just £2,233. Lowering the cut-off to £50,000 corrected it. Lesson: test a threshold before trusting a ranking.
- **A high rate can come from one customer.** Looking inside each high-rate country showed that one customer's cancellations explain most of it. Lesson: look behind a rate before acting on it.
- **Value and rate answer different questions.** Popular products and busy months sell more, so they can lead on refund value but not on rate.
- **Fees look like refunds.** Counting every "C" invoice as a refund would have more than doubled the answer.

---

## Limitations

- The data has **no reason code**, so cancellations and returns cannot be separated.
- Credit notes are **not linked to the sale they cancel**, so return time cannot be measured.
- **Refund value is not profit.** The data has no cost information.
- **Dec 2011 covers 1 to 9 Dec only**, and 22.6% of sales lines have no Customer ID, so customer analysis covers identified customers only.

---

## Conclusion

About 3.65% of product sales (£716K of £19.6M) went back as refunds, and two huge orders cancelled within minutes make up about a third of that. Differences between countries come from single customers, not from many small returns. The data shows how much was refunded but not why, so the next step is to record a reason on every credit note.

