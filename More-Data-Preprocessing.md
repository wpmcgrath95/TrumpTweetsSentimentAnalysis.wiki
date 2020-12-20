## Encoding 

As part of the data processing, I encoded __two categorical predictors__: 
> Note: I will go into more details on the next page.
   - **topic** = _5 topics_ that I gathered from my Latent Dirichlet Allocation ([LDA](https://medium.com/@yanlinc/how-to-build-a-lda-topic-model-using-from-text-601cdcbfd3a6)) model
      - News/Fox News/CNN, 
      - Trump/Great/President
      - Fake News/Things Trump Wants to Change as President
      - America/Campaign
      - MAGA/Golf

   - **day of the week** = _all 7 days_

I used [OneHotEncoding](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.OneHotEncoder.html) to turn these two categorical predictors into discrete predictors.

![](https://github.com/wpmcgrath95/TrumpTweetsSentimentAnalysis/blob/data_and_feat_engineering/plots/ohe.png)

![](https://github.com/wpmcgrath95/TrumpTweetsSentimentAnalysis/blob/data_and_feat_engineering/plots/ohe_2.png)


