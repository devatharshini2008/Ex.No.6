# Ex.No.6 AI-Assisted Programming and Debugging

# Date: 8/12/26
# Register no. 212225060047
# Aim: Write and implement Python code that integrates with multiple AI tools to automate the task of interacting with APIs, comparing outputs, and generating actionable insights with Multiple AI Tools

#AI Tools Required:

# Explanation:
Experiment the persona pattern as a programmer for any specific applications related with your interesting area. 
Generate the outoput using more than one AI tool and based on the code generation analyse and discussing that. 
Learnerss generate

Python
C
Java
using AI.

Then

identify bugs
optimise code
explain complexity
generate unit tests
Finally compare manual coding versus AI-assisted coding. 
Deliverable

Code quality analysis.
# Conclusion:
# Program:
~~~
from nltk.sentiment import SentimentIntensityAnalyzer
import nltk

nltk.download('vader_lexicon')

# Simulated AI-generated text
generated_text = input()

print("Generated Review:\n")
print(generated_text)

# Sentiment analysis
sia = SentimentIntensityAnalyzer()
sentiment = sia.polarity_scores(generated_text)

print("\nSentiment Analysis:")
print(sentiment)

# Insight generation
if sentiment['compound'] > 0:
    print("\nInsight: The review is positive and suitable for marketing promotion.")
else:
    print("\nInsight: The review tone is neutral or negative.")
~~~
# Output:

Positive input

This smartphone offers outstanding battery life and an intelligent AI camera that captures stunning photos.

Generated Review:

This smartphone offers outstanding battery life and an intelligent AI camera that captures stunning photos.

Sentiment Analysis: {'neg': 0.0, 'neu': 0.556, 'pos': 0.444, 'compound': 0.8625}

Insight: The review is positive and suitable for marketing promotion.

Negative input

This smartphone offers bad battery life condition and not an intelligent AI camera that captures photos.

Generated Review:

This smartphone offers bad battery life condition and not an intelligent AI camera that captures photos.

Sentiment Analysis: {'neg': 0.299, 'neu': 0.701, 'pos': 0.0, 'compound': -0.7167}

Insight: The review tone is neutral or negative.

# Result: 
The corresponding Prompt is executed successfully.
