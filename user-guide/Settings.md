Deutsch: [[Einstellungen]]

Open "Settings" in the navigation bar. The page groups the settings into panels; click a panel to open it. AI Studio saves every change at once, so there is no Save button.

## The panels

| Panel | What for | More |
|---|---|---|
| "Provider Confidence" | How much you trust which provider, and a minimum for the whole app | [Provider Confidence](https://github.com/MindWorkAI/AI-Studio/wiki/Provider-Confidence) |
| "Configure LLM Providers" | The providers and models you chat with | [Providers and Models](https://github.com/MindWorkAI/AI-Studio/wiki/Providers-and-Models) |
| "Configure Embedding Providers" (beta) | The models that prepare your documents for data sources | [Data Sources](https://github.com/MindWorkAI/AI-Studio/wiki/Data-Sources) |
| "Configure Transcription Providers" | The models that turn speech into text | [Voice Input](https://github.com/MindWorkAI/AI-Studio/wiki/Voice-Input) |
| "App Options" | Language, look, updates, defaults, and more; see below | |
| "Tool Settings" | Which tools exist, their settings, their minimum confidence, and which tool calls you confirm | [Tools in the Chat](https://github.com/MindWorkAI/AI-Studio/wiki/Tools-in-the-Chat) |
| "Configure Data Sources" (beta) | Your files, folders, and ERI servers as data sources | [Data Sources](https://github.com/MindWorkAI/AI-Studio/wiki/Data-Sources) |
| "Configure Document Templates" | Your Word and PowerPoint templates for exports and slides | [Document Templates](https://github.com/MindWorkAI/AI-Studio/wiki/Document-Templates) |
| "AI Task: Data Source Selection" (beta) and "AI Task: Retrieval Context Validation" (beta) | The models that choose data sources and check what they found | [Data Sources](https://github.com/MindWorkAI/AI-Studio/wiki/Data-Sources) |
| "AI Task: Chat Compression" | The model that summarizes a long chat, and what happens when a chat fills the context window | [Using the Chat](https://github.com/MindWorkAI/AI-Studio/wiki/Using-the-Chat#settings-of-chat-compression) |
| "AI Task: Text Content Cleaner" | The model that cleans up web pages loaded with "Read content from web?" | [Assistants](https://github.com/MindWorkAI/AI-Studio/wiki/Assistants) |
| "AI Task: Security Audit for external Assistants" | The check of assistant plugins before you activate them | [Plugins](https://github.com/MindWorkAI/AI-Studio/wiki/Plugins) |
| "AI Task: Document Structure Analysis" and "AI Task: Filling Document Templates" | The models that analyze and fill your Word templates when you export into them, and what happens to fields they don't fill | [Document Templates](https://github.com/MindWorkAI/AI-Studio/wiki/Document-Templates#filling-a-word-template) |
| "Data Backup & Restore" | Back up all your data, or restore it | [Backup and Restore](https://github.com/MindWorkAI/AI-Studio/wiki/Backup-and-Restore) |

The panels marked beta appear once you switch on the data sources; see [[What AI Studio Offers|What-AI-Studio-Offers]].

The panels starting with "AI Task:" each set the model of a task which AI Studio hands to a model on its own: the data source selection, the retrieval context validation, the summary when compressing a chat, the text content cleaner, the security audit, and the analysis and filling of Word templates. **Requires AI Studio v26.12.1 or newer:** they also set the minimum confidence of that model, and the empty entry of the model selection names the model AI Studio uses instead, such as "Use the model of the chat". Older versions call these panels "Agent: …", such as "Agent: Text Content Cleaner Options".

Some settings live elsewhere:

- **Chat options** and **workspace options**: the gear icons on the chat page; see [[Using the Chat|Using-the-Chat]] and [[Workspaces and Chat Search|Workspaces-and-Chat-Search]].
- **Profiles** and **chat templates**: "Manage your profiles" and "Manage your templates"; see [[Profiles]] and [[Chat Templates|Chat-Templates]].
- **The options of each assistant**: the gear icon on its tile or in the assistant; see [[Assistants]].

## App Options

"Language and look"

- "Language behavior": follow the language of your system, or choose a "Language" yourself.
- "Form of address": whether AI Studio addresses you formally or informally. The option shows only when AI Studio speaks a language with both forms of address, such as German. When you switch, all texts change right away, and so do the conversations of the BeyondFacts Lab. **Requires AI Studio v26.12.1 or newer.**
- "Color theme": follow your system, or always light or dark.
- "Interface size on this screen": how large AI Studio appears on the screen its window is on. "System scaling" follows your operating system; with "Custom", you choose a percentage with a slider. On the screen of a laptop, "App default", the default there, shows AI Studio in the same size on every laptop. AI Studio remembers the size for each screen and switches to it when you move its window to another screen. **Requires AI Studio v26.11.1 or newer.** Older versions always follow the scaling of your operating system.
- "Navigation bar behavior": whether the navigation bar expands, and whether it shows tooltips.
- "Start page": the page AI Studio opens with, from the next start on.
- "Enable spellchecking?": spellchecking in all input fields. Depending on your system, right-click a word for corrections.
- "Save energy?": updates a streaming answer every three seconds instead of continuously.

"Messages and requests"

- "Close messages about exported files automatically?": whether the message after an export closes by itself.
- "Show details when suspicious content was removed?": see [[Privacy and Security|Privacy-and-Security]].
- "Request timeout": how long AI Studio waits for a provider, from 2 to 60 minutes; 60 by default.
- "Share feature usage with operators of self-hosted servers?": see [[Privacy and Security|Privacy-and-Security]].

"Updates"

- "Check for updates": never, at every start, or every hour, day, or week; every hour by default.
- "Update installation method": install updates yourself, or automatically.

Some installations update in other ways, for example, through Flatpak or your IT department. Then these settings are locked; see [Updates](https://github.com/MindWorkAI/AI-Studio/wiki/Installing-AI-Studio#updates).

"Defaults"

- "Preselected provider": the provider for the whole app. A provider you choose in the options of an assistant takes precedence.
- "Preselect one of your profiles?": the profile for the whole app.

"Voice input"

- "Select a transcription provider", "Voice recording shortcut", and "Transcription audio quality"; see [[Voice Input|Voice-Input]].

"More"

- "Add a notice to AI-generated content?": see [[Privacy and Security|Privacy-and-Security]].
- "Preview feature visibility" and "Select preview features": switch on features that are still in development; see [Preview features](https://github.com/MindWorkAI/AI-Studio/wiki/What-AI-Studio-Offers#preview-features).
- "Show administration settings?": shows the tools for IT departments, such as exporting a provider as a configuration; see [[Enterprise IT|Enterprise-IT]].

## Settings of your organization

Your organization may manage some settings for you. Such a setting shows a red lock and the tooltip "This feature is managed by your organization and has therefore been disabled." Providers, data sources, and tools of your organization show a building icon or a note in their row. Some settings are only defaults of your organization, which you can still change.

## Where AI Studio keeps your settings

In the file `settings.json`, in the configuration folder of AI Studio:

- Windows: `%APPDATA%\com.github.mindwork-ai.ai-studio\`
- macOS: `~/Library/Application Support/com.github.mindwork-ai.ai-studio/`
- Linux: `~/.config/org.mindworkai.AIStudio/`; with the Flatpak, `~/.var/app/org.mindworkai.AIStudio/config/org.mindworkai.AIStudio/`

The "Information" page shows the folders on your device. Your API keys aren't in the file; they are in the secure storage of your system. To move your settings to another device, use a backup; see [[Backup and Restore|Backup-and-Restore]].

## Where to go next

- [[Backup and Restore|Backup-and-Restore]]
- [[Troubleshooting]]
