# Coronavirus Hashtags on Twitter in 2020

I used a MapReduce-style pipeline in Python to count how coronavirus hashtags
were used in every geotagged tweet from 2020 (366 daily files).

**How it works**
- `src/map.py` counts hashtags per language and country for one day. `run_maps.sh` runs all 366 days in parallel with `nohup` and `&`.
- `src/reduce.py` adds the daily counts into yearly totals.
- `src/visualize.py` makes the bar graphs.
- `src/alternative_reduce.py` makes the line plot over time.

## Results

**#coronavirus by language**
![](img/reduced.lang_coronavirus.png)

**#coronavirus by country**
![](img/reduced.country_coronavirus.png)

**Korean hashtag by language**
![](img/reduced.lang_korean.png)

**Korean hashtag by country**
![](img/reduced.country_korean.png)

**Hashtag usage over time**
![](img/alternative_reduce.png)

## Findings

#coronavirus was mostly English and from the US. The Korean hashtag was almost
all Korean tweets from South Korea. #coronavirus and #covid19 peaked in
mid-March 2020, while #flu and #sick stayed flat all year.
