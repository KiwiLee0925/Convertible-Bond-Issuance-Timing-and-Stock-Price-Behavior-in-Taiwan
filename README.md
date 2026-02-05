# Convertible-Bond-Issuance-Timing-and-Stock-Price-Behavior-in-Taiwan

This project studies the relationship between **convertible bond (CB) issuance events** and **underlying stock price movements** in the Taiwanese equity market. By compiling multiple CB cases across different firms and years, the project aims to empirically examine whether systematic price patterns exist around key issuance-related dates.

## Motivation

Convertible bonds are hybrid securities combining characteristics of both debt and equity.  
In practice, market participants often suspect that CB issuance timing may be associated with short-term stock price pressure, information asymmetry, or strategic corporate behavior.

This project is motivated by the following questions:
- Do stock prices exhibit consistent trends before CB pricing or listing dates?
- Are there observable differences across issuance types (domestic vs. overseas, first-time vs. repeated issuance)?
- Can issuance-related timelines provide useful signals for event-driven analysis?

## Data Description

The dataset consists of **Taiwan-listed companies** that issued convertible bonds between **2009 and 2025**, including:

- Company name and ticker
- Convertible bond issuance type  
  (domestic / overseas, secured / unsecured)
- Board resolution date
- Regulatory filing (receipt) date
- Pricing date or listing (trading) date
- Daily stock prices surrounding issuance events

For some firms, cases with insufficient price data were excluded to maintain consistency.

## Methodology

1. **Event Timeline Construction**  
   Each CB issuance is aligned using a standardized event timeline:
   - Board resolution date
   - Filing / approval date
   - Pricing or listing date (defined as event date *T*)

2. **Price Window Analysis**  
   Stock price movements are plotted and analyzed over windows such as:
   - Pre-event period (T–N)
   - Event date (T)
   - Post-event period (T+N)

3. **Visualization and Comparison**  
   - Individual time-series plots for each issuance
   - Cross-company comparison of price behavior
   - Identification of recurring price patterns or anomalies

## Key Observations

- In several cases, stock prices exhibit **downward or volatile movements prior to pricing dates**, especially for overseas or repeated issuances.
- The length of time between board approval and pricing varies significantly across firms.
- Not all CB issuances lead to negative price reactions, suggesting **heterogeneous market expectations**.

> This project focuses on descriptive and exploratory analysis rather than predictive modeling.

## Limitations

- Sample size is limited to publicly available issuance cases.
- Results may be influenced by broader market conditions not explicitly controlled for.
- No abnormal return model (e.g., CAPM or Fama–French) is applied at this stage.

## Possible Extensions

- Incorporate abnormal return analysis using market benchmarks
- Compare CB issuance effects with seasoned equity offerings (SEO)
- Extend to arbitrage-related metrics such as conversion value vs. CB market price
- Apply rolling or cross-sectional regression analysis

