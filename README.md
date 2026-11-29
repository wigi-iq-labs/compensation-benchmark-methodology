# Compensation Benchmark Methodology

This reference method describes how a future compensation study can calculate p25, p50 and p75 for comparable observations. The [Q4 2026 public dataset](https://doi.org/10.5281/zenodo.24643471) supplies published asking ranges. Computing percentiles requires underlying observations.

## Comparable cohorts

Group observations by role, seniority, market, engagement type, currency and time window. Deduplicate repeated observations for the same subject and period before aggregation. Record the observation window and cohort size, and suppress cohorts below a documented minimum size.

Annual FTE and monthly B2B must retain their original units. When a B2B annual-equivalent is needed, multiply the monthly rate by explicitly assumed paid contract months per year. State exclusions such as bonuses, equity, benefits and taxes. Convert currency only with a documented rate, source and date. Report both engagement types separately, even when an annual-equivalent display is provided.

## Percentiles

Within each cohort and compensation measure, sort observations from lowest to highest. For percentile p between 0 and 1 and n observations, calculate rank (n − 1) × p. Interpolate between the adjacent observations when rank is fractional. Report p25, p50 and p75 for p values 0.25, 0.50 and 0.75. Publish the cohort definition, count, period, currency and calculation method with the results.

## Timezone overlap

Use named IANA timezones and each party’s declared working hours. Convert windows to UTC for each working day in the comparison period so daylight-saving differences are reflected. For each day, divide shared hours by the requested overlap, cap at 1, then average across the requested working days. Report the date range and required overlap in hours. Record missing hours as missing data and keep the overlap score separate from compensation percentiles.

[Wigiwork role directory](https://wigiwork.com/roles)
