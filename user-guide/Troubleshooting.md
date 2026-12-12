Deutsch: [[Fehlerbehebung]]

When something goes wrong, AI Studio shows a message at the edge of the window, red for errors and yellow for warnings. The message usually names the cause, often with the text the provider sent. This page lists the most common problems and what helps.

## A provider doesn't answer

AI Studio retries by itself when a provider is busy or has a temporary problem: up to six times, waiting longer each time. If the request still fails, the message appears, and your message stays in the chat. Click "Edit" on it to put the text back into the input field, choose another provider if you like, and send it again. If the answer broke off, "Regenerate" asks the model again.

| The message says | What helps |
|---|---|
| "The API key might be invalid" or the key "is missing or was rejected" | Enter the key again: "Settings" → "Configure LLM Providers" → "Edit". |
| The API key contains "a space or a line break", "an invisible character", or a character "which an API key cannot contain" | Copy the key once more from the page of your provider, or type it, and enter it again where you entered it, e.g., "Settings" → "Configure LLM Providers" → "Edit". AI Studio removes spaces and line breaks around a key by itself. If your organization provides the key, contact your IT department. Requires AI Studio v26.12.1 or newer. |
| "You might not be able to use this provider from your location" or the provider "refused the request" | Your account may not be allowed to use the model, or the provider doesn't serve your region. Choose another model or provider. |
| "too many requests were sent" | Wait a moment and try again. If it happens often, check the limits of your plan with the provider. |
| You have no "API credits left" | Add credits to your account with the provider. |
| The provider "could not be reached", or "There were some problems with the request" | Check your network, VPN, and proxy. For a provider you run yourself, check that the server runs and that the address in the provider settings is right. |
| The request "timed out" | Try again. For long tasks, raise "Request timeout" in the [Settings](https://github.com/MindWorkAI/AI-Studio/wiki/Settings). |
| The provider "does not know the selected model", "Something was not found", or the model "is no longer available" | Edit the provider, click "Load models", and choose a current model. |
| The data is "too large for the selected model", or the text "was longer than the selected model accepts" | Remove attachments, [compress the chat](https://github.com/MindWorkAI/AI-Studio/wiki/Using-the-Chat#compressing-a-chat) (requires AI Studio v26.12.1 or newer), start a new chat, or choose a model with a larger context window. |
| "The selected model is not able to use tools" | Choose a model that can, or switch tools off; the message tells you how. |
| "The server might be down" or "The provider is overloaded" | Try again later, or choose another provider. |

## No provider to choose

Below the provider selection, AI Studio explains why it is empty:

- "No LLM providers are configured yet." Add one: see [[Providers and Models|Providers-and-Models]].
- "The use of all your LLM providers has been prohibited by your organization." Add a provider your organization allows, or ask your IT department.
- "No LLM providers meet the confidence requirements." A minimum confidence hides your providers, either for the whole app or for this assistant. Lower it, or add a provider you trust more; see [[Provider Confidence|Provider-Confidence]]. Your organization may have set the minimum.

## The models don't load

"Load models" works once you entered an API key, or for a provider you run yourself, once you chose its host. When loading fails, the message names the reason: a missing, invalid, or expired key, missing permissions, no credits, too many requests, or a provider that can't be reached.

For a provider you run yourself, "due to an unknown error" usually means that the server isn't running or the address is wrong. The address must start with `http://` or `https://`, for example, `http://localhost:1234`.

## AI Studio can't store your API key

"Failed to store the API key in the operating system" names the reason. On Linux, AI Studio needs a password manager with the FreeDesktop Secret Service and an unlocked default collection:

- "no default collection is configured": create a collection in your password manager, unlock it, and set it as the default.
- "the default collection is locked": unlock it in your password manager.
- "No compatible secure-storage service is available": set up a password manager that offers the Secret Service.

See [Secure storage for API keys](https://github.com/MindWorkAI/AI-Studio/wiki/Installing-AI-Studio#secure-storage-for-api-keys). On Windows and macOS, the details are in the log; see below.

## Files

- **A `.doc` file:** convert it to `.docx`, for example, with Microsoft Word.
- **HEIC, AVIF, or SVG images:** convert them to JPG or PNG.
- "Images are not supported by the selected provider and model": choose a model that reads images.
- **A file "needs Pandoc":** install Pandoc; see [[Pandoc and File Formats|Pandoc-and-File-Formats]].
- "No text could be read from the file": often a scanned PDF without a text layer. Run text recognition on it first.
- **The file "is currently open in another program":** close it there and try again.
- **Audio and video** need a transcription provider; see [[Voice Input|Voice-Input]].
- "Some files could not be accessed" after dropping them: choose them with the file chooser instead.

## Data sources

- **No embedding provider:** local data sources need one; add it right where AI Studio asks, or see [[Data Sources|Data-Sources]].
- **A data source "Needs attention":** open the data sources and look at its message. If its index can't be read anymore, "Repair this data source by indexing it anew" rebuilds it.
- **A folder "cannot be reached":** connect the drive it is on. AI Studio removes nothing from the index meanwhile.
- "Your data sources cannot be used with the selected providers": the data sources demand a provider you trust more. Choose another provider.
- "An ERI server reports 'Connection failed.'": check the address and port, and ask your IT department.
- The username, access token, or password of an ERI data source contains "an invisible character", "a space or a line break", or another character "which the ERI server cannot receive" or "which an access token cannot contain": enter it again under "Settings" → "Configure Data Sources" → "Edit". Spaces inside a password or username are fine, and AI Studio removes spaces and line breaks around it by itself. An umlaut or a typographic quotation mark can't reach the ERI server; if your password really contains one, or your organization provides the data source, contact your IT department. Requires AI Studio v26.12.1 or newer.
- The text "was longer than the selected model accepts" in a chat with data sources: the matches don't fit into the model. See [Limits](https://github.com/MindWorkAI/AI-Studio/wiki/Data-Sources#limits).
- **A mailbox no longer signs in:** after the server rejected the password, AI Studio doesn't try again, so that your account isn't locked. On the "Data sources" page, click "Change the password" or "Try to sign in again"; see [When the sign-in fails](https://github.com/MindWorkAI/AI-Studio/wiki/Mailboxes#when-the-sign-in-fails).
- "No encrypted connection to the server could be established" for a mailbox: your organization probably uses a certificate authority of its own. In "Settings" → "App Options", switch on "Use additional root certificates for external HTTPS requests?", choose the bundle under "Root certificate bundle path", and add the host of the mail server under "Allowed hosts for additional root certificates". Your IT department can also configure this for you.
- **A mailbox waits for you to agree:** a synchronization would remove many mails from the index at once. See [When many mails would leave the index](https://github.com/MindWorkAI/AI-Studio/wiki/Mailboxes#when-many-mails-would-leave-the-index).

## Updates

- "Failed to check for updates." AI Studio asks GitHub for new versions; AI Studio v26.12.1 and newer also ask our own update server and GitLab when GitHub doesn't answer. A firewall or proxy may block all of them; download the new version from the website instead.
- **AI Studio can't update itself,** for example, as a Flatpak or when your organization manages it. "Information" → "How to update" explains what to do.
- "AI Studio could not install the update. Please try again later." AI Studio couldn't download the update from any of its update servers, for example, because a firewall or proxy blocks the download. Your installed version is unchanged and keeps working: try again later, or download the new version from the website. Requires AI Studio v26.12.1 or newer.
- **AI Studio no longer responds after a failed update,** for example, when the setup couldn't start. Close AI Studio and start it again: your installed version is unchanged, so you can simply try the update again. AI Studio v26.11.1 and newer restart by themselves in this case.
- "Your settings were created by a newer AI Studio version." You started an older version after a newer one. Install the latest update; until then, AI Studio doesn't save your changes.

For problems with the installation, see [[Installing AI Studio|Installing-AI-Studio]].

## Reporting a problem

1. On the "Information" page, note the version under "Versions".
2. Under "Logbook", open the log files, or click "Open Log Viewer"; see [[Log Viewer|Assistant-Log-Viewer]]. The logs contain no passwords, but they may contain file paths and other details of your work, so look through the lines you share.
3. Use the link "Report your concern here" on the "Information" page, or [open an issue on GitHub](https://github.com/MindWorkAI/AI-Studio/issues/new/choose).

If your organization provides AI Studio, ask your IT department first.

## Where to go next

- [[Settings]]
- [[Privacy and Security|Privacy-and-Security]]
