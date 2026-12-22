# 🤖 AI-Powered LinkedIn Post Generator

**Turning ideas into engaging LinkedIn posts with the power of AI agents!**

An AI-powered LinkedIn Post Generator built with **Python, LangChain, and OpenRouter**. This project simplifies content creation by generating professional and engaging LinkedIn posts based on a user's topic and preferred language.

Instead of spending time writing every post from scratch, users can simply enter a topic, select a language, and let the AI agents handle the content generation process.

## 🌟 Project Overview

The main idea behind this project was to explore how multiple AI agents can collaborate to automate a real-world content creation task.

I designed a multi-agent workflow where each agent has a specific responsibility.

A **Router Agent** first analyzes the user's topic and classifies it into one of two categories:

- 💻 **Tech:** AI, Machine Learning, Programming, Data Science, Software, and other technology-related topics.
- 🌍 **General:** Leadership, Education, Productivity, Career, Teamwork, and other non-technical topics.

Based on the classification, the system automatically routes the request to the appropriate writing agent, which generates a LinkedIn post in the user's preferred language.

## ✨ Key Features

- Accepts a topic and preferred language from the user.
- Automatically classifies topics as Tech or General.
- Uses a dedicated Tech Writer Agent for technology-related content.
- Uses a General Writer Agent for non-technical content.
- Implements conditional routing using LangChain's `RunnableBranch`.
- Generates professional, engaging, and meaningful LinkedIn posts.
- Supports multiple languages.
- Ends generated posts with a thoughtful question or call to action (CTA).

## 🛠️ Technologies Used

- Python
- LangChain
- LangChain OpenAI
- OpenRouter API
- Pydantic
- Google Colab / Jupyter Notebook

## 🏗️ Project Structure

```text
ai-powered-linkedIn-post-generator/
│
├── ai_powered_linkedIn_post_generator.ipynb
├── README.md
├── requirements.txt
├── .env.example
├── .gitignore
```

### 🔄 Workflow Diagram

```mermaid
flowchart TD
    A["👤 User Input<br/>Topic + Preferred Language"] --> B["🧭 Router Agent"]
    B --> C{"Topic Classification"}

    C -->|"Tech"| D["💻 Tech Writer Agent"]
    C -->|"General"| E["🌍 General Writer Agent"]

    D --> F["✍️ Generate LinkedIn Post"]
    E --> F

    F --> G["📄 Final Output"]
    G --> H["🌐 Professional LinkedIn Post<br/>in Requested Language"]
```

## ⚙️ How It Works

### 1. 👤 User Input

The process starts when the user provides two inputs:

- **Topic:** What the LinkedIn post should be about.
- **Preferred Language:** The language in which the post should be generated.

### 2. 🧭 Router Agent

The Router Agent analyzes the given topic and classifies it into either `tech` or `general`.

It also provides a short explanation for its classification decision.

### 3. 🔀 Conditional Routing

I implemented conditional routing using LangChain's `RunnableBranch`.

It checks the Router Agent's classification and forwards the request to the appropriate writer agent.

- If the topic is `tech`, the Tech Writer Agent is selected.
- If the topic is `general`, the General Writer Agent is selected.

### 4. ✍️ Specialized Writer Agent

The selected writing agent generates a LinkedIn post following the defined writing instructions.

The generated post includes:

- 2–4 short paragraphs.
- A professional and engaging tone.
- Relevant insights related to the topic.
- A thoughtful question or call to action at the end.
- The language selected by the user.

### 5. 📄 Final Output

Finally, the generated LinkedIn post is displayed to the user.

The entire process happens through the multi-agent workflow, without requiring the user to manually select a writing agent.

## 🧪 Project Demonstrations

I tested the workflow using two different topics and languages to verify that the Router Agent correctly selects the appropriate writing agent.

### 💻 Demo 1: Tech Topic (English)

**Input:**

- **Topic:** `AI in Healthcare`
- **Language:** `English`

**Expected Workflow:**

```text
AI in Healthcare
       ↓
  Router Agent
       ↓
 Tech Classification
       ↓
 Tech Writer Agent
       ↓
 English LinkedIn Post
```

**Result:** The Router Agent identifies the topic as technology-related and forwards it to the Tech Writer Agent, which generates an English LinkedIn post.

### 🌍 Demo 2: General Topic (Bengali)

**Input:**

- **Topic:** `Remote Work Productivity`
- **Language:** `Bengali`

**Expected Workflow:**

```text
Remote Work Productivity
           ↓
      Router Agent
           ↓
    General Classification
           ↓
    General Writer Agent
           ↓
      Bengali LinkedIn Post
```

**Result:** The Router Agent identifies the topic as general and forwards it to the General Writer Agent, which generates a Bengali LinkedIn post.

Both demonstrations helped me test the conditional routing mechanism and verify that the system selects the appropriate writer based on the topic.

## 📚 What I Learned

While building this project, I gained practical experience with several important concepts in AI application development:

- Building AI-powered applications using LangChain.
- Designing reusable prompts for specialized AI agents.
- Implementing structured output with Pydantic.
- Creating conditional workflows using `RunnableBranch`.
- Connecting LLMs through the OpenRouter API.
- Understanding how multiple AI agents can collaborate within a workflow.
- Managing language preferences and content generation through prompt engineering.


## 🎯 Project Focus

One of the most interesting things I learned from this project is how different AI agents can work together, with each agent handling a specific task.

By combining a Router Agent with specialized writing agents, I built a workflow that can classify topics and generate LinkedIn posts in different languages.

This project gave me valuable hands-on experience with **LangChain, prompt engineering, structured output, and conditional routing**.

