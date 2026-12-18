import re
from collections import defaultdict, Counter

# Multiple training sentences
sentences = [
    "I love machine learning",
    "I love natural language processing",
    "I love python programming",
    "Machine learning is interesting",
    "Machine learning is useful",
    "Natural language processing is a part of AI",
    "Python programming is easy",
    "Python is a popular language",
    "I like learning new technologies",
    "I like python programming"
]

# Create a bigram model
word_pairs = defaultdict(Counter)

for sentence in sentences:
    words = sentence.lower().split()

    for i in range(len(words) - 1):
        current_word = words[i]
        next_word = words[i + 1]

        word_pairs[current_word][next_word] += 1

# Function for next word prediction
def predict_next_word(input_text):

    words = re.findall(r"\b\w+\b", input_text.lower())

    if not words:
        print("Please enter a sentence.")
        return

    last_word = words[-1]

    if last_word in word_pairs:
        predictions = word_pairs[last_word]

        print("\nNext Word Predictions:")

        for word, count in predictions.most_common(3):
            print(word, "-> Frequency:", count)

        print("\nBest Prediction:", predictions.most_common(1)[0][0])

    else:
        print("No prediction found for this word.")

# User input
print("NEXT WORD PREDICTION SYSTEM")
print("---------------------------")

while True:
    text = input("\nEnter a sentence (or type exit): ")

    if text.lower() == "exit":
        print("Thank you!")
        break

    predict_next_word(text)
