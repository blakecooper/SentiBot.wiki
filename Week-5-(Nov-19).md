**11/12 (2.5 hours):** This week's work is all about _embedding expansion_--word and character vector representations designed to match OOV words with words in the lexicon in order to improve the accuracy of the sentiment response.

Today I read about how to implement embeddings (Mikolov 2013, Wieting et al. 2016, Bjanowski and Grave 217) as well as documentation on Gensim, a NLP Python library with a word vector implementation. I also began drafting the paper/poster in Overleaf.

**11/13 (1.5 hours):** Set up gensim and wrote the code to look for a suitable replacement for OOV words using word vectors. I still need to do some testing before I run the output script though, because I'm not certain it's working right.

**11/17 (7.5 hours):** Improved the tokenizer (specifically, I learned that nltk has a Twitter-specific tokenizer, which worked perfectly!), then improved the word embedding implementation.

I then moved onto the character embedding implementation. This is proving difficult. First of all, the Cao's code hasn't been updated since the article came out in 2016, and so relied on old versions of Keros and Tensorflow. Also, this is my first experience with Keros and Tensorflow, so any errors they're throwing are causing me problems. If the Cao framework worked as expected there wouldn't be an issue, but as it is I'll have to keep troubleshooting.

Time is getting tight, however... only one more week of work to put into this project! It's possible I won't be able to implement the character vectors in that time, but at least I will have reproduced and demonstrated the claim about word vectors from Araque et al.