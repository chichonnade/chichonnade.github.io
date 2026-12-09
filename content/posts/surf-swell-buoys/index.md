---
title: "Reading Swell Trains from Wave Buoys to Correct a Surf Forecast"
date: 2026-12-08
draft: false
cover:
  image: assets/spectrum_tracking_viridis.gif
  alt: "Animated 3D surface of wave energy at a buoy over five days, with a moving label on each of three swell trains"
---

{{< mathjax >}}

I built [Surfleaks](https://surfleaks.com), an ad-free surf forecast for California. Every surf app starts from the same global wave model. Offshore, wave buoys measure the real ocean every hour. Surfleaks uses the buoys in two steps: it splits each buoy measurement into separate **swell trains**, then uses those trains to **correct each swell train in the model forecast** for nearby spots.

Replayed on about 10,000 forecasts from 2026 at 15 California buoys, the correction removes **46% of the forecast's wave-height error over the next six hours** (0.29 m down to 0.16 m) and 27% a day ahead. An extension of it still removes 20% three days ahead. This post describes how each step works and how I tested it.

{{< image_center src="assets/spectrum_tracking_viridis.gif" alt="Animated 3D surface of wave energy by period and direction at the San Nicolas Island buoy over five days. Three labels giving height, period and direction each stay on one swell train as it moves, above a strip tracing each train's period over the five days" width="900" >}}

*Five days at the San Nicolas Island buoy, one frame per hour. The surface is wave energy by period and direction, rebuilt from the few numbers the buoy publishes. Each bump is one swell train, and each label stays on its train from hour to hour. The orange label picks up a swell on 28 October at 17 seconds and follows it for three days as its period shortens to 11 seconds: long waves travel faster, so they arrive first.*

## Why swell trains and not wave height

A surfer does not care about total wave height. One metre at 16 seconds from the west is a good day; one metre at 6 seconds is chop. The sea is a sum of several trains from different storms, plus local wind waves, and the forecast model predicts each one. To correct the model with a buoy, the buoy measurement has to be split the same way.

## Step 1: from buoy numbers to swell trains

A buoy does not measure which direction every wave comes from. For each of about 50 frequency bands it publishes five numbers: the energy, and four numbers that summarise direction. The pipeline turns those into swell trains in two steps.

1. **Reconstruct** the full spectrum, energy by frequency and direction: pick a directional shape that reproduces the four directional numbers exactly.
2. **Partition** it with a watershed. Treat the spectrum as terrain; each peak, with the slopes that drain to it, is one swell train. Its height is the energy in the basin, its period is the peak, its direction is the energy-weighted mean.

The reason to work in two dimensions is that a frequency-only split cannot separate two swells of the same period, such as a north-west groundswell and a south swell both arriving at 15 seconds.

### Choosing the reconstruction

Four directional numbers per frequency do not fix the shape of the spectrum, so the reconstruction has to assume something. Two standard forms both reproduce the buoy's numbers exactly.

- The **two-pole** form (Lygre and Krogstad, 1986) is the most common for buoy data. A single swell with some spread and two narrow beams side by side give almost the same four numbers, and this form chooses the two beams. The watershed then finds two trains, each smaller than the real one.
- The **smoothest-shape** form (Kobune and Hashimoto, 1986) looks for the smoothest shape that reproduces the same four numbers, and shows two peaks only when the data require them:

$$ D(\theta) = \exp\Bigl(-\lambda_0 - \sum_{n=1}^{2} \bigl(\lambda_n \cos n\theta + \mu_n \sin n\theta\bigr)\Bigr) $$

The coefficients have no closed form, but the problem is convex, and a few Newton steps per frequency solve it in about 10 ms per spectrum.

{{< image_center src="assets/tanner_bank_viridis.png" alt="Three polar plots of wave energy at the Tanner Bank buoy with numbered swell trains: four in the forecast model, five from the two-pole reconstruction of the buoy data, three from the smoothest-shape reconstruction" width="1000" >}}

*One hour at the Tanner Bank buoy, off southern California, on 6 November 2026. The forecast model (left) lists four swell trains. The buoy is the measurement, so its heights need not match the forecast; what to compare is how the two forms draw the same buoy data. The two-pole form (middle) shows the 12-second swell as two trains either side of its direction, and the 8-second swell the same way. The smoothest-shape form (right) shows each as one swell and keeps the southern train. It does not separate the model's 16-second train from the 12-second one.*

There is no ground truth for swell trains in the real ocean, so I tested both forms against a known answer. The forecast model publishes its full spectrum at each buoy location. I took 5,627 of those spectra from six buoy sites across 2026, reduced each to the five numbers a buoy would publish, added sampling noise, rebuilt and partitioned them, and compared with partitioning the full spectrum directly. A train counts as recovered when a found train matches it in period and direction with a height within 30%. A sea state (the sea at one place and hour) is correct when every train is recovered and none is invented.

| | Frequency only | Two-pole | Smoothest shape |
|---|---|---|---|
| Whole sea state correct | 25% | 41% | 64% |
| Swell trains recovered | 61% | 71% | 84% |
| Invented trains, per sea state | 0.81 | 0.53 | 0.24 |
| Main swell off by over 20% | 22% | 27% | 11% |

Working in two dimensions recovers more trains with either form, and the smoothest-shape form is best on every row. The two-pole form reports two swells at the same period in 21% of sea states. The model spectra contain such a pair in 2.5%, and the smoothest-shape form reports one in 1.5%.

On 61,486 real buoy-hours from 2026, the smoothest-shape form also agrees with the forecast model more often: 66% of buoy trains line up with a model train, against 60%.

### Why a watershed

Cutting a spectrum into swell trains is a clustering problem, so I compared the watershed with five general-purpose clustering methods on 2,763 of the model's sea states, scored against the list of swell trains the model itself publishes. Each of the five had its settings tuned on 471 separate sea states.

{{< image_center src="assets/clustering_viridis.png" alt="Seven heat maps of the same model wave spectrum at Cape San Martin. Rings mark the four swell trains the model lists. Stars mark the trains reported by watershed, HDBSCAN, mean shift, Gaussian mixture, DBSCAN and k-means, each with its height and its score" width="1000" >}}

*The model's spectrum at Cape San Martin on 12 October 2026. Rings are the four swell trains the model lists, and stars are the trains each method reports. Only the watershed puts a correct star in all four rings. Four of the others join the 2.6 m swell at 10 seconds to the 1.0 m swell at 19 seconds from the same direction.*

The watershed finds 72% of the listed trains and the others 51% to 60%. A swell train is a peak, and the watershed climbs to peaks, so two swells that touch stay separate as long as there is a dip between them. Density methods merge touching swells, and mixture and k-means methods have to guess the number of trains. The watershed is also the cheapest, at 0.5 ms per spectrum against 17 ms for HDBSCAN. One caution: the wave model builds its own list with a watershed too (Hanson and Phillips, 2001), so the reference favours this family of methods.

### Following trains through time

The animation at the top adds one more step. Ranking the trains by size every hour makes a display slot flip whenever two trains are close in size, so each label remembers the period and direction of its train and takes the closest train in the next hour. Over 61,391 buoy-hours this halves the hour-to-hour jumps in what the three slots show (15 a day against 29), and the largest train of the hour has a label 97% of the time.

## Step 2: correcting the forecast

### What the buoys say about the model

With a year of matched swell trains, the model's errors have a clear structure.

{{< image_center src="assets/model_bias_by_period.png" alt="Bar chart of forecast model height relative to buoy by swell period band: plus 12 percent under 6 seconds, falling to minus 21 percent over 18 seconds" width="760" >}}

The model over-forecasts short wind waves and under-forecasts long-period swell, by more the longer the period. The longest groundswells, which are the ones surfers plan around, come in about 20% low. One correction factor for the whole sea cannot fix both ends, which is why the correction is applied per swell train.

On total wave height the model is low by 0.2 m on average, about 12% of the mean 1.85 m. That varies by site: 4% low at exposed Cape San Martin, and nearly 50% low inside Santa Monica Bay over the 45 days available there, probably because the offshore islands shelter the coast in ways a coarse model grid cannot resolve.

### How the correction works

For every forecast hour the model publishes a list of swell trains, 3.7 on average across the 15 buoys. The correction treats each one separately:

1. **Match.** Over the last 48 hours, pair each buoy train with the model train of similar period and direction for the same hour.
2. **Group.** Collect the buoy-to-model height ratios by direction sector (45°) and period band (short, mid, long).
3. **Correct each train.** Multiply every forecast train by the ratio of its own group. A group with too few pairs borrows from the neighbouring direction, then falls back to one factor for the whole sea.
4. **Cap.** Keep the corrected total within a whole-sea factor, measured on total wave height over the last 12 hours.
5. **Fade.** Reduce the correction linearly to nothing over 48 hours of lead time, which is how far ahead the forecast looks.

### Does it help?

I replayed that code at every 6-hourly forecast of 2026 at 15 California buoys, about 10,600 forecasts, each using only data available at the time, and scored five days ahead against what the buoy then measured. The chart scores total wave height, which needs no partitioning of the measurement, so it shows the whole-sea factor from the last 12 hours. It covers the 9,764 forecasts that have 30 days of history behind them.

{{< image_center src="assets/error_removed_by_lead.png" alt="Line chart of error removed against forecast lead time: the correction from the last 12 hours of buoy data fading over 48 hours, a fixed per-buoy factor, and both together" width="860" >}}

Over the first 6 hours the raw model is off by 0.29 m on average and the corrected forecast by 0.16 m: 46% of the error removed. A day ahead it removes 27% (blue line).

Per swell train, correcting each train with its own factor removes 16% of the train-height error over the first 6 hours, against 4% when one factor is applied to all trains. Step 1 carries through to step 2: with trains from the two-pole reconstruction the gain is 8%.

### Two extensions

Both were tested in the same replay.

- **A fixed factor per buoy, for five days.** A single factor per buoy, learned from the previous 30 days, removes 33% of the error in the first hours and still 12% five days out (orange line). Most of the model's error at a site is not a passing mismatch on today's swell. It is a constant. Fading toward this factor, not toward the raw model, keeps the full short-range gain and removes 20% of the error three days ahead, from 0.30 m to 0.24 m (green line).
- **A fixed factor per period band, for the bias.** Learned the same way in four period bands, it removes the bias in the bar chart above. Three to five days ahead, swell over 16 seconds goes from 14% low to 1% high, and swell of 12 to 16 seconds from 10% low to 1% low. It reduces the typical error much less, by 2 to 4%, because at that range most of the error is the swell arriving earlier, later or at a different size than forecast, which no fixed factor removes.

### Away from the buoy

A surf spot is tens of kilometres from its buoy, and there is no measurement at the beach to score against. As a stand-in, I applied each buoy's factor at a different buoy. For the 42 pairs within 150 km, the median gain over the first day is 22%, about half of what a buoy gets from its own data. The factor transfers well between sites with similar exposure and poorly between an exposed and a sheltered one. Exposure matters more than distance.

## What I learned

- **Test against a known answer.** Both reconstructions look right on any single spectrum inspected by eye. Scored against the model's own spectra, one gets 64% of sea states right and the other 41%.
- **Match the method to the shape of the answer.** Swell trains are peaks, and a method that climbs to peaks beat five general-purpose clustering methods that were each tuned for the task.
- **A reconstruction is a prior.** Four numbers cannot tell one wide swell from two narrow ones. Both maximum-entropy methods fit the data exactly; they differ in what they assume, and only one assumption matches how swell behaves.
- **Separate the constant from the passing.** Part of the model's error is a mismatch on today's swell and fades within two days. Most of it is a fixed property of the site, and can be learned once and kept.
- **Limits.** Everything is scored at buoys, not at beaches. Eight of the 15 buoys have only 45 days of archived spectra. Both known-answer tests use model spectra, which are smoother than the real sea, and the clustering reference comes from a watershed inside the wave model. The bias by period compares model trains with buoy trains cut by my own partition, so part of it may come from the partition and not from the model.

## Data and references

Buoy spectra are from the NOAA National Data Buoy Center. Forecast lists of swell trains and model spectra are GFS-Wave station output from the NOAA Open Data archive.

- A. Lygre and H. E. Krogstad, "Maximum entropy estimation of the directional distribution in ocean wave spectra", *Journal of Physical Oceanography*, 1986.
- K. Kobune and N. Hashimoto, "Estimation of directional spectra from the maximum entropy principle", *Proc. 5th OMAE Symposium*, 1986.
- J. L. Hanson and O. M. Phillips, "Automated analysis of ocean surface directional wave spectra", *Journal of Atmospheric and Oceanic Technology*, 2001.
