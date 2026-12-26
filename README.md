# Which visitors of an online shop buy something?

**About:** I am Mehrdad, a computer science student in Łódź. This is part of my data analytics portfolio.

## 1. My question
Which visitors are more likely to buy: new or returning?

- In which months do people buy most often?
- Is the difference between new and returning visitors real?

## 2. Data and source
12,330 visits to an online shop, one row per visit. Source: Online Shoppers Purchasing Intention, [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset) (CC BY 4.0).

## 3. Tools
Python, pandas, SciPy, Matplotlib

## 4. What I did
- Removed 125 duplicate rows.
- Calculated the probability of buying inside each group.
- Tested the difference with a chi-square test.
- Compared the months.

## 5. What I found
**Visitors:** a new visitor buys in 24.9% of visits and a returning visitor in 14.1%. But most purchases (1,470 of 1,892) still come from returning visitors, because there are many more of them.

![Visitors](images/visitors.png)

**Months:** November is the best month, with 25.5%.

![Months](images/months.png)

## 6. What was tricky in this project
- Probability and number of purchases tell different stories. New visitors buy more often, but returning visitors buy more in total.
- A third visitor type, "Other", has only 81 visits. It is too small to compare, so it is left out of the test.

## 7. Limits
- One shop, one year, and January and April are missing.
- One person can visit many times before buying. This makes returning visitors look worse than they are.

## 8. How to run it
```
pip install -r requirements.txt
jupyter notebook who_buys_online.ipynb
```
Then choose Run All. It also works in Google Colab.

Credit: project idea from [DataCamp](https://www.datacamp.com/blog/data-analytics-projects-all-levels).
