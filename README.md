Here is the concise, professional README.md file for this workflow:

AI Video Generation & Cross-Platform Auto-Posting Pipeline
An automated content creation and multi-channel distribution system built in n8n. The workflow schedules daily creative video ideas, transforms them into cinematic prompts for Google Veo3 via Fal.ai, monitors video generation asynchronously, and cross-posts the completed media assets to multiple social media channels simultaneously using the Blotato API.

🚀 Features
Automated Scheduling: Runs on a daily cron trigger to ensure consistent content generation.

AI-Driven Concepts: Uses Google Gemini to generate highly structured, viral-friendly video concepts, captions, dynamic emojis, and organized hashtags.

Advanced Veo3 Prompting: Tailors technical, single-paragraph prompts for Google Veo3 (including lighting, lens selection, and implied audio specifications).

Asynchronous API Long-Polling: Submits rendering requests to Fal.ai and implements a 5-minute wait state before fetching the finished video URL.

Multi-Platform Syndication: Automatically deploys content via Blotato to Instagram, YouTube, TikTok, Facebook, and Threads simultaneously.

Centralized Logging: Keeps track of production pipelines and publishing statuses across Google Sheets.

🛠️ Tech Stack & Workflow Structure
Automation Engine: n8n (v1 execution order)

AI Orchestration: LangChain integration (n8n-nodes-langchain.agent)

Core LLM Model: Google Gemini Chat Model

Media Processing APIs: Google Veo3 via Fal.ai (queue.fal.run)

Social Media Cross-Poster: Blotato API (backend.blotato.com)

Data Logging: Google Sheets

Core Nodes Pipeline
Trigger: Schedule Trigger launches the cycle daily.

Concept Stage: AI Agent: Generate Video Concept structures a creative narrative, parsed cleanly via a Structured Output Parser.

Draft Storage: Google Sheets: Save Script Idea logs the new concept to your database.

Prompt Optimization: AI Agent: Create Veo3-Compatible Prompt writes hyper-detailed, cinematic technical specs for Veo3.

Video Generation: Call Veo3 API submits the payload to Fal.ai, pauses for 5 minutes (Wait node), and pulls the generated clip via Retrieve Final Video URL.

Syndication Lookup: Get my video retrieves the ready asset, and Assign Social Media IDs formats your tracking tokens.

Cross-Posting Engine: Upload Video to Blotato moves the binary payload to the cross-poster, simultaneously calling individual destination endpoints:

TikTok (Configures visibility settings and flags content as AI-generated)

YouTube (Passes description, titles, and sets privacy defaults)

Instagram (Maps captions and assets directly to account profiles)

Facebook (Targets exact Page IDs)

Threads (Publishes short text + media attachments)

Finalization: Updates the core Google Sheet row STATUS value to "Publish".

📋 Setup & Prerequisites
1. API Keys & Authentication
Google Gemini API Account: Attached to both Gemini Chat Model nodes.

Fal.ai Header Auth: Used for interacting with the Veo3 video generation endpoints.

Blotato API Key: Insert your master key parameter in place of YOUR_API_HERE inside all downstream HTTP requests.

Google Sheets OAuth2: Verification permissions for your content management sheet.

2. Sheet Matrix Layout
Ensure your target Google Sheet possesses two main tabs or appropriate mapping columns matching these exact headers:

Creation Flow: id, idea, caption, production, environment_prompt, final_output

Distribution Flow: PROMPT, DESCRIPTION, URL VIDEO, Titre, STATUS, row_number

📖 How to Use
Import Blueprint: Copy the provided JSON matrix and paste it directly onto your n8n workspace canvas.

Inject Credentials: * Connect your Gemini API accounts to the LangChain models.

Authorize your Google Sheets node access.

Open the HTTP nodes (Call Veo3 API, Retrieve Final Video URL, Upload Video to Blotato, and the platform-specific posting blocks) and replace placeholder authentication configurations with your active live keys.

Configure Social Channels: Open the Assign Social Media IDs node and replace the "1111" string values with your true brand account identification numbers.

Go Live: Ensure the Call Veo3 API and Retrieve Final Video URL nodes are toggled back to Enabled (as they are default disabled during workflow imports), then flip the global switch to Active.
