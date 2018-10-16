10/11 (.5 hours): Discussed project ideas with Professor Park. He suggested I work on emotional/sentiment analysis, which may help me improve my work later with chatbots and conversational technology.

10/15 (1.5 hours): Prof. Park sent me a paper about [DepecheMood++: a Bilingual Emotion Lexicon Built Through Simple Yet Powerful Techniques](https://arxiv.org/pdf/1810.03660.pdf). I read the paper and found a few interesting ideas for my project:
* the authors of this paper found that using a word cutoff frequency of ten in the their lexica improved results. I wonder whether this effect could be reproduced in other lexica?
* the authors also found that "for  English... tokenization  suffices, and further stages in the pre-processing pipeline do not significantly contribute to the generated lexicon precision." It might be worth testing this on other lexica.
* Lastly, and most intriguing to me, the authors discussed embeddings, or "dense and continuously valued vectorial representations of words," and their potential to improve on existing lexica:
> "We propose a technique we call embedding expansion, that aims to expand lexica vocabulary by means of a word embedding model.  The idea is to map words that do not originally appear in a certain lexicon to a word that is contained in the aforementioned lexicon.

Trying to implement this final idea, I think, would make an excellent project.

I have also emailed the authors of the paper to ask their input. If I don't hear back by Friday, perhaps I will go forward with the embedding expansion. In the meantime, I'll do some research.

