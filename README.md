# Twitter post performance and hashtag counts

I used a guided Python exercise to explore how impressions, engagements, likes and retweets varied with the number of hash characters in a post. The analysis compares posts with and without a `#` and examines how much each group contributes to overall activity.

## Reading the analysis

[SocialMediaDataAnalysis.ipynb](SocialMediaDataAnalysis.ipynb) combines activity exports, derives a count from post text and plots the metrics using pandas, Matplotlib and Seaborn.

The count includes every literal `#`, including repeated symbols and URL fragments. It can overstate the number of hashtags.

## Reproduction and privacy

The two source exports are absent. The reduced CSV cannot reproduce the original text-processing step. The notebook writes to the same CSV path twice, so rerunning it in place can overwrite the tracked copy of `tweets_merged.csv`. The first write can leave post text and identifiers on disk. Use synthetic inputs in a separate directory for any future checks.

## Interpretation

The narrative about zero engagement needs verification against the individual metrics. A group's share of total activity depends on its size. The analysis cannot establish whether adding hashtags changes performance.

[Technical notes](docs/technical-notes.md)
