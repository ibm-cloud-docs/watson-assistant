---

copyright:
  years: 2024, 2026
lastupdated: "2026-10-30"

subcollection: watson-assistant

---

{{site.data.keyword.attribute-definition-list}}

[{{site.data.keyword.IBM_notm}} Software Hub]{: tag-teal}

# Installing {{site.data.keyword.conversationshort}} for {{site.data.keyword.IBM_notm}} Software Hub
{: #install-hub}

Learn how to install {{site.data.keyword.conversationshort}} for {{site.data.keyword.IBM_notm}} Software Hub.
{: shortdesc}

{{site.data.keyword.IBM}} Software Hub is a cloud-native solution that enables you to install, manage, and monitor {{site.data.keyword.IBM_notm}} solutions on Red Hat OpenShift Container Platform. 

{{site.data.keyword.IBM_notm}} Software Hub also includes a centralized management interface, called {{site.data.keyword.IBM_notm}} Software Hub Control Center. With Control Center you can manage multiple instances of {{site.data.keyword.IBM_notm}} Software Hub on the same cluster. {{site.data.keyword.IBM_notm}} Software Hub provides an integrated web client that makes it easy for users to move between any solutions that are installed on the same instance.

The installation process differs depending on the version you are installing. The following table shows the available versions.

| Version |  Cluster | Installation instructions |
| --- | --- | --- |
| 5.4.0 Patch 8 | {{site.data.keyword.IBM_notm}} Software Hub 5.4.x | [Available patches for 5.4.0](https://www.ibm.com/docs/en/software-hub/5.4.x?topic=540-watsonx-assistant#assistant-patch__patch-8__title__1){: external}|
| 5.4.0 Patch 5 | {{site.data.keyword.IBM_notm}} Software Hub 5.4.x | [Available patches for 5.4.0](https://www.ibm.com/docs/en/software-hub/5.4.x?topic=540-watsonx-assistant#assistant-patch__patch-5__title__1){: external}|
| 5.4.0 | {{site.data.keyword.IBM_notm}} Software Hub 5.4.x | [Installing 5.4.0](https://www.ibm.com/docs/en/software-hub/5.4.x?topic=assistant-installing){: external}|
| 5.3.1 Patch 5 | {{site.data.keyword.IBM_notm}} Software Hub 5.3.x | [Available patches for 5.3.1](https://www.ibm.com/docs/en/software-hub/5.3.x?topic=531-watsonx-assistant#assistant-patch__patch-5__title__1){: external} |
| 5.3.1 Patch 2 | {{site.data.keyword.IBM_notm}} Software Hub 5.3.x | [Available patches for 5.3.1](https://www.ibm.com/docs/en/software-hub/5.3.x?topic=531-watsonx-assistant#assistant-patch__patch-2__title__1){: external} |
| 5.3.1 | {{site.data.keyword.IBM_notm}} Software Hub 5.3.x | [Installing 5.3.1](https://www.ibm.com/docs/en/software-hub/5.3.x?topic=assistant-installing){: external} |
| 5.3.0 | {{site.data.keyword.IBM_notm}} Software Hub 5.3.x | [Installing 5.3.0](https://www.ibm.com/docs/en/software-hub/5.3.x?topic=assistant-installing){: external} |
| 5.2.2 | {{site.data.keyword.IBM_notm}} Software Hub 5.2.x | [Installing 5.2.2](https://www.ibm.com/docs/en/software-hub/5.2.x?topic=assistant-installing){: external} |
| 5.2.1 | {{site.data.keyword.IBM_notm}} Software Hub 5.2.x | [Installing 5.2.1](https://www.ibm.com/docs/en/software-hub/5.2.x?topic=assistant-installing){: external} |
| 5.2.0 | {{site.data.keyword.IBM_notm}} Software Hub 5.2.x | [Installing 5.2.0](https://www.ibm.com/docs/en/software-hub/5.2.x?topic=assistant-installing){: external} |
| 5.1.3 | {{site.data.keyword.IBM_notm}} Software Hub 5.1.x | [Installing 5.1.3](https://www.ibm.com/docs/en/software-hub/5.1.x?topic=assistant-installing){: external} |
| 5.1.2 | {{site.data.keyword.IBM_notm}} Software Hub 5.1.x | [Installing 5.1.2](https://www.ibm.com/docs/en/software-hub/5.1.x?topic=assistant-installing){: external} |
| 5.1.1 | {{site.data.keyword.IBM_notm}} Software Hub 5.1.x | [Installing 5.1.1](https://www.ibm.com/docs/en/software-hub/5.1.x?topic=assistant-installing){: external} |
| 5.1.0 | {{site.data.keyword.IBM_notm}} Software Hub 5.1.x | [Installing 5.1.0](https://www.ibm.com/docs/en/software-hub/5.1.x?topic=assistant-installing){: external} |
{: caption="Available versions" caption-side="top"}


## Support matrix
{: #install-hub-support-matrix}

The following table describes which versions of {{site.data.keyword.conversationshort}} are supported on which versions of {{site.data.keyword.IBM_notm}} Software Hub and Red Hat OpenShift.

| {{site.data.keyword.conversationshort}} version | {{site.data.keyword.IBM_notm}} Software Hub version | Red Hat OpenShift version |
| --- | --- | --- |
| 5.4.0 Patch 8 | 4.16, 4.18, 4.19, 4.20, or 4.21 |
| 5.4.0 Patch 5 | 4.16, 4.18, 4.19, 4.20, or 4.21 |
| 5.4.0| 5.4.x | 4.16, 4.18, 4.19, 4.20, or 4.21 |
| 5.3.1 Patch 5 | 5.3.x | 4.14, 4.16, 4.17, 4.18, 4.19 or 4.20 |
| 5.3.1 Patch 2 | 5.3.x | 4.14, 4.16, 4.17, 4.18, 4.19 or 4.20 |
| 5.3.1| 5.3.x | 4.14, 4.16, 4.17, 4.18, 4.19 or 4.20 |
| 5.3.0| 5.3.x | 4.14, 4.16, 4.17, 4.18, 4.19 or 4.20 |
| 5.2.2| 5.2.x | 4.12, 4.14, 4.15, 4.16, 4.17, 4.18 or 4.19 |
| 5.2.1| 5.2.x | 4.12, 4.14, 4.15, 4.16, 4.17, or 4.18 |
| 5.2.0| 5.2.x | 4.12, 4.14, 4.15, 4.16, 4.17, or 4.18 |
| 5.1.3| 5.1.x | 4.12, 4.14, 4.15, 4.16, 4.17, or 4.18 |
| 5.1.2| 5.1.x | 4.12, 4.14, 4.15, 4.16, or 4.17 |
| 5.1.1| 5.1.x | 4.12, 4.14, 4.15, 4.16, or 4.17 |
| 5.1.0| 5.1.x | 4.12, 4.14, 4.15, 4.16, or 4.17 |
{: caption="Support matrix" caption-side="top"}
