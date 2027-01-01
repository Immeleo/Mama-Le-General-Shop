# Mama Le General Shop — Python Data Analysis Practice



A hands-on Python project analyzing one week of sales, inventory, and customer transaction data for ***Mama Le General Shop***, a retail shop located in Kayole, Nairobi. 



This notebook covers core Python fundamentals using plain Python data structures—without external libraries like Pandas.



## Project Overview

The project walks through seven structured sections (Parts A–G):

***Part A — Variables, Strings & Numbers:*** String formatting with f-strings, string methods, change calculations, and VAT computations.



***Part B — Lists & Tuples:*** Extracting dictionary keys, list indexing, aggregating transaction quantities, tuple slicing, and immutability.



***Part C — Dictionaries & Sets:*** Querying and updating nested product dictionaries, safe lookups with `.get()`, and using set operations (intersections and differences) to analyze customer shopping patterns.



***Part D — Loops & Conditionals:*** Iterating through sales records, flagging low-stock items, counting payment methods (Cash vs. M-Pesa), categorizing price tiers, and using `break` statements.


***Part E — Comprehensions:*** Writing list, dictionary, and set comprehensions with conditional logic to calculate profits, apply category-specific discounts, and identify unsold inventory.



***Part F — Functions:*** Building modular, reusable helper functions (`sale\_amount`, `add\_vat`, `total\_for\_day`, `customer\_spend`, `is\_low\_stock`, and `record\_sale`).



***Part G — Mini Project (Weekly Report):*** Combining helper functions and comprehensions to generate a formatted weekly business summary.



## Sample Output (Weekly Report)

Running the final section generates a clean summary of shop performance:



```

========================================

WEEKLY REPORT - Mama Le General Shop

======================================== 

Mon: KES 685

Tue: KES 1,285

Wed: KES 1,670

Thu: KES 460

Fri: KES 1,740

Sat: KES 1,750

----------------------------------------

Week total:    KES 7,590

Week profit:   KES 1,210

Best day:      Sat(KES 1,750)

Units sold:    47 units

Top product:   Milk 500ml (13 units)

Top customer:  Wanjiru (KES 2,175)

Restock: Eggs (tray),Soap Bar,Tea Leaves 250g

```



## How to Run

1. Clone this repository or download the `.ipynb` notebook file.

2. Open it in ***Jupyter Notebook***, ***JupyterLab***, ***VS Code***, or ***Google Colab***.

3. Run the cells sequentially starting from the top (`The data` cell) so that dictionary updates (such as price adjustments and stock deductions) execute in the intended order.



## Requirements

***Python 3.x*** (uses built-in Python data types only; no third-party packages required).

## Article about this Project
This is a link to my article explaining how i worked around to get the project done. <https://dev.to/leonardmwilu139/turning-raw-sales-into-insights-building-a-weekly-report-for-mama-le-general-shop-in-plain-python-k8>

