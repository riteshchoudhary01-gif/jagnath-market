# Jagannath Kirana Stock Tool

A small tool for Khetaram, owner of Jagannath Kirana in Ghatkopar, Mumbai. I visited the shop on 28 December 2026 and collected one day of stock data for 20 products.

He orders milk and other daily items by guess. On some days extra milk spoils, and on some days stock finishes early. This tool shows how much was sold, how much stock is left, and how much to order tomorrow.

## How to run

npm install

npm run dev

Then open the link shown in the terminal in your browser. Click Import CSV and select data.csv.

## Real output

With the data collected at the shop, the tool showed:

- Total products: 20
- Opening stock value: Rs 37,300
- Today's sales value: Rs 21,202
- Remaining stock value: Rs 13,854
- Low stock products: 10
- Products requiring reorder: 17
- Tomorrow's purchase plan total: Rs 28,550

For example, only 3 litres of milk were left, so the tool suggested ordering 107 litres for tomorrow.

## What it gets wrong

The tool uses only one day of sales. If tomorrow is a Sunday, a festival day, or a rainy day, sales can be very different. It also cannot know if the supplier will give less stock or if prices change. So the order quantity is only a suggestion, not a final decision.

## Screen recording
https://drive.google.com/file/d/1_dbm4MTxp4MVN3gcITT5ZglkcLwt8ZtX/view?usp=sharing
