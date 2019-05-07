# Natural Language Generation
The goal of language generation is to convey a message by predicting the next word in a sentence. Language models can be constructed at a character level, n-gram level, sentence level or even paragraph level. For example, to predict the next word that comes after “I need to learn how to ___”, the model assigns a probability for the next possible set of words which can be “write”, “drive” etc. Recent advances in neural networks such as RNNs and LSTMs have allowed processing of long sentences, significantly improving the accuracy of language models.
https://medium.com/phrasee/neural-text-generation-generating-text-using-conditional-language-models-a37b69c7cd4b

## Markov chains
Markov chains are among the earliest algorithms used for language generation. They predict the next word in a sentence by just using the current word. For example, if a model was trained using only the following sentences: “I drink coffee in the morning” and “I eat sandwiches with tea”. There is 100% chance it would predict “coffee” to follow “drink”, while there is 50% chance for “I” to be followed by “drink” and 50% to be followed by “eat”. A Markov chain takes the relationship between each unique word into consideration to calculate the probability of the next word. They were used in earlier versions of smartphone keyboards to generate suggestions for the next word in the sentence.
https://medium.com/@sebastian.enger/text-content-generation-based-on-markov-chains-a-short-overview-a71fdf246e65

## Recurrent Neural Network (RNN)

## Long Short-Term Memory (LSTM)

## Transformer

# Reference
https://medium.com/sfu-big-data/evolution-of-natural-language-generation-c5d7295d6517

