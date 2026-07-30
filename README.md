import sys
from google import genai
from google.genai import types

# 1. Paste your API key here
API_KEY = "YOUR_GOOGLE_API_KEY"

def main():
    # Prevent execution if the placeholder key hasn't been changed
    if API_KEY == "YOUR_GOOGLE_API_KEY":
        print("[Error] Please replace 'YOUR_GOOGLE_API_KEY' with your actual Google AI Studio API key.")
        sys.exit(1)

    print("Initializing your AI chatbot...")
    
    try:
        # 2. Initialize the client using the correct modern SDK entrypoint
        client = genai.Client(api_key=API_KEY)
        
        # 3. Create a continuous chat session using the standard Gemini 2.5 Flash model
        # The chats.create() method automatically manages your conversation history (memory).
        chat = client.chats.create(
            model="gemini-2.5-flash",
            config=types.GenerateContentConfig(
                system_instruction="You are a helpful, concise, and friendly AI chatbot."
            )
        )
        
        print("\n==================================================")
        print("Chatbot Ready! Type your message and press Enter.")
        print("Type 'quit', 'exit', or 'bye' to close the program.")
        print("==================================================\n")

        # 4. Start the interactive chat loop
        while True:
            # Safely capture user input
            try:
                user_input = input("You: ").strip()
            except (KeyboardInterrupt, EOFError):
                print("\n\nAI: Goodbye!")
                break

            # Check for termination keywords
            if user_input.lower() in ["quit", "exit", "bye"]:
                print("AI: Goodbye!")
                break

            # Skip empty inputs
            if not user_input:
                continue

            # 5. Send message to the AI and print the response
            try:
                response = chat.send_message(user_input)
                print(f"\nAI: {response.text}\n")
            except Exception as e:
                print(f"\n[API Error] Failed to generate a response: {e}\n")

    except Exception as e:
        print(f"[Initialization Error] Could not connect to the AI client: {e}")
        print("Please check your API key and internet connection.")

if __name__ == "__main__":
    main()
    
