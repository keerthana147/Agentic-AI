# Social Media Agent

An AI-powered social media assistant built in **Langflow** using **IBM watsonx.ai** and an **IBM Granite** model. The project is intended to help brands, influencers, and organizations work with social-media content and make more informed content decisions.

## Problem Statement

Brands, influencers, and organizations find it difficult to keep up with the fast-changing and fragmented social-media environment. Trends change quickly, audience sentiment shifts, and competitor activity can be hard to monitor. Managing several platforms can result in scattered information, missed engagement opportunities, and ineffective campaigns.

The goal is to move beyond simply collecting social-media data by helping users analyze information, anticipate changes, and identify useful actions.

## Project Objectives

The proposed Social Media Agent aims to:

1. **Fuse multichannel data**  
   Collect and combine content, comments, hashtags, and competitor posts from platforms such as X, LinkedIn, Instagram, and Facebook.

2. **Enable multimodal interaction**  
   Accept text, image, or voice inputs and help create post drafts, captions, and campaign ideas that match a brand's tone.

3. **Create a predictive and agentic layer**  
   Forecast trending hashtags, changes in audience sentiment, and competitor engagement patterns, and suggest suitable posting schedules.

4. **Visualize social-media activity**  
   Provide a dashboard for engagement trends, influencer mapping, sentiment tracking, and campaign-performance forecasts.

## Technology Stack

The workflow in this project uses the following approach:

- **Langflow** – visual workflow builder for connecting the input, AI agent, and output components.
- **IBM watsonx.ai** – model provider and inference service.
- **IBM Granite** – language model used by the agent (`ibm/granite-4-h-small`).

The project brief also lists these acceptable technology approaches:

- Langflow + IBM watsonx.ai + Granite Models
- IBM Cloud Agentic Lab with IBM Granite Models
- LangChain + RAG + IBM Granite Models

## Current Workflow

The supplied Langflow export contains three nodes connected in this sequence:

```text
Chat Input  →  Agent  →  Chat Output
```

- **Chat Input:** receives the user's message.
- **Agent:** processes the message using the configured IBM watsonx.ai Granite model and its agent instructions.
- **Chat Output:** displays the agent's response.

### Agent Configuration

| Setting | Configured value |
|---|---|
| Model provider | IBM WatsonX |
| Model | `ibm/granite-4-h-small` |
| watsonx.ai endpoint | `https://eu-de.ml.cloud.ibm.com` |
| Chat-history messages | 100 |
| Maximum iterations | 15 |
| Current-date tool | Enabled |
| Calculator tool | Enabled |
| Streaming | Enabled in the Agent component |

## Setup

1. Install and start Langflow using the installation method recommended in the [Langflow documentation](https://docs.langflow.org/).
2. Open Langflow in your browser.
3. Import the provided `social media agent.json` workflow into Langflow.
4. Configure access to IBM watsonx.ai:
   - Provide your IBM watsonx.ai API key.
   - Set the correct watsonx.ai endpoint for your IBM Cloud region.
   - Enter your watsonx.ai project ID if required by your account configuration.
   - Ensure the selected Granite model is available to your project.
5. Save the workflow and open the Playground.
6. Enter a prompt and run the flow to view the agent's response.

**Security:** Do not commit API keys, access tokens, or other credentials to a public repository. Use Langflow's secret configuration or environment variables.

## Example Prompts

Once the workflow is configured, try prompts such as:

- `Write three Instagram captions for a new eco-friendly product.`
- `Suggest a one-week social media content plan for a small clothing brand.`
- `Create a professional LinkedIn post announcing a new product launch.`
- `Suggest relevant hashtags for a campaign about sustainable living.`

These are examples of tasks that can be given to the language model; they do not imply that the workflow is connected to live social-media accounts.

## Current Scope and Future Enhancements

**Important implementation note:** The uploaded JSON currently defines a basic chat workflow with a Chat Input, an Agent, and a Chat Output. It configures the Granite model, the agent instructions, and the current-date and calculator tools.

The JSON does **not** currently show configured integrations for retrieving live posts or comments from X, LinkedIn, Instagram, or Facebook. It also does not contain a configured analytics dashboard, influencer-mapping pipeline, sentiment-analysis pipeline, trend-forecasting component, or automated posting scheduler. These are objectives in the project brief and would need to be implemented as additional components or integrations.

Possible next development steps include:

- Connect authorized social-media APIs or data sources.
- Add data collection and retrieval for posts, comments, hashtags, and competitor content.
- Add sentiment analysis and trend-detection capabilities.
- Build engagement analytics and influencer-mapping views.
- Add forecasting and posting-time recommendations.
- Extend the workflow to handle image and voice inputs where supported.

## Project File

```text
.
└── social media agent.json   # Exported Langflow workflow
```

This README documents the workflow represented by the supplied JSON export and distinguishes its current configuration from the broader project objectives.
