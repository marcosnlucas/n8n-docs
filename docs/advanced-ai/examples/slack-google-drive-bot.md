---
#https://www.notion.so/n8n/Frontmatter-432c2b8dff1f43d4b1c8d20075510fe4
title: Slack chatbot with Google Drive data
contentType: howto
description: Build a Slack chatbot that uses Google Drive, Google Analytics, and Google Search Console to answer questions with OpenAI.
---

# Slack chatbot with Google Drive data

Use n8n to connect a Slack bot to your Google Drive documents. This workflow demonstrates how the Tools Agent can combine Google Drive with Google Analytics, Google Search Console, and a browser tool to answer questions in Slack using OpenAI.

[[ workflowDemo("file:///advanced-ai/examples/slack_drive_chatbot.json") ]]

## Key features

This workflow uses:

* [Slack Trigger](/integrations/builtin/trigger-nodes/n8n-nodes-base.slacktrigger.md) to receive messages.
* [Tools Agent](/integrations/builtin/cluster-nodes/root-nodes/n8n-nodes-langchain.agent/tools-agent.md) with the [OpenAI Chat Model](/integrations/builtin/cluster-nodes/sub-nodes/n8n-nodes-langchain.lmchatopenai/index.md).
* [Google Drive](/integrations/builtin/app-nodes/n8n-nodes-base.googledrive/index.md) to read files from specific folders.
* [Google Analytics](/integrations/builtin/app-nodes/n8n-nodes-base.googleanalytics.md) and Google Search Console to provide website data.
* [HTTP Request](/integrations/builtin/cluster-nodes/sub-nodes/n8n-nodes-langchain.toolhttprequest.md) as a browser tool for additional searches.
* [Slack](/integrations/builtin/app-nodes/n8n-nodes-base.slack.md) to post the answer back to the channel.

--8<-- "_snippets/examples-color-key.md"
