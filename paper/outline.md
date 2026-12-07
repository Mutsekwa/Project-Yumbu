# Paper 1: outline

The current writing plan, with section-by-section structure, figures, working hypotheses and schedule, is the doc "Paper Writing Plan: Low-Cost but Not Affordable": https://claude.ai/artifact/XCCv7BDbEceMToerbn6RHx (private until shared). Data-quality notes and early findings: `paper/data-quality.md`.

## Title

**Low-Cost but Not Affordable: Decomposing the Airfare Gap Between Kenya and Mature Low-Cost Markets**

Alternatives:
- *Cheap for Whom? Low-Cost Air Travel and Affordability in Kenya*
- *Low Cost, High Fare: Why Kenya's Low-Cost Airlines Have Not Made Flying Affordable*

## Research question

Why are low-cost airfares in Kenya higher per kilometre than in Europe, North America and Asia, and how far could they fall if Kenya's cost disadvantages were removed?

Sub-questions:
1. **How big is the gap?** Fare per km on Kenyan routes against distance-matched low-cost routes elsewhere.
2. **How big is it relative to income?** Weeks of average income for a return ticket.
3. **What explains it?** Which cost components (fuel, airport and navigation charges, taxes, aircraft size and utilisation, financing) account for the difference.
4. **How far could fares fall?** The fare a Kenyan LCC would need if each disadvantage were brought to European levels, and whether that fare would be affordable on Kenyan incomes.

Sub-question 4 is the heart of the paper. If fares fell to European levels *in dollars* and were still several weeks of income, the conclusion is that cost reform is necessary but not sufficient. That is a finding, not a failure.

## Opening (draft)

> A return flight between Nairobi and Mombasa, little more than an hour in the air, typically costs between US$120 and US$160. On many European low-cost routes of similar length, the same money buys a return ticket to another country. Measured against income, the gap is wider still: a typical return ticket in Africa costs almost seven weeks of national income per person, against less than one week in Europe or North America (IATA, 2019).

Replace the first two sentences' figures with your own collected data once you have it.

## Structure (target 7,000–8,000 words)

1. **Abstract** (200 words, written last)
2. **Introduction**: the hook; why affordability matters (Kenya's travellers, tourism, the Kenyan LCC sector exists and is growing); the research question; your contribution (a transparent, reproducible decomposition of the gap); outline of the paper.
3. **Background and literature**
   - 3.1 The low-cost model and how it lowered fares in Europe, the US and Asia
   - 3.2 Why flying costs more in Africa: fuel, charges, taxes, fleet age, small markets
   - 3.3 Demand and affordability: what drives African air travel, how fares affect it
   - 3.4 The gap your paper fills
4. **Data and method**
   - 4.1 Route sample: Kenyan domestic, East African cross-border, and comparison routes matched by distance
   - 4.2 Fare data: weekly snapshots, booking horizons, nonstop vs connecting, manual validation
   - 4.3 Income data and the "weeks of income" measure
   - 4.4 Cost model (equations, every assumption in a table with its source)
   - 4.5 Counterfactual scenarios
   - 4.6 Limitations
5. **Results**
   - 5.1 The fare gap (fare per km)
   - 5.2 The affordability gap (weeks of income)
   - 5.3 Decomposing the cost gap
   - 5.4 Counterfactual fares
6. **Discussion**: which barriers policy can change (taxes, charges, fuel supply, liberalisation) and which it can't quickly (incomes, market size); compare with published findings; the cross-border premium (the bridge to Paper 2).
7. **Conclusion**: answer the question in one paragraph; future work.
8. **References** (use the target journal's style)
9. **Appendix**: route list, assumption table, link to the GitHub repository.

## Starter reading list (all checked to exist)

1. Tolcha, T. D., Njoya, E. T. & Christidis, P. (2026). Exploring the determinants of domestic air travel across Africa. *Journal of Air Transport Management*, 131, 102924. https://doi.org/10.1016/j.jairtraman.2025.102924. Read first: covers Kenya, LCCs and fares; finds demand is price-inelastic (elasticity about −0.5).
2. IATA (2025). *Cost disadvantage of African airlines* (Chart of the Week, 31 July 2025). Unit costs about double the world average; fuel and non-fuel breakdown.
3. IATA (2019). *The challenge of delivering affordable air travel in Africa* (Chart of the Week, 1 March 2019). The "7 weeks of income" figure.
4. AFRAA (2024). *Taxes, Fees and Charges Study 2024.* https://afraa.org/wp-content/uploads/2025/06/Taxes-Fees-and-Charges-Study-2024.pdf
5. Heinz, S. & O'Connell, J. F. (2013). Air transport in Africa: toward sustainable business models for African airlines. *Journal of Transport Geography*, 31, 72–83.
6. InterVISTAS (2014). *Transforming Intra-African Air Connectivity: The Economic Benefits of Implementing the Yamoussoukro Decision.* Mainly for Paper 2, but cite for liberalisation.

Search terms: "low-cost carrier" Africa fares; airfare affordability income; "airline unit cost" Africa; "taxes and charges" African aviation; Jambojet; Kenya domestic aviation; "Yamoussoukro Decision"; "Single African Air Transport Market".

Tools: Google Scholar, Constructor's library access for Elsevier journals, Connected Papers (to find related work from paper 1).

---

# Paper 2 (later): intra-African connectivity

**Title idea:** *Open Skies Deferred: Intra-African Connectivity, Fares and the Single African Air Transport Market*

**Question:** Why is travel between African countries so poorly connected and expensive, and is the Single African Air Transport Market (SAATM) changing that?

**Starting facts:** SAATM was launched in 2018 to implement the 1999 Yamoussoukro Decision. AFCAC reports 38 states have joined, 26 have signed Memoranda of Implementation and 21 take part in the pilot implementation programme (check the latest figures when you start).

**Method:** route network built from airport destination tables; count city pairs with direct service versus routings through hubs inside and outside Africa; compare fares and connectivity for SAATM implementers against non-implementers over time.
