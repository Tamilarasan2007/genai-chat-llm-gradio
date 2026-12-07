## Development and Deployment of a 'Chat with LLM' Application Using the Gradio Blocks Framework

### AIM:
To design and deploy a "Chat with LLM" application by leveraging the Gradio Blocks UI framework to create an interactive interface for seamless user interaction with a large language model.

### PROBLEM STATEMENT:
To develop an interactive chatbot application that accepts user messages, generates responses using the Groq LLM API, and maintains conversation history through the Gradio Blocks framework.



### DESIGN STEPS:

#### STEP 1:
 Import the required libraries (Gradio and Groq) and configure the Groq API key to connect with the LLM.
  
#### STEP 2:
Create a chatbot function that sends user messages and previous conversation history to the Groq API using the GPT-OSS-120B model and receives the generated response.

#### STEP 3:
Develop an interactive interface using Gradio Blocks with a chatbot display, text input, and Send button. Connect the chatbot function and launch the application using demo.launch().


### PROGRAM:
```python
# Name: Tamilarasan R
# Register No: 212225040459

import gradio as gr
from groq import Groq

client = Groq(api_key="***************")

def chat(message, history):

    messages = [
        {"role": "system", "content": "You are a helpful assistant."}
    ] + history + [
        {"role": "user", "content": message}
    ]

    response = client.chat.completions.create(
        model="openai/gpt-oss-120b",
        messages=messages
    )

    reply = response.choices[0].message.content

    history = history + [
        {"role": "user", "content": message},
        {"role": "assistant", "content": reply}
    ]

    return "", history


with gr.Blocks() as demo:

    gr.Markdown("# Chat with LLM")
    gr.Markdown("Ask questions and interact with the AI assistant.")

    chatbot = gr.Chatbot()

    msg = gr.Textbox(label="Enter your message")

    send = gr.Button("Send")

    send.click(chat, inputs=[msg, chatbot], outputs=[msg, chatbot])
    msg.submit(chat, inputs=[msg, chatbot], outputs=[msg, chatbot])

demo.launch()
```

### OUTPUT:

<img width="1022" height="517" alt="exp8-gen" src="https://github.com/user-attachments/assets/3a47bbe7-c462-4811-9274-12ea13d5658d" />



### RESULT:
Thus, an interactive Chat with LLM application using the Groq API, GPT-OSS-120B model, and Gradio Blocks framework was successfully developed and implemented with conversation history support.
