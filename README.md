# From harvest to payment

<a href="https://github.com/stevenmar81/Orbit-Farm-Landing-Page"><img align="right" width="92" alt="Orbit Farm coconut logo" src="https://raw.githubusercontent.com/stevenmar81/Orbit-Farm-Landing-Page/main/assets/images/logo/orbit-farm-icon.png"></a>

One order of coconuts can leave the farm in two loads and be paid for in three instalments. When I open the records, I want two answers. **What’s left to deliver? What’s left to collect?**

I’m Steven Mar. I use what I learn managing a coconut farm in Malaysia to design websites and build software for small businesses.

## Selected work

### [Orbit Farm](https://github.com/stevenmar81/Orbit-Farm-Landing-Page) · Farm website

I built an English and Chinese website so buyers can see how we harvest, sort, and load coconuts before they make an enquiry. The site uses HTML, CSS, and JavaScript.

### [Bigcapital · Pull request #2120](https://github.com/bigcapitalhq/bigcapital/pull/2120) · Open-source contribution

A payment of 40 could reduce outstanding invoices by 60. I proposed a TypeScript fix that checks the total across all payment lines for both customer receipts and supplier payments.

[Read the original issue](https://github.com/bigcapitalhq/bigcapital/issues/1900) · [See the code and regression tests](https://github.com/bigcapitalhq/bigcapital/pull/2120/files)

## How I test

I start with a small example I can check by hand. Then I try a partial payment, a repeated submission, or an edit to an earlier entry. I use synthetic records and compare the final balances with my own calculation.
