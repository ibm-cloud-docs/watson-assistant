---

copyright:
  years: 2018, 2026
lastupdated: "2026-12-02"

subcollection: watson-assistant

---

{{site.data.keyword.attribute-definition-list}}

# Upgrade from watsonx Assistant
{: #migrate-overview}




Upgrade your existing watsonx Assistant instance or assistants to take full advantage of the agentic AI capabilities in watsonx Orchestrate. Your existing assets (assistants, dialog flows, actions, and integrations) continue to operate without disruption after the upgrade.
{: shortdesc}

This section covers everything you need to plan, execute, and extend your upgrade.

## Upgrade paths
{: #migrate-overview-paths}

| Path | Description | Best for |
|------|-------------|----------|
| [In-place upgrade](#migrate-overview-in-place) | Adds watsonx Orchestrate capabilities directly to your existing IBM Cloud instance. Self-service, no data movement required. | Standard, Plus, and Enterprise plan customers who want the fastest path to agentic features. |
| [Modernizing assistants into agents](#migrate-overview-modernize) | Transforms existing AI Assistants into AI Agents using agentic orchestration patterns. | Customers who want to go beyond conversational AI and unlock multi-step automation, tool calling, and multi-agent orchestration. |

## In-place upgrade
{: #migrate-overview-in-place}

The in-place upgrade adds watsonx Orchestrate features directly to your existing IBM Cloud watsonx Assistant instance. Your assets stay where they are and no data movement is required. After the upgrade, you can immediately start building agents alongside your existing assistants.

For more information, see [Upgrading to agents with an in-place upgrade](/docs/watson-assistant?topic=watson-assistant-in-place-upgrade).

## Modernizing assistants into agents
{: #migrate-overview-modernize}

After an in-place upgrade, you can optionally modernize your existing AI Assistants by transforming them into AI Agents. Modernizing is not required; your assistants continue to work after the upgrade. When you are ready, modernizing unlocks agentic capabilities such as:

- Context sharing across assistants and agents for more fluid conversations
- Multi-intent handling for complex, open-ended user requests
- Agent supervision with RAG for expanded knowledge coverage
- Controls and guardrails applied at the agent level

For more information, see [Modernizing assistants into agents](/docs/watson-assistant?topic=watson-assistant-modernizing).

## Upgrade FAQs
{: #migrate-overview-faq}

Have questions about plans, pricing, timelines, or what happens to your data? See [Upgrade FAQs](/docs/watson-assistant?topic=watson-assistant-upgrade-faq).

