---

copyright:
  years: 2021, 2026
lastupdated: "2026-10-06"

subcollection: watson-assistant

---

{{site.data.keyword.attribute-definition-list}}

# Retrain {{site.data.keyword.conversationshort}} assistants
{: #retrain-the-model-actions}

## Overview

When you create or update an action or dialog in {{site.data.keyword.conversationshort}}, the system retrains the associated model. In most cases, training completes successfully and your changes become available within a short time (approximately 5s). In rare cases, training can get into an invalid state and remain in a training state for an extended period. This topic explains how to retrain the model and when to contact IBM Support.

## Symptom

You see the message `Your changes could not be added` for an unusually long time (approximately 30 mins) when the system training fails. 

## Why this happens

Training runs as a background process. Occasionally it does not complete due to unrecoverable system or configuration errors, causing the action or dialog to remain in a permanent training state.

## Retrain the model

If your action does not finish training, repeat the action update process to trigger training again.

### For actions:

1. Go to **Home** > **Actions** for the problematic assistant.
2. In the actions UI add, edit, or delete one of the "Customer starts with" examples for any of the actions.
3. Save the changes and allow the system to start training again.
4. Verify that assistant training completes successfully. 
5. On successful completion, the assistant action training status must change to `Complete`.
6. The action is ready to test in **Preview**.

### For dialog:

1. Go to **Home** > **Dialog** for the problematic skill.
2. In the dialog UI add, edit, or delete one of the intent or entity examples. 
3. Save the changes and allow the system to start training again.
4. Verify that skill training completes successfully. 
5. On successful completion, the skill training status must change to `Complete`.
6. The skill is ready to test in **Preview**.

## Next steps if retraining fails

If the action remains stuck in training after a second attempt, contact [IBM Support](https://www.ibm.com/mysupport/s/?language=en_US){: external}. Provide the following information to help resolve the issue faster:

- Assistant name and ID
- Action name
- Approximate timestamps of when the issue started
- The exact error message that you received
- Your IBM Cloud region

## Expected outcome

Successful retraining updates the model and makes the newly added or modified action available for testing and use.
