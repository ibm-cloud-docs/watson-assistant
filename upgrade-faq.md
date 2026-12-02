---

copyright:
  years: 2026, 2026
lastupdated: "2026-12-02"

subcollection: watson-assistant

---

{{site.data.keyword.attribute-definition-list}}

# Upgrade FAQs
{: #upgrade-faq}




Find answers to frequently asked questions about the automatic in-place upgrade from watsonx Assistant to watsonx Orchestrate.
{: shortdesc}

For a full walkthrough of the upgrade process, see [Upgrading to agents with an in-place upgrade](/docs/watson-assistant?topic=watson-assistant-in-place-upgrade).

## Functional and user experience impact
{: #upgrade-faq-functional}

**Have any existing features been deprecated, modified, or replaced?**
No. All watsonx Assistant features (including assistants, dialog flows, and actions) remain fully intact after the upgrade. The upgrade adds agent-building capabilities on top of your existing setup; nothing is removed or disabled.

**Are there any known limitations, behavioral differences, or post-upgrade actions required?**
No changes to existing behavior are introduced. Administrators and end users do not need to take any post-upgrade action. Your instance continues to operate exactly as before, with the watsonx Orchestrate agent-building capabilities now available alongside your existing content.

**Is there updated documentation or an upgrade guide available?**
Yes. The following resources are available:

- [Upgrading to agents with an in-place upgrade](/docs/watson-assistant?topic=watson-assistant-in-place-upgrade): step-by-step upgrade guide
- [Upgrade from watsonx Assistant](/docs/watson-assistant?topic=watson-assistant-migrate-overview): overview and paths
- [Modernizing assistants into agents](/docs/watson-assistant?topic=watson-assistant-modernizing): optional next step after upgrading

## Technical impact
{: #upgrade-faq-technical}

**Were any APIs, endpoints, authentication mechanisms, or integrations modified?**
No. The upgrade does not modify any underlying APIs, endpoints, authentication mechanisms, or integration points. All existing API calls, webhooks, connectors, and SDK-based implementations continue to work without changes.

**Are there any known technical side effects or issues from previous upgrades?**
No side effects have been observed. The upgrade has been running for several months across hundreds of customers with no reported disruption. IBM continues to monitor upgrade outcomes closely.

**Is there any impact on custom integrations, embedded deployments, or SDK-based implementations?**
No. Custom integrations, embedded deployments, connectors, webhooks, and SDK-based implementations are unaffected by the upgrade.

**Are there any changes to performance, scalability, latency, quotas, or service limits?**
No. The upgrade does not alter performance characteristics, service limits, or quotas for existing workloads.

**Is a rollback available if a critical issue is identified?**
The upgrade has been deployed to hundreds of customers over several months without any issues requiring a rollback. IBM monitors every upgrade and is prepared to respond to any unexpected issues. Contact [IBM Support](https://cloud.ibm.com/unifiedsupport/supportcenter){: external} if you encounter a problem.

## Billing and consumption impact
{: #upgrade-faq-billing}

**Has the instance subscription model changed?**
No. Your existing subscription, entitlements, and contracted commitments remain unchanged. The upgrade does not alter your current plan, billing cycle, or pricing model.

**Are there any implications for contracted commitments or renewals?**
No. Your existing contracts, entitlements, and renewal terms are not affected by the upgrade.

**What happens to pricing for new watsonx Orchestrate features?**
Base pricing for assistants and AI agents remains the same as your current watsonx Assistant pricing plan, whether you are on a Monthly Active Users (MAU) or Messages-based model.

New features available in watsonx Orchestrate, such as premier large language models (LLMs) and premier voice capabilities for AI agents, carry additional consumption charges. These features are opt-in: you are only charged for them if you explicitly enable and use them.

| Scenario | Billing impact |
|----------|----------------|
| Existing assistants and agent usage (base) | No change; same pricing as your watsonx Assistant plan |
| Premier LLMs (opt-in) | Additional consumption charges apply |
| Premier voice (opt-in) | Additional consumption charges apply |
| Not opting into new features | No change |

