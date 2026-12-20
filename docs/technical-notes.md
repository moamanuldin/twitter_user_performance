# Twitter analysis notes

Static review of the notebook source at `7669a617`. No account data or numerical results were verified.

## Data flow and privacy

1. The notebook combines two input files, `tweet_activity_first.csv` and `tweet_activity_second.csv`, and writes `tweets_merged.csv`.
2. It counts literal hash characters in the text field. Repeated symbols and URL fragments can inflate the count. Missing text can interrupt this step.
3. It drops columns by position and overwrites the merged file. If execution stops after the first write, text or identifiers may remain on disk. A changed column order can also leave unexpected fields in the output.
4. The zero-count subset is compared with the larger analysis sample. The reported summary does not establish which individual metric supports the written conclusion.

## Checks before reuse

Use a separate working directory with synthetic inputs only. Confirm the expected column names, inspect duplicate identifiers before discarding them, and explicitly select safe output columns. Keep raw inputs and saved outputs outside the repository.

The original row combination uses `DataFrame.append`. A modern port could use `pd.concat`. This change has not been made.

For each group, compare the number of posts, median impressions per post, and total engagements divided by total impressions where the denominator is positive. Keep likes and retweets separate to avoid counting overlapping actions twice. Test missing text, zero impressions and a group with no posts.
