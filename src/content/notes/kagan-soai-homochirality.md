---
title: One extra molecule in a million. The chemistry Nobel for how life chose a hand.
description: Henri Kagan and Kenso Soai received the 2026 Nobel Prize in Chemistry for showing how a tiny excess of one mirror-image molecule can take over a whole reaction. The chain of ideas from van 't Hoff to Soai, with runnable code.
date: 2026-12-11
kit: chemistrykit
draft: false
---

On 10 December 2026, in Stockholm, Henri Kagan (emeritus, the then Université Paris-Sud) and Kenso Soai (emeritus, Tokyo University of Science) received the Nobel Prize in Chemistry "for the discovery of non-linear effects and autocatalysis in asymmetric organic synthesis". The prize was announced on 7 October. Heiner Linke, who chairs the Nobel Committee for Chemistry, said they had "provided a solution to a chemical mystery that is over a century old." Coverage: [Nobel press release](https://www.nobelprize.org/prizes/chemistry/2026/press-release/), [Chemistry World](https://www.chemistryworld.com/news/reactions-that-demonstrate-how-homochirality-can-emerge-take-chemistry-nobel-prize/4024187.article), [GEN](https://www.genengnews.com/topics/drug-discovery/kagan-soai-win-2026-nobel-prize-in-chemistry-for-discoveries-related-to-asymmetric-organic-synthesis/).

The mystery is this. Many molecules come in two mirror-image forms, like left and right hands. Ordinary chemistry makes both forms in equal amounts. Life does not: its amino acids are almost all left-handed and its sugars right-handed. How can a one-handed world arise from even-handed chemistry?

## 1874: why molecules have a hand

Jacobus van 't Hoff and Joseph Le Bel, working independently, proposed that carbon's four bonds point to the corners of a tetrahedron. A carbon with four *different* neighbours then has no mirror symmetry. Its mirror image is a different molecule, an **enantiomer**, and no rotation turns one into the other.

The [tetrahedral chirality example](https://cpoli.github.io/chemistrykit/api/gallery/structure/vsepr/plot_02_tetrahedral_chirality.html) in [chemistrykit](https://cpoli.github.io/chemistrykit/) builds bromochlorofluoromethane on a real tetrahedron. It computes a signed volume from three of the bonds. Any rotation leaves the sign unchanged, and a reflection flips it.

The two hands matter in medicine. Two enantiomers of a drug can act differently in the body. The thalidomide disaster of the 1960s made that a safety question, and making one hand selectively, **asymmetric synthesis**, became central to drug manufacturing.

Chemists measure the imbalance as the **enantiomeric excess**, $\text{ee} = (R - S)/(R + S)$. A 50:50 mixture has ee = 0. A pure single hand has ee = 100%.

## 1910: a reaction that copies itself

Alfred Lotka asked whether pure chemistry could behave like a population. In his scheme an intermediate $X$ catalyses its own production, $A + X \to 2X$. This is **autocatalysis**: the product makes more of itself, so it grows exponentially until the supply of $A$ runs out. The [Lotka example](https://cpoli.github.io/chemistrykit/api/gallery/kinetics/oscillators/plot_02_lotka_autocatalytic_oscillator.html) integrates his scheme with chemistrykit's general mass-action engine.

## 1953: Frank's recipe

The physicist Charles Frank (Bristol) combined the two ideas in a short paper, *On spontaneous asymmetric synthesis*. Suppose each enantiomer copies itself, $A + R \to 2R$ and $A + S \to 2S$, and that the two hands destroy each other when they meet, $R + S \to RS$. Then the hand that starts slightly ahead wins.

This is a mechanism, and it can be run. The same engine as Lotka's example integrates Frank's scheme from an excess of one molecule in a million:

```python
from chemistrykit.kinetics.systems.networks import StoichiometricNetwork

species = ("A", "R", "S", "RS")     # achiral A, two mirror images, inert pair
stoich = [[-1, -1,  0],             # A + R -> 2R    (R copies itself)
          [ 1,  0, -1],             # A + S -> 2S    (S copies itself)
          [ 0,  1, -1],             # R + S -> RS    (mirror images pair off)
          [ 0,  0,  1]]
orders = [[1, 1, 0], [1, 0, 1], [0, 1, 1], [0, 0, 0]]
start = [1.0, 0.0005000005, 0.0004999995, 0.0]   # ee = 0.0001 %

for k_pair in [0.0, 100.0]:
    net = StoichiometricNetwork(species, stoich, [1.0, 1.0, k_pair], orders, start)
    run = net.integrate((0.0, 30.0), dt=1e-3, method="rk4")
    R, S = run.concentration("R"), run.concentration("S")
    ee = (R - S) / (R + S)
    print(k_pair, [f"{ee[i]:.4%}" for i in (0, 10_000, 20_000, 30_000)])
# 0.0 ['0.0001%', '0.0001%', '0.0001%', '0.0001%']
# 100.0 ['0.0001%', '0.0763%', '99.2946%', '100.0000%']
```

The columns are the ee at times 0, 10, 20 and 30. Two lessons follow.

- **Copying alone preserves the imbalance.** With no pairing (`k_pair = 0`), both hands grow at the same rate and the ee stays at 0.0001% forever. Autocatalysis copies the ratio. It does not amplify it.
- **Copying plus mutual removal amplifies it.** Pairing removes equal amounts of $R$ and $S$. That barely dents the majority and wipes out the minority, which then has nothing left to copy. The ee rises a millionfold, to 99.29% by time 20 and 100% by time 30.

Frank's paper was pure theory. For four decades, no one had a reaction that worked this way.

## 1986: Kagan's non-linear effect

Kagan's team ran asymmetric reactions with a catalyst that was not enantiomerically pure. The textbook expectation was linear: a catalyst at 50% ee should give a product at half the ee that the pure catalyst gives. Kagan described at least three reactions that broke that rule. The reason is the same pairing as in Frank's model. A left-handed and a right-handed catalyst molecule can bind into a pair that behaves differently from the single-handed ones, often barely working at all.

Take the extreme case: a catalyst that is 75% R and 25% S, at 50% ee. If every S pairs off with an R into an inactive pair, what is left working is 50% of the material, all of it R. The catalyst behaves as if it were enantiomerically pure. This **non-linear effect** is now a standard diagnostic for how a catalyst works.

## 1995 to 2003: Soai's reaction

Soai found the real reaction Frank had imagined. In 1995 he reported a molecule that catalyses its own formation, with the same hand. Each new product molecule becomes a catalyst for more of the same enantiomer. Pairing of the kind Kagan described then lets the majority hand pull ahead.

In 2003, Soai's group reported amplification "from extremely low to greater than 99.5 % ee" in a single reaction system (Sato *et al.*, *Angew. Chem. Int. Ed.* 42, 315). Nobel committee member Peter Somfai called it "probably the coolest experiment in organic chemistry." It was the first reaction outside living things to make one hand almost exclusively.

The snippet above is a cartoon of Soai's chemistry, not a model of it. It shows the two ingredients the laureates found, copying and pairing, and that removing either one stops the amplification.

## Where it goes from here

Soai's reaction does not explain *why* life chose left-handed amino acids. Something must still have tipped the first balance, and candidates range from polarised starlight to random fluctuations. It does show that chemistry can turn any small tip, even one molecule in a million, into a one-handed world.

The full chronology, from Wilhelmy's first rate law in 1850 through Lotka and the Brusselator, is on chemistrykit's [kinetics history page](https://cpoli.github.io/chemistrykit/history/kinetics_breakthroughs.html), and van 't Hoff and Le Bel are on the [structure history page](https://cpoli.github.io/chemistrykit/history/structure_breakthroughs.html). Every entry has a runnable example.
