# Awesome-Multi-Currency-Settlement-FX

# Top Multi-Currency Settlement & FX Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Cross-Border Payouts, Multi-Currency Ledgers, FX Conversion Engines & Treasury Settlement Rails*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Multi-Currency Settlement & Foreign Exchange (FX)**. These systems enable global businesses, marketplaces, and fintech platforms to accept, hold, convert, hedge, and settle funds across dozens of fiat and digital currencies—minimizing cross-border SWIFT fees, automating FX markups, and maintaining auditable multi-currency double-entry ledgers.

**Examples** include Stripe Multi-Currency Settlement, Airwallex, Wise Business, Currencycloud, Kantox, Adyen, Payoneer, Revolut Business, OFX, and Convera (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted multi-currency core banking engines, atomic Payment-vs-Payment (PvP) settlement kernels, central-bank FX rate aggregators, Interledger/ISO 20022 cross-border gateways, and multi-currency ledger cores — ideal for fintech architects, treasury engineers, and developers building transparent settlement infrastructure.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Stripe Multi-Currency Settlement](https://stripe.com)**  
  Global payments and treasury infrastructure enabling businesses to accept 135+ currencies and settle like-for-like into multi-currency bank accounts without forced FX conversion.

- **[Airwallex](https://airwallex.com)**  
  Global financial infrastructure platform offering multi-currency accounts, interbank FX rates, programmatic cross-border payouts, and global treasury management.

- **[Wise Business](https://wise.com)**  
  International business account and API platform delivering mid-market exchange rates, local account details in 40+ currencies, and low-cost global batch payouts.

- **[Currencycloud (Visa)](https://currencycloud.com)**  
  B2B embedded cross-border solutions API providing real-time wholesale FX conversion, virtual multi-currency IBANs, and global payment rails.

- **[Kantox (BNP Paribas)](https://kantox.com)**  
  Dynamic FX hedging and currency management automation software enabling corporate treasuries to automate micro-hedging and multi-currency cash flows.

- **[Adyen](https://adyen.com)**  
  Global acquiring and financial technology platform featuring multi-currency settlement, dynamic currency conversion (DCC), and unified global payouts.

- **[Payoneer](https://payoneer.com)**  
  Cross-border B2B payment and multi-currency receiving account platform built for international marketplaces, suppliers, and global exporters.

- **[Revolut Business](https://revolut.com)**  
  Multi-currency corporate banking and FX platform offering automated forward contracts, global wire transfers, and multi-currency spend management.

- **[OFX](https://ofx.com)**  
  International money transfer and corporate FX risk management provider supporting spot contracts, forwards, and multi-currency marketplace collections.

- **[Convera](https://convera.com)**  
  Global B2B cross-border payment and FX hedging platform settling commercial transactions across 140+ currencies and 200+ countries.

## Open-Source GitHub Projects

- **[Mojaloop](https://github.com)**  
  Linux Foundation open-source real-time clearing and settlement switch engineered for interoperable, multi-currency instant payment networks.

- **[Rafiki (Interledger)](https://github.com)**  
  Open-source Interledger Protocol (ILP) node and Open Payments server enabling seamless cross-currency packetized settlement between disparate wallets and banks.

- **[Apache Fineract](https://github.com)**  
  Enterprise open-source core banking platform featuring multi-currency accounts, configurable FX rate tables, loan/deposit ledgers, and multi-branch accounting.

- **[Mifos X](https://github.com)**  
  Open-source financial inclusion and core banking stack built on Apache Fineract with multi-currency teller operations, FX modules, and settlement workflows.

- **[Blnk](https://github.com)**  
  Open-source Go double-entry ledger core built for fintechs requiring multi-currency wallet balances, shadow ledgers, inflight escrow, and automated reconciliation.

- **[Formance Ledger](https://github.com)**  
  Programmable open-source financial ledger and Numscript engine designed for atomic multi-currency conversions, split settlements, and complex money movement.

- **[TigerBeetle](https://github.com)**  
  High-throughput distributed financial accounting database purpose-built for strict double-entry multi-currency clearing and deterministic settlement safety.

- **[Frankfurter](https://github.com/lineofflight/frankfurter)**  
  Open-source exchange rate API aggregating daily and historical FX rates from 130+ central banks and official sources with Docker self-hosting.

- **[fawazahmed0/exchange-api](https://github.com/fawazahmed0/exchange-api)**  
  Zero-rate-limit open-source currency exchange rate JSON API supporting 200+ fiat currencies, precious metals, and cryptocurrencies.

- **[Swap (florianv/swap)](https://github.com)**  
  Battle-tested PHP currency conversion library retrieving real-time and historical FX rates across 30+ providers with automatic fallback and caching.

- **[cross-border-pvp-kernel](https://github.com)**  
  Open-source atomic multi-currency Payment-vs-Payment (PvP) two-phase settlement engine and BIS Project Nexus ISO 20022 (`pacs.008`) gateway.

- **[sera-mcp](https://github.com)**  
  Open-source multi-currency settlement Model Context Protocol (MCP) server providing 32 tools over stablecoin FX rails for autonomous AI agents.

- **[ZIP-0](https://github.com)**  
  Open-source cross-border USDC settlement rails connecting EVM chains and Stellar via on-chain vaults and off-chain relayers without SWIFT hops.

- **[currencyinfo](https://github.com)**  
  Self-hosted TypeScript/MongoDB microservice aggregating fiat and crypto exchange rates from multiple market sources behind a unified REST API.

- **[ustreasury-exchange-rate](https://github.com/AllRates-Today/ustreasury-exchange-rate)**  
  Zero-dependency Node.js/TypeScript client and open endpoint serving official U.S. Department of the Treasury reporting exchange rates for compliance.

- **[fx-payments-accounting](https://github.com/apideck-samples/fx-payments-accounting)**  
  Open-source reference architecture for posting cross-border FX settlements, realized FX gains/losses, and multi-currency bank feeds into ERP ledgers.

- **[Multi-Currency-Payment-Processing-API (PayFlow)](https://github.com/puneetdixit200/Multi-Currency-Payment-Processing-API)**  
  Next.js, TypeScript, and PostgreSQL payment workflow sandbox modeling merchant transfers, FX conversions, settlements, and audit trails.

### Additional Strong Open-Source Options

- **[money.js](http://openexchangerates.github.io/money.js/)** for ultra-lightweight (~1 KB) dependency-free JavaScript client-side currency conversion.
- **[go-money / currency](https://github.com)** for type-safe Go multi-currency arithmetic, rounding, and precision formatting.
- **[MoneyPHP](https://github.com)** for Martin Fowler's Money pattern implementation in PHP preventing floating-point FX rounding bugs.
- **[Dinero.js](https://github.com)** for immutable TypeScript/JavaScript multi-currency monetary calculations, allocations, and FX conversions.
- **[Stellar Anchor Platform](https://github.com)** for self-hosted fiat-to-stablecoin cross-border remittance and settlement anchors.

**Frameworks for building custom systems**: Combine **Blnk / Formance Ledger** or **TigerBeetle** with **Frankfurter** (for central-bank FX rates), **Rafiki / Mojaloop** (for clearing rails), and **Dinero.js / MoneyPHP** for a deterministic, auditable multi-currency settlement engine.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Multi-currency settlement and FX platforms must comply with AML/KYC regulations, FinCEN/MSB or EMI licensing, SWIFT/ISO 20022 messaging standards, and local central bank capital controls.
- Self-hosted open-source settlement engines require strict decimal precision handling (avoiding IEEE 754 floats), idempotency keys, and cryptographic audit trails.

---

**Made for fintech architects, treasury engineers, cross-border payment builders, and open-source developers.**  
Let's make multi-currency settlement and foreign exchange infrastructure more open, transparent, and interoperable.
