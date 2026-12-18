# Introduction to Agents and Google's Agent Ecosystem

## AI Agents 
- AI Agents are designed to Observe, Act and Achieve Goals.
- An AI agent is a software system that uses artificial intelligence, usually language models, to achieve a specific goal on behalf of a user. Agents observe the world and act upon it, using the tools and inputs that it has available.
- Unlike simple chatbots or assistants that follow predefined rules, agents focus on autonomous action. This means they have a higher ability to independently set goals and carry them out within a defined environment. Agents can also be proactive in their approach to reaching their goals.
- Agents incorporate two key elements
    - Reasoning Loop -  Iterative process where the agent: **Observes**: Gathers information about its environment and the task at hand. **Interprets**: Processes the information and assesses the current situation. **Plans**: Plans a course of action to achieve its goal. **Acts**: Executes the planned action.
    - Tools - Tools are functionalities that allow the agent to interact with its environment. Tools can be anything from accessing and processing data to interacting with software applications or even physical robots. This empowers agents to connect with real-world information and services, much like apps on our phones. (example: Access and update a company's inventory. Schedule meetings by checking calendars. Automatically order new supplies when stock is low. Or communicate with a robot’s sensors and actuators) 
- By combining reasoning and tools, AI agents transcend the limitations of large language models (LLMs). They move beyond text generation to solve complex problems, manage multi-step tasks and produce results beyond just text or media. When solving complex problems, agents analyze information, gather data using tools, and make informed decisions with minimal human intervention. 
- Agents excel at complex workflows that LLMs alone can't handle, such as: conducting in-depth research, troubleshooting code, and automating tasks across multiple systems.  

## Agent Abstractions 
- LLM's are frozen in time and disconnected from the world. It can process information but can’t interact with external systems.
- Then came LLMs with function calling, now the model could call functions, interact with APIs, and even update databases. But here's the catch: You still had to orchestrate everything. Every function call needed your explicit instruction.
- The agent abstraction represents a fundamental shift in how we think about AI systems
    - From reactive to proactive: Agents don’t just respond; they pursue goals.
    - From isolated to integrated: Agents maintain context and state across interactions.
    - From advisory to executive: Agents don’t just tell you what to do; they do it.
    - From static to adaptive: Agents adjust their approach based on what they learn.

## How Agents work?
### Components that make up an agent
- Model 
    - Enables autonomous decision making and environmental awareness.
- Tools 
    - Enables real world action
    - Types
        - Pre-built integrations handle common tasks by connecting to external services like Weather API, Flights API.
        - Custom Functions allow the agent to leverage your existing application code. The agent determines that a specific operation should be performed and prepares the request, but your application actually executes it. This is perfect when you need control—like requiring human approval before making a purchase, or when you want to tap into business logic you have already written.
        - Information retrieval from databases. 
- Orchestration 
    - Enables goal directed, proactive behavior.
    - An agent’s true power lies in its ability to orchestrate and chain multiple tool calls together
    - The orchestration layer is a cyclical process that governs how the agent takes in information, performs internal reasoning, and uses that reasoning to inform its next action or decision

## Agents in action
- Agents excel when you need:
    - Goal-oriented behavior over simple responses.
    - Multi-step reasoning with external actions.
    - Adaptive problem-solving that handles variations.
    - Integration across multiple systems to be seamless
- Examples - Automated Incident Response, Research and analysis, Daily business Intelligence
- When not to use Agents
    - Simple Q&A
    - Single API calls
    - High Volume, low complexity tasks - Agents add latency and cost. When you need to process 10,000 identical operations, use traditional automation.
    - Deterministic workflows
    - Real-time, latency-sensitive operations

### Google Cloud Agent Building Ecosystem
- Build
    - Agent Development Kit: A modular, model-agnostic framework for building and deploying complex AI agents.
    - Agent Studio: A low-code visual canvas for designing, prototyping, and managing agent reasoning loops and workflows.
    - Agent Garden: A library of prebuilt agents and templates to accelerate development.
    - Model Garden: Access to Google's frontier models (like Gemini models), third-party, and open-source models.
    - RAG Engine: Securely connects private enterprise data to LLMs to improve answer accuracy and reduce hallucinations.
    - Vector Search: AI-native search engine for storing, searching, and managing data for AI applications.
    - Managed Agents API on Agent Platform: A config-driven, REST-first API for building autonomous agents inside a fully managed sandbox. Create and manage agent configurations and sandbox environments with mounted sources, such as skills and artifacts, by using the Agents API, and interact directly with your deployed agents at runtime by using the Interactions API.
- Scale
    - Scale agents with Agent Runtime: High-performance, scalable runtime environment for deploying and managing agents, supporting features like sub-second cold starts and long-running agents.
    - Agent Platform Sessions: Manages stateful data and context within a single agent interaction.
    - Agent Platform Memory Bank: Enables agents to have persistent memory and recall information across multiple sessions.
    - Code Execution: Enables AI agents to generate and run Python code in a secure, sandboxed environment to perform calculations, data analysis, and other complex logic.
- Govern    
    - Agent Registry: A centralized catalog for discovering, tracking, and managing all agents, tools, and MCP servers across the organization.
    - Agent Identity: Provides a fully managed, unique identity for each agent, enabling secure access control and auditing.
    - Agent Gateway: A central policy enforcement point to govern all agent tool calls, manage authentication, and apply security policies.
    - Governance Policies: Including Content Protection and Semantic Governance to mitigate risks like data leakage and ensure compliance.
    - AI threat and vulnerability scanning: Real-time threat detection and vulnerability scanning specific to agentic systems.
    - AI Content Detection API: Provides a method to identify AI-generated content to support responsible media governance.
- Optimize
    - Agent evaluation Systematically assess agent quality with tools like Multi-Turn AutoRaters and Online Evaluation for live traffic.
    - Simulate and evaluate agent behavior Generate synthetic test scenarios and simulate multi-turn user interactions with configurable personas to stress-test agent logic.
    - Observability Comprehensive monitoring, logging, and tracing tools, including the Unified Trace Viewer, provide detailed visibility into agent reasoning and performance for effective debugging.
    - Optimize agent prompts Programmatically refine agent system instructions and tool descriptions by analyzing failure patterns and proposing targeted updates.

## Enterprise Agents and Use Cases
- An agent’s value comes from the business impact it achieves, whether that means closing a sale, writing better code, or protecting data. To better understand an agent's practical applications, this lesson connects AI agent types to the real world by categorizing agents based on the value they create for the enterprise.
    - Customer service agents deliver highly personalized customer experiences by understanding and resolving customer needs. They often utilize Conversational Agent features like Generative Responses and Generative Playbooks to quickly build virtual agents.
    - Employee productivity agents streamline processes, manage repetitive tasks, answer questions, and edit or translate content. Gemini Enterprise enables this on a unified platform for generative search, workflow automation, and content synthesis via a single conversational interface.
    - Creative agents supercharge the design and creative process by generating content, images, and ideas, assisting with design, writing, personalization, and campaigns.
    - Code agents accelerate software development with AI-enabled code generation and coding assistance, and to ramp up on new languages and code bases. Many organizations are seeing significant gains in productivity, leading to faster deployment and cleaner, clearer code.
    - Data agents are built for complex data analysis. They have the potential to find and act on meaningful insights from data, all while ensuring the factual integrity of their results.
    - Security agents strengthen security posture by mitigating attacks or increasing the speed of investigations. They can oversee security across various surfaces and stages of the security life cycle: prevention, detection, and response.
- Gemini Enterprise app
    - Gemini Enterprise app provides the software as a service (SaaS) experience for users to simply use agents off-the-shelf. It includes tools like enterprise connectors, a knowledge graph, along with pre-built and custom agents. It also has mechanisms for policy enforcement and agent discoverability.
    - It is a great choice when you need out-of-the-box agents or a simple way to create employee productivity agents with chat and search functionality. This is the simplest entry point for internal team use cases. 
- Conversational Agents
    - Business users can build agents without code using the Conversational Agents platform, which is a part of the Customer Engagement Suite.
    - This layer enables business users to build and manage agents without writing code, featuring a fully managed runtime, integrated analytics and continuous integration and continuous delivery (CI/CD) capabilities. It also offers and the ability to mix deterministic flows with powerful LLMs and platform integrations.
    - It's ideal for customer engagement use cases where structured, multi-turn conversations are key.
- Gemini Enterprise Agent Platform
    - Gemini Enterprise Agent Platform is an agent development platform that helps developers create agents with their desired level of abstraction. It offers several capabilities, including the Agent Development Kit (ADK), Agent Garden, Agent Engine, and the Gemini API.

Knowledge consolidation
0/10
[ ] Differences between AI, ML, generative AI and LLMs
[ ] Differences between LLMs, chatbots and AI agents
[ ] Anatomy and execution lifecycle of an AI agent
[ ] Reasoning, planning and tool calling
[ ] Agent memory, state and sessions
[ ] Google's agentic AI ecosystem
[ ] Gemini Enterprise vs ADK vs managed AI infrastructure
[ ] Single-agent and multi-agent architectures
[ ] MCP vs A2A
[ ] Agent evaluation, security and governance
