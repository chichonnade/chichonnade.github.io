---
title: "Surfleaks: fixing a surf forecast with wave buoys"
date: 2026-12-08
draft: false
cover:
  image: assets/swell_animation.webp
  responsiveImages: false
  relative: true
  alt: "Animated 3D surface of wave energy at a buoy over five days, with a moving label on each of three swells"
card:
  summary: "I built Surfleaks, a surf forecast for California with no ads. This is the part I spent the most time on: using wave buoys to fix the forecast."
---

I built [Surfleaks](https://apps.apple.com/us/app/surfleaks/id6782450692), a surf forecast for California with no ads. This page is about the part I spent the most time on: using wave buoys to fix the forecast.

Every surf app starts from the same global wave model, NOAA's GFS-Wave. It's good, but at the buoys I looked at it's off by about 0.3 m on average, and it has habits, like calling long-period swell too small. Meanwhile there are buoys sitting offshore measuring the actual waves every hour. So the idea is simple: look at what the buoy saw over the last day or two, compare it with what the model said for the same hours, and nudge the forecast accordingly.

I replayed all of 2026 to see if it works, about 10,000 forecasts at 15 buoys. It cuts the wave-height error by 46% over the next six hours (0.29 m down to 0.16 m) and by 27% a day out.

{{< image_center src="assets/swell_animation.webp" alt="Animated 3D surface of wave energy by period and direction at the San Nicolas Island buoy over five days. Three labels giving height, period and direction each stay on one swell as it moves, above a strip tracing each swell's period over the five days" width="900" >}}

*Five days at the San Nicolas Island buoy, one frame per hour. The surface shows wave energy: the taller and brighter it is, the more energy is arriving from that direction at that period. Each bump is a swell, and the labels follow them from hour to hour. Watch the orange one: it shows up at 17 seconds and slides down to 11 over three days, because long waves travel faster and get here first.*

## Swells, not wave height

Total wave height doesn't tell a surfer much. What matters just as much is the period, the number of seconds between two waves. The longer it is, the more powerful the wave. A metre at 16 seconds from the west is a good day. A metre at 6 seconds is chop.

What's in the water at any moment is several swells from different storms stacked on top of each other, plus local wind waves. The model forecasts each of them separately. To compare it with a buoy, I first have to pull the same swells out of the buoy data.

## Getting swells out of a buoy

This turned out to be the hard part. A wave buoy is a float that rides the waves and records how it moves. It doesn't see separate swells. Here is everything it reports for one hour:

{{< image_center src="assets/raw_buoy_tanner_bank.png" alt="Two charts of what the Tanner Bank buoy reports for one hour. Top: bars of wave energy at each wave period, with one hump around 8 seconds and a bigger one around 12 seconds. Bottom: for each period, a dot for the average direction the waves come from and a bar for how spread out it is, mostly from the west-north-west and turning toward the south for the longest periods" width="900" >}}

*One hour at the Tanner Bank buoy. Top: how much energy there is in waves of each period. Bottom: where the waves of that period come from, on average, and how spread out they are. The buoy reports four numbers about direction for each period. I only drew the two that are easy to read.*

You can already guess at two swells from the two humps in the top chart, one around 8 seconds and a bigger one around 12. What I want in the end is a short list like "1.5 m at 12 seconds from the west-north-west". Getting there takes three steps.

### a. From the buoy's numbers to a map

First I turn those numbers into a map of the sea: how much energy arrives from each direction, at each period. On the map every swell is a blob. The surface in the animation at the top is this same map, in 3D.

Why not skip the map and just split the humps in the top chart? I tried. It works when the swells have different periods. But two swells with the same period coming from different directions make one single hump, and the buoy's average direction just points somewhere between the two.

The catch is that the buoy only gives an average direction and a spread, so drawing a full map means filling in the blanks, and how you fill them in matters a lot. The usual method (called "two-pole", from Lygre and Krogstad) tends to draw one swell as two narrow beams side by side, which then get counted as two smaller swells. A less common one (from Kobune and Hashimoto) draws the smoothest map that fits the buoy's numbers, and only shows two swells when the numbers really need two.

{{< image_center src="assets/tanner_bank_viridis.png" alt="Three circular maps of wave energy at the Tanner Bank buoy with numbered swells: four in the forecast model, five from the two-pole method on the buoy data, three from the smoothest-shape method" width="1000" >}}

*Maps for the same hour as the chart above. Read each one like a compass: the angle is where the waves come from, and longer periods are closer to the centre. The forecast model is on the left for reference. The other two are drawn from the same buoy numbers. In the middle, the two-pole method splits both the 12-second swell and the 8-second swell in two. On the right, the smoothest-shape method shows each of them as one swell.*

To find out which one to trust I needed a case where I know the right answer. The forecast model publishes its own full map at each buoy. So I took about 5,600 of those from 2026, boiled each one down to what a buoy would report, rebuilt the map both ways, and checked whether I got the original swells back.

| | No map, period only | Two-pole map | Smoothest-shape map |
|---|---|---|---|
| Whole picture right | 25% | 41% | 64% |
| Swells found | 61% | 71% | 84% |
| Made-up swells, per hour | 0.81 | 0.53 | 0.24 |
| Main swell off by over 20% | 22% | 27% | 11% |

The smoothest-shape map wins on every line, so that's the one to use. The two-pole map showed a pair of swells at the same period in 21% of cases, when the truth had one in 2.5%.

### b. From the map to separate swells

Next I cut the map into swells. I treat it like a landscape where energy is height. Every hill is one swell, and the border between two swells runs along the valley between them. Each hill then becomes one line in the list: a height, a period and a direction. Those are the numbered outlines in the maps above.

This way of cutting is called a watershed. I also tried five off-the-shelf clustering algorithms in its place.

{{< image_center src="assets/clustering_viridis.png" alt="Seven heat maps of the same model wave map at Cape San Martin. Rings mark the four swells the model lists. Stars mark the swells reported by watershed, HDBSCAN, mean shift, Gaussian mixture, DBSCAN and k-means, each with its height and its score" width="1000" >}}

*One example hour at Cape San Martin. Rings are the swells the model lists and stars are what each method found. The watershed is the only one that gets all four.*

Over about 2,800 hours, the watershed found 72% of the swells the model lists and the others found between 51% and 60%. It's also much faster. I think the reason is that a swell is a hill, and the watershed is the only one of the six that actually looks for hills. Fair warning: the model builds its own list with a similar method, so this test is tilted in the watershed's favour.

### c. From one hour to the next

Last step. Once I have the swells for each hour, I link them from one hour to the next by period and direction. That way a swell keeps its identity as it arrives and fades, and the list doesn't reshuffle every hour. That's what the labels in the animation are doing. Compared with just ranking the swells by size each hour, it halves how often the top three change.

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

I started with just the 48-hour fade (blue). Then I found that combining it with a long-term correction, one fixed factor per buoy learned from the past month (orange), gives the best results at every range (green).

A few other things I checked:

- Correcting swell by swell really is better than one factor for everything. It removes 16% of the per-swell error against 4%.
- A fixed factor per period band fixes the "long swell comes in low" problem on average: three to five days out, 14% low becomes about right. It barely improves any single forecast though. That far out, the error is mostly the swell showing up earlier, later or bigger than predicted, and a fixed factor can't help with that.
- A buoy's correction works about half as well at a neighbouring buoy as it does at home. What matters is exposure more than distance: it carries over between two open-coast sites, and not from an open one to a sheltered one.

## What it looks like on one forecast

{{< image_center src="assets/one_forecast_total_and_swells.png" alt="Three line charts over five days at the San Clemente Basin buoy. The top one shows total wave height, the two below show a west-northwest swell and a south swell separately. In each, a dashed line is the model forecast, a green line the forecast with the buoy correction, and dots what the buoy then measured. The dashed lines sit below the dots and the green lines run through them" width="900" >}}

*One five-day forecast at the San Clemente Basin buoy, from 7 June 2026. Dashed is the model alone, green is with the combined correction (the green curve in the chart above), and the dots are what the buoy measured afterwards. The top panel is all the swells together. The two below are the two main swells on their own: a short-period swell from the west-northwest, and a long-period swell from the south that shows up a day and a half in.*

Each swell gets its own correction, built the same way as for the total: what the buoy said recently, fading into a factor learned over the past month for swells of that period.

The model was too low on both swells, but not by the same amount: 26% on the first and 14% on the second. Correcting them separately handles that. One factor for everything would have pushed the south swell too high and left its error where it was. On total wave height, the average miss over the five days goes from 0.50 m to 0.13 m.

This is one of the best forecasts in the whole test, at a buoy where the model had been running low all month. A typical forecast gains much less.

## Caveats

All of this is scored at buoys and not at the beach, because that's where the measurements are. About half of the buoys only have 45 days of archived data. The known-answer tests use the model's own maps, which are cleaner than the real ocean. And the bias chart compares the model's swells with swells I cut out of the buoy data myself, so some of that bias could be mine.

## Data and references

Buoy data comes from NOAA's National Data Buoy Center and the forecasts from NOAA's GFS-Wave.

- A. Lygre and H. E. Krogstad, "Maximum entropy estimation of the directional distribution in ocean wave spectra", *Journal of Physical Oceanography*, 1986.
- K. Kobune and N. Hashimoto, "Estimation of directional spectra from the maximum entropy principle", *Proc. 5th OMAE Symposium*, 1986.
- J. L. Hanson and O. M. Phillips, "Automated analysis of ocean surface directional wave spectra", *Journal of Atmospheric and Oceanic Technology*, 2001.
