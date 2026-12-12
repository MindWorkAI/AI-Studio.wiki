Deutsch: [[Assistenten]]

**Assistants** handle common tasks without you writing a prompt: you fill in a form, and the assistant writes the instructions for the AI. This page explains what all assistants have in common. Each assistant has a page of its own; see [the list below](https://github.com/MindWorkAI/AI-Studio/wiki/Assistants#all-assistants).

## The Assistants page

Open "Assistants" in the navigation bar. The page groups the assistants into categories: "General", "Business", "Learning & Reflecting", and "Software Development" first, then further categories which assistant plugins bring, and "AI Studio Development" last. Assistants that you or your organization installed as plugins appear under their categories, next to the built-in assistants; see [Assistant plugins](https://github.com/MindWorkAI/AI-Studio/wiki/Assistants#assistant-plugins). **Requires AI Studio v26.12.1 or newer;** older versions show all of them under "Installed Assistants".

Each tile has two buttons:

- "Start" opens the assistant.
- The gear icon opens the options of the assistant, if it has any.

While an assistant works, its tile shows a badge: it's still running, its result is ready, or it failed or was canceled.

Some assistants are beta features and only appear once you switch on the preview features; see [[What AI Studio Offers|What-AI-Studio-Offers]]. Your organization may also hide assistants it doesn't need, or disable whole categories. You can't show a category your organization disabled.

## Collapsing and hiding categories

**Requires AI Studio v26.12.1 or newer.**

- Click the heading of a category to collapse it, for example, when you rarely need its assistants. Click it again to expand it. AI Studio remembers which categories you collapsed.
- Click the eye next to the heading, "Hide this category", to hide a category you don't need. AI Studio asks first: the dialog explains what hiding does to the assistants of the category and how to show it again, and it reminds you that collapsing the category might be all you want. Click "Yes" to hide it.

The gear next to the heading of the page, "Open the assistant settings", opens the "Assistant Settings":

- "What should happen to assistants of categories you collapsed?" and "What should happen to assistants of categories you hid?" decide whether AI Studio offers these assistants elsewhere. Choose "Keep offering me the assistants, e.g., in the "Send to ..." menu" or "Treat the assistants as if they did not exist, e.g., not in the "Send to ..." menu". By default, AI Studio keeps offering the assistants of collapsed categories and leaves out those of hidden ones. Your organization may preset or lock both options.
- "What should happen to your inputs when you leave an assistant?" decides whether assistants keep your inputs while you are elsewhere in AI Studio; see [Leaving an assistant](https://github.com/MindWorkAI/AI-Studio/wiki/Assistants#leaving-an-assistant). Choose "Keep my inputs and the last result until I reset the assistant or quit AI Studio", the default, or "Reset the assistant, so that it starts anew next time". Your organization may preset or lock this option.
- Below "Categories", a switch per category shows or hides it. The list holds the categories the page shows and the ones you hid.

When you hid every category, the page says so and points you to the gear.

## Using an assistant

1. Fill in the form.
2. Choose a provider at the bottom of the form.
3. Click the button below the form, for example, "Translate" or "Summarize".

The result appears below the form while the model writes it. "Stop generation" ends it early. If something is missing, a box "Issues" lists what to fix.

**Requires AI Studio v26.12.1 or newer.** When a request of the assistant, together with its files, would take 95 percent of the context window of the model or more, the assistant asks before sending it: "This request nearly fills the context window of the model", or "This request is too long for the model" when it no longer fits at all. "Send anyway" sends the request as it is; the answer may break off, or the provider may refuse it. "Cancel" stops the run, so you can attach fewer or smaller files, shorten your input, or select a model which takes longer texts. The notice needs the context window of the model, see "Override Model Limits" in [[Providers and Models|Providers-and-Models]]. A few assistants which send many requests of their own, such as [[Batch Processing|Assistant-Batch-Processing]], don't ask.

Each run starts anew: the assistant doesn't remember earlier runs, and a new run replaces the previous result. To continue working on a result in a conversation, send it to a new chat; see below.

## Loading text from files and the web

Many assistants offer two helpers above their input field:

- "Use file content as input": loads the text of a file into the input field. You can also drop a file anywhere on the assistant. Audio and video files are transcribed first, which needs a transcription provider.
- "Read content from web?": loads the text of a web page. Enter the address under "URL from which to load the content" and click "Fetch". With "Clean up the content with AI?", called "Cleanup content by using an LLM agent?" before v26.12.1, a model removes advertisements and other clutter first, by default the model of the assistant. This doesn't work for pages behind a paywall.

Both replace the text in the input field. Some assistants call the file button differently, for example, "Load text from file".

## The result

The result card has two icons:

- "Copies the content to the clipboard": copies the result.
- "Export result": saves the result, for example, as a Word document; see [[Pandoc and File Formats|Pandoc-and-File-Formats]].

Below the result, you find:

- "Send to ...": sends the result to another assistant, where it lands in the input field, or to a "New Chat", where you can continue the conversation with the AI. Most assistants give this chat their role and the settings you chose, so that the AI answers your follow-up questions about the result; see [The system prompt](https://github.com/MindWorkAI/AI-Studio/wiki/Using-the-Chat#the-system-prompt). **Requires AI Studio v26.11.1 or newer.**
- "Copy result": copies the result.
- "Reset": clears the form and the result, and restores the preselected values.

At the bottom, the shield shows the confidence level of the provider, and the profile button and the tool selection appear in the assistants that use them.

## Leaving an assistant

You can leave an assistant while it works. It keeps running in the background, and when you come back, you find its result.

**Requires AI Studio v26.12.1 or newer.** When you leave an assistant, for example, for the chat or for another assistant, it keeps your inputs, your options, and its last result. When you come back, you find them as you left them, until you click "Reset" or quit AI Studio. Loading a web page with "Read content from web?", its cleanup included, goes on in the background as well: when you come back, the text is in the input field. A text which you send to the assistant with "Send to ..." replaces them. An assistant in which you changed nothing keeps nothing, so that it starts with its preselected values next time. To have assistants start anew whenever you open them, choose "Reset the assistant, so that it starts anew next time" in the "Assistant Settings"; see [Collapsing and hiding categories](https://github.com/MindWorkAI/AI-Studio/wiki/Assistants#collapsing-and-hiding-categories).

A few things always come back as they are now:

- An [assistant plugin](https://github.com/MindWorkAI/AI-Studio/wiki/Assistants#assistant-plugins) brings back your inputs only when the plugin did not change in the meantime and may still start.
- The [[Document Analysis|Assistant-Document-Analysis]] assistant always shows the selected policy as it is now, also when your organization changed it in the meantime.

AI Studio keeps all of this in memory only. It doesn't save assistant results on disk: copy, export, or send a result to a chat to keep it.

## Options

The gear icon in the assistant, or on its tile, opens its options. Changes apply at once and take effect the next time you open the assistant, or after "Reset":

- "Preselect … options?", for example, "Preselect translator options?": when on, the assistant starts with the values you choose here, such as a language or a provider. When off, it starts with its defaults.
- "Select a minimum confidence level": only providers at this level or higher can be used; see [[Provider Confidence|Provider-Confidence]].
- "Preselected provider": the provider the assistant starts with; see [[Providers and Models|Providers-and-Models]].
- "Show tool selection in this assistant?" and "Default tools for this assistant": see [[Tools in the Chat|Tools-in-the-Chat]].

**Requires AI Studio v26.12.1 or newer.** An assistant which still holds your inputs from an earlier visit keeps them, so that changed options take effect there only after "Reset"; see [Leaving an assistant](https://github.com/MindWorkAI/AI-Studio/wiki/Assistants#leaving-an-assistant).

## All assistants

| Category | Assistant |
|---|---|
| General | [Text Summarizer](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-Text-Summarizer), [Translation](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-Translation), [Grammar & Spelling](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-Grammar-and-Spelling), [Rewrite & Improve](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-Rewrite-and-Improve), [Prompt Optimizer](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-Prompt-Optimizer), [Synonyms](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-Synonyms), [Model Comparison](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-Model-Comparison), [Assistant Builder (beta)](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-Builder) |
| Business | [E-Mail](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-E-Mail), [SWOT Analysis](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-SWOT-Analysis), [Document Analysis](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-Document-Analysis), [Batch Processing](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-Batch-Processing), [My Tasks](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-My-Tasks), [Agenda Planner](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-Agenda-Planner), [Job Posting](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-Job-Posting), [Legal Check](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-Legal-Check), [Icon Finder](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-Icon-Finder), [Slide Assistant](https://github.com/MindWorkAI/AI-Studio/wiki/Slide-Assistant), [Visual Briefing (beta)](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-Visual-Briefing) |
| Learning & Reflecting | [Bias of the Day](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-Bias-of-the-Day), [BeyondFacts Lab (prototype)](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-BeyondFacts-Lab) |
| Software Development | [Coding](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-Coding), [ERI Server (beta)](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-ERI-Server) |
| AI Studio Development | [Localization](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-Localization), [Log Viewer](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-Log-Viewer) |

## Assistant plugins

Assistant plugins add assistants of their own, written by your organization or by others. Each one appears under the categories its plugin names, for example, "Business", and only once under each heading. A plugin may also name a category of its own, such as "Space Travel": AI Studio shows that name as the plugin writes it, in every language, and places such categories before "AI Studio Development". **Requires AI Studio v26.12.1 or newer;** older versions show all assistant plugins under "Installed Assistants".

Before AI Studio starts such an assistant, it checks the plugin for security risks. Your organization may approve plugins for you. Some plugins open a chat directly instead of a form. See [[Plugins]].
