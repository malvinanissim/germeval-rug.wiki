Important Dates  

Schedule

    March 2018: Release of Sample Data
    March 19, 2018: Registration opens
    April 2018: Release of Training Data
    July 3, 2018: Registration deadline
    July 17, 2018: Release of Test Data
    August 7, 2018: Submission of System Runs and System Description papers
    August 14, 2018: Feedback on System Description papers
    August 21, 2018: Final Submission of System Description papers
    September 21, 2018: Workshop co-located with KONVENS-2018

BINARY CLASSIFICATION

| 		|		|   |OFFENSE  |  || |OTHER ||  ||
| ------------- |------------- | ------------- | ------------- | ------------- |------------- |------------- | ------------- |------------- |------------- | ------------- |
| Classifier  | Accuracy| Fscore | Pred | Rec | F-score | |Pred | Rec | F-score | embeddings |
|  SVM  | 0.779 |0.712   | 0.740 | 0.580   | 0.639 | | 0.805 | 0.881 | 0.841 | 52d TW
|  SVM  | 0.7789 |0.739 | 0.711| 0.578   | 0.637| | 0.804| 0.881| 0.840 | 52 d TW + 52d WIKI FeatUnion
|  SVM  | 0.778 | 0.739| 0.710225   | 0.579399  | 0.638007   || 0.804581 | 0.879839 | 0.840497 | 52d WIKI
|  SVM  | 0.778 | 0.739| 0.709   | 0.580  | 0.638  || 0.805 | 0.879|  0.840 | 52d PCA WIKI+Hate



| 		|		|   |OFFENSE  |  || |OTHER ||  ||
| ------------- |------------- | ------------- | ------------- | ------------- |------------- |------------- | ------------- |------------- |------------- | ------------- |
| Classifier  | Accuracy| Fscore | Pred | Rec | F-score | |Pred | Rec | F-score | feature|
|  SVM  | 0.744| 0.674 |    0.732  |   0.379| 0.499   | | 0.746 | 0.925 |  0.830 | tfidf-weighted unigrams
|  SVM  | 0.748| 0.663 |    0.732|  0.401| 0.518   | | 0.752 |  0.929|  0.828 | preprocessing
|  SVM  | 0.742|  0.698 |    0.642| 0.534| 0.582   | | 0.782 |   0.848|  0.813 | CountVectorizer + simple preprocessing
|  SVM  |  0.770|  0.728 |    0.700|0.557| 0.620   | | 0.796 |   0.878|   0.835 | sp + word uni & bigrams + char n-grams in range (3,7) (all unweighted)
|  Class-weighted SVM  |  0.770|  0.728 |    0.700|0.557| 0.620   | | 0.796 |   0.878|   0.835 |  sp + word uni & bigrams + char n-grams in range (3,7)
|  Class-weighted SVM  |  0.771|  0.729|    0.701|0.560| 0.622   | | 0.797 |   0.878|   0.835 |  above + binary setting CountVectorizer
|  Class-weighted SVM  |  0.770|  0.729|    0.700|0.560| 0.622   | | 0.797 |   0.877|   0.835 |  s. above + non-binary setting vectorizer + German stop word list
|  Class-weighted SVM  |  0.776|  0.736|    0.707|0.575| 0.634   | | 0.803 |   0.879|   0.839 |  s. above + normalising user names


