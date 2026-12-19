# Awesome Multi-Currency Settlement & FX 🌍💱

![Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/Category-Fintech-0ea5e9?style=flat-square" alt="Category"/>
  <img src="https://img.shields.io/badge/Focus-Multi--Currency%20%26%20FX-8b5cf6?style=flat-square" alt="Focus"/>
  <img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Multi-Currency-Settlement-FX?style=flat-square&color=f472b6" alt="Stars"/>
  <img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Multi-Currency-Settlement-FX?style=flat-square&color=34d399" alt="Last Commit"/>
  <img src="https://img.shields.io/badge/License-MIT-64748b?style=flat-square" alt="License"/>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square" /></a>
</p>

---

## 📊 Sector Overview & Market Dynamics

The **global cross-border payments & FX settlement market** is estimated at **$150–200B+ TAM** (2024), growing at ~12–15% CAGR driven by e-commerce globalization, marketplace proliferation, and corporate treasury digitization. The sector is **moderately concentrated** at the top (Stripe, Adyen, Wise, Airwallex capture ~40%+ of volume) but **highly fragmented** in the mid-market and long-tail, with 100+ niche providers, regional specialists, and emerging open-source infrastructure creating competitive pressure on pricing and transparency. Winner-take-most dynamics exist in enterprise acquiring and network effects (local rails, licenses), while self-hosted settlement infrastructure (ledgers, FX engines, PvP kernels) remains a greenfield for differentiation.

---

## 🏢 SaaS / Hosted Platforms

| # | Platform | Starting Price (USD) | Free Tier / Trial | Valuation / Revenue (2023–24) | Key Capabilities |
|---|----------|---------------------|-------------------|-------------------------------|------------------|
| 1 | **[Stripe](https://stripe.com)** | 2.9% + $0.30/card + 0.8% FX (domestic); 1.5% + $0.30 + 0.8% FX (international) | **Free tier**: No monthly fee, pay-as-you-go; **30-day trial** for Stripe Treasury/Issuing | **$65B valuation** (2024); **$14B+ revenue** (2023) | 135+ currencies, like-for-like settlement, multi-currency accounts, Treasury, Issuing, Radar |
| 2 | **[Adyen](https://adyen.com)** | Interchange++ (€0.11 + scheme fees) + 0.6% FX markup; custom enterprise rates | **No free tier**; **Proof-of-concept** pilot (typically 30–60 days, volume-capped) | **€45B+ market cap** (2024); **€1.3B+ net revenue** (2023) | 150+ currencies, DCC, unified commerce, local acquiring in 50+ markets, revenue acceleration |
| 3 | **[Wise Business](https://wise.com/business)** | 0.35–1.5% FX fee (mid-market rate); $4.14/mo for account details (first free) | **Free tier**: Hold 40+ currencies free, local details in 10 currencies (first free), batch payouts | **£8B+ valuation** (2024); **£1.1B+ revenue** (FY24) | Mid-market FX, 40+ currency balances, local rails (SEPA, Faster Payments, ACH, SWIFT), API |
| 4 | **[Airwallex](https://airwallex.com)** | 0.5–1% above interbank FX; $0 domestic; $15–$29/mo per additional currency account | **Free tier**: Global account free, 0.6% FX, 23+ currencies; **30-day trial** on Scale plan ($149/mo) | **$5.5B valuation** (2024); **$500M+ ARR** (2023) | 150+ currencies, 120+ local rails, virtual IBANs, embedded finance, card issuing, expense mgmt |
| 5 | **[Currencycloud (Visa)](https://currencycloud.com)** | Custom/volume-based; ~0.4–0.8% FX + $0.50–$1.50 per payment; $500/mo platform fee (waived at volume) | **Free tier**: Sandbox unlimited; **30-day production trial** (up to 100 payments, 10 currencies) | **Acquired by Visa $970M** (2021); **~$100M+ ARR** est. | 35+ currencies, virtual IBANs, real-time FX, payment tracking, compliance automation |
| 6 | **[Revolut Business](https://revolut.com/business)** | **Free plan**: 5 local transfers/mo, 0.4% FX (£1k/mo free); **Grow £25/mo**: 100 transfers, 0.3% FX; **Scale £100/mo**: 1000 transfers, 0.2% FX | **Free forever plan**: 5 local transfers, £1k/mo FX free, 28 currencies, virtual/physical cards | **$45B valuation** (2024); **$2.2B+ revenue** (2023) | 28+ currencies, interbank FX, corporate cards, expense mgmt, API, payroll, accounting integrations |
| 7 | **[Payoneer](https://payoneer.com)** | Receiving: 1% (marketplaces); Withdrawal: 2% above mid-market; $29.95/yr card fee | **Free tier**: Receiving accounts free (USD, EUR, GBP, etc.), no monthly fee; **No trial**—freemium model | **$1.5B+ market cap** (2024); **$600M+ revenue** (2023) | 70+ currencies, marketplace integrations, mass payouts, working capital, VAT/compliance |
| 8 | **[Kantox (BNP Paribas)](https://kantox.com)** | Custom enterprise; typically $2k–$5k/mo platform + 0.2–0.5% FX volume discounts | **No free tier**; **Pilot program** (60–90 days, 5–10 currency pairs, capped volume) | **Acquired by BNP Paribas** (2022); **~€50M+ ARR** est. | Dynamic hedging, micro-hedging, multi-currency cash flow automation, forward contracts, API |
| 9 | **[OFX](https://ofx.com)** | No transfer fee; 0.4–1.5% FX margin (volume-tiered); $0 for >$10k | **No free tier**; **First transfer fee-free** (promotional); no ongoing free plan | **Private (owned by Macquarie)**; **~$200M+ revenue** est. | 50+ currencies, forwards, options, market orders, dedicated dealer, marketplace collections |
| 10 | **[Convera](https://convera.com)** | Custom/enterprise; ~0.5–1.2% FX + SWIFT fees; platform fees by volume | **No free tier**; **Consultative pilot** (30–60 days, tailored scope) | **Private (Western Union spinout)**; **~$1B+ revenue** est. | 140+ currencies, 200+ countries, hedging, mass payouts, education/healthcare verticals |

> **Notes**: Prices are indicative starting rates for standard commercial plans (2024). Enterprise/volume pricing varies significantly. "Free tier" = ongoing freemium; "Trial" = time-boxed. Valuations/revenues from public filings, press, or reliable estimates.

---

## 🔓 Open-Source GitHub Projects

| GitHub_Stars | Project | Description | Language | License |
|-------|---------|-------------|----------|---------|
| [![TigerBeetle Stars](https://img.shields.io/github/stars/tigerbeetle/tigerbeetle?style=social&label=Stars&color=white)](https://github.com/tigerbeetle/tigerbeetle/stargazers) | **[TigerBeetle](https://github.com/tigerbeetle/tigerbeetle)** | High-throughput distributed financial accounting database for strict double-entry multi-currency clearing & deterministic settlement safety | Zig | Apache-2.0 |
| [![Frankfurter Stars](https://img.shields.io/github/stars/lineofflight/frankfurter?style=social&label=Stars&color=white)](https://github.com/lineofflight/frankfurter/stargazers) | **[Frankfurter](https://github.com/lineofflight/frankfurter)** | Open-source exchange rate API aggregating daily/historical FX from 130+ central banks with Docker self-hosting | TypeScript | MIT |
| [![fawazahmed0/exchange-api Stars](https://img.shields.io/github/stars/fawazahmed0/exchange-api?style=social&label=Stars&color=white)](https://github.com/fawazahmed0/exchange-api/stargazers) | **[fawazahmed0/exchange-api](https://github.com/fawazahmed0/exchange-api)** | Zero-rate-limit currency exchange rate JSON API supporting 200+ fiat, metals, crypto | JavaScript | MIT |
| [![Apache Fineract Stars](https://img.shields.io/github/stars/apache/fineract?style=social&label=Stars&color=white)](https://github.com/apache/fineract/stargazers) | **[Apache Fineract](https://github.com/apache/fineract)** | Enterprise core banking platform with multi-currency accounts, configurable FX rate tables, loan/deposit ledgers | Java | Apache-2.0 |
| [![Formance Ledger Stars](https://img.shields.io/github/stars/formancehq/ledger?style=social&label=Stars&color=white)](https://github.com/formancehq/ledger/stargazers) | **[Formance Ledger](https://github.com/formancehq/ledger)** | Programmable financial ledger & Numscript engine for atomic multi-currency conversions, split settlements | TypeScript | Apache-2.0 |
| [![Blnk Stars](https://img.shields.io/github/stars/blnkfinance/blnk?style=social&label=Stars&color=white)](https://github.com/blnkfinance/blnk/stargazers) | **[Blnk](https://github.com/blnkfinance/blnk)** | Go double-entry ledger core for multi-currency wallets, shadow ledgers, inflight escrow, automated reconciliation | Go | Apache-2.0 |
| [![Rafiki (Interledger) Stars](https://img.shields.io/github/stars/interledger/rafiki?style=social&label=Stars&color=white)](https://github.com/interledger/rafiki/stargazers) | **[Rafiki](https://github.com/interledger/rafiki)** | Open-source Interledger Protocol (ILP) node & Open Payments server for cross-currency packetized settlement | Rust | Apache-2.0 |
| [![Swap Stars](https://img.shields.io/github/stars/florianv/swap?style=social&label=Stars&color=white)](https://github.com/florianv/swap/stargazers) | **[Swap](https://github.com/florianv/swap)** | PHP currency conversion library with 30+ providers, automatic fallback, caching | PHP | MIT |
| [![Mojaloop Stars](https://img.shields.io/github/stars/mojaloop/mojaloop?style=social&label=Stars&color=white)](https://github.com/mojaloop/mojaloop/stargazers) | **[Mojaloop](https://github.com/mojaloop/mojaloop)** | Linux Foundation real-time clearing & settlement switch for interoperable multi-currency instant payment networks | Java/Go | Apache-2.0 |
| [![fx-payments-accounting Stars](https://img.shields.io/github/stars/apideck-samples/fx-payments-accounting?style=social&label=Stars&color=white)](https://github.com/apideck-samples/fx-payments-accounting/stargazers) | **[fx-payments-accounting](https://github.com/apideck-samples/fx-payments-accounting)** | Reference architecture for posting cross-border FX settlements, realized gains/losses, multi-currency bank feeds | TypeScript | MIT |
| [![Mifos X Stars](https://img.shields.io/github/stars/openMF/mifos-x?style=social&label=Stars&color=white)](https://github.com/openMF/mifos-x/stargazers) | **[Mifos X](https://github.com/openMF/mifos-x)** | Financial inclusion core banking stack on Fineract with multi-currency teller ops, FX modules, settlement workflows | Java | Apache-2.0 |
| [![Multi-Currency-Payment-Processing-API Stars](https://img.shields.io/github/stars/puneetdixit200/Multi-Currency-Payment-Processing-API?style=social&label=Stars&color=white)](https://github.com/puneetdixit200/Multi-Currency-Payment-Processing-API/stargazers) | **[Multi-Currency-Payment-Processing-API](https://github.com/puneetdixit200/Multi-Currency-Payment-Processing-API)** | Next.js/TypeScript/PostgreSQL payment workflow sandbox: merchant transfers, FX conversions, settlements, audit trails | TypeScript | MIT |
| [![ustreasury-exchange-rate Stars](https://img.shields.io/github/stars/AllRates-Today/ustreasury-exchange-rate?style=social&label=Stars&color=white)](https://github.com/AllRates-Today/ustreasury-exchange-rate/stargazers) | **[ustreasury-exchange-rate](https://github.com/AllRates-Today/ustreasury-exchange-rate)** | Zero-dependency Node.js/TypeScript client for official U.S. Treasury reporting exchange rates | TypeScript | MIT |

### 🧩 Additional Strong Open-Source Libraries

| GitHub_Stars | Library | Description | Language |
|-------|---------|-------------|----------|
| [![Dinero.js Stars](https://img.shields.io/github/stars/dinerojs/dinero.js?style=social&label=Stars&color=white)](https://github.com/dinerojs/dinero.js/stargazers) | **[Dinero.js](https://github.com/dinerojs/dinero.js)** | Immutable TypeScript/JS multi-currency monetary calculations, allocations, FX conversions | TypeScript |
| [![MoneyPHP Stars](https://img.shields.io/github/stars/moneyphp/money?style=social&label=Stars&color=white)](https://github.com/moneyphp/money/stargazers) | **[MoneyPHP](https://github.com/moneyphp/money)** | Martin Fowler's Money pattern in PHP preventing floating-point FX rounding bugs | PHP |
| [![go-money Stars](https://img.shields.io/github/stars/Rhymond/go-money?style=social&label=Stars&color=white)](https://github.com/Rhymond/go-money/stargazers) | **[go-money](https://github.com/Rhymond/go-money)** | Type-safe Go multi-currency arithmetic, rounding, precision formatting | Go |
| [![money.js Stars](https://img.shields.io/github/stars/openexchangerates/money.js?style=social&label=Stars&color=white)](https://github.com/openexchangerates/money.js/stargazers) | **[money.js](https://github.com/openexchangerates/money.js)** | Ultra-lightweight (~1KB) dependency-free JS client-side currency conversion | JavaScript |
| [![Stellar Anchor Platform Stars](https://img.shields.io/github/stars/stellar/anchor-platform?style=social&label=Stars&color=white)](https://github.com/stellar/anchor-platform/stargazers) | **[Stellar Anchor Platform](https://github.com/stellar/anchor-platform)** | Self-hosted fiat-to-stablecoin cross-border remittance & settlement anchors | TypeScript |

> **Frameworks for building custom systems**: Combine **Blnk / Formance Ledger** or **TigerBeetle** with **Frankfurter** (central-bank FX rates), **Rafiki / Mojaloop** (clearing rails), and **Dinero.js / MoneyPHP** for a deterministic, auditable multi-currency settlement engine.

---

## 🤝 How to Contribute

1. **Fork** the repo
2. **Add/edit** entries in `README.md` (follow existing format)
3. **Include**: name, link, 1–2 sentence description, category (SaaS / open-source), pricing/free tier (for SaaS), GitHub_Stars (for OSS)
4. **Submit PR** with a short explanation

⭐ **Star the repo** if you find it useful!

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement
- Multi-currency settlement and FX platforms must comply with AML/KYC regulations, FinCEN/MSB or EMI licensing, SWIFT/ISO 20022 messaging standards, and local central bank capital controls
- Self-hosted open-source settlement engines require strict decimal precision handling (avoiding IEEE 754 floats), idempotency keys, and cryptographic audit trails

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Multi-Currency-Settlement-FX&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Multi-Currency-Settlement-FX&type=date&legend=top-left)

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Multi-Currency-Settlement-FX&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Multi-Currency-Settlement-FX&type=date&legend=top-left)

---

## 🙏 Support

If you find this curated list valuable for your fintech, treasury, or cross-border payment projects, please consider supporting it:

- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to create your own customized version
- 📢 **Share** it with your team, colleagues, or on social media
- ☕ **Buy me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007) — every contribution helps maintain and expand this resource

Your support keeps this list updated, accurate, and useful for the community. Thank you! 💙

---

<p align="center">
  <strong>Made for fintech architects, treasury engineers, cross-border payment builders, and open-source developers.</strong><br>
  Let's make multi-currency settlement and foreign exchange infrastructure more open, transparent, and interoperable. 🚀
</p>
