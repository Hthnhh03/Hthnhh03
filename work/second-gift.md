[← Back to Hà’s profile](https://github.com/Hthnhh03)

<img align="right" width="24%" src="../assets/second-gift.webp" alt="Second Gift, a donor retention study">

# Second Gift

*Team project · Data analytics*

Our team studied a specific question about donor retention. **Which first-time donors are likely to give again within twelve months?** We compared predictive models and examined how much they relied on the year of the first gift.

## A calendar can fool a model

Consider two imaginary donors. Both have made one donation and neither has given again by the date we extract the data.

| Donor | Time since first gift | What we know |
| --- | --- | --- |
| A | 14 months | No second gift within twelve months. |
| B | 2 months | Ten months remain in the observation window. |

Giving both people the same negative label would turn a lack of observation time into an apparent difference in behaviour.

## What I’d check before using the predictions

1. Make sure every negative example has a full twelve months of follow-up.
2. Compare models with and without the year of the first gift. A year can capture changes in campaigns or in how data was collected.
3. Test on a later group of donors whose outcome window has closed.

A useful follow-up would be to test an outreach strategy with a comparison group. Predicting who is likely to give again and measuring who responds to outreach are two different questions.

<sub>This example is illustrative. No donor records or client results are shared here.</sub>
