
Chat + Sentiment Analysis Bot

This project is a simple interactive chat system powered by Google Gemini API, combined with sentiment analysis and data visualization.

Features
Interactive chat with an AI assistant (Gemini 2.0 Flash)
Stores full conversation history (user + bot)
Loads previous conversations from file
Sentiment analysis for each message
Visualization of conversation data using graphs:
Sentiment trend over time
Average sentiment comparison (User vs Bot)
Most frequent negative words
How it works
The user writes messages in a loop.
Each message is sent to the Gemini API along with full chat history.
The bot responds and both messages are saved in memory.
When the user types finish:
The conversation is saved to chat.json
Sentiment analysis is performed on all messages
Graphs are generated using matplotlib
Sentiment Analysis

Each message is scored based on a predefined dictionary of positive and negative words.
The final score represents the emotional tone of the conversation.

Technologies Used
Python
Google Gemini API
Matplotlib (for graphs)
JSON (for saving chat history)
How to run
Install dependencies:
pip install google-genai matplotlib
Run the script:
python main.py
Start chatting:
Type messages normally
Type finish to end session and view graphs
Output

At the end of each session, the program generates:

Sentiment trend graph
User vs Bot sentiment comparison
Negative word frequency chart
