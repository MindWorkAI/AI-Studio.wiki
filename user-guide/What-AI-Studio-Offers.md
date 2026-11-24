Deutsch: [[Was AI Studio bietet|Was-AI-Studio-bietet]]

AI Studio brings AI models from many providers into one desktop app. This page gives you an overview of what you can do with it.

## Chat

Talk to the model of your choice, and switch the model whenever another one suits your task better. Keep your chats in **[[workspaces|Workspaces-and-Chat-Search]]**, or start a chat that deletes itself. Attach files and images, and export answers, for example, as a Word document. [[Pandoc and File Formats|Pandoc-and-File-Formats]] lists the formats. See [[Using the Chat|Using-the-Chat]] for the details.

You can prepare your chats, too:

- **[[Profiles]]** tell the AI who you are and how you want your answers, so you don't have to repeat it in every chat.
- **[[Chat templates|Chat-Templates]]** start a chat with prepared instructions, for example, for a recurring task.

## Assistants

Assistants handle common tasks without you writing a prompt. You fill in a form, and the assistant writes the instructions for the AI. The "Assistants" page groups them as follows: [[Assistants]] explains how they work.

| Group | Assistant | What it does |
|---|---|---|
| General | [Text Summarizer](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-Text-Summarizer) | Summarizes a text. |
| | [Translation](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-Translation) | Translates a text into another language. |
| | [Grammar & Spelling](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-Grammar-and-Spelling) | Checks the grammar and spelling of a text. |
| | [Rewrite & Improve](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-Rewrite-and-Improve) | Rewrites and improves a text in a style you choose. |
| | [Prompt Optimizer](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-Prompt-Optimizer) | Improves a prompt along a structured guideline. |
| | [Synonyms](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-Synonyms) | Finds synonyms for a word or phrase. |
| | [Model Comparison](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-Model-Comparison) | Compares two models blindly, on the same request or on your own tasks. **Requires AI Studio v26.11.2 or newer.** |
| | [Assistant Builder (beta)](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-Builder) | Creates assistants of your own. |
| Business | [E-Mail](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-E-Mail) | Writes an e-mail for a given context. |
| | [SWOT Analysis](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-SWOT-Analysis) | Finds strengths, weaknesses, opportunities, threats, and next steps in your information. |
| | [Document Analysis](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-Document-Analysis) | Analyzes a document along rules you define and extracts key information. |
| | [Batch Processing](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-Batch-Processing) | Processes all documents of a folder in one run and collects the results. |
| | [My Tasks](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-My-Tasks) | Finds the tasks you need to do in a text or an e-mail. |
| | [Agenda Planner](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-Agenda-Planner) | Plans the agenda of a meeting, seminar, or similar event. |
| | [Job Posting](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-Job-Posting) | Writes a job posting from a job description. |
| | [Legal Check](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-Legal-Check) | Answers questions about a legal document. |
| | [Icon Finder](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-Icon-Finder) | Suggests search terms for icons that fit a context. |
| | [Slide Assistant](https://github.com/MindWorkAI/AI-Studio/wiki/Slide-Assistant) | Turns texts and documents into slides, also as a PowerPoint file in the design of your template. |
| | [Visual Briefing (beta)](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-Visual-Briefing) | Turns documents, data, images, audio, and video into an interactive briefing for your audience. |
| Learning | [Bias of the Day](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-Bias-of-the-Day) | Introduces you to one cognitive bias every day. |
| | [BeyondFacts Lab (prototype)](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-BeyondFacts-Lab) | Helps researchers prepare step by step for a challenging appearance, such as a panel discussion. **Requires AI Studio v26.11.2 or newer.** |
| Software Engineering | [Coding](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-Coding) | Helps you write and debug code. |
| | [ERI Server (beta)](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-ERI-Server) | Generates a server that connects your organization's data to AI Studio. |
| AI Studio Development | [Localization](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-Localization) | Translates the texts of AI Studio into other languages. |
| | [Log Viewer](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-Log-Viewer) | Shows and filters the log files of AI Studio. |

Assistants that you or your organization install as plugins appear under their categories, next to the built-in assistants, and may bring categories of their own. You can collapse or hide categories you rarely need; see [[Assistants]]. **Requires AI Studio v26.11.2 or newer;** older versions show all of them under "Installed Assistants".

## Tools

AI models can use tools on their own: "Web Search", "Read Web Page", and "Search Confluence". When you ask something a model can't answer from what it knows, it looks it up and names the sources it used. You decide which tools a model may use. See [[Tools in the Chat|Tools-in-the-Chat]].

## Your own data (beta)

The AI can answer from your own documents. Add folders and files from your computer, or data of your organization, as **data sources**. The AI searches them when a question calls for it, and names the passages it used. For your own files, AI Studio keeps the search index on your computer. See [[Data Sources|Data-Sources]]. As a prototype, the AI also searches and reads your e-mails; see [[Mailboxes]].

## Voice input

Dictate your messages instead of typing them, and have recordings, audio files, and video files transcribed. For this, you add a transcription provider, which can also run on your own computer. See [[Voice Input|Voice-Input]].

## Many providers

AI Studio works with OpenAI, Anthropic, Google, Mistral, xAI, DeepSeek, Alibaba Cloud, Perplexity, OpenRouter, Hetzner (experimental), IONOS, LiteLLM, Requesty, Hugging Face, Groq, and Fireworks.ai, with the AI services Helmholtz Blablador and GWDG SAIA for research, and with models you run yourself through ollama, LM Studio, llama.cpp, vLLM, or llmman. You're not tied to any of them. See [[Providers and Models|Providers-and-Models]].

## Privacy and control

- **You decide where your data goes.** With the provider confidence, you rate how far you trust each provider, and you can keep sensitive work away from providers you trust less. See [[Provider Confidence|Provider-Confidence]].
- **Your keys stay safe.** AI Studio keeps API keys in the credential store of your operating system.
- **AI Studio doesn't report to us.** It sends nothing to its developers. To look for new versions, it asks GitHub, and you can switch that off.

See [[Privacy and Security|Privacy-and-Security]].

## Plugins

Plugins extend AI Studio: language plugins translate the app, assistant plugins add assistants, and configuration plugins let your organization set up AI Studio for you. You manage them on the "Plugins" page; see [[Plugins]].

## For organizations

IT departments can manage AI Studio centrally: roll out providers, assistants, chat templates, and tools, set defaults, or lock settings. See [[Enterprise IT|Enterprise-IT]].

## Preview features

Some features are still in development. They are marked as beta here and appear only after you switch them on:

1. Open "Settings" → "App Options".
2. Under "Preview feature visibility", choose "Also show features in beta: these are almost ready for release; expect some bugs".
3. Under "Select preview features", choose the features you want.

## Free and lean

AI Studio is free for personal and commercial use. It needs little storage and memory, and runs even on low-cost hardware such as a Raspberry Pi. You only pay your provider for what you use.
