# PriceTrack

Simple RPA project made with Microsoft Power Automate Desktop to check the price of a product on Amazon (Echo Dot 5th Gen) and show an alert if it drops below a target price.

## Tools

- Microsoft Power Automate Desktop
- Microsoft Edge

## How it works

1. Sets a target price in a variable (`PrecoLimite`) at the start of the flow so it is easy to change later.
2. Opens Microsoft Edge on the product page and extracts the listed price into `DataFromWebPage`.
3. Pulls the value from the first cell (`DataFromWebPage[0][0]`) and converts it from text to a number (`PrecoAtual`).
4. Compares `PrecoAtual < PrecoLimite`, displays a message box with the result, and closes the browser when done.

## Issue I ran into while building it

When I first tried to compare `DataFromWebPage` directly inside an `If` condition, Power Automate threw an error because the web extraction action returns a Data Table (even for a single value), not a number.

To fix it, I read the specific cell using `%DataFromWebPage[0][0]%` and passed it through the **Convert text to number** action before running the comparison.

## Flow overview

![PriceTrack flow](./flow-overview.png)

## Test results

**Price below target:**

![Alert below target](./alert-below-limit.png)

**Price above target:**

![Alert above target](./alert-above-limit.png)

## How to run it

1. Open Microsoft Power Automate Desktop and create a new flow.
2. Copy the contents of [`pricetrack-flow.txt`](./pricetrack-flow.txt).
3. Paste (`Ctrl + V`) inside the flow editor.
4. Change `PrecoLimite` if needed and run the flow.
