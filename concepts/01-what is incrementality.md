# Concept: What is Incrementality (and why should you care?)

## What it is

You run an ad campaign. Sales go up. You celebrate.

But here's the uncomfortable question: would those sales have happened anyway, even without the ad?

Incrementality is the answer to that question. It measures the *additional* sales (or conversions, or revenue) that happened *because* of your ad, not just *after* your ad.

The difference between "after" and "because of" is where most companies lose millions of dollars.

## Why it matters

Most ad measurement is based on correlation. You showed an ad, someone bought something, you take credit. But that person might have bought it anyway. They were already searching for it. They were already in the store.

Incrementality strips away that noise and tells you: **what actually changed because you spent this money?**

This is why 71% of advertisers now consider incrementality the most important KPI for retail media (ANA, 2024). The industry is waking up to the fact that a lot of ad spend is taking credit for sales it didn't cause.

## How it actually works

The core idea is borrowed from clinical trials. You need two groups:

- **Treatment group**: People/regions that see the ad
- **Control group**: People/regions that don't see the ad

You compare the two. The difference is your incremental lift.

Sounds simple. It's not.

In practice, there are two main approaches:

### 1. User-level experiments
Split individual users into test and control. Show ads to one group, not the other. Compare outcomes.

- Pro: Granular, precise
- Con: Hard to implement (requires ad platform cooperation), contamination risk (users talk to each other, share devices)

### 2. Geo-level experiments
Split geographic regions (cities, DMAs, stores) into test and control. Run ads in some regions, not others.

- Pro: No user-level tracking needed, works with privacy changes
- Con: Fewer "units" to work with, more variance, harder to get statistical significance

The metric everyone cares about: **iROAS** (incremental Return on Ad Spend). For every $1 you spent on ads, how much *incremental* revenue did you get?

## The part nobody talks about

Here's what I've learned working on this:

**1. The counterfactual is everything (and it's imaginary).**
You're comparing what happened to what *would have* happened. You can never observe the counterfactual directly. You estimate it. And the quality of your estimate determines everything.

**2. Most "positive" results are less impressive than they look.**
When you subtract the baseline (what would have happened anyway), the incremental lift is often much smaller than the raw numbers suggest. This makes stakeholders uncomfortable.

**3. The hardest conversation isn't statistical (it's political).**
Telling a team "your campaign didn't actually move the needle" is not a fun meeting. Incrementality measurement forces honest conversations that organizations aren't always ready for.

**4. Privacy changes are making this harder and more important.**
With cookies dying and Apple's ATT, user-level tracking is getting harder. Geo-level approaches are having a moment. But they come with their own complexity.

## Common mistakes

- **Confusing correlation with incrementality.** "Sales went up during the campaign" is not incrementality. It's just timing.
- **Not running a holdout.** Without a clean control group, you're guessing.
- **Ignoring the halo effect.** An ad for Oreos might lift cookie sales in general. If you only measure Oreo sales, you're missing the full picture.
- **Underpowered tests.** Running a geo-test with 3 test markets and 3 control markets? You probably don't have enough statistical power to detect anything meaningful.
- **Confusing iROAS with ROAS.** Regular ROAS includes baseline sales. iROAS isolates the incremental part. They can tell very different stories.

## Further reading
- GeoLift by Meta: https://facebookincubator.github.io/GeoLift/
- CausalImpact by Google: https://google.github.io/CausalImpact/
- 2025 DTC Incrementality Benchmarks (Stella): https://www.stellaheystella.com/blog/2025-dtc-digital-advertising-incrementality-benchmarks
- ANA survey on incrementality (2024): https://www.dataslayer.ai/blog/incrementality-becomes-the-primary-kpi-for-retail-media-advertisers

## LinkedIn post draft

#See: linkedin_post_week01.md - TBD
