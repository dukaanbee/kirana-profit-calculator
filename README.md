# Kirana profit calculator

One page with three sums: margin on an item, the price for a margin you want, and the daily sales that cover your monthly costs.

Download the repository and open `index.html`. It works offline and saves nothing.

## The formulas

| You want | Formula | Example |
|---|---|---|
| Margin | (price − cost) ÷ price × 100 | Buy at ₹85, sell at ₹100: 15% |
| Markup | (price − cost) ÷ cost × 100 | Buy at ₹85, sell at ₹100: 17.6% |
| Price for a margin | cost ÷ (1 − margin ÷ 100) | ₹85 at 12% margin: ₹96.59 |
| Daily sales to cover costs | monthly costs ÷ margin ÷ days open | ₹24,000 at 12% over 26 days: ₹7,693 |

## Margin and markup are not the same

Adding 10% to the cost does not give a 10% margin. An item bought at ₹100 and sold at ₹110 has a margin of 9.1%. Suppliers often quote markup, so ask which one they mean.

Packed goods cannot be sold above the MRP on the pack. If the calculator asks for more than the MRP, look for a better purchase price.

More on finding your real monthly profit: [kirana profit margin](https://blog.dukaanbee.com/kirana-profit-margin).

## Licence

[MIT](LICENSE). Made by [DukaanBee](https://www.dukaanbee.com).
