# CostUnfold
**The cheapest quote isn't always the cheapest**

I built a private beta that compares supplier quotes by what the buyer would actually pay. A quote can look cheapest until transport, installation, or another separately charged item is added.

![CostUnfold's real private beta with fictional quotes](../media/costunfold-comparison.jpg)

![Illustrated CostUnfold demo walkthrough](../media/costunfold-walkthrough.png)

## Worked demo (fictional quotes)
| Supplier | Upfront quote | Additional costs | Comparable total |
| --- | ---: | ---: | ---: |
| **Orchid** | ৳80,000 | ৳2,000 | **৳82,000** |
| Vista | ৳85,000 | Included | ৳85,000 |
| Delta | ৳75,000 | ৳12,000 | ৳87,000 |

Delta is cheapest on the quote, but Orchid is **৳5,000 less** after extra charges. If Orchid's transport rises to ৳7,000, Vista becomes cheapest. If a charge is unknown, the app does not assume zero or declare a winner.

The beta supports manual entry, editable matches across suppliers, Bangla numerals, and CSV/printable output. Six unit tests and Chromium checks passed, including a narrow mobile layout and export flows. Automated import and quote extraction are not part of this beta.

[Back to the portfolio](../README.md)
