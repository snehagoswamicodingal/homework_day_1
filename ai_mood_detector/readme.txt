
This Python program is a simple AI Mood Detector game that uses the TextBlob library to analyze the sentiment of sentences entered by the user. After greeting the player by name, it continuously asks them to type in any sentence. The program then calculates the sentiment polarity of the input: if the score is positive, it displays a happy message 😊, if negative, a sad message 😞, and if neutral, a neutral face 😐. The game keeps running until the user types "exit", at which point it politely says goodbye and ends.

### 1. **Importing the Library**
pip install textblob
```python
from textblob import TextBlob
```

* You’re importing the **TextBlob** class from the `textblob` library.
* `TextBlob` is a Python library for **natural language processing (NLP)**. It can analyze text for **sentiment**, **subjectivity**, **spelling correction**, etc.

---

### 2. **Greeting the User**

```python
print("👋 Welcome to the AI Mood Detector!")
name = input("What's your name? ")
print(f"Nice to meet you, {name}! Let's find out the sentiment of your sentences.")
print("Type 'exit' to quit.\n")
input() is a built-in Python function used to take user input from the keyboard.
print() is a built-in Python function used to display output on the screen.
f-strings (formatted string literals) were introduced in Python 3.6.

They allow you to embed variables and expressions directly inside strings using {}.

The f before the string tells Python: “evaluate whatever is inside curly braces {} and insert it into the string.”


You can print text, numbers, variables, or even complex objects.

Syntax:
Whatever the user types is returned as a string.
```

* Welcomes the user.
* Asks their **name** and stores it in the variable `name`.
* Explains that typing `"exit"` will stop the program.

---

### 3. **Infinite Loop for Input**

```python
while True:
    sentence = input("📝 Your sentence: ")
```

* This loop keeps running forever until the user types `"exit"`.
* `sentence` stores whatever the user types in.

---

### 4. **Exit Condition**

```python
if sentence.lower() == 'exit':
    print(f"Goodbye, {name}! 👋")
    break
```

* If the user types `"exit"` (case insensitive), the loop **breaks** and the program ends.

---

### 5. **Sentiment Analysis**

```python
blob = TextBlob(sentence)
sentiment = blob.sentiment.polarity
```

* `TextBlob(sentence)` creates a TextBlob object from the user’s input.
NLP stands for Natural Language Processing.

👉 It is a field of Artificial Intelligence (AI) that focuses on making computers understand, interpret, and respond to human language (text or speech).

In short:
🧑 Human Language ➝ 🤖 Computer Understanding ➝ 🧑 Useful Output
* `blob.sentiment.polarity` gives a **sentiment score** between **-1.0 and +1.0**:
sentiment is a named tuple with two values:

polarity → measures how positive or negative the text is.

  * **-1.0** → very negative
  * **0.0** → neutral
  * **+1.0** → very positive

---

### 6. **Classifying Sentiment**

```python
if sentiment > 0:
    print("😊 Positive sentiment detected!\n")
elif sentiment < 0:
    print("😞 Negative sentiment detected!\n")
else:
    print("😐 Neutral sentiment detected!\n")
```

* Based on the score:

  * `> 0` → **Positive**
  * `< 0` → **Negative**
  * `= 0` → **Neutral**
* Shows an emoji with the result.

---

✅ **Summary of Program Flow**

1. Welcome user → ask for name.
2. Keep asking for sentences.
3. If user types `"exit"` → stop program.
4. Otherwise, analyze sentiment with `TextBlob`.
5. Print **Positive / Negative / Neutral** with emoji.

---

⚡ Example Run:

```
👋 Welcome to the AI Mood Detector!
What's your name? Sneha
Nice to meet you, Sneha! Let's find out the sentiment of your sentences.
Type 'exit' to quit.

📝 Your sentence: I love programming!
😊 Positive sentiment detected!

📝 Your sentence: This is terrible.
😞 Negative sentiment detected!

📝 Your sentence: It is a book.
😐 Neutral sentiment detected!

📝 Your sentence: exit
Goodbye, Sneha! 👋
```

---

Would you like me to also **explain how TextBlob calculates sentiment under the hood** (polarity + subjectivity), or keep it at this simple level?
