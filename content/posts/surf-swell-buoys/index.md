---
title: "Reading Swell Trains from Wave Buoys to Correct a Surf Forecast"
date: 2026-12-08
draft: false
cover:
  image: assets/spectrum_tracking.gif
  alt: "Animated 3D surface of wave energy at a buoy over five days, with three swell trains followed in colour"
---

{{< mathjax >}}

I built [Surfleaks](https://surfleaks.com), an ad-free surf forecast for California. Every surf app starts from the same global wave model. Offshore, wave buoys measure the real ocean every hour. Surfleaks uses the buoys in two steps: it splits each buoy measurement into separate **swell trains**, then uses those trains to **correct each swell train in the model forecast** for nearby spots.

This post describes both steps, and what happened when I tested them against a known answer over a year of data. The tests found a flaw in the first step and a missed opportunity in the second.

{{< image_center src="assets/spectrum_tracking.gif" alt="Animated 3D surface of wave energy by period and direction at the San Nicolas Island buoy over five days, with three swell trains coloured and followed through time" width="900" >}}

*Five days at the San Nicolas Island buoy, one frame per hour. The surface is wave energy by period and direction, rebuilt from the few numbers the buoy publishes. Each coloured bump is one swell train, and a colour stays with its train for as long as it can be followed. The blue train arrives on 28 October at 18 seconds and its period shortens day by day: long waves travel faster, so they arrive first.*

## Why swell trains and not wave height

A surfer does not care about total wave height. One metre at 16 seconds from the west is a good day; one metre at 6 seconds is chop. The sea is a sum of several trains from different storms, plus local wind waves, and the forecast model predicts each one. To correct the model with a buoy, the buoy measurement has to be split the same way.

## From five numbers per frequency to a picture of the sea

A buoy does not measure which direction every wave comes from. For each of about 50 frequency bands it publishes five numbers: the energy, a mean direction, how concentrated the energy is around it, and the same pair for the second harmonic. The pipeline turns those into swell trains in two steps.

1. **Reconstruct** the full spectrum, energy by frequency and direction, with a maximum-entropy method: pick a directional shape that reproduces the four directional numbers exactly.
2. **Partition** it with a watershed. Treat the spectrum as terrain; each peak, with the slopes that drain to it, is one swell train. Its height is the energy in the basin, its period is the peak, its direction is the energy-weighted mean.

The reason to work in two dimensions is that a frequency-only split cannot separate two swells of the same period. In California that happens often: a north-west groundswell and a south swell can both arrive at 15 seconds.

## Testing it against a known answer

There is no ground truth for swell trains in the real ocean. The closest reference is the forecast model: at every buoy location it publishes its own list of swell trains and its full spectrum. I used both, over a year of data.

**One real hour.** The Tanner Bank buoy, off southern California, on 6 November 2026.

{{< image_center src="assets/tanner_bank_model_vs_buoy.png" alt="Three polar plots of wave energy at the Tanner Bank buoy with numbered swell trains: four in the forecast model, five from the original buoy method, three from the corrected method" width="1000" >}}

*The forecast model (left) lists four swell trains: 1.6 m at 8 seconds, 1.1 m at 12 seconds and 0.6 m at 16 seconds, all from the west-north-west, and 0.5 m at 14 seconds from the south-south-west. The original buoy pipeline (middle) reports the 12-second swell as two trains either side of its direction, and the 8-second swell the same way. The corrected pipeline (right) reports each as one swell and keeps the southern train. It does not separate the model's 16-second train from the 12-second one.*

Given **one** swell, the original reconstruction draws two lobes either side of the true direction, and the watershed reports two trains, each smaller than the real one.

**Why it happens.** The original reconstruction (Lygre and Krogstad, 1986) is the standard choice for buoy data. It describes the directional shape with two poles. A single swell with some spread and two narrow beams side by side give almost the same four numbers, and this method always chooses the two beams.

**The fix.** I replaced it with the Shannon-entropy form (Kobune and Hashimoto, 1986), which looks for the smoothest shape that reproduces the same four numbers:

$$ D(\theta) = \exp\Bigl(-\lambda_0 - \sum_{n=1}^{2} \bigl(\lambda_n \cos n\theta + \mu_n \sin n\theta\bigr)\Bigr) $$

It shows two peaks only when the data require them. The coefficients have no closed form, but the problem is convex, so a few Newton steps per frequency solve it in about 10 ms per spectrum.

**A year of model sea states.** I took 5,627 of the model's spectra from six buoy sites across 2026, reduced each to the five numbers a buoy would publish, added sampling noise, partitioned, and compared with partitioning the full spectrum directly. "1D" is the frequency-only method.

| | 1D | Original | Corrected |
|---|---|---|---|
| Whole sea state correct | 25% | 41% | 64% |
| Swell trains recovered | 61% | 71% | 84% |
| Invented trains, per sea state | 0.81 | 0.53 | 0.24 |
| Main swell off by over 20% | 22% | 27% | 11% |

Working in two dimensions was the right idea (41% against 25%), and the corrected reconstruction is what makes it pay off. The original method reports a swell split in two in 21% of sea states, where the model spectra themselves contain such a pair in 2.5%. In sea states with a single swell train it gets the answer right 60% of the time, and the corrected method 85%.

**Real buoys.** On 61,486 real buoy-hours from 2026 there is no truth to score against, but the two reconstructions can be compared. The original reports the main swell more than 15% smaller than the corrected one in 20% of hours. That matches the 21% of false splits in the test above. With the corrected reconstruction, more buoy trains also line up with a train in the forecast model (66% against 60%).

The corrected reconstruction is evaluated here but not yet deployed in the app.

## Is a watershed the right way to find the bumps?

Cutting a spectrum into swell trains is a clustering problem, and there are many general-purpose clustering methods. I compared the watershed with five of them on 2,763 of the model's sea states from 2026, at six California buoys. The reference is the list of swell trains the model publishes for the same hour. Each method had its settings chosen on 471 separate sea states. The watershed kept the settings it has in the app.

{{< image_center src="assets/clustering_real_sea_states.png" alt="Seven small maps of the same model wave spectrum at Cape San Martin: the four swell trains the model lists, and the clusters found by watershed, HDBSCAN, mean shift, Gaussian mixture, DBSCAN and k-means, each with its score" width="1000" >}}

*The model's spectrum at Cape San Martin on 12 October 2026, with the four swell trains it lists. Only the watershed finds all four. Every other method joins the 19-second swell to the 10-second swell from the same direction, and k-means also cuts the largest swell in two.*

The watershed finds 72% of the trains the model lists. The other methods find 51% to 60%. It gets the whole sea state right 47% of the time, against 36% for HDBSCAN and 35% for mean shift. The difference comes from what each method looks for:

- **A swell train is a peak.** The watershed climbs to peaks, so two swells that touch stay separate as long as there is a dip between them.
- **Density methods** (DBSCAN, HDBSCAN) look for regions separated by empty space, so touching swells become one.
- **A Gaussian mixture** has to choose how many components to use. It invented 0.37 trains per sea state, against 0.14 for the watershed.
- **k-means** has to be told the number of trains in advance, and invented one train per sea state.

Reduced to what a buoy publishes and rebuilt, the same spectra are harder for every method: the watershed finds 67% of the trains and the others 47% to 57%. It is also the cheapest, at 0.5 ms per spectrum against 17 ms for HDBSCAN.

One caution: the wave model builds its own list with a watershed too (Hanson and Phillips, 2001), helped by the local wind. The reference is independent of my code, but it favours this family of methods.

## Following swells through time

The animation at the top adds one more step. The app fills its three swell slots by ranking the trains by size every hour, so when two trains are close in size a slot flips between them. The animation links each hour's trains to the previous hour's by period and direction, and a slot keeps its train until the train disappears.

I counted how often what a slot shows jumps from one hour to the next, by more than 0.02 Hz or 45°, or by emptying or filling. Over 61,391 buoy-hours, the three slots together jump 29 times a day with hourly ranking and 17 times a day with tracking, while still showing 87% of the energy of the hourly top three.

Tracking is far from perfect. Swell of 8 seconds and longer is followed for 18 to 25 hours on average before the track breaks. Wind sea under 8 seconds is followed for 10 hours, because it is a broad, shifting bump that the watershed cuts differently from one hour to the next. Tracking is also evaluated here and not yet in the app.

## What the buoys say about the model

With a year of matched swell trains, the model's errors have a clear structure.

{{< image_center src="assets/model_bias_by_period.png" alt="Bar chart of forecast model height relative to buoy by swell period band: plus 12 percent under 6 seconds, falling to minus 21 percent over 18 seconds" width="760" >}}

The model over-forecasts short wind waves and under-forecasts long-period swell, by more the longer the period. The longest groundswells, which are the ones surfers plan around, come in about 20% low. One correction factor for the whole sea cannot fix both ends, which is why the correction is applied per swell train.

On total wave height the model is low by 0.2 m on average (about 12%), but that varies by site: 4% low at exposed Cape San Martin, and nearly 50% low inside Santa Monica Bay over the 45 days available there, probably because the offshore islands shelter the coast in ways a coarse model grid cannot resolve.

## Does correcting the forecast help?

The model does not forecast one swell. Across the 15 buoys, its bulletin lists 3.7 swell trains per forecast hour on average, and three or more in 82% of hours. The correction that ships in the app treats each one separately:

1. **Match.** Over the last 48 hours, pair each buoy train with the model train of similar period and direction for the same hour.
2. **Group.** Collect the buoy-to-model height ratios by direction sector (45°) and period band (short, mid, long).
3. **Correct each train.** Multiply every forecast train by the ratio of its own group. A group with too few pairs borrows from the neighbouring direction, then falls back to one factor for the whole sea.
4. **Cap.** If the corrected trains add up to more than the whole-sea factor allows, scale them down.
5. **Fade.** Reduce the correction linearly to nothing over 48 hours.

I replayed that code at every 6-hourly forecast of 2026 at 15 California buoys, about 10,600 forecasts, each using only data available at the time, and scored five days ahead against what the buoy then measured. The chart scores total wave height, because that needs no partitioning of the measurement. The per-train scores follow it.

{{< image_center src="assets/skill_by_lead.png" alt="Line chart of error removed against forecast lead time for three corrections: the shipped 12-hour factor fading by 48 hours, a fixed per-buoy factor, and both combined" width="860" >}}

As shipped, the correction removes 46% of the error in total wave height over the first 6 hours and 27% a day ahead. By construction it removes nothing after 48 hours.

The surprise is the orange line. A **single fixed factor per buoy**, learned from the previous 30 days, removes 33% of the error in the first hours and still 12% five days out. Most of the model's error at a site is not a passing mismatch on today's swell. It is a constant.

Combining the two is straightforward: fade toward the per-buoy factor, not toward no correction. That keeps the full short-range gain and still removes 20% of the error three days ahead, where the shipped version removes none. The 48-hour fade itself was about right for the passing part of the error: its fitted weight falls from 0.77 at 6 hours to 0.30 at two days.

Two further results from the same replay:

- **Per swell train.** Correcting each train with its own factor removes 16% of the train-height error over the first 6 hours. Applying one factor to all trains removes 4%. Fitting the factors on the original, split-prone partitions halves the gain to 8%.
- **Away from the buoy.** A surf spot is tens of kilometres from its buoy, and there is no measurement at the beach to score against. As a stand-in, I applied each buoy's factor at a different buoy. For the 42 pairs within the app's 150 km limit, the median gain over the first day is 22%, half of what a buoy gets from its own data, and 7 pairs do worse than the raw model. It transfers between sites with similar exposure (Mission Bay and Point Loma South, 25 km apart: 56 to 59%) and fails between an exposed and a sheltered one (Harvest to Santa Maria, 60 km: 73% worse). Exposure matters more than distance.

## What I learned

- **Test against a known answer.** The direction-aware partitioner looked right on every spectrum I inspected by eye. Scored against the model's own spectra, it split one swell in two in a fifth of sea states.
- **Match the method to the shape of the answer.** Swell trains are peaks, and a method that climbs to peaks beat five general-purpose clustering methods without any tuning.
- **A reconstruction is a prior.** Four numbers cannot tell one wide swell from two narrow ones. Both maximum-entropy methods fit the data exactly; they differ in what they assume, and only one assumption matches how swell behaves.
- **Separate the constant from the passing.** I had treated all of the model's error as something that fades. Most of it is a fixed property of the site, and can be learned once and kept.
- **Limits.** Everything is scored at buoys, not at beaches. Eight of the 15 buoys have only 45 days of archived spectra. Both known-answer tests use model spectra, which are smoother than the real sea, and the clustering reference comes from a watershed inside the wave model. The corrected reconstruction, the tracking and the per-buoy factor are not live in the app yet.

## Data and references

Buoy spectra are from the NOAA National Data Buoy Center. Forecast bulletins and model spectra are GFS-Wave station output from the NOAA Open Data archive.

- A. Lygre and H. E. Krogstad, "Maximum entropy estimation of the directional distribution in ocean wave spectra", *Journal of Physical Oceanography*, 1986.
- K. Kobune and N. Hashimoto, "Estimation of directional spectra from the maximum entropy principle", *Proc. 5th OMAE Symposium*, 1986.
- J. L. Hanson and O. M. Phillips, "Automated analysis of ocean surface directional wave spectra", *Journal of Atmospheric and Oceanic Technology*, 2001.
