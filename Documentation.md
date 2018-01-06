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
1. Generate a new BagOfWord vocabulary and feed it all training data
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

# Pipeline
Since most steps required to perform the sentiment analysis are be composed as chains of function calls, we have implemented most functionality following a **pipeline-design pattern**, which can be used as shown in the following example:

```
PipelineFactory<String, List<String>> preprocessingChain = PipelineFactory
    .start(Preprocessing.negationFilter)
    .append(Preprocessing.luceneTokenizer)
    .append(Preprocessing.stopwordFilter)
    .append(Preprocessing.porterStemmer);
```

New steps can be easily added by implementing the following interface:

```
public interface Pipe<T, U> {
    public U process(T input) throws Exception;
}
```

When building function chains, make sure that the order, in which you add the steps, makes sense regarding the argument types. Some prebuilt preprocessing require a plain string while others require an already tokenized `List<String>` and must be added after the tokenizer!

# Features
Add new features by calling the `addFeature` method on the `Features` object and pass it a Feature object.

There are currently 3 Feature-types:

* NominalFeature
* NummericFeature
* BagOfWordFeature (is used internally by the BagOfWord model)

The nummericFeature requires the following arguments:
* a name (which will be the name of the resulting weka attribute)
* a lambda expression that receives the review text as a string and returns a double that determins the features value

Example of a feature that simply counts the length of the review:

```
 // Review-Length-Feature
 this.addFeature(new NummericFeature("reviewLengthFeature",
     (review) -> {
        return (double) review.length();
     }
 ));
```

Within the function, you can use chains as mentioned above, to describe the feature.

When adding new feature types, make sure they extend from the abstract base class ``Feature`:

```
public abstract class Feature<T> {
   public Attribute attr;
   public String name;
   public Function<String, T> fxDetermine;        // this function will calculate the value of a feature

   public Feature(String name, Function<String, T> fx){
       this.name = name;
       this.fxDetermine = fx;
   }

    public void addToFeatureVector(ArrayList vec){
        vec.add(this);
    }
    public T determineValue(String review){
        return fxDetermine.apply(review);
    }
}
```

# Preprocessing & caching
When writing new preprocessing / Processing steps, it's important to write caches because all features are initially passed the unprocessed review text and might require different pre-processing to be done to it. However, some pre-processing steps might be performed multiple times on the same input and should therefore be cached for performance reasons. 

Example of the posTagger, which returns a `Pair` of two String-lists:

```ConcurrentMap<Integer, Pair<List<String>, List<String>>> cache = new ConcurrentHashMap();```

Within the `process` function, make sure to first check if the input is present in the cache:

        if(this.cache.containsKey(input.hashCode()))
            return this.cache.get(input.hashCode());

        // do the processing if not cached

        // add the result to the cache:
        this.cache.put(input.hashCode(), res);

# Vocabulary Generation
Current implementation:
* For every training review, iterate through all the tokens, 
* Check if the token has an absolute polarity of >= 0.25 according to SentiWordNet, if yes, add it to the positive or negative hashMap
* Merge both HashMaps into a single HashMap
* Order the vocabulary by the number of occurrences and limit it to n words

```
    public Map<String, Integer> sortAndLimit(Map<String, Integer> map, int n){
        return map.entrySet()
                .stream()
                .sorted(Collections.reverseOrder(Map.Entry.comparingByValue()))
                .limit(n)
                .collect(
                        toMap(Map.Entry::getKey, Map.Entry::getValue, (e1, e2) -> e2,
                                LinkedHashMap::new));
```

After the vocabulary has been generated - use the ToWordVector function to vectorize reviews.

Important: ToWordVector is the counterpart of NGramVocabularyBuilder! Within ToWordVector, always use the same NGramTokenizer returned by `NGramVocabularyBuilder.getTokenizer()` to make sure they are not using different dimensions. Also make sure that the tokenization chains use the exact same preprocessing filters in both ends.