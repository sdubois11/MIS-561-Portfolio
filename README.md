# Sean DuBois | Business Analytics Portfolio

## About Me

I'm an MS MIS student at the University of Arizona's Eller College of Management, aiming for a business analyst role. I turn sales, account, and card data into one clear recommendation for the person making the decision, using Excel, Tableau, and Power BI.

[Tableau Public](https://public.tableau.com/app/profile/sean.dubois) · [LinkedIn](https://www.linkedin.com/in/sean11dubois/)

## Featured Work

### Give Supplies the recovery plan: its $1,240 loss is the closest to break-even

**Client:** Southwest Office Solutions · **For:** Anita Reyes, VP of Merchandising · **Decision:** which subcategory goes on a margin-recovery plan

**Recommendation:** Put Supplies on the recovery plan. It lost $1,240, the smallest loss of the three losing subcategories (Bookcases lost $3,314 and Tables lost $16,937).

**Built with:** Tableau (map filter action, information button), Excel (three sheets joined on the order key, PivotTable)

[View the interactive dashboard on Tableau Public](https://public.tableau.com/app/profile/sean.dubois/viz/SouthwestOfficeSolutionsProductCategoryProfitAnalysis/ExploratoryDashboard)

### Cap discounts at 20% to protect account profit

**Client:** Southwest Office Solutions · **For:** Marcus Reyes, VP of Sales · **Decision:** which one change to fund in the FY2026 account service policy

**Recommendation:** Cap discounts at 20% and require approval above it. Accounts at 20% or more lost $67,756 after cost to serve, while accounts below 20% made $91,071. The cap covers 247 accounts.

**Built with:** Tableau (filters, scatterplot with trend lines), Excel (calculated columns, PivotTable with slicer)

[View the interactive dashboard on Tableau Public](https://public.tableau.com/app/profile/sean.dubois/viz/SouthwestOfficeSolutionsAccountProfitabilityandServiceTiers/AccountPortfolioDashboard)

### Replace 776 non-contactless cards by the end of Q4 for $6,208

**Client:** Bear Down Bank · **For:** Renee Castillo, Director of Card Operations · **Decision:** which cards go in one early-replacement batch, and what it will cost

**Recommendation:** Order 776 replacement cards (748 Debit, 27 Debit (Prepaid), and 1 Credit) for cards expiring by Dec. 31, 2026, at $8 per card, $6,208 in total.

**Built with:** Tableau (related data sources, calculated fields, navigation buttons), Excel

[View the interactive dashboard on Tableau Public](https://public.tableau.com/app/profile/sean.dubois/viz/BearDownBank-CardPortfolio/ExploratoryDashboard)

## More Work

- **Card Growth Analysis: Wildcat Rewards Offer** (Bear Down Bank): which customer group gets the pilot mailing, and how many qualify under the 670 FICO cutoff. [Tableau Public](https://public.tableau.com/views/CardGrowthAnalysisWildcatRewardsOffer_17929864815560/ExploratoryDashboard)

- **Data Storytelling with Adobe Express:** a one-page work sample recommending the Wildcat Rewards pilot for 24 qualifying Texas Gen X customers. [Work sample (PDF)](https://github.com/sdubois11/MIS-561-Portfolio/blob/main/adobe/dubois-data-storytelling.pdf)

- **Product Pitch with Generative AI in Adobe Express:** a pitch asking the VP of Card Growth to approve a six-week first phase of the Texas Gen X pilot. [Pitch deck (PDF)](https://github.com/sdubois11/MIS-561-Portfolio/blob/main/adobe/dubois-product-pitch.pdf)

## Training and Credentials

- **DataCamp Power BI:** Introduction to Power BI (Sep. 28, 2026), Introduction to DAX in Power BI (Oct. 4, 2026), and Data Visualization in Power BI (Oct. 6, 2026). [Power BI training story on Tableau Public](https://public.tableau.com/app/profile/sean.dubois/viz/SeanDuBoissDatacampCertificates/CertificateIntroductiontoPowerBI) · [Certificates (power-bi folder)](https://github.com/sdubois11/MIS-561-Portfolio/tree/main/power-bi)

- **Adobe Express:** data storytelling and generative AI pitch trainings. [adobe folder](https://github.com/sdubois11/MIS-561-Portfolio/tree/main/adobe)

## How I Use AI

I use AI as a reviewer and drafting partner: it checks my dashboards against feedback, suggests clearer titles, and drafts text that I then check against my data. I don't rely on it for the numbers or the recommendation; every figure comes from my own analysis in Excel and Tableau. [ai folder](https://github.com/sdubois11/MIS-561-Portfolio/tree/main/ai)

## Course Log

### Advancing in Excel & Tableau – Pt. 1: Southwest Office Solutions Product Category Profit Analysis

Here I did data analysis to find the best and worst performing subcategories at Southwest Office Solutions, where Anita Reyes, VP of Merchandising, will use it to determine which product will be given a recovery plan.

One thing I would change about this assignment would likely be the use of some different visuals and more advanced analysis on specific products.

[Tableau Public](https://public.tableau.com/app/profile/sean.dubois/viz/SouthwestOfficeSolutionsProductCategoryProfitAnalysis/ExploratoryDashboard)

### Advancing in Excel & Tableau – Pt. 2: Southwest Office Solutions Account Profitability and Service Tiers

Here I analyzed account profitability at Southwest Office Solutions, where Marcus Reyes, VP of Sales, will use it to decide which one change to make in the FY2026 account service policy: how accounts are tiered, what it costs to serve them, or how Southwest discounts. My analysis found that accounts with an average discount of 20% or more lost $67,756 after cost to serve, so I recommended capping discounts at 20%.

One thing I would change about this assignment is how I measured discounts. I used the simple average of each account's discounts, and a revenue-weighted average would be more accurate. I would also test different cutoffs, like 15% and 25%, to make sure the 20% cap holds up.

[Tableau Public](https://public.tableau.com/app/profile/sean.dubois/viz/SouthwestOfficeSolutionsAccountProfitabilityandServiceTiers/AccountPortfolioDashboard)

### DataCamp Introduction to Power BI (09/28/2026)

In my earlier order and account analyses, I used XLOOKUP in Excel to pull customer details from a separate customer sheet into the order sheet by matching on CustomerID, building one combined table before I could bring anything into Tableau. When I loaded data into Power BI, it recognized that the tables shared that ID column and linked them automatically, so I could chart customer and order fields together without building the combined sheet first. For analyses that have to be rerun every month, like the margin and account reviews, I would choose Power BI, because the link between tables stays accurate as new orders come in, while my XLOOKUP columns had to be filled down and rechecked every time rows were added. For a quick one-time lookup, I would still use Excel, since a single formula is faster than setting up a data model.

[Certificate (power-bi folder)](https://github.com/sdubois11/MIS-561-Portfolio/tree/main/power-bi) · [Power BI training story on Tableau Public](https://public.tableau.com/app/profile/sean.dubois/viz/SeanDuBoissDatacampCertificates/CertificateIntroductiontoPowerBI)

### DataCamp Introduction to DAX in Power BI (10/04/2026)

In my account profitability analysis, I calculated each account's average discount rate by dividing its total discount dollars by its gross revenue before discount, and I used that number to find the accounts at or above 20% that lost money after cost to serve. In Power BI, I would build this as a measure instead of a fixed column in the data, because a discount rate has to be recalculated for whatever group of accounts you are looking at. If it were a fixed column, filtering to Managed accounts or a single quarter would add up or average each account's percentage, which gives you the wrong rate for that group. As a measure, it divides total discount by total revenue for exactly the accounts on your screen. That means you can filter by tier, region, or quarter during a meeting and see right away which accounts cross 20%, without waiting for me to rebuild the workbook, and everyone on your team sees the same number because it comes from one shared definition.

[Certificate (power-bi folder)](https://github.com/sdubois11/MIS-561-Portfolio/tree/main/power-bi) · [Power BI training story on Tableau Public](https://public.tableau.com/app/profile/sean.dubois/viz/SeanDuBoissDatacampCertificates/CertificateIntroductiontoPowerBI)

### DataCamp Data Visualization in Power BI (10/06/2026)

Sarah,

In my profitability dashboard, a sorted bar chart showed the three subcategories losing money: Tables, Bookcases, and Supplies. For Anita's monthly margin report, I would rebuild it in Power BI as a matrix of subcategories by month. In my Power BI training, I used rule-based conditional formatting to turn every product below average red, and that approach would make losses stand out in the table Anita already reads, so she can tell a one-month dip from a pattern. I would leave out the gauge I built against a 70% margin target, since a KPI visual shows the same target plus the trend. I calculated each account's discount rate as a fixed number, but in Power BI I would build it as a measure, so Marcus can filter by tier or quarter and still get the correct rate.

I would still use Excel for quick, one-time checks and Tableau for exploring data when I am still figuring out the story. Power BI is for monthly reports other people rely on, because one data model and shared measures keep everyone on the same numbers. My gap is that I have built reports in Power BI Desktop, but I have never published to the Power BI Service or maintained a report others depend on. To close it, I would publish the margin report, set up its monthly refresh, and support it for a full quarter with Anita as its first user.

[Certificate (power-bi folder)](https://github.com/sdubois11/MIS-561-Portfolio/tree/main/power-bi) · [Power BI training story on Tableau Public](https://public.tableau.com/app/profile/sean.dubois/viz/SeanDuBoissDatacampCertificates/CertificateIntroductiontoPowerBI)

### Advancing in Excel & Tableau – Pt. 3: Bear Down Bank Card Portfolio, Contactless Readiness

Customers' non-contactless Credit, Debit, and Prepaid Debit cards are expiring soon, and a count of them is needed to place an early replacement batch as soon as possible.

If I were to redo this assignment, I would start earlier and review it a few times to make sure I understand the information 100%.

[Tableau Public](https://public.tableau.com/app/profile/sean.dubois/viz/BearDownBank-CardPortfolio/ExploratoryDashboard)

### Advancing in Excel & Tableau – Pt. 4: Card Growth Analysis, Wildcat Rewards Offer

Which group of existing Bear Down Bank customers should receive the Wildcat Rewards pilot mailing, and how many of them qualify under Credit Risk's guardrails at the 670 FICO cutoff?

If I were to redo this assignment, I would create more measures in order to get more specific information about every generation and possibly target by generation as opposed to the amount of potential customers in each state.

[Tableau Public](https://public.tableau.com/views/CardGrowthAnalysisWildcatRewardsOffer_17929864815560/ExploratoryDashboard)

### Data Storytelling with Adobe Express (11/02/2026)

Work sample for Jordan Ellis, VP of Card Growth at Bear Down Bank: send the Wildcat Rewards pilot mailing to Gen X customers in Texas, where 24 customers already qualify.

[Work sample (PDF)](https://github.com/sdubois11/MIS-561-Portfolio/blob/main/adobe/dubois-data-storytelling.pdf) · [Adobe Express](https://new.express.adobe.com/id/urn:aaid:sc:VA6C2:efcf2ba0-75ba-4db6-bcea-79f7764cae90?accept=true&invite=true&promoid=Z2G1FQKR&mv=other)

Design choice: I charted eligible customers by generation instead of eligibility rate, because Jordan needs a group large enough to test, and on a rate chart the tallest bar was Silent, with only 6 customers. I removed the outlined boxes around all four numbers in the summary strip; with only the 24 boxed in navy, the eye goes straight from the recommendation to the matching Gen X bar.

Training completed: 11/02/2026

### Product Pitch with Generative AI in Adobe Express (11/7/2026)

Pitch to Jordan Ellis, VP of Card Growth at Bear Down Bank: approve a six-week first phase to mail the Wildcat Rewards pilot to Texas Gen X customers and measure the response.

[Pitch deck (PDF)](https://github.com/sdubois11/MIS-561-Portfolio/blob/main/adobe/dubois-product-pitch.pdf) · [Adobe Express](https://new.express.adobe.com/id/urn:aaid:sc:VA6C2:0feae789-29c8-5b46-8abb-618c667d66e3?accept=true&invite=true&promoid=Z2G1FQKR&mv=other)

Toughest objection: "Twenty-four customers can't prove anything, and there's no success measure yet." Slide 6 answers it: Phase 1 proposes the measure up front (the share of the 24 who apply within four weeks of mailing) and has the next wave of 44 qualified Texas customers ready, so the pilot is a first step, not the whole test.

AI use: Claude (Opus 5.5), Anthropic, 11/7/2026: feedback on slide layout and wording, and drafting slide titles and text. Claude (Haiku 5.5), Anthropic, 11/7/2026: objection test on the draft deck. Adobe Firefly 4 in Adobe Express, 11/7/2026: practice image during the guided build; not used in the deck.

Training completed: 11/7/2026
