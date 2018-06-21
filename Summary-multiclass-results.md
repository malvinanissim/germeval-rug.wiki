
| MULTICLASS EMBEDDINGS| |  |  | |
| ------------- |------------- | ------------- | ------------- |------------- |
| Classifier  | Accuracy| Fscore | embeddings | Profanity
|  Class-weighted SVM | 0.732 |0.421  | 52D De Twitter embeddings
|  Class-weighted SVM | 0.7260 |0.427| 0.711| 52 d TW + 52d WIKI FeatUnion | 0.500   0.029   0.0560
|  Class-weighted SVM  |  0.730 | 0.419| 52d WIKI
|  Class-weighted SVM | 0.732 | 0.421| 52d PCA WIKI+Hate




| MULTICLASS FEATURES | |  |  | |
| ------------- |------------- | ------------- | ------------- |------------- |
| Classifier  | Accuracy| Fscore | Feature | Profanity
|  SVM  | 0.709| 0.332 | tfidf-weighted unigrams
|  SVM  | 0.706| 0.332  | preprocessing
|  SVM  |  0.689|  0.402 |  CountVectorizer + simple preprocessing | 0.200   0.0235   0.0421
|  SVM  | 0.730|  0.416 |  sp + word uni & bigrams + char n-grams in range (3,7) (all unweighted)
|  Class-weighted SVM  |  0.730|  0.416  |   sp + word uni & bigrams + char n-grams in range (3,7)
|  Class-weighted SVM  |  0.731|  0.415 | above + binary setting CountVectorizer
|  Class-weighted SVM  |  0.731|  0.418| s. above + non-binary setting vectorizer + German stop word list
|  Class-weighted SVM  |  0.731|  0.420| s. above + normalising user names
