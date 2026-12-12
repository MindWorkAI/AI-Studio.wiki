Deutsch: [[Datenquellen]]

**Data sources** let the AI answer from your own documents: a file, all files of a folder, or the data of your organization on an ERI server. The AI searches them when a question calls for it, and names the passages it used.

Data sources are a beta feature: almost ready, but expect some bugs. Your e-mails can come in as well, as mailboxes, which are a prototype of their own; see [[Mailboxes]].

## Switching data sources on

1. Open "Settings" → "App Options".
2. Under "Preview feature visibility", choose "Also show features in beta: these are almost ready for release; expect some bugs".
3. Under "Select preview features", choose "RAG: Preview of our RAG implementation where you can refer your files or integrate enterprise data within your company".

The navigation bar then shows "Data sources", and the chat gets a button for choosing data sources.

## What you need

Files and folders on your computer need an **embedding provider**. It turns your texts into numbers that AI Studio can search. Set one up in "Settings" → "Configure Embedding Providers"; see [[Providers and Models|Providers-and-Models]].

With an embedding provider in the cloud, your documents are sent to that provider, and embedding can cost money, also repeatedly after changes. AI Studio asks you to confirm this. An embedding provider on your own computer, for example, with ollama, keeps your documents with you.

Data sources on an ERI server need no embedding provider: the server searches its data itself.

## Adding a data source

Open "Settings" → "Configure Data Sources", or the gear icon on the "Data sources" page, and click "Add Data Source":

- "Local File": one file. Audio and video files are transcribed first, which needs a transcription provider.
- "Local Directory": all files of a folder, and with "Include subfolders?" also those of its subfolders.
- "External Data (ERI-Server v1)": the data of your organization on an ERI server.
- "Mailbox (IMAP)": your e-mails on a mail server. It appears once you switch on the prototype for mailboxes; see [[Mailboxes]].

### Files and folders

- "Data Source Name": at most 40 characters.
- "Description": what the data source contains. It helps the AI choose the right data source.
- "Embedding": the embedding provider.
- "Required provider confidence level": only providers at this level or higher may see the content.
- "Where a chat may send data after reading this data source": see [Where a chat may send data](https://github.com/MindWorkAI/AI-Studio/wiki/Tools-in-the-Chat#where-a-chat-may-send-data). The default keeps your content out of web searches.

For a folder, "Files to include" decides which files AI Studio reads, by default all documents and text files. Separate patterns with semicolons, for example, `*.pdf;*.docx`. The expert settings offer more: hidden files and folders, files and folders to leave out, such as `node_modules/`, a size limit of 1,024 MB by default, and how AI Studio cuts the documents into pieces.

### ERI servers

Enter the "ERI v1 Server Hostname" and the "Port", then click "Test connection & read available metadata". After a successful test, choose the "Authentication Method" that the server offers, enter your credentials, and choose a retrieval process. Under "Your security policy", decide whether the content may go to any provider or only to self-hosted ones.

Your IT department gives you the address and the way to sign in. To build an ERI server yourself, see [[ERI Server|Assistant-ERI-Server]].

## Indexing

AI Studio prepares files and folders in the background. The "Data sources" page shows the progress of each data source: how many files are indexed, which are waiting, and which were skipped and why, for example, because a PDF has no readable text, a file is too large, or a recording needs a transcription provider. Images aren't indexed.

AI Studio indexes large data sources in steps of a few minutes, so that your other data sources get their turn in between. Between two steps, AI Studio can pause, to spare an embedding server which many people share, for example, in your organization. Set the pause under "Settings" → "Configure Data Sources", or with the gear icon on the "Data sources" page: AI Studio waits for a random time between "Shortest pause between indexing steps" and "Longest pause between indexing steps", each from 0 to 300 seconds. Both are 0 seconds by default, which means no pause. The pause applies to mailboxes as well. While a pause is set, the "Data sources" page names it under "Background embeddings", for example, "Between two steps, AI Studio pauses for 30 to 90 seconds, to spare an embedding server which many people share." Your organization can also fix one bound or both; a lock then shows which one you can't change. **Requires AI Studio v26.10.1 or newer.**

Instead of two sliders, one slider with two handles sets the pause: "Pause between indexing steps", from 0 to 300 seconds, in steps of 5 seconds. If your organization fixed a bound, the option shows a lock, and you can't move the handle of that bound. **Requires AI Studio v26.12.1 or newer.**

AI Studio notices when files change, and updates the index by itself. You can switch this off with "Automatic local data source refresh" and update a data source with "Refresh" instead. A new folder can be searched once its first indexing is finished.

## Using data sources in the chat

1. In the chat, click "Select the data you want to use here." in the toolbar.
2. Switch on "Are data sources enabled?".
3. Choose how the AI uses them:
   - "AI-based data source selection" on: the AI picks the fitting data sources itself. Off: you choose them under "Available Data Sources".
   - "Semantic Search" on, the default: the AI searches your data sources whenever a question calls for it. Off: AI Studio searches them with every message before the AI answers, which is called classic RAG.

Semantic Search needs a model that can use tools. Otherwise, AI Studio uses classic RAG, and the selection says why.

Data sources that the selected provider may not see are greyed out or missing. To start every new chat with certain data sources, set them in the "Chat Options" under "Data Source Selection".

## Sources in the answer

The passages the AI received are listed below its answer, as "Sources provided by the data providers". The eye button shows exactly what the AI received from a source.

For documents with pages, the page numbers of a source are links: each opens the document at its page, and a range of pages, such as "33–57", opens at its first page. This works only for PDFs, and only with programs that AI Studio can tell a page. Otherwise, the document opens as its program opens it by itself, usually at the beginning, and the page number in the source tells you where the passage is. **Requires AI Studio v26.10.1 or newer.**

AI Studio can tell these programs a page:

- Windows: Adobe Acrobat and Acrobat Reader, Foxit PDF Reader and Foxit PDF Editor, PdfCraft, and the browsers Microsoft Edge, Google Chrome, Firefox, Opera, and Brave.
- Linux: Evince, Atril, Xreader, Okular, Zathura, PdfCraft except as an AppImage, and the browsers Google Chrome, Chromium, Microsoft Edge, and Firefox. Papers, the newer document viewer of GNOME, isn't among them.
- macOS: PdfCraft. On macOS, AI Studio can't tell Preview or a browser a page.

When AI Studio runs as a Flatpak, no document opens at its page. This is a technical limit of the Flatpak, not a fault of AI Studio: the sandbox doesn't let AI Studio start the program itself, and the way through the system, which AI Studio has to take instead, knows no pages.

When a document opens without the page you clicked, AI Studio tells you on which page the passage is and why it couldn't open the document there: for example, because AI Studio runs as a Flatpak, or because the program that shows the document doesn't allow choosing a page. In the Flatpak, the tooltip of a page number says so already. **Requires AI Studio v26.12.1 or newer.**

## Limits

Two settings of a data source decide how much text the AI receives from it:

- "How many matches do you want at most per query?": 10 by default, and at least 10.
- "Token limit": how long a single match may be. By default, a match may be as long as the embedding provider takes at once. The field names this limit, often 8,192 tokens.

For files and folders, both are under "Show Expert Settings". On an ERI server, the server decides how long a match is.

Files and folders return at most this many matches. **Requires AI Studio v26.11.1 or newer.** Older versions could return up to twice as many, because the search by meaning and the search by words each brought their own matches.

With classic RAG, AI Studio sends the matches of all chosen data sources along with your message. With matches of 8,192 tokens, the default of 10 matches can already hold about 80,000 tokens per data source. That's more than many models take, especially models you run yourself. AI Studio therefore sends only as many matches as fit into half of the model's context window; the rest stays for the chat and the answer. When AI Studio doesn't know the context window, it sends at most 100,000 characters. For a model you run yourself, you can state its window under "Override Model Limits"; see [[Providers and Models|Providers-and-Models]]. The data sources take turns: first the best match of each, then the second best, and so on. AI Studio shortens a match longer than the whole limit. Matches that don't fit are left out, and AI Studio tells you so with each answer. **Requires AI Studio v26.11.1 or newer.** Older versions sent all matches, and the provider turned the message down when they were too many. A long chat with large attachments can still exceed what the model takes; see [[Troubleshooting]].

"AI-based data validation" keeps only the matches that fit your question best. It asks the AI once for each match, though, so many matches mean many requests. It appears in the chat once you switch on "Validate the retrieval contexts?" under "AI Task: Retrieval Context Validation" in the settings; before v26.12.1, the option is "Enable the retrieval context validation agent?" under "Agent: Retrieval Context Validation Options".

Matches that the AI judges as not fitting your question are left out, however sure the AI is. When none of them fits, the AI answers without your data sources, as when the search finds nothing. When the check fails for a match, for example, because the AI gives no usable answer, the match stays; when it fails for all matches, AI Studio tells you. **Requires AI Studio v26.12.1 or newer.** Older versions also kept matches that the AI had judged as not fitting.

Semantic Search gets the matches page by page. A single search returns at most 100,000 characters; see [Tools in the Chat](https://github.com/MindWorkAI/AI-Studio/wiki/Tools-in-the-Chat#limits). Matches that don't fit start the next page, which the AI can ask for, so it reaches every match. AI Studio shortens a match longer than a whole page and tells the AI so. When the AI searches several data sources at once, they share one page; the AI gets the rest by searching a data source alone. **Requires AI Studio v26.11.1 or newer.** In older versions, matches that didn't fit were left out, and no later page brought them back.

What helps:

- Keep the default of 10 matches.
- Lower the "Token limit". More matches then fit into a message and into a search. AI Studio indexes the data source again afterward, which costs money with an embedding provider in the cloud.
- With classic RAG, switch on "Semantic Search", choose fewer data sources, or choose a model with a larger context window. More matches then reach the AI.

## Where to go next

- [[Tools in the Chat|Tools-in-the-Chat]]: Semantic Search and the other tools.
- [[Provider Confidence|Provider-Confidence]]: keep confidential documents away from some providers.
