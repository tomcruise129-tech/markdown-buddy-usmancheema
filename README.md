# Simple Sales Data Analysis

## 1. Project Overview

This is a small beginner R project about shop sales. It uses made-up (synthetic) sales data. The aim is to show how R can read a few sales records and find the total sales amount.

All example prices are in Canadian dollars (CAD).

## 2. Project Files

- `README.md` explains the project.
- `Project_Documentation.Rmd` explains the R script and includes a small code example.
- `Reflection.md` contains a short reflection about using AI for this project.

## 3. Software Needed

- R
- RStudio (or Posit Cloud)

No extra R packages are needed for this example.

## 4. Example Data

The example uses made-up sales for three products. It does not contain real customer information.

## 5. Example Code

```r
sales <- data.frame(
  product = c("Tea", "Coffee", "Sandwich"),
  quantity = c(3, 4, 2),
  price_cad = c(2, 3, 4)
)

sales$total_cad <- sales$quantity * sales$price_cad
print(sales)
sum(sales$total_cad)
```

The code makes a small table, works out the total for each product, and adds the amounts together. The prices and totals are in Canadian dollars (CAD).

## 6. How to Run the Example

1. Open RStudio.
2. Open a new R script.
3. Copy the example code into the script.
4. Run the code.

## 7. Expected Output

- Tea: CAD $6
- Coffee: CAD $12
- Sandwich: CAD $8

The total sales amount is CAD $26.

## 8. License

This is a practice project for learning. It is not intended for commercial use.

## 9. AI Assistance Disclosure

I used ChatGPT (GPT-6) on 7 December 2026 to help plan the project and prepare a first draft of this README and the R Markdown documentation. Prompts used included:

- "Explain this BDA400 Assignment 1 in easy language and tell me what files are required."
- "Suggest a very simple beginner R project using synthetic data."
- "Help prepare a basic README and an R Markdown file that documents one simple R script."
- "Make the writing simple and explain what I need to do after downloading the files."

The final project uses made-up sales data and a short R example.

GitHub Repository:
https://github.com/tomcruise129-tech/markdown-buddy-usmancheema
