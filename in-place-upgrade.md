---

copyright:
  years: 2026, 2026
lastupdated: "2026-12-02"

subcollection: watson-assistant

---

{{site.data.keyword.attribute-definition-list}}

# Upgrading to agents with an in-place upgrade
{: #in-place-upgrade}


Use this guide to understand how an eligible watsonx Assistant instance is upgraded to [watsonx Orchestrate](https://www.ibm.com/products/watsonx-orchestrate). The upgrade adds the agent-building capabilities of watsonx Orchestrate to your existing instance. Your conversational AI assets, including assistants, dialog flows, and actions, remain in place and continue to operate without disruption.

After the upgrade, all instances appear as **IBM watsonx Orchestrate (formerly Assistant)** in IBM Cloud, whether upgraded or not.

## Before you begin
{: #in-place-upgrade-before-you-begin}

Verify that your instance meets the following conditions before the upgrade can begin:

- The watsonx Assistant instance is provisioned on IBM Cloud.
- The instance is on a supported service plan.

The in-place upgrade is currently available for Standard, Plus, and Enterprise plans. Lite and Trial plans are not eligible. Support for Enterprise with Data Isolation, Premium API, and Premium MAU plans is coming in a future release.

## Upgrade your instance to watsonx Orchestrate
{: #in-place-upgrade-steps}

Complete the following steps to upgrade your watsonx Assistant instance:

1. Go to [cloud.ibm.com/resources](https://cloud.ibm.com/resources) and sign in with your IBM Cloud credentials.

1. Locate and open the instance page for a watsonx Assistant instance on a compatible plan.

1. If your account and instance are eligible, the upgrade starts automatically when you open the instance page. No manual action is required to begin the upgrade.

1. While the upgrade is in progress, a banner on the instance page notifies you that watsonx Orchestrate features are being provisioned.

1. After the upgrade completes, a banner confirms that the instance was upgraded to watsonx Orchestrate.

1. When you return to the instance page later, the confirmation banner remains available so that you can identify upgraded instances and open the upgrade documentation.

## Navigate back to Assistant builder
{: #in-place-upgrade-navigate-back}

After the upgrade, access Assistant builder directly from within watsonx Orchestrate:

1. In the watsonx Orchestrate interface, click the menu icon in the navigation menu.

1. Click **Assets**, then click **Assistants** to open your existing assistants.


For more information, see [Building assistants in Assistant builder](https://www.ibm.com/docs/en/watsonx/watson-orchestrate/base?topic=building-assistants).

## What remains in place after the upgrade
{: #in-place-upgrade-what-remains}

Your existing AI assistants and all associated configuration remain in place after the upgrade completes. The following continue to operate without modification:

- Dialog skills
- Actions
- Extensions
- Environments
- Classic Assistant interface
- All resource IDs (Assistant IDs, Environment IDs, Service Instance URLs)

## Instance naming after the upgrade
{: #in-place-upgrade-naming}

All watsonx Assistant instances appear as **IBM watsonx Orchestrate (formerly Assistant)** in IBM Cloud going forward, whether upgraded or not. This change is cosmetic and does not affect service functionality or your existing assets.

