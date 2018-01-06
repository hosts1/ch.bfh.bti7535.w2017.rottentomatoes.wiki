## Project Structure:
* **classifier**: Contains all code relevant for classification and the BagOfWord model, such as vocabulary creation, ToWordVector, NaiveBayes, Evaluation etc.
* **features**: Contains the abstract and concrete Feature-Type classes and the Features container class, where all the features are implemented.
* **pipeline**: Contains an interface and implementation for the pipeline pattern
* **preprocessing**: Is where all the preprocessing steps are implemented
* **sentimentAnalysis**: Baseline functionality such as SentiWordNet polarity extraction, average review polarity calculation etc.
* **utils**: Several helper classes like the Review collection, FileReader etc.

## Application:

Since we want to evaluate the result with the k=10 fold cross evaluation, we loop k times and do the following in every iteration:

0. Set-up features and reviews
1. Generate a new BagOfWord vocabulary and feed it all training revies
2. Process all test reviews (add DenseInstance, create a vocabulary vector, determine the feature values)
3. Optimize the features using wekas AttributeSelection algorithm
(4.) optionally: dump the instances as an .arff file for debugging purposes
5. Build a naive bayes classifier with the training data
6. Evaluate the model using the test reviews

```
PipelineFactory<ClassifierArguments, Double> naiveBayesChain = PipelineFactory
    .start(generateNewBagOfWordsModel)      // generate new BoW vocabulary, add features for every NGram
    .append(trainModel)                     // determine feature values for every review document and create weka instances
    .append(processDocuments)               // determine feature values for every review document and create weka instances
    .append(optimizeAttributes)             // use wekas AttributeSelection algorithm to remove redundant features
    .append(dumpToArffFile)                 // save BoW features (after optimization) to disc for debugging
    .append(classifyNaiveBayes)             // naive bayes classification
    .append(evaluateClassifier);            // evaluate model

naiveBayesChain.run(chainArgs)
```

The ClassifierArguments object serves as a container for transporting data through the chain, for example the reviews, features, weka instances etc., and holds some variables as configuration input, for example:

- vectorSize --> the maximum number of words of the vocabulary
- k --> the current iteration of the k-cross-fold evaluation, required to fetch stratisfied reviews from the collection