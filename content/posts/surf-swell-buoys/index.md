---
title: "Surfleaks: fixing a surf forecast with wave buoys"
date: 2026-12-08
draft: false
cover:
  image: assets/spectrum_tracking_viridis.gif
  alt: "Animated 3D surface of wave energy at a buoy over five days, with a moving label on each of three swells"
---

I built [Surfleaks](https://surfleaks.com), a surf forecast for California with no ads. This page is about the part I spent the most time on: using wave buoys to fix the forecast.

Every surf app starts from the same global wave model, NOAA's GFS-Wave. It's good, but at the buoys I looked at it's off by about 0.3 m on average, and it has habits, like calling long-period swell too small. Meanwhile there are buoys sitting offshore measuring the actual waves every hour. So the idea is simple: look at what the buoy saw over the last day or two, compare it with what the model said for the same hours, and nudge the forecast accordingly.

I replayed all of 2026 to see if it works, about 10,000 forecasts at 15 buoys. It cuts the wave-height error by 46% over the next six hours (0.29 m down to 0.16 m) and by 27% a day out.

{{< image_center src="assets/spectrum_tracking_viridis.gif" alt="Animated 3D surface of wave energy by period and direction at the San Nicolas Island buoy over five days. Three labels giving height, period and direction each stay on one swell as it moves, above a strip tracing each swell's period over the five days" width="900" >}}

*Five days at the San Nicolas Island buoy, one frame per hour. Each bump is a swell, and the labels follow them from hour to hour. Watch the orange one: it shows up at 17 seconds and slides down to 11 over three days, because long waves travel faster and get here first.*

## Swells, not wave height

Total wave height doesn't tell a surfer much. A metre at 16 seconds from the west is a good day. A metre at 6 seconds is chop.

What's in the water at any moment is several swells from different storms stacked on top of each other, plus local wind waves. The model forecasts each of them separately. To compare it with a buoy, I first have to pull the same swells out of the buoy data.

## Getting swells out of a buoy

This turned out to be the hard part. A buoy doesn't record where every wave comes from. For each frequency it gives you the energy and four numbers that roughly describe direction. From those I rebuild the full picture, energy by period and direction, which is the surface in the animation. Then I cut it into swells by treating it like a landscape, where every hill is one swell.

Rebuilding a whole picture from four numbers involves a guess, and the guess matters a lot. The usual method (the "two-pole" one, from Lygre and Krogstad) tends to draw a single swell as two narrow beams side by side, and those get counted as two smaller swells. A less common one (Kobune and Hashimoto) looks for the smoothest shape that fits the numbers, and only shows two swells when the data really need two.

{{< image_center src="assets/tanner_bank_viridis.png" alt="Three polar plots of wave energy at the Tanner Bank buoy with numbered swells: four in the forecast model, five from the two-pole method on the buoy data, three from the smoothest-shape method" width="1000" >}}

*Same buoy, same hour (Tanner Bank, 6 November 2026). The forecast model is on the left for reference. In the middle, the two-pole method splits both the 12-second swell and the 8-second swell in two. On the right, the smoothest-shape method shows each of them as one swell.*

To find out which one to trust I needed a case where I know the answer. The model publishes its full spectrum at each buoy, so I took about 5,600 of those from 2026, boiled each one down to what a buoy would report, rebuilt it both ways, and checked whether I got the original swells back.

| | Period only, no direction | Two-pole | Smoothest shape |
|---|---|---|---|
| Whole picture right | 25% | 41% | 64% |
| Swells found | 61% | 71% | 84% |
| Made-up swells, per hour | 0.81 | 0.53 | 0.24 |
| Main swell off by over 20% | 22% | 27% | 11% |

The smoothest-shape method wins on every line, so that's the one to use. The two-pole method reported a pair of swells at the same period in 21% of cases, when the truth had one in 2.5%.

I also tried swapping the hill-finding step (a watershed) for five off-the-shelf clustering algorithms.

{{< image_center src="assets/clustering_viridis.png" alt="Seven heat maps of the same model wave spectrum at Cape San Martin. Rings mark the four swells the model lists. Stars mark the swells reported by watershed, HDBSCAN, mean shift, Gaussian mixture, DBSCAN and k-means, each with its height and its score" width="1000" >}}

*One example hour at Cape San Martin. Rings are the swells the model lists and stars are what each method found. The watershed is the only one that gets all four.*

Over about 2,800 hours, the watershed found 72% of the swells the model lists and the others found between 51% and 60%. It's also much faster. I think the reason is that a swell is a peak, and the watershed is the only one of the six that actually looks for peaks. Fair warning: the model builds its own list with a similar method, so this test is tilted in the watershed's favour.

One last piece. Once the swells are found each hour, I link them from one hour to the next by period and direction. That way a swell keeps its identity as it arrives and fades, and the list doesn't reshuffle every hour. That's what the labels in the animation are doing. Compared with just ranking swells by size each hour, it halves how often the top three change.

## Fixing the forecast

Lining up a year of buoy swells against the model shows where the model goes wrong.

{{< image_center src="assets/model_bias_by_period.png" alt="Bar chart of forecast model height relative to buoy by swell period band: plus 12 percent under 6 seconds, falling to minus 21 percent over 18 seconds" width="760" >}}

It overdoes short wind waves and undersells long-period swell, and the longer the period, the worse it gets. The big groundswells, the ones everyone plans around, come in about 20% under. Since the errors go in opposite directions, one correction for the whole sea can't fix both. Each swell needs its own.

So the correction goes swell by swell:

1. Take the buoy's swells from the last 48 hours and match each one with the model swell of similar period and direction.
2. Work out how far off the model was for each group of swells, grouped by direction and by short, medium or long period.
3. Scale each swell in the forecast by its group's ratio, with a cap so the total stays reasonable.
4. Fade the correction out over the next 48 hours, since what the buoy saw today says less and less about later days.

To test it I replayed every forecast of 2026 at 15 California buoys, only ever using data that existed at the time, and compared with what the buoys measured afterwards.

{{< image_center src="assets/error_removed_by_lead.png" alt="Line chart of error removed against forecast lead time: the correction from the last 12 hours of buoy data fading over 48 hours, a fixed per-buoy factor, and both together" width="860" >}}

The blue line is the correction. It removes 46% of the wave-height error over the first six hours and 27% a day ahead.

The other two lines are something I found along the way. A lot of the model's error at a given buoy is the same every day. A single fixed factor per buoy, learned from the past month, takes off a third of the error right away and still 12% five days out (orange). Put the two together (green) and you keep the short-range gain and still remove 20% at three days.

A few other things I checked:

- Correcting swell by swell really is better than one factor for everything. It removes 16% of the per-swell error against 4%.
- A fixed factor per period band fixes the "long swell comes in low" problem on average: three to five days out, 14% low becomes about right. It barely improves any single forecast though. That far out, the error is mostly the swell showing up earlier, later or bigger than predicted, and a fixed factor can't help with that.
- A buoy's correction works about half as well at a neighbouring buoy as it does at home. What matters is exposure more than distance: it carries over between two open-coast sites, and not from an open one to a sheltered one.

## Caveats

All of this is scored at buoys and not at the beach, because that's where the measurements are. About half of the buoys only have 45 days of archived data. The known-answer tests use model spectra, which are cleaner than the real ocean. And the bias chart compares the model's swells with swells I cut out of the buoy data myself, so some of that bias could be mine.

## Data and references

Buoy data comes from NOAA's National Data Buoy Center and the forecasts from NOAA's GFS-Wave.

- A. Lygre and H. E. Krogstad, "Maximum entropy estimation of the directional distribution in ocean wave spectra", *Journal of Physical Oceanography*, 1986.
- K. Kobune and N. Hashimoto, "Estimation of directional spectra from the maximum entropy principle", *Proc. 5th OMAE Symposium*, 1986.
- J. L. Hanson and O. M. Phillips, "Automated analysis of ocean surface directional wave spectra", *Journal of Atmospheric and Oceanic Technology*, 2001.
