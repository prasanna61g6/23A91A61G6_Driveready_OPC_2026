
# AI Agent Development – Learning Notes

## 1. Introduction to AI Agents
AI agents are systems that use AI to understand user requests and perform tasks. They can make decisions, use tools, and follow workflows. Unlike basic chatbots, agents can interact with external systems to complete tasks.

## 2. Large Language Models (LLMs)
LLMs are AI models trained on large amounts of text data. They understand prompts and generate human-like responses. In our project, we use an LLM to understand bakery customer messages and generate replies.

## 3. API and API Communication
An API allows two software applications to communicate with each other. We use an API to connect our Python application with the Groq AI model. The application sends a request and receives the model's response.

## 4. Groq API
Groq provides access to AI models through its API. We connect to Groq using the OpenAI Python SDK and its compatible API endpoint. The API key is used to authenticate our application.

## 5. System Prompts
A system prompt defines the role, behaviour, and rules of an AI assistant. It guides the model on how to respond to users. Our bakery assistant follows rules such as keeping replies short and matching the customer's language.

## 6. AI Assistants and AI Agents
An AI assistant mainly responds to user instructions, while an AI agent can also use tools and perform actions. Agents can access information, make decisions, and execute tasks. This makes them useful for automating business activities.

## 7. Tools and Function Calling
Tools allow AI agents to perform tasks beyond generating text. Function calling helps the model identify when a particular tool is needed. In our bakery example, tools can retrieve product prices, check availability, and record enquiries.

## 8. LangChain
LangChain is a framework used to build applications powered by language models. It provides components for connecting models, tools, and prompts. We use LangChain to create AI agents and manage their tools.

## 9. Agent Creation
The `create_agent()` function helps create an AI agent using a model, tools, and system instructions. The agent decides when to use the available tools. This reduces the need to manually manage every tool call.

## 10. Error Handling and Rate Limits
Error handling helps applications manage unexpected failures without stopping completely. API rate limits restrict how many requests can be made within a specific period. Retry mechanisms can help recover from temporary errors.

## 11. Structured Output
Structured output makes AI responses follow a predefined format instead of returning plain text. It is useful when applications need predictable data. For example, customer details can be represented using specific fields.

## 12. Pydantic
Pydantic is a Python library used for data validation and structured data creation. It uses models and field types to define the expected format. It helps ensure that AI-generated information follows the required structure.

## 13. Google Sheets Integration
Google Sheets can be connected to Python applications to store and manage information. Using libraries such as `gspread`, an application can access spreadsheets and add records. This can be used to maintain customer enquiries and order details.

## 14. Memory in AI Agents
Memory allows an AI agent to retain relevant information across interactions. It helps the agent maintain context instead of treating every message as a completely new conversation. Memory is useful for building more consistent user experiences.

## 15. Types of Memory
Short-term memory maintains information during an ongoing conversation. Long-term memory stores useful information for future interactions. Both help agents maintain context and provide relevant responses.

## 16. Threads and Checkpointers
A thread represents a particular conversation or workflow session. A checkpointer saves the state of that session. Together, they allow an agent to continue a conversation using previously saved information.

## 17. Retrieval-Augmented Generation (RAG)
RAG combines information retrieval with AI-generated responses. Instead of depending only on the model's training data, the system retrieves relevant information from an external knowledge source. The retrieved information is then used to generate an answer.

## 18. Embeddings
Embeddings convert text into numerical representations called vectors. These vectors capture the meaning of the text. They help applications find information based on similarity rather than exact keyword matching.

## 19. Vector Databases
Vector databases store and search numerical embeddings. They help retrieve information that is semantically similar to a user's query. They are commonly used in RAG-based applications.

## 20. ChromaDB
ChromaDB is a vector database used to store and retrieve embeddings. It helps applications search through documents based on their meaning. In our learning exercise, it is used as part of the RAG workflow.

## 21. Document Chunking
Chunking is the process of dividing large documents into smaller sections. Smaller chunks make information retrieval more manageable and relevant. These chunks can be converted into embeddings and stored in a vector database.

## 22. Workflows and Planning
A workflow is a sequence of steps followed to complete a task. Planning helps an agent decide which steps are needed and in what order. This makes complex tasks easier to manage.

## 23. LangGraph
LangGraph is a framework for building stateful and multi-step AI workflows. It represents workflows as graphs containing nodes and connections. It provides control over how an agent moves between tasks.

## 24. State in LangGraph
State stores the information shared between different steps of a workflow. It can contain user messages, detected intent, and generated responses. Nodes read and update this state as the workflow progresses.

## 25. Nodes and Edges
Nodes represent individual tasks or functions in a LangGraph workflow. Edges define how the workflow moves from one node to another. Together, they form the structure of an AI workflow.

## 26. Conditional Edges
Conditional edges decide the next step based on the current state. They allow workflows to follow different paths depending on the input. For example, a bakery query can be routed to an order agent or an FAQ agent.

## 27. Classification and Routing
Classification identifies the category or intent of a user's message. Routing sends the message to the appropriate agent or function based on that category. In our bakery workflow, messages are classified as order, FAQ, or other.

## 28. Multi-Agent Systems
A multi-agent system contains multiple specialized agents working together. Each agent is responsible for a particular task. For example, one agent can handle orders while another answers frequently asked questions.

## 29. Agent Handoffs
A handoff occurs when one agent transfers a task to another agent. It allows specialized agents to collaborate instead of handling every task independently. Shared state helps agents exchange the required information.

## 30. VS Code and Virtual Environments
VS Code is a code editor used to develop and manage Python projects. Virtual environments provide separate spaces for installing project dependencies. They help keep the project organized and avoid package conflicts.

## 31. Environment Variables
Environment variables store configuration values separately from source code. Sensitive information such as API keys should not be directly written into Python files. The `python-dotenv` package helps load values from a `.env` file.

## 32. Git and .gitignore
Git is a version-control system used to track changes in a project. The `.gitignore` file specifies which files should not be uploaded to a Git repository. It is important for excluding secret files, virtual environments, and unnecessary files.

## 33. Human-in-the-Loop
Human-in-the-loop means involving a person in an AI workflow when human judgement or approval is required. It helps prevent important actions from happening without supervision. In our bakery example, an owner can review an order before it is confirmed.

## 34. Interruptions and Workflow Resumption
LangGraph supports interrupting a workflow when human approval is required. The workflow can pause, wait for approval, and resume later. Checkpointing helps preserve the workflow state during this process.

## 35. Complete AI Agent Workflow
An AI agent workflow combines an LLM, prompts, tools, memory, and decision-making logic. LangGraph can coordinate these components through nodes, edges, and shared state. Together, these concepts help build practical AI applications such as the Sweet Crumbs Home Bakery assistant.

