# Simple API Pricing Calculator

中文说明：[`README.zh-CN.md`](README.zh-CN.md)

A small open-source calculator for estimating the price of a paid API from usage cost, payment fees, refunds, free-tier subsidy, and target margin.

I built this because pricing an API is easy to hand-wave and surprisingly easy to get wrong. A plan that looks fine at average usage can lose money when a few customers hit the included quota, send longer AI outputs, retry aggressively, or use a free tier more than expected.

This repo keeps the math intentionally plain. No billing vendor lock-in, no account system, no database, and no hidden magic.

## What it calculates

The basic pricing model is:

```text
required_revenue = cost_to_fund / (1 - target_margin - payment_fee_rate - refund_rate - bad_debt_rate)
```

Where `cost_to_fund` can include:

- request delivery cost;
- token or usage cost;
- fixed monthly infrastructure;
- retry or traffic-spike buffer;
- support and observability allocation;
- free-tier subsidy.

The calculator is useful for quick questions like:

- How much should I charge for API access?
- What overage price keeps heavy users profitable?
- How much does a free tier cost the paid plan?
- What margin do I actually have after fees and refunds?
- How many paid users are needed to break even?

## Example

Suppose an API costs $3,774 per month to serve after variable usage, fixed costs, free-tier usage, and a 20% operating buffer.

You want:

- 55% target margin;
- 4% payment fees;
- 3% refunds and bad debt.

```text
required_revenue = 3774 / (1 - 0.55 - 0.04 - 0.03)
required_revenue = 3774 / 0.38
required_revenue = 9931.58
```

If you expect 400 paid customers:

```text
average_revenue_per_customer = 9931.58 / 400
average_revenue_per_customer = 24.83
```

That does not mean the plan must be exactly `$24.83`. It means the pricing page should produce roughly that revenue per average paying customer before you add growth cushion, enterprise discounts, or annual commitments.

## Minimal JavaScript version

```js
export function calculateApiPrice({
  deliveryCost,
  fixedMonthlyCost = 0,
  freeTierSubsidy = 0,
  bufferRate = 0.2,
  targetMargin = 0.55,
  paymentFeeRate = 0.04,
  refundRate = 0.03,
  badDebtRate = 0,
  expectedPaidCustomers = 1,
}) {
  const baseCost = deliveryCost + fixedMonthlyCost + freeTierSubsidy;
  const costToFund = baseCost * (1 + bufferRate);
  const revenueShareAvailable =
    1 - targetMargin - paymentFeeRate - refundRate - badDebtRate;

  if (revenueShareAvailable <= 0) {
    throw new Error("Margin, fees, refunds, and bad debt leave no revenue to cover cost.");
  }

  const requiredMonthlyRevenue = costToFund / revenueShareAvailable;

  return {
    costToFund,
    requiredMonthlyRevenue,
    averageRevenuePerCustomer:
      requiredMonthlyRevenue / Math.max(1, expectedPaidCustomers),
  };
}
```

## Why this is not a full billing system

This project is deliberately small. It does not create invoices, meter production traffic, store API keys, or connect to Stripe. It is meant to help founders and API developers reason about pricing before they ship a plan.

For a more complete set of browser calculators, I keep a free toolkit here:

- API pricing calculator: https://www.payapikey.com/tools/api-profit-calculator
- API cost estimate calculator: https://www.payapikey.com/tools/api-cost-calculator
- Usage-based API billing calculator: https://www.payapikey.com/tools/api-usage-estimator

There is also a longer write-up on the model:

https://www.payapikey.com/blog/how-to-price-an-api

## Suggested pricing checklist

Before publishing a paid API plan, write down:

- the billable unit customers will understand;
- the real cost driver behind that unit;
- expected monthly usage by customer segment;
- included quota and overage price;
- free-tier cost and abuse controls;
- payment fees, refund rate, and bad debt assumption;
- target gross margin;
- the usage level where the plan stops being profitable.

If you cannot explain the price with a short example invoice, the pricing model is probably too complex.

## License

MIT
