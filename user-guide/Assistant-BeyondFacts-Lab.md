Deutsch: [[Assistent BeyondFacts Lab|Assistent-BeyondFacts-Lab]]

**Requires AI Studio v26.11.2 or newer.** The "BeyondFacts Lab" (prototype) helps researchers prepare step by step for a challenging appearance, such as a panel discussion, an interview, or a hearing. Each event gets a preparation of its own, which leads you through seven steps and shows you which key details are still missing. In each step, the lab guides you with questions in a conversation. Lara Wüster of the Technical University of Munich (TUM) designed the concept and the content of the lab.

## Switching it on

The lab is a prototype, so switch it on first. In "Settings" → "App Options":

1. Under "Preview feature visibility", choose "Show also prototype features: these are works in progress; expect bugs and missing features".
2. Under "Select preview features", choose "BeyondFacts Lab: Prepare for challenging conversations about your research, step by step".

Its tile then appears under "Learning". See also [[What AI Studio Offers|What-AI-Studio-Offers]].

## The notes

When you open the lab for the first time, it shows notes on data protection and on how to read its results. Confirm them with "I have read the notes". The notes appear again whenever their text changes, and after you switch AI Studio to another language.

## Getting started

Above "Your preparations", two areas help you start:

- "Working with the lab" explains what the lab is for and what not, that a preparation takes about 30 to 60 minutes, how to proceed, and how to recognize good results. It is open while you have no preparation yet.
- "Is the lab right for my task?" holds a conversation in which you describe your task, and the lab tells you whether it fits and how to work with it. The lab doesn't prepare your appearance there, and it doesn't carry the conversation over into a preparation.

This conversation works like the conversation of a step, see [The conversation](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-BeyondFacts-Lab#the-conversation), with a few differences:

- It has a "Provider" of its own, which starts with the provider the conversation used last, or else with the "Preselected provider". The list offers the same providers as for a preparation.
- It leaves out the guide of the lab, so any model will do; the minimum of 32,000 tokens applies to the steps only.
- The lab keeps one such conversation, also in the folder `beyondFactsLab`. "Start over" deletes it.

## Preparations

The lab keeps one preparation for each event. "Your preparations" lists them, with the time of their last change, and marks those with "Details missing":

- "New preparation" asks for a name, such as the title of a panel discussion.
- "Rename" and "Delete" act on the open preparation. Deleting removes the preparation with everything in it for good.
- "The event has taken place" marks the event as over. The lab shows the date on which you switched it on.

AI Studio saves every change at once, in the folder `beyondFactsLab` of its data folder. Backups of AI Studio include it; see [[Backup and Restore|Backup-and-Restore]].

When AI Studio can't read a preparation, for example because a newer version of AI Studio stored it, the list shows it as unavailable. AI Studio leaves its files unchanged, and you can delete it.

## The seven steps

A preparation has seven steps, which you can open in any order:

| Step | What it is about |
|---|---|
| "Event details" | What the event is about, for whom, and what you were asked to contribute |
| "Knowledge and uncertainty" | What you know for sure, what is uncertain, and where your expertise ends |
| "Goals and role" | What you want to achieve, and in which role you speak |
| "Values and perspectives" | What matters to you, what touches you, and what moves others |
| "Strategy" | How you convey evidence, trade-offs between values, and open questions |
| "Test situation" | Critical questions and opposing positions to play through |
| "Results and materials" | What you take away from your preparation |

Under "Your details", each step asks for what it needs, mostly in text fields; some steps offer suggestions or a choice, such as the "Type of questions" in the test situation. You can leave any field empty. Fields marked with * are key details: while one of them is empty, the step shows "Details missing".

## The provider

Above the steps, "Provider" chooses the AI which holds the conversations of the preparation. The lab remembers your choice for each preparation. The list offers only providers with at least the confidence "Medium"; see "Select a minimum confidence level" under [Options](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-BeyondFacts-Lab#options).

The model also needs a context window of at least 32,000 tokens, because the guide of the lab alone takes about 20,000. The lab refuses a smaller model and asks you to select another provider. A model whose context window AI Studio doesn't know is accepted; you can enter its window under "Override Model Limits", see [[Providers and Models|Providers-and-Models]].

## Material

Beside the steps, the area "Material" holds documents for your preparation, such as notes, a talk draft, a paper, or the invitation. It stays in view while you scroll through a conversation; in a narrow window, it stands below the step. Material applies to all steps: the lab reads it in every conversation of the preparation and asks you about it.

- Drag documents anywhere onto the page of the lab, or click the paperclip in the area and choose them. The lab takes documents such as PDF, Word, Excel, PowerPoint, OpenDocument, Markdown, and text files, up to 100 MB each.
- The lab reads each document once, when you add it, and keeps its text in the preparation. A later change to the document on your computer doesn't reach the lab: remove the material and add the document again. A document whose content the material holds already, the lab doesn't add twice.
- Under each material, the list shows its size and the day you added it. "Some parts of it could not be read." means that the lab got only part of its text.
- AI Studio removes hidden instructions from the text before the lab reads it, as it does for attachments, see [Protection against prompt injection](https://github.com/MindWorkAI/AI-Studio/wiki/Privacy-and-Security#protection-against-prompt-injection). "Suspicious passages removed: …" says how many passages it removed.
- "Remove material" removes a material after asking you. The document on your computer stays as it is.

Under "Notes on how to use your materials" in the step "Knowledge and uncertainty", you can tell the lab how to use your material, for example, that one paper is the basis for the content. When the lab draws on a material, it names it. When the material answers a missing detail, the lab proposes the answer, and you can enter it under "Your details".

**Which provider may see it.** Every message of a step sends your material to the provider of the preparation, so add only what you may process with that provider.

**How much the model reads.** Every message of a step carries your material, together with the guide and your details. The material gets at most half of what these leave free in the context window of the model, so that room stays for the conversation, and at most about 100,000 tokens; when AI Studio doesn't know the context window, it gets about 10,000 tokens. When your material is longer, the lab shares the room out evenly: a short material comes whole, and of the long ones, the lab sends only the beginning and tells the model so. Under such a material, the list says "Only its first … % fits into the context window of the selected model." or "Nothing of it fits into the context window of the selected model; the model learns only its name." A provider whose model reads more at once gets more of your material.

When AI Studio can't read a material, for example because a newer version of AI Studio stored it, the list shows "Material which cannot be opened". AI Studio leaves its files unchanged, and you can remove it.

## The conversation

Below "Your details", each step has a "Conversation" with the lab. It asks about your preparation along the guide "(Geistes-)Wissenschaft im öffentlichen Diskurs" by Lara Wüster:

- "Start the conversation" lets the lab begin: it takes up what your details already say and asks for what is missing. You can also write first, under "Your message", and send it as in the chat: with the arrow at the end of the field, or with the "Shortcut to send input" of the "Chat Options".
- "Stop" ends the answer the lab is writing.
- "Start over" deletes the conversation of the step after asking you. Your details stay as they are.
- You can copy each message, and export each answer of the lab ("Export message").

Each step keeps its conversation, so you can continue it later. Deleting the preparation deletes its conversations as well.

**What the lab knows.** With every message, the lab reads your details of all steps and your material, so a change under "Your details" or to your material counts from your next message on. Your "Personal involvement" in "Values and perspectives" reaches only the conversation of that step. The lab neither searches the web nor reads web pages or your data sources, and it uses no profile. What it can't know, such as the current positions of other participants, it notes as an open point for you to research.

**Language.** The lab answers in the language of AI Studio, or in the language you write in. In German, it addresses you as "Form of address" sets, see [Options](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-BeyondFacts-Lab#options).

**Length.** Below the conversation, the lab shows how many tokens of the context window of the model it takes. Once it takes most of the window, the lab warns you that you'll soon have to start over. Once the window is full, the lab stops sending: start the conversation over, or select a provider whose model reads more at once. When AI Studio doesn't know the context window of the model, the lab shows only the tokens of the conversation.

## Options

The gear on the tile or on the page opens "Assistant: BeyondFacts Lab Options":

- "Form of address": whether the lab addresses you formally or informally. The option shows only when AI Studio speaks a language with both forms of address, such as German. It starts with the formal address; when you switch, all texts of the lab change right away.
- "Select a minimum confidence level": your preparations usually contain unpublished research, so the lab accepts only providers with at least the confidence "Medium", whatever you choose here. You can raise the minimum, for example, to use only self-hosted models; see [[Provider Confidence|Provider-Confidence]].
- "Preselected provider": the provider that new preparations and the conversation "Is the lab right for my task?" start with. A preparation keeps the provider you select for it, as long as its confidence suffices.

Your organization may set these options for you.

## Where to go next

- [[Assistants]]
- [[Provider Confidence|Provider-Confidence]]