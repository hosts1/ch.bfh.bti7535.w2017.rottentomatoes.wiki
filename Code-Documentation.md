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