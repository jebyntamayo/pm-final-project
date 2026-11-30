# A/B Experiment Brief, StreamLine (B2C)

## Parameters
| Parameter | Decision |
|---|---|
| Feature under test | A1 Spotlight Curated Rail, A human-picked shelf answers Tom's "hand-picked" need directly and targets the Month 1 retention metric. |
| Persona | Tom, former subscriber (UXR-04) |
| Expected outcome | Discover quality films and shows through relevant, hand-picked recommendations without having to search endlessly. |
| Primary success metric | Month 1 retention of Wanderers exposed to Spotlight. |
| Baseline rate | 30+ minute sessions fell from 19% to 11%, and daily users are down 21% |
| Guardrail metric | Power Users' sessions per week (currently 4.8×). |
| Guardrail boundary | Power Users' sessions per week must not drop more than 5% below the 4.8× baseline (below about 4.56×) for two consecutive weeks. |
| Second guardrail | · |
| Minimum Detectable Effect | +5 pts in Month 1 retention (from about 65% to 70%) |
| Sample size per arm | 1,377 |
| Traffic split | 50/50 |
| Test duration | 6 weeks |
| Significance threshold | p < 0.05 (95%) |

## Control vs. Variant
- **Control (A):** Wanderers see the current StreamLine homepage with no Spotlight rail: Continue Watching, Trending Now and New Releases, ranked by the algorithm. This is Tom's moment of misery: "It became a warehouse. Volume went up, quality of my evenings went down." Our data shows what it produces: Wanderers get 61% of their viewing from trending and only 18% from curated content, use the app about 1.1 times a week, and only 11% of visitors reach a 30+ minute session. Baseline Month 1 retention is about 65%.
- **Variant (B):** The same homepage with the Spotlight Curated Rail added above the existing rows. It shows 5-8 hand-picked titles in the curator's order, a "This week's picks" header, and a "Picked by [curator]" byline on every card. A tap on a pick opens a detail screen with the curator's name and a one-line note, and a Play button starts playback within 2 taps of opening the homepage. The rail is hidden if fewer than 5 valid titles are available, and titles are updated weekly through a config file with no code deploy.
- **Held constant (isolation check):** The app version and release schedule are the same for both groups.
The existing homepage rows keep the same content and order.
The recommendation engine and ranking algorithm are unchanged.
Notifications and emails are the same (no Digest Email in this test).
Onboarding, pricing, search and the title page layout are unchanged.
No personalization, AI labels, mood picker or filters appear in either arm.
Only Wanderers are enrolled, split 50/50 at random, and both groups run over the same dates.

## Hypothesis
> I believe that A1 Spotlight Curated Rail, A human-picked shelf answers Tom's "hand-picked" need directly and targets the Month 1 retention metric. for Tom, former subscriber (UXR-04) will result in Discover quality films and shows through relevant, hand-picked recommendations without having to search endlessly., as measured by a +5 pts in Month 1 retention (from about 65% to 70%) change in Month 1 retention of Wanderers exposed to Spotlight. within 6 weeks. We will protect Power Users' sessions per week (currently 4.8×). throughout the test.

## Shipping criteria
> We will **ship** if Month 1 retention of Wanderers exposed to Spotlight. improves by ≥ +5 pts in Month 1 retention (from about 65% to 70%) at p < 0.05 (95%) and Power Users' sessions per week (currently 4.8×). does not reach Power Users' sessions per week must not drop more than 5% below the 4.8× baseline (below about 4.56×) for two consecutive weeks. after 6 weeks.
> We will **iterate** if direction is positive but lift is below the MDE.
> We will **kill** if the primary metric shows no improvement or moves negatively.
> The read date is fixed at the end of 6 weeks, no results reviewed before this date.
