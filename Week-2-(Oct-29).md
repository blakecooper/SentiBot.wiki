**10/22 (.5 hours):** The goal for this week is to do a thorough literature review and finalize the _Previous Work_ section, while also identifying both the vector embedding methods to test, and corpora/lexica on which to test them. 

I'll be reading and annotating papers each day on my commute, and I've blocked off several larger blocks of time during the week as well. I'll be at a conference in Denver next week (10/29-11/2), so for this week and the next I'll likely only be able to commit the minimum 5 hours per week to this project.</p>

**10/23 (.5 hours):** Reformulated my project title, abstract and methodology based on a conversation with Prof. Park. I'll now be developing a chatbot with the capability to detect emotion in an interlocutor and respond accordingly.

**10/24 (.5 hours):** After some more reading, I'm not developing my method further (details are available on the Overleaf page, under the "Proposed Method" section. I now have a sense of the type of chatbot to develop (seq-to-seq), the emotional lexicon and scale to use (DepecheMood++, from Araque et al., 2018) as well as some methodology for implementing and evaluating sentiment analysis in the chatbot model (Lee et al., 2018).

**10/25 (.5 hours):** Prof. Park mentioned in class last night that, because it can take weeks to train, a sequence to sequence model may not be viable for this project. I may want to build a chatbot more in the style of Chatterbot--an open source Python library that collects lines of conversation as input and learns to select the best response based on the corpus of input. If I can implement a sentiment learning through word embeddings with this model, it may be one potential route.

Open question: how can I control for other factors in order to test the sentiment response? Ideally I'll find a chatbot that has been tested and has previous experimental data. 