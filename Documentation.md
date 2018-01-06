Structure:
* **classifier**: Contains all code relevant for classification and the BagOfWord model, such as vocabulary creation, ToWordVector, NaiveBayes, Evaluation etc.

* **features**: Contains the abstract and concrete Feature-Type classes and the Features container class, where all the features are implemented.

* **pipeline**: Contains an interface and implementation for the pipeline pattern

* **preprocessing**: Is where all the preprocessing steps are implemented

* **sentimentAnalysis**: Baseline functionality such as SentiWordNet polarity extraction, average review polarity calculation etc.

* **utils**: Several helper classes like the Review collection, FileReader etc.