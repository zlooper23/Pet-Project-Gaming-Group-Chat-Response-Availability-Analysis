# Group Chat Game Invites Data Analysis

This repository contains a Jupyter Notebook analyzing group chat activity from `PlayInvites_Dataset.csv`. The analysis focuses on invitation frequencies across days of the week, member response rates, message read/response times, visual participation patterns, and Apriori association rule mining to predict invitation outcomes

## Prerequisites & Libraries

The notebook requires Python 3 and the following packages:

* `pandas`
* `numpy`
* `matplotlib`
* `apyori`
* `datetime`

## Dataset

The script expects a CSV file named `PlayInvites_Dataset.csv` in the root directory containing the following columns:

* `Invite_ID`: Unique identifier for each game invitation
* `Friend_ID`: Identifier for the group member (`A`, `B`, `C`, `D`, `E`)
* `Sender`: Identifier of the member who sent the invite
* `Weekday`: Day of the week the invite was sent (`Monday` through `Sunday`)
* `Date`: Date of the invitation
* `Time_Sent`: Timestamp indicating when the invite was sent
* `Response`: Member's reply status (`Yes`, `No`, or `No Response`)
* `Minutes_To_See`: Time elapsed (in minutes) before the member viewed the message
* `Minutes_To_Respond`: Time elapsed (in minutes) before the member replied to the message 

---

## Functions Reference

### Response Rate Analysis

* **`get_response_percentages(df, friend_id)`**
  Filters the dataset for a specific `friend_id` and prints the percentage breakdown of `"Yes"`, `"No"`, and `"No Response"` statuses relative to their total messages

* **`invites_per_weekday(df)`**
  Iterates through the week (`Monday` to `Sunday`) and prints the total count of unique `Invite_ID` entries sent on each day

* **`get_response_percentages_by_weekday(df, weekday)`**
  Filters the dataset for a given `weekday` and prints the percentage distribution of `"Yes"`, `"No"`, and `"No Response"` across all messages sent on that day

### Read & Response Speed Analysis

* **`filter_received(df)`**
  Returns a copy of the DataFrame excluding rows where `Sender == Friend_ID`. This prevents self-sent invites (which are read and answered immediately) from skewing response time metrics

* **`avg_time_to_see(df, group_col="Friend_ID", exclude_sender=True)`**
  Calculates and prints the seen count, mean minutes to see, and median minutes to see grouped by `group_col` (defaults to `"Friend_ID"`, also supports `"Weekday"` with chronological sorting). Calls `filter_received(df)` by default when `exclude_sender=True`

* **`avg_time_to_respond(df, group_col="Friend_ID", exclude_sender=True)`**
  Calculates and prints total invites received, total responses, mean minutes to respond, median minutes to respond, and overall response rate percentage grouped by `group_col`. Excludes self-sent invites by default when `exclude_sender=True`

### Data Visualization

* **`plot_response_counts(df, column, responses)`**
  Generates and displays a `matplotlib` bar chart showing the frequency of specified response types (passed as a list in `responses` -> `["Yes"]`) grouped by any target `column` (such as `"Weekday"`, `"Friend_ID"`, or `"Date"`). Automatically handles chronological ordering for dates and weekdays

### Feature Engineering & Discretization

* **`bin_time(time_val)`**
  Extracts the hour from a `Time_Sent` string or time object and discretizes it into categorical periods: `Time_Morning` (`05:00`–`11:59`), `Time_Afternoon` (`12:00`–`18:59`), or `Time_Night` (`19:00`–`04:59`). Returns `np.nan` for missing values

* **`bin_speed(series, prefix)`**
  Discretizes continuous minute durations (`Minutes_To_See` or `Minutes_To_Respond`) into categorical speed buckets with a custom prefix: `<prefix>_Quick` (`< 10` mins), `<prefix>_Moderate` (`10`–`60` mins), or `<prefix>_Late` (`> 60` mins)

### Association Rule Mining (Apriori)

* **`interpret_apyori_output(association_results)`**
  Parses raw `apyori` relation records for itemsets containing two or more elements, structuring each rule's `antecedent`, `consequent`, `support`, `confidence`, and `lift` into a dictionary keyed by itemset tuples

* **`run_apriori_analysis(df)`**
  Converts the discretized categorical DataFrame (`df_cat`) into non-null transaction lists, runs the Apriori algorithm (`min_support=0.05`, `min_confidence=0.50`, `min_lift=1.2`), parses results via `interpret_apyori_output()`, and prints rules whose single consequent predicts an `Outcome_` status (`Outcome_Yes`, `Outcome_No`, or `Outcome_NoResponse`)