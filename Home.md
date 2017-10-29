### **SENTIMENTAL ANALYSIS ON TWITTER TWEETS**


**ABSTRACT:**

In today’s world, Social Networking websites like Twitter, Facebook, Tumbler, etc., plays a very significant role. Sentiment Analysis is about dealing with identifying and classifying opinions or sentiments expressed in source text. Social media is generating a vast amount of sentiment rich data in the form of tweets, status updates, blog posts etc. Sentiment analysis of this user generated data is very useful in knowing the opinion of the crowd. Twitter sentiment analysis is difficult compared to general sentiment analysis due to the presence of slang words and misspellings. The maximum limit of characters that are allowed in Twitter is 140.

**IMPORTANCE OF SENTIMENTAL ANALYSIS:**

* Sentiment analysis is a process of determining whether a piece of writing is positive, negative or neutral.
* Sentiment analysis is also known as opinion mining, diving the opinion or attitude of a speaker.
* A common use case for this technology is to discover how people feel about a particular topic.
* It is classification of the polarity of a given text in the document, sentence or phrase.

**PURPOSE OF CHOOSING TWITTER:**

* Twitter is a micro blogging platform where anyone can read or write short messages which are called as Tweets. 
* The amount of data accumulated on twitter is very huge. This data is unstructured and written in natural language. 
* Twitter Sentimental Analysis is the process of accessing tweets for a particular topic and predicts the sentiment of   these tweets as positive, negative or neutral with the help of machine learning.

**USES OF SENTIMENTAL  ANALYSIS:**

* It is useful in industries like film industry etc.
* Opinion of the mass is important.
* Political party may want to know whether people support their program or not.
* Before investing into a company, one can leverage the sentiment of the people for the company to find out where it stands.
* A company might want find out there views of its products.

**PRE-REQUISITIES:**

1. pip3 install tweepy
2. pip3 install textblob
3. pip3 install nltk
4. In terminal python3

*   import nltk
*   nltk.download(“stopwords”)
*   nltk.download(“punkt”)

**Search API of Twitter**

The Twitter Search API is part of Twitter’s REST API. It allows queries against the indices of recent or popular Tweets and behaves similarly to, but not exactly like the Search feature available in Twitter mobile or web clients, such as Twitter.com search. The Twitter Search API searches against a sampling of recent Tweets published in the past 7 days.
Before getting involved, it’s important to know that the Search API is focused on relevance and not completeness. This means that some Tweets and users may be missing from search results. If you want to match for completeness you should consider using a Streaming API instead.



**LIBRARIES USED:**

**TEXT BLOB:**

 TextBlob is a Python (2 and 3) library for processing textual data. It provides a simple API for diving into common natural language processing (NLP) tasks such as part-of-speech tagging, noun phrase extraction, sentiment analysis, classification, translation, and more. The sentiment property returns a named tuple of the form Sentiment (polarity, subjectivity). The polarity score is a float within the range [-1.0, 1.0]. The subjectivity is a float within the range [0.0, 1.0] where 0.0 is very objective and 1.0 is very subjective. 
TextBlob will attempt to detect the language. You can specify the source language explicitly, like so. Raises Translator Error if the TextBlob cannot be translated into the requested language or Not Translated if the translated result is the same as the input string.
Text blob contains analysed data sets which has positive and negativity based on polarity range which helps for the users to find  polarity and subjective when sentence is given.    
 
**TWEEPY**:

With tweepy, it's possible to get any object and use any method that the official Twitter API offers.

**NLTK (Natural Language Toolkit):**

Natural Language Processing with Python provides a practical introduction to programming for language processing. Written by the creators of NLTK, it guides the reader through the fundamentals of writing Python programs, working with corpora, categorizing text, analyzing linguistic structure, and more.

**nltk.corpus**:

nltk.corpus package automatically creates a set of corpus reader instances that can be used to access the corpora in the NLTK data package. Section Corpus Reader Objects ("Corpus Reader Objects") describes the corpus reader instances that can be used to read the corpora in the NLTK data package.

**Word Tokenizer:**

Tokenizers are used to divide strings into lists of substrings. For example, Sentence tokenizer can be used to find the list of sentences and Word tokenizer can be used to find the list of words in strings.

**Stop words:**

Stopwords are words that are generally considered useless. Most search engines ignore these words because they are so common that including them would greatly increase the size of the index without improving precision or recall. NLTK comes with a stopwords corpus that includes a list of 128 english stopwords.

**PROCESS:**

* Taking sentiment analysis into consideration tweets will analyzed that users post on Specific Topic.
* Using Tweet API we will be Searching on Particular topic which is tweeted by each and every individual.
* Run a search for users similar to find people button on Twitter.com, the same results return by people search on twitter.com by using API.
* Tweets will be verified word to word so that it will give result about the tweet whether it is positive or negative or neutral.
* Polarity will be looking after this and if there increases more than 1.0 then it will be treated as positive else negative.
* Next  is finding the emotions

. word list is to be collected which consists of emotions like happy  ,sad, angry, surprise ,love.

. Data cleaning is to be done  for the words which we got from tweets.
Eg: I am tired.   

After cleaning ( tired ) only that word is considered.

. under which emotion does it comes will be verified and gives the output which kind of emotion it is.





