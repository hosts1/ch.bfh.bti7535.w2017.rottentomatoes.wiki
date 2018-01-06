Welcome to the ch.bfh.bti7535.w2017.rottentomatoes wiki!


Python Example for IMDB Reviews:
http://www.minvolai.com/files/sentiment_analysis.pdf

# action plan based on minvolai
* reduce each review to the list of words
* filter stop words
* base words / lemmatization / stemming
* make features -> positiveness or negativeness
* classifier -> predict positivity

# Team
* Pre-Processing: Yannick
* BagOfWord model & Features: Kevin
* Classification & Weka: Silvan

## libraries
  * WEKA
  * Lucence Tokenizer
  * opennlp maxEntropyPosTagger

## features
  * Average review polarity
  * Average review purity
  * Review length
  * Number of words with high sentiment score
  * Word occurrences (BagOfWord)

## feature ideas
http://ceur-ws.org/Vol-917/SDAD2012_1_Gezici.pdf
https://asso-aria.org/coria/2012/273.pdf