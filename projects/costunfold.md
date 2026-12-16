# CostUnfold

**The cheapest quote isn't always the cheapest.**

A Dhaka university club has ৳90,000 for a summit stage with lighting. Delta Stage quotes ৳75,000. What will the club actually pay? I built CostUnfold to help buyers answer that question before committing to a supplier.

[View the four-page case study](../media/costunfold/CostUnfold-Case-Study.pdf) · [Download the interactive demo](https://github.com/mdmaienuddin-stack/mdmaienuddin-stack/raw/refs/heads/main/media/costunfold/CostUnfold-Demo.html) · [Download all nine screenshots, demo and PDF](https://github.com/mdmaienuddin-stack/mdmaienuddin-stack/raw/refs/heads/main/media/costunfold/CostUnfold-Showcase.zip)

The demo is a self-contained HTML file. Save it on a computer, open it in a browser and try **Delta with extras included**. On a phone, the worked example and screenshots below are available directly on this page.

![CostUnfold's three fictional stage quotes](../media/costunfold/light1440.png)

## How the ranking changes

All vendors, quotes and outcomes in this example are fictional. Each vendor offers the same scope.

| Supplier | Upfront quote | Additional costs | Payable |
| --- | ---: | ---: | ---: |
| **Orchid Events** | ৳80,000 | ৳2,000 | **৳82,000** |
| Vista Live | ৳85,000 | Included | ৳85,000 |
| Delta Stage | ৳75,000 | ৳12,000 | ৳87,000 |

Delta charges ৳5,000 for transport, ৳4,000 for installation and ৳3,000 in other fees. Orchid would cost **৳5,000 less than Delta** and leave ৳8,000 in the budget. The club should still confirm delivery and warranty terms.

![The app compares the base price, fees and payable totals side by side](../media/costunfold/result1440.png)

## What would change the decision?

- If Delta includes all extras at its original price, it leads Orchid by ৳7,000.
- If Orchid adds ৳7,000 for transport, Vista takes the lead.
- If transport is unknown, the app flags the gap and withholds the ranking until the buyer resolves it.

## What I built and tested

The local edition supports manual quotes, Excel and CSV imports, Word documents, PDFs and on-device English and Bangla OCR. Buyers check extracted amounts and item matches before ranking. They can test a budget, split an order across suppliers, reconcile an invoice and export reports. The optional local team edition adds roles, approvals and revision history.

I tested the cost calculations, access controls, document imports, offline workflow and report downloads with synthetic fixtures. The release passed 15 automated domain and service tests and 21 Chromium browser tests. The figures above illustrate a purchasing decision and do not represent actual customer savings.

[Mobile screenshot](../media/costunfold/dark390.png) · [Illustrated walkthrough](../media/costunfold-walkthrough.png) · [Earlier comparison](../media/costunfold-comparison.jpg) · [Back to the portfolio](../README.md)

<sub>Made by MD Maien Uddin · BRAC University</sub>
