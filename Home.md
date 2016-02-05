# Summary

## warmup.py

![](https://github.com/mjw6/iXperienceCodingChallenges/blob/master/warmup.png)

## battery.py

I took a couple basic steps here to classify the data. First I looked at a scatterplot to visually understand the shape of the data (since it's two-dimensional). Then, seeing a linear function until a threshold where the battery would not charge any longer followed by a flat horizontal line, I divided the data into two sections:
If the battery was charged < threshold:
predict using linear model (regression)
If the battery was charged >= threshold:
predict using fixed max_charge value

![](https://github.com/mjw6/iXperienceCodingChallenges/blob/master/battery.png)

## classifier.py

I am unable to attach a useful screenshot from hacker rank here because I do not pass their speed requirement. While I've only spent 3-4 hours on this project to this point (not including waiting on run-time), I'm a bit crunched for time with getting my thesis going, another independent project, and courses starting up. If you are looking for something more than what I have submitted, let me know and I'll spend some more time on it, but I thought I'd try to submit at first.

On the input00.txt file I had a 35% accuracy (not particularly strong).

Some improvements I would make to improve speed and accuracy:
- a more robust feature set. Right now I just use the top 2000 words in the training document, where "words" are defined by the nltk word_tokenize function. I could be more careful here about which words I choose, and using context-features to combine some words as well.
- trying more classifiers. I use a Naive Bayes classifier here and tried a Decision Tree as well, but there are a number of other classifiers baked into nltk and sklearn that would be worth a try (i.e. Random Forest - requires a bit of tuning)
- Looking for inefficiencies in the code. I'm sure there are loops I'm running that could be done in a way that is faster in python.


