import datetime
import random

name = "Devi Bala"

print("=" * 40)
print("   WELCOME TO DEVI BALA'S CHATBOT")
print("=" * 40)

print(f"\nBot: Hello! I'm your personal chatbot.")
print(f"Bot: Nice to meet you, {name}! 💗")
print("Bot: You can talk to me. Type 'bye' to exit.\n")

responses = {
    "hi": [
        f"Hello, {name}! 😊",
        f"Hey {name}! How are you?",
        f"Hi {name}! Nice to see you!"
    ],

    "hello": [
        f"Hello, {name}! Welcome back!",
        f"Hey there, {name}! 💗"
    ],

    "how are you": [
        "I'm doing great! Thanks for asking.",
        "I'm always ready to chat with you!"
    ],

    "good morning": [
        f"Good morning, {name}! Have a wonderful day! ☀️"
    ],

    "good night": [
        f"Good night, {name}! Sweet dreams! 🌙"
    ],

    "thank you": [
        "You're most welcome! 😊",
        "Happy to help you!"
    ],

    "i am bored": [
        "Why not listen to some music?",
        "Let's talk about something interesting!",
        "How about learning something new?"
    ],

    "who am i": [
        f"You are {name}! And this is your personal chatbot."
    ],

    "what is your name": [
        "I'm Devi Bala's personal chatbot!"
    ],

    "who created you": [
        f"I was created by {name} using Python!"
    ],

    "i am happy": [
        "That's wonderful! Keep enjoying your day! 💗"
    ],

    "i am sad": [
        "I'm sorry to hear that. Take a little break."
    ],

    "i love you": [
        "That's sweet! Sending positive vibes! 💗"
    ]
}

while True:

    user = input("\nYou: ").lower().strip()

    if user in ["bye", "exit", "goodbye"]:
        print(f"Bot: Goodbye, {name}! See you again! 👋")
        break

    elif "time" in user:
        current_time = datetime.datetime.now()
        print("Bot: Current time is",
              current_time.strftime("%I:%M %p"))

    elif "date" in user or "today" in user:
        current_date = datetime.datetime.now()
        print("Bot: Today's date is",
              current_date.strftime("%d-%m-%Y"))

    elif user in responses:
        print("Bot:", random.choice(responses[user]))

    else:
        print(f"Bot: Interesting, {name}! Tell me more.")