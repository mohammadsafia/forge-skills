# Charts that don't lie

## Baseline: bars start at zero

Problem: a truncated axis turns a 4% gain into "+400%" (or 2 points of approval into a landslide; a dashboard with bars starting at 90 makes W8/W3 look 4x when it is 1.08x).

1. Bar charts start at zero. No exceptions — bars encode length.
2. Line charts may skip zero, but label the axis start clearly.

- [ ] Every bar chart's value axis starts at 0
- [ ] Any non-zero line-chart baseline is labelled

_Source: reels [3087307248136449](https://www.facebook.com/reel/3087307248136449), [2112714999632984](https://www.facebook.com/reel/2112714999632984)_

## Match the chart to the question

1. Compare values → bar chart.
2. Change over time → line chart.
3. Avoid pie charts; they break past 5 slices because the eye can't rank angles.
4. The question picks the chart, not taste.
5. Past 5 series, a chart stops answering (12 lines, 0 answers). Switch to a sortable table (name, trend sparkline, value, change) or small multiples.

- [ ] Bars for comparison, lines for time
- [ ] No pie with more than 5 slices
- [ ] ≤ 5 series per chart; otherwise sortable table / small multiples

_Source: reels [3087307248136449](https://www.facebook.com/reel/3087307248136449), [2112714999632984](https://www.facebook.com/reel/2112714999632984)_

## Color is encoding, not decoration

1. Categorical palette for groups, sequential for magnitude/scale, diverging for above/below a midpoint.
2. One accent for the point you're making; everything else goes gray (e.g. Pro plan in teal, the other four plans gray). Five plans in five bright colors means nothing stands out.

- [ ] Palette type matches data type
- [ ] One highlighted series, the rest neutral

_Source: reels [3087307248136449](https://www.facebook.com/reel/3087307248136449), [2112714999632984](https://www.facebook.com/reel/2112714999632984)_

## Strip chartjunk, label directly

1. Remove heavy grid lines, 3D bars and drop shadows. Maximize Tufte's data-ink ratio: every pixel should be data.
2. Drop the legend box; label each line directly at its end. A legend costs the reader a trip down and back for every line.

- [ ] No 3D, shadows or heavy gridlines
- [ ] Series labelled at line end; no separate legend

_Source: reels [3087307248136449](https://www.facebook.com/reel/3087307248136449), [2112714999632984](https://www.facebook.com/reel/2112714999632984)_

## Aspect ratio: bank to 45°

1. The same data squished flat looks dead; stretched tall it spikes. Size the chart so the important slopes sit near 45° — where the eye reads change best.

- [ ] Main trend slopes roughly 45°, not flat or vertical

_Source: reel [3087307248136449](https://www.facebook.com/reel/3087307248136449)_

## Annotate the spike

1. Put the reason on the peak as a short note on the chart (e.g. "Launch day, Product Hunt") so nobody has to ask in comments why Tuesday jumped.

- [ ] Every notable peak/dip carries an inline annotation

_Source: reel [2112714999632984](https://www.facebook.com/reel/2112714999632984)_
