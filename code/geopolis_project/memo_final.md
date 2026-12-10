# Food choice at Géopolis: do price and sustainability drive lunch-menu choices?

Sustainable Choice Models, Project 2. Rafael Alves Albuquerque, Silas Carl Bubenzer, Jean-Paul Fahmy, Mattia Maraschio

## 1. From transactions to choice data

To model menu choices, we need to know not only what customers bought but also what they could have chosen. We therefore matched the cashier transactions with the daily menu offer by day and product code. Each formula keeps the same product code while its dish changes daily, so every purchase can be linked to the dish chosen and to the other menus served that day (three to five).

This required four assumptions. A lunch ticket with a main dish (a plate, the salad buffet, a sandwich) but no menu is treated as an opt-out, while tickets with only a drink or a snack are left out. Cashier codes such as "Menu à 16.00" and "Univers 17.00" are recoded as the Menu Univers, sold at a higher price: on those days the usual Univers code sells almost nothing and the dish name states the price. Tickets with more than one menu (about 3% of choices) are dropped, since the second menu was probably chosen by someone else. Finally, as the menu file has no prices, we rebuilt the price of every alternative from the transactions for each day and price level (campus or student); it matches the amount paid in 99.6% of purchases.

From 119,931 transaction lines we obtain 44,848 menu choices and 6,067 opt-outs, and after removing multi-menu tickets an estimation sample of 47,546 choices made by 4,686 customers over 146 days. Several checks support this construction. Each ticket belongs to a single day, customer and meal period, every chosen menu was on offer that day, our daily sales follow the kitchen's count of dishes served (correlation of 0.85), and choice shares by dish type and Eco class are close to the shares in the offer.

## 2. Research question

We ask how far price and sustainability influence lunch-menu choices at Géopolis, and whether students react more to prices. We expect a higher price to lower the probability of choosing a menu (H1), a higher Eco score, displayed to customers on a 0 to 100 scale, to raise it (H2), and students to be more price-sensitive than other customers (H3).

## 3. Model and identification

We estimate multinomial logit models in which a menu's utility is V = ASC + β_price × price + β_eco × Eco, with the opt-out as reference (V = 0). The constants absorb average differences between formulas, so the coefficients come from variation within each formula. For the Eco score this variation is large, as the dish changes every day.

Price is more problematic. For a given price level, menu prices never change over the period, except for the Univers on 31 premium days (CHF 1.50 more). A standard model thus learns the price effect mostly from the gap between student and campus prices: students get larger discounts on Air and Eau and choose Air much more often (27.8% of their choices against 17.0%), but this could also reflect different tastes. We tested this by adding student-specific constants (Table 1).

Table 1. Coefficients across specifications (robust t-statistics in brackets)

| Model | β_price | β_eco | BIC |
|---|---|---|---|
| Baseline: price and Eco | −0.344 (−31.2) | −0.0037 | 158,712 |
| A. Baseline with Univers premium days | −0.426 (−34.2) | −0.0025 | 158,543 |
| B. A with a student constant on the opt-out | −0.403 (−29.2) | −0.0025 | 158,538 |
| C. A with student constants for every menu | 0.111 (0.6) | −0.0024 | 158,362 |
| D. Main model: price, Eco and student constants | −0.084 (−4.0) | −0.0024 | 158,353 |

Once students can have their own preference for each formula (C), the price effect disappears. The only price variation left is on premium days, when the higher price and the premium dish come together and cannot be separated. Without the premium variable (D), price has a small but significant effect. BIC improves by about 190 points compared with A, so the data reject the idea that students and other customers share the same tastes, and we use D as our main model. Adding a health score did not improve the fit; a meat indicator and formula-specific Eco coefficients lowered BIC slightly without changing the interpretation, so we keep them as robustness checks.

## 4. Results and policy simulation

With standard errors clustered by customer (about ten choices each), the main model gives β_price = −0.084 and β_eco = −0.0024, both significant at the 0.1% level. Students prefer Air much more than other customers but show no extra preference for the Univers, so part of what looked like a price effect is taste. The fit is modest (ρ² = 0.015), as many reasons for choosing a dish are not observed.

H1 is supported, but the size of the effect is uncertain. Model D probably understates it, because on premium days a better dish offsets part of the price increase, while model A overstates it by attributing taste differences to price; the true value likely lies between −0.08 and −0.43.

H2 is not supported. The Eco coefficient is negative in every specification. Adding a meat indicator makes it more negative, and it is negative within every formula except the Univers, so neither meat nor the premium days explain it. The dishes themselves do: in the vegetarian formulas Air and Eau, the lowest scores mostly go to cheese- and dairy-based dishes such as ricotta tortellini, chosen 1.6 points more often than their formula's average, while higher-scoring tofu or legume dishes are chosen slightly less (0.5 points below). The score seems to reflect the type of recipe, and since it was displayed, a visible label was not enough to steer customers towards greener menus.

H3 receives only weak support. The price and student interaction is not significant without student constants (p = 0.68), but becomes negative with them (−0.084, p = 0.044). It relies only on the premium days, though, and could also mean that students like premium meat dishes less.

The implied willingness to pay, −β_eco/β_price, is −CHF 0.03 per Eco point (−CHF 0.29 for ten points): a greener menu would need a small discount to be as attractive. The sign holds in every model, the amount does not (−CHF 0.006 in model A).

We then simulated a CHF 1 discount on the menu with the best Eco score of the day (Air on 64% of occasions, Eau on 29%), close to the only price change observed in the data, and compared it with two alternatives (Table 2).

Table 2. Predicted effects of a CHF 1 discount

| Scenario | Air share | Opt-out share | Mean Eco score of menus chosen | Mean CO₂e (kg per kg of dish) |
|---|---|---|---|---|
| No discount (equal to observed shares) | 22.0% | 12.8% | 68.4 | 2.91 |
| Discount on the greenest menu | 22.8% | 12.5% | 68.8 | 2.87 |
| Discount on all menus | 22.2% | 11.9% | 68.4 | 2.91 |
| Discount on the least green menu | 21.7% | 12.5% | 67.9 | 2.98 |

The discounted menu gains less than one point, mostly from other menus, and the CO₂ intensity of the menus chosen falls by only 1.4%. Targeting matters, since a general discount leaves the Eco score unchanged, but a discount of this size would hardly make choices more sustainable. Given the uncertainty on β_price, these figures are rough orders of magnitude.

## 5. Limitations and conclusion

The main weakness is the lack of price variation: our price coefficient rests on 31 premium days on which price and dish change together, and the willingness to pay and the simulation inherit this uncertainty. The simulation is a model prediction, not the causal effect of a real policy. The Eco score is tied to recipes and to attributes we do not see, such as taste or portion size, so its coefficient mixes the label with the dish. Student status is inferred from the price level, which also sets the price. The opt-out is reconstructed and its content unknown. Customer-clustered standard errors correct inference for repeated choices, but the logit still assumes identical tastes and independence of irrelevant alternatives, and the results only describe Géopolis customers.

Better data could solve much of this. A short experiment at Géopolis, rotating discounts across menus and days or showing the Eco score only on some days, would separate price sensitivity from tastes and measure the effect of the label. Stated-preference data, as in Project 1, could vary price, score and dish independently, and a mixed logit on the repeated choices would capture differences in tastes between customers.

Overall, neither price nor a displayed Eco score strongly steers Géopolis customers towards the most sustainable menus. The dishes matter more: offering more low-impact recipes that customers actually like, such as the tofu massaman curry (one of the most chosen dishes, with a score of 93), may do more than price incentives.

<p style="font-size: 9pt; font-style: italic; color: #555; margin-top: 2em;">
Use of AI: Claude (Anthropic) helped with coding, debugging and reviewing the analysis. All modelling choices, interpretations and conclusions are our own.
</p>
