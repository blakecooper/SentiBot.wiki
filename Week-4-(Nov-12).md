**11/5 (.5 hours):** Reviewed documentation for Chatterbot to better understand Responses and Logic Adapters, both of which I'll need to make changes to for this project.

**11/6 (.5 hours):** Took inventory of every step needed to complete the project on time, and distributed the work in my calendar to ensure it will be finished in time. It's a lot of work, but I think I can do it!

**11/7 (2 hours):** Wrote a python script to score data based on the DepecheMood++ scoring, and successfully computed the average baseline distance in mood between a natural language input and the Chatterbot's response, based on some 309,000 lines of dialogue.

**11/10 (6 hours):** Created a "sentiment logic adapter" for the chatbot that returns the response that's closest in sentiment to the input. This proved to be a little more difficult than expected, since a lot of abstract classes needed to be altered so the sentiment adapter could inherit the right parameters. There was a lot of debugging involved too.

The script is running right now on the same data as the baseline, to develop a new set of scores for this new sentiment unit. The next step is to include word embeddings in the logic of the chatbot to (hypothetically) improve these scores.