Deutsch: [[Den Chat nutzen|Den-Chat-nutzen]]

In the chat, you talk to the AI model of your choice. This page explains the chat page, sending messages, working with the answers, and the options of the chat.

## The chat page

- **The title** shows where the chat belongs: "Chat in Workspace" with the name of the workspace, or "Disappearing Chat" for a chat outside the workspaces.
- **The provider selection** below the title decides which model answers. You can switch it between messages.
- **The input field** shows the provider in use in its label. Below it, a counter shows how many tokens the chat uses.
- **The toolbar** below the input field holds the buttons for new chats, templates, attachments, formatting, the system prompt, profiles, tools, and data sources.

At the right end of the toolbar, AI Studio reminds you: "LLMs can make mistakes. Check important information."

## Writing and sending

Type your message and press Enter, or click the send arrow at the end of the input field. Press Shift+Enter for a new line. You can change this in the "Chat Options" under "Shortcut to send input":

- "Enter is sending the input": the default.
- "Modifier key + enter is sending the input": Enter alone starts a new line; Shift, Ctrl, Alt, or Cmd with Enter sends.
- "No key is sending the input": only the send arrow sends.

The buttons "Bold", "Italic", "Heading", "Bulleted List", and "Code" format the selected text in Markdown.

To attach files, click the paperclip or drop the files anywhere on the chat page. See [[Attachments]].

## While the AI answers

The answer appears while the model writes it. Meanwhile, you can't change the input, the provider, the profile, the tools, or the data sources; your choices apply again from the next message.

- "Stop generation" ends the answer early. The part already written stays.
- You can open another chat or another page in the meantime. The answer keeps being written, and the "Chat" icon in the navigation bar changes its color while it does.

When the model uses tools, a box shows "Using tool:" and the name of the tool.

Before the answer appears, AI Studio tells you what is happening: "Processing the prompt..." until the model starts to respond, and "The model is thinking..." while it reasons before it writes the answer. **Requires AI Studio v26.12.1 or newer.**

## The token counter

The counter below the input field shows how many tokens the chat uses, for example, "approx. 12,000 of 128,000 tokens", including your current message and the share of tools. It turns orange when the chat uses 80 percent of what the model can handle, and red when it uses all of it or carries more images than the model accepts. Long chats then become slow, expensive, or fail; start a new chat, or remove messages you no longer need.

"approx." means that AI Studio estimates the number. It counts with a tokenizer of its own, which differs from that of the model by a few percent on prose and by more on code. Once the provider reports how many tokens the chat used, usually with the first answer, the number is exact and "approx." goes away. It comes back when you delete a message or switch to another model, and it stays with providers that report nothing. The share of the message you are writing ("plus approx. … for your message") and, while tools work, their share ("of which approx. … from tools") are always estimates. When the preview feature for data sources is on, a tokenizer file for the model in the [expert settings](https://github.com/MindWorkAI/AI-Studio/wiki/Providers-and-Models#expert-settings) of the provider makes the number exact from the start.

**Requires AI Studio v26.12.1 or newer.** Once the chat with your message would take 95 percent of the context window or more, AI Studio asks before sending it, unless you chose otherwise in the [settings of chat compression](https://github.com/MindWorkAI/AI-Studio/wiki/Using-the-Chat#settings-of-chat-compression): "This chat nearly fills the context window of the model", or "This chat is too long for the model" when it no longer fits at all.

- "Send anyway" sends your message as it is. The answer may break off, or the provider may refuse your message or leave out a part of the conversation.
- "Compress chat" compresses the chat, see [Compressing a chat](https://github.com/MindWorkAI/AI-Studio/wiki/Using-the-Chat#compressing-a-chat). Your message goes along into the input field of the new chat, so you can send it there. The dialog offers this only when compressing makes enough room for your message. Otherwise, it says why compressing would not help, for example, because your message alone nearly fills the window, or because the new chat would keep a large file of your last message.
- "Cancel" leaves your message in the input field.

The gear at the top of the notice, "Settings of chat compression", opens these settings, so that you can decide what AI Studio does in such a case from now on, such as compressing automatically.

The notice needs the context window of the model. AI Studio knows the windows of common models and reads them from the list of models of many services, see [Expert settings](https://github.com/MindWorkAI/AI-Studio/wiki/Providers-and-Models#expert-settings). When it knows none, for example, for a model on your own server which names no window, enter it under "Override Model Limits" in the settings of the provider.

## The system prompt

The eye in the toolbar, "Show the complete system prompt the AI receives", opens the system prompt of the chat: the instructions the AI receives ahead of your conversation. AI Studio assembles it from up to five parts and shows each under its own heading, in the order in which the AI reads them:

- the current date and time;
- the default prompt of AI Studio, the prompt of your chat template, which replaces it, or the prompt of an assistant;
- data from your data sources;
- your profile, unless the chat template doesn't allow profiles;
- the instructions for your tools, worded for this chat.

A chat which you start from the result of an assistant, for example, with "Send to ..." and "New Chat", gets the prompt which the assistant chooses for it: the default prompt of AI Studio, the system prompt of the assistant, or a chat prompt which the assistant writes for your follow-up questions. A chat prompt keeps the role of the assistant and the settings you chose, such as the language, but not its rules for the result, such as a fixed format. The heading of this part names the assistant, and for a chat prompt, a note below it says that it differs from the instructions with which the assistant created its result. **Requires AI Studio v26.11.1 or newer.**

The data from your data sources is what AI Studio sent with your last message. With classic RAG, AI Studio searches your data sources again when you send your next message and replaces this part; with Semantic Search, the AI receives what it finds as the result of its search. Which passages an answer received, its [sources](https://github.com/MindWorkAI/AI-Studio/wiki/Data-Sources#sources-in-the-answer) show. You can copy each part on its own, or the whole prompt with "Copy the complete prompt". **Requires AI Studio v26.11.1 or newer.**

## Working with messages

Each message has a header with "You" or "AI" and the time. Its buttons depend on the message:

| Button | Where | What it does |
|---|---|---|
| Copy, "Copies the content to the clipboard" | every message | Copies the message as Markdown, with its sources. |
| "Edit" | your last message | Puts your message and its attachments back into the input field. If the AI has already answered, AI Studio asks first and removes the answer. |
| "Regenerate" | the last answer | Asks the current provider again. Useful after switching to another model. |
| "Roll back to this response" | earlier answers | Removes everything after this answer, including attachments. |
| "Removes this block" | every message | Removes the message after asking you. |
| "Export AI response" | answers | Saves the answer as a document, also in one of your Word templates, or a single table or code block; see [Pandoc and File Formats](https://github.com/MindWorkAI/AI-Studio/wiki/Pandoc-and-File-Formats) and [Document Templates](https://github.com/MindWorkAI/AI-Studio/wiki/Document-Templates). |
| "Send to ..." | your messages and the answers | Sends the text to an assistant, or into a "New Chat", where it waits in the input field. |

Code blocks in a message have their own save button, for example, "Save as Python (.py)".

AI Studio colors the code in Python, JavaScript, TypeScript, Java, C, C++, C#, Go, Kotlin, Rust, SQL, shell scripts, PowerShell, Lua, CSS, HTML, XML, JSON, and YAML. When a code block names no language, AI Studio recognizes it from the code, if it's clear: it colors the block, and its save button suggests the matching extension, for example, "Save as C# (.cs)". **Requires AI Studio v26.11.1 or newer.** Older versions color more languages, such as Ruby or PHP, but save a code block without a language as a text file.

Formulas have buttons as well: point at one to copy its LaTeX code or to save it as a LaTeX file, and the export menu of an answer offers its formulas, too. When a model puts a single formula into a code block marked as LaTeX, the chat shows it as a formula. **Requires AI Studio v26.11.1 or newer.** Older versions show formulas without buttons, and such a code block as code.

## Tools and sources in answers

When the AI used tools, a wrench button next to the time shows them, for example, "Show 2 tool calls". Click it to see each call with its arguments and its result, and whether it was "Executed", "Failed", or "Blocked".

When an answer relies on sources, such as web pages or your data sources, they're listed below the answer with numbers like [1]. "Number of sources" in the header jumps to the list. See [[Tools in the Chat|Tools-in-the-Chat]] for setting up the tools.

## New chats and copies

| Button | What it does |
|---|---|
| "Start temporary chat" | Starts a new chat outside the workspaces. |
| "Start new chat in workspace '…'" | Starts a new chat in the workspace of the open chat. |
| "Delete this chat & start a new one." | Deletes the open chat after asking you, and starts a new one. |
| "Move the chat to a workspace, or to another if it is already in one." | Moves the chat into a workspace you choose. |
| "Copy this chat & continue in the copy." | Copies the chat under a new name and opens the copy. |
| "Compress this chat & switch to a new chat with its summary." | Continues the chat in a new chat with a summary, see [Compressing a chat](https://github.com/MindWorkAI/AI-Studio/wiki/Using-the-Chat#compressing-a-chat). Without workspaces, it says "Compress this chat: its summary takes the place of the earlier messages." instead. Requires AI Studio v26.12.1 or newer. |
| "Save chat" | Saves the chat, if you chose to store chats manually. |

A new chat takes its name from the first ten words of your first message. You rename it in the workspace list; see [[Workspaces and Chat Search|Workspaces-and-Chat-Search]].

## Compressing a chat

**Requires AI Studio v26.12.1 or newer.** A long chat gets slow and expensive, and at some point it no longer fits into the context window of the model. "Compress this chat & switch to a new chat with its summary." in the toolbar lets the AI summarize the chat, and the conversation continues in a new chat:

- The new chat holds the summary, your last message with its files, and the last answer of the AI. The summary stands ahead of your last message, which stays as you wrote it, and so does the answer.
- It keeps the profile, chat template, provider, tools, and data sources of your chat, and it is named after it, for example, "Project plan (continued)".
- The summary takes in the text of the documents and transcripts you attached. Of images, it keeps what the conversation said about them. A note above the summary reminds you that it only describes the files attached in the original chat: attach a file again when the AI needs its full content.
- Your original chat stays as it is, so you can always go back to the whole conversation.

The dialog "Compress Chat" asks for the "Name of the new chat", and under "What should the summary pay particular attention to? (optional)", you can give the summary a focus. "Compress & switch" starts. A long chat is summarized in several parts, which takes a while. When your last message got no answer, for example, because the chat had grown too long for the model, the new chat puts that message into its input field, so you can send it there.

Compressing needs an answer of the AI and a model with a context window of at least 8,192 tokens: the model of the chat, or the model you picked for compressing. When neither is large enough, the button stays off, and its tooltip says why.

Without workspaces, AI Studio stores no chats, so there is no new chat to switch to: the summary takes the place of the earlier messages of the chat, and your last message and the last answer of the AI stay as they are. The message you are writing stays in the input field. The dialog then says "Compress" instead of "Compress & switch".

### Settings of chat compression

"Settings" → "AI Task: Chat Compression" holds the settings of compressing. The gear "Settings of chat compression" at the top of the dialog "Compress Chat" and of the notice before sending opens the same settings.

- "What should happen when a chat grows too long for the context window?" decides what AI Studio does before sending a message which fills the window: "Ask me what to do" shows the notice, as described in [The token counter](https://github.com/MindWorkAI/AI-Studio/wiki/Using-the-Chat#the-token-counter). "Compress automatically and continue in a new chat" and "Compress automatically and replace the earlier messages" start the summary right away; the dialog shows its progress, and you can still cancel it. Afterward, AI Studio sends your message. "Send the message without asking" sends it as it is. Assistants cannot compress their request, so they ask unless you chose to send without asking.
- "Fill level of the context window from which AI Studio steps in" sets the share from 50 to 95 percent; by default, AI Studio steps in at 95 percent. A lower share keeps more room for long answers.
- "Select a minimum confidence level" sets the confidence the model picked for compressing needs, see [[Provider Confidence|Provider-Confidence]].
- The model selection sets the model which writes the summary, such as one with a large context window, which summarizes long chats in fewer steps. "Use the model of the chat" leaves it to the model of the chat. When the picked model may not see a chat, for example, because of a data source of the chat, or when it is too small or below the minimum confidence, the model of the chat writes the summary, and the dialog tells you why. The chat continues with its own model either way.
- "Longest summary" sets how many tokens a summary takes at most, from 1,024 to 32,768; by default, 8,192. A summary never takes more than a quarter of the context window.
- "Preselect what the summary should pay particular attention to" fills in the focus of the dialog. Compressing automatically uses this focus.

Your organization may preset or lock these settings.

## Chat Options

The gear icon next to the title, "Show the chat options", opens the "Chat Options". Changes apply at once. Besides the send shortcut and the preselection of provider, profile, and chat template, you find:

- "When returning to the chat page": what the chat page shows when you come back to it, for example, from an assistant or the settings. "Reopen the last chat until AI Studio closes", the default, shows the chat you left, together with the message you started in it; a chat which is not saved waits there as well. "Reopen the last chat, also after a restart" brings your last chat back after AI Studio starts again, too, if it is saved. "Start a new chat" shows a new chat every time, as older versions did. Whatever an assistant sends to the chat, and a direct chat launcher tile, takes precedence. **Requires AI Studio v26.12.1 or newer.**
- "Show the latest message after loading?": whether an opened chat shows its newest or its oldest message.
- "Read changed attachments again?": whether AI Studio sends the new content of an attached file that changed since you sent it. By default, the AI keeps receiving the content the file had when you first sent it.
- "Provider selection when creating new chats": whether a new chat starts with the provider you used last or with your preselected one.
- "Provider selection when loading a chat and sending assistant results to chat": whether an opened chat continues with its own provider, the one you used last, or your preselected one.
- "Default tools for chat": the tools every new chat starts with.

## When something goes wrong

Errors appear as a notice at the edge of the window. The answer that failed is removed, and your message stays, so you can resend it with "Edit". Common causes:

- "The API key might be invalid": check the key in the settings of the provider.
- "The provider is overloaded" or "too many requests were sent": wait a moment and try again.
- "The data of the chat, including all file attachments, is probably too large": start a new chat, or attach fewer or smaller files.
- "The selected model is no longer available": choose another model in the settings of the provider.

When the input field reads "Select a provider first", choose a provider. When the provider selection says that no provider is configured or none meets the requirements, add a suitable provider in the settings; see [[Providers and Models|Providers-and-Models]].

## Where to go next

- [[Workspaces and Chat Search|Workspaces-and-Chat-Search]]: keep, find, and organize your chats.
- [[Attachments]]: give the AI files, images, and recordings.
