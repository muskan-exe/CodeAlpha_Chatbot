# CodeAlpha_Chatbot
chatbot
import random
responses={
   "hello":["hello!","hi there!","hey!"],
   "how are you":["i'm fine!","i'm doing great!"],
   "bye":["goodbye!","see you soon!"]
}
print("hello,i'm your chatbot.")

while True:
   user=input("you:").lower()
   if user=="exit":
       print("chatbot:GOODBYE!")
       break
    elif user in responses:
        print("chatbot:",random.choice(responses[user]))
    else:
        print("chatbot:Sorry i don't understand.")
