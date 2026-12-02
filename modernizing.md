---

copyright:
  years: 2026, 2026
lastupdated: "2026-12-02"

subcollection: watson-assistant

---

{{site.data.keyword.attribute-definition-list}}

# Modernizing assistants into agents
{: #modernizing}




After you upgrade to watsonx Orchestrate, you can modernize your existing AI Assistants by connecting them to AI Agents or fully transforming them into agents. Modernizing is optional; your existing assistants continue to work after the upgrade without any changes required.
{: shortdesc}

## Why modernize?
{: #modernizing-why}

Connecting your AI Assistant to an AI Agent unlocks capabilities that a traditional assistant cannot provide on its own.

### Agents bring more context to a chat session
{: #modernizing-why-context}

If you deploy an AI Agent with an AI Assistant as a collaborator, the context from the session is shared across the assistant and the agent by default. When context is shared, chat users experience a more fluid conversation that does not require them to repeat their answers, and the agent better understands references made earlier in the conversation.

### Agents can handle multi-intent interactions from users
{: #modernizing-why-multi-intent}

Chat users sometimes send complex requests that a traditional AI Assistant cannot properly handle because the assistant can only match the top intent. An AI Agent can break apart a complex request and create a plan to resolve each component. For example, if a user asks "Did I pay my bill last month? What's my remaining balance?", the agent works on both requests and resolves the entire query.

### Leveraging the controls feature
{: #modernizing-why-controls}

If you deploy an AI Agent with an AI Assistant as a collaborator, you can add policies and controls at the agent level to manage content, PII, and other guardrails. This gives you centralized governance over your deployed assistant without modifying the assistant itself.

## Methods
{: #modernizing-methods}

There are several paths to get value from the wider watsonx Orchestrate capabilities. The right path depends on your business goals and desired outcomes.

| Method | Suited for | Complexity |
|--------|------------|------------|
| [Expand your assistant with an agent supervisor that performs RAG](#modernizing-rag) | Customers who want to expand their AI Assistant with light agentic ability and knowledge | Low |
| [Expand your assistant with multiple agents](#modernizing-multi-agent) | Customers who want to expand their AI Assistant with knowledge and multiple agents and tools | Low |
| [Add voices to your assistant through an agent](#modernizing-voice) | Customers who want to add voice capabilities to their AI Assistant | Low |
| [New use cases for different audiences](#modernizing-new-use-cases) | Customers who do not want to change their AI Assistant, but want to deploy AI Agents for other use cases and audiences | Medium |
| [Completely modernize an assistant to an agent](#modernizing-completely) | Customers who want to fully transform their AI Assistant into an AI Agent | Hard |

## Expand your assistant with an agent supervisor that performs RAG
{: #modernizing-rag}

To bring agentic experiences to your pre-existing AI Assistants (Actions or Dialog), connect an assistant to an AI Agent. The AI Agent acts as a supervisor and routes to the assistant when it is the best place to answer the user.

You can expand the covered area of support by also including a knowledge base with the supervisor agent. The supervising AI Agent routes between the AI Assistant and generates answers grounded by the added knowledge.

1. Create an AI Agent (this will act as the supervisor).
1. Provide a title and description for the agent.
1. Add instructions to the agent. For guidance, see [Writing agent instructions](/docs/watson-assistant?topic=watson-assistant-guidelines_routing).
1. Add a collaborator. For steps, see [Adding an assistant as a collaborator](/docs/watson-assistant?topic=watson-assistant-add-collaborator).
1. Add knowledge. For steps, see [Adding knowledge to agents](/docs/watson-assistant?topic=watson-assistant-knowledge_to_agents).
1. Preview your agent.
1. Create a version and deploy.
1. Connect your chat application to the agent chat completions API.

## Expand your assistant with multiple agents
{: #modernizing-multi-agent}

Another approach is to place your AI Assistant under a supervising agent alongside other agents it can collaborate with. The supervisor agent can route to the AI Assistant or to the other AI Agents depending on the request.

1. Create an AI Agent (this will act as the supervisor).
1. Provide a title and description for the agent.
1. Add instructions to the agent. For guidance, see [Writing agent instructions](/docs/watson-assistant?topic=watson-assistant-guidelines_routing).
1. Add a collaborator (your AI Assistant). For steps, see [Adding an assistant as a collaborator](/docs/watson-assistant?topic=watson-assistant-add-collaborator).
1. Add another collaborator (an additional AI Agent).
1. Add knowledge. IBM recommends keeping knowledge with the supervisor agent. For steps, see [Adding knowledge to agents](/docs/watson-assistant?topic=watson-assistant-knowledge_to_agents).
1. Preview your agent.
1. Create a version and deploy.
1. Connect your chat application to the agent chat completions API.

## Add voices to your assistant through an agent
{: #modernizing-voice}

watsonx Orchestrate provides access to high-quality voices and transcription through partnerships with Deepgram and Eleven Labs. To add voice capabilities to your existing AI Assistant, configure an AI Agent with a voice configuration and then add the assistant as a collaborator.

For steps, see [Configuring voice for agents](/docs/watson-assistant?topic=watson-assistant-voice-config).

## New use cases for different audiences
{: #modernizing-new-use-cases}

Customers who began their journey with AI Assistants often started with Customer Service use cases. Many are now exploring the catalog of pre-built AI Agents to rapidly build agents for HR, Procurement, Sales, and other domains, with out-of-the-box connectors to SAP, Workday, Salesforce, and other vendors.

To get started, [explore the AI Agent catalog](/docs/watson-assistant?topic=watson-assistant-agent-catalog).

## Completely modernize an assistant to an agent
{: #modernizing-completely}

More information coming soon.

