**10/22 (.5 hours):** The goal for this week is to do a thorough literature review and finalize the _Previous Work_ section, while also identifying both the vector embedding methods to test, and corpora/lexica on which to test them. 

I'll be reading and annotating papers each day on my commute, and I've blocked off several larger blocks of time during the week as well. I'll be at a conference in Denver next week (10/29-11/2), so for this week and the next I'll likely only be able to commit the minimum 5 hours per week to this project.</p>

**10/23 (.5 hours):** Reformulated my project title, abstract and methodology based on a conversation with Prof. Park. I'll now be developing a chatbot with the capability to detect emotion in an interlocutor and respond accordingly.

**10/24 (.5 hours):** After some more reading, I'm now developing my method further (details are available on the Overleaf page, under the "Proposed Method" section. I now have a sense of the type of chatbot to develop (seq-to-seq), the emotional lexicon and scale to use (DepecheMood++, from Araque et al., 2018) as well as some methodology for implementing and evaluating sentiment analysis in the chatbot model (Lee et al., 2018).

**10/25 (.5 hours):** Prof. Park mentioned in class last night that, because it can take weeks to train, a sequence to sequence model may not be viable for this project. A rules-based chatbot may be the solution. It could potentially work like this:
1. The chatbot receives an input
1. There are a selection of appropriate outputs, based on the sentiment of the input
1. A logic adapter (a la [the Chatterbot model](https://chatterbot.readthedocs.io/en/stable/_images/chatterbot-process-flow.svg)) with word embeddings can help the chatbot determine the "empathetic" response by decoding the sentiment of the input.
1. Experiments can then be conducted on the logic adapter to increase the statistical probability of an emotionally correct response.

I know there's a corpus of Twitter exchanges that are coded for sentiment, perhaps those could be the exchanges the rules are built from?

**10/26 (.5 hours):** I looked over the DepecheMood++ corpus and began pondering how to use it in the bot's logic adapter. 

**10/27 (2.5 hours):** Prof. Park suggested I explore WordNet as a solution for expanding the sentiment lexica to OOV items. I read about WordNet and SentiWordNet today, and I also reread the "Experiments" section of the DepecheMood++ paper. Their naive regression task seems like a suitable way to score for a baseline:

> "we simply compute a value, for any affective dimension, by averaging the corresponding affective scores."

Next week my task will be to set up the chatbot, train it, establish baseline scores, and develop a methodology for improving the correlation (possibly using word embeddings).