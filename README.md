# Twitter Sentiment Analysis

This fork of the [original hashtag analysis project](https://github.com/I-am-sayantan/public-sentiment-analysis-based-on-twitter-hashtags) compares how three sentiment methods score the same tweets and how those scores vary over time.

**Stack:** Python · pandas · NLTK · VADER · TextBlob · SentiWordNet

## Results

In the saved run, the combined method labeled **6,692 of 8,936 morning tweets (74.9%)** positive, compared with **5,818 of 8,084 evening tweets (72.0%)**. These percentages describe the sampled tweets and depend on the scoring rules.

## Approach

Open the [sentiment analysis notebook](CONTRIBUTION/Jupyter%20notebooks/Jeevesh_Mahajan.ipynb) to see the preprocessing steps, score distributions and charts.

- **VADER** assigns a compound sentiment score to each tweet.
- **TextBlob** estimates polarity and subjectivity.
- **SentiWordNet** scores words using their senses and parts of speech.

The notebook averages the VADER compound score, TextBlob polarity and SentiWordNet score. A near-zero average can reflect neutral scores or disagreement between methods. The analysis has no human labels for measuring accuracy.

## Quick start

1. Review the [dataset notes](datasets/data.md) and extract the [dataset archive](datasets/datasets.rar).
2. Open the notebook in Jupyter or Colab. If you use local files, skip the Google Drive mount and change the path in `pd.read_csv` to your extracted CSV.
3. Run the setup cells to load the NLP libraries and NLTK resources, then run the analysis cells in sequence.

## Further reading

- [How the dataset was built](BUILDING%20THE%20DATASET/)
- [Other analysis notebooks](CONTRIBUTION/Jupyter%20notebooks/)
- [License](LICENSE)
