Deutsch: [[Assistent BeyondFacts Lab|Assistent-BeyondFacts-Lab]]

**Requires AI Studio v26.12.1 or newer.** The "BeyondFacts Lab" (prototype) helps researchers prepare step by step for a challenging appearance, such as a panel discussion, an interview, or a hearing. Each event gets a preparation of its own, which leads you through seven steps and shows you which key details are still missing. In each step, the lab guides you with questions in a conversation. Lara Wüster of the Technical University of Munich (TUM) designed the concept and the content of the lab.

## Switching it on

The lab is a prototype, so switch it on first. In "Settings" → "App Options":

1. Under "Preview feature visibility", choose "Show also prototype features: these are works in progress; expect bugs and missing features".
2. Under "Select preview features", choose "BeyondFacts Lab: Prepare for challenging conversations about your research, step by step".

Its tile then appears under "Learning & Reflecting"; before v26.12.1, the category was called "Learning". See also [[What AI Studio Offers|What-AI-Studio-Offers]].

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

**Requires AI Studio v26.12.1 or newer.** When your organization has set guidelines for public appearances, a third area shows them, see [Guidelines from your organization](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-BeyondFacts-Lab#guidelines-from-your-organization).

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
| "Goals and roles" | What you want to achieve, and in which roles you speak |
| "Knowledge and uncertainty" | What you know for sure, what is uncertain, and where your expertise ends |
| "Values and perspectives" | What matters to you, what touches you, and what moves others |
| "Strategy" | How you convey evidence, trade-offs between values, and open questions; for a public event, with research on the web |
| "Test situation" | Critical questions and opposing positions to play through, with generic counterparts or with participants whom the lab researched in depth |
| "Results and materials" | What you take away from your preparation |

Under "Your details", each step asks for what it needs, mostly in text fields; some steps offer suggestions or a choice, such as the "Type of questions" in the test situation. You can leave any field empty. Fields marked with * are key details: while one of them is empty, the step shows "Details missing".

Once you confirm the work state of a step, the steps at the top mark it as done; "Outdated" or "Details changed" asks you to check it again, see [The work state](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-BeyondFacts-Lab#the-work-state). **Requires AI Studio v26.12.1 or newer.**

## The value card sort

**Requires AI Studio v26.12.1 or newer.** In "Values and perspectives", "Your details" fall into three sections: "What matters to me", "What touches me", and "What moves others". The first one offers a card sort of twelve values, based on the Personal Values Card Sort by Miller et al. (2001). It is voluntary, and you can finish the step without it:

- "Round 1" to "Round 3" show four values each, with what they mean. Sort each value with a button: "Especially important", "Also important", "Less important for this occasion", or "Unclear". Clicking the chosen button again leaves the value open; an open value doesn't count as less important. A round whose values you sorted all shows a check mark.
- "Own values" takes up to ten values the deck misses, each with what it means to you. "Add" adds a value, and the trash can removes it.
- "Look more closely" lets you choose two or three values, of the deck or your own, for the conversation to explore: what they mean for your contribution, and where they might pull in different directions. Your choice is no ranking.

The card sort is no validated test of values or personality. AI Studio saves it with your details. The conversation of "Values and perspectives" knows it from your next message on and builds on it. You can also sort values in your own words in the conversation; as the lab can't change the buttons, it reminds you to adjust the card sort yourself. The later steps learn what you take from the card sort only through the confirmed work state of "Values and perspectives". When you change the card sort after confirming that work state, the step shows "Details changed". A session you share with the research team contains your card sort, once you have sorted, added, or chosen a value.

## Another reality

**Requires AI Studio v26.12.1 or newer.** In "Values and perspectives", the section "What moves others" of "Your details" ends with the window "Another reality". There, you read a short story from the perspective of people whom you have considered little so far, and think about what matters to them and where values collide. The window is closed at first, and its header counts the stories you read. Like the whole step, it is voluntary:

- Under "Perspective", enter whose everyday life you would like to understand better, such as relatives who care for a parent in the countryside, in at most 200 characters. "Another perspective" lets the lab suggest one which your stories don't cover yet, and closes the stories, so that you see the new perspective; it searches nothing for that. When you open the window while the field is empty, the lab suggests one right away.
- "Read a story" lets the lab look for a published text from this perspective, such as a report or an essay, and summarize it. If it finds none whose source it can check, or if it can't search the web, it writes a fictional scene instead. Meanwhile, the window shows what the lab does, and "Stop" ends it.
- "Continue without a story" closes the window and writes "I would like to think about the perspective '…' without a story." into the conversation of the step, or "I would like to continue without a story." while the field is empty. "Skip" only closes the window.

**The stories.** Each story has a panel of its own with its perspective and the day the lab told it, and the newest one is open. Every story shows which of two kinds it is:

| Kind | What the window shows |
|---|---|
| "Summary of a published text" | "Source checked", the author and the work with "Open the text", a summary of 100 to 150 words in the words of the lab, and at most one sentence quoted word for word from the page. The lab keeps such a summary only when the address of the page came from the web search and the lab read the page itself, and it drops a quotation which doesn't stand on that page exactly so. |
| "Fictional, AI-generated scene" | A scene of 100 to 150 words about an invented person, with the notice "This scene is made up. It shows a possible view and is no report about real people. Check your assumptions with people who are actually affected." When the web search found no text whose source the lab could check, the scene says so. |

Below a story for which the lab searched the web, the window names what the search received, and lists the "Queries sent to the web search" and the "Web pages opened". "Think about it in the conversation" writes "I have read the story from the perspective '…' and would like to think about it." into the conversation of the step, and "Delete" removes the story after asking you. The window writes into the conversation only while it can answer; meanwhile, it says "The message did not reach the conversation. Wait until the conversation has answered, and try again."

**What the lab sends.** The search for a text receives only the perspective and the "Topic of the event", the topic only while you haven't chosen "Not public" under "Is the event public?"; the window tells you which. For a scene, the model of the preparation receives the perspective, the topic of the event, and the topic and the short description of your contribution; to suggest a perspective, it also receives your notes under "Other perspectives" and the perspectives of your earlier stories. What you wrote under "What touches me", your material, your work states, and your conversations never reach a story. The search needs what the research on the web needs, see [Research on the web](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-BeyondFacts-Lab#research-on-the-web). Otherwise, the window says "The lab cannot search the web with the selected provider and your tool settings. Therefore, it writes a fictional scene, and nothing goes to the web."

**Limits.** The lab summarizes only public pages, one text for each story, and never posts of private people on social networks or forums, or pages behind a sign-in or a paywall. A scene names no real people and invents no facts which sound like evidence, such as figures or studies. Neither kind depicts violence or self-harm drastically. No story shows what people who are affected actually think.

**In the conversation.** The conversation of "Values and perspectives" reads your ten newest stories, each with its kind. After you read a story, it asks you what matters to this person and how you can tell from the story, and which assumptions you would have to check with people who are actually affected, one question per message; without a story, it asks only the latter. Where it fits, it relates your answers to the values you chose for the occasion. When a button of the window starts the conversation, the conversation first tells you briefly what the step offers and picks up your details, such as your card sort, and then turns right to your message. It tells no stories itself, but points you to the window, so that every story shows what it is. The later steps learn what you take from the stories only through the confirmed work state of "Values and perspectives", which notes for each perspective whether it rests on statements of people who are affected, on the summary of a published text, on a fictional scene, or on assumptions.

The lab keeps your stories and the perspective you entered in the preparation. "Start over" in the conversation leaves them as they are, and deleting the preparation deletes them. When AI Studio can't read them, for example because a newer version of AI Studio stored them, the window says "AI Studio cannot open the stories of this preparation." and leaves their file unchanged.

## The provider

Above the steps, "Provider" chooses the AI which holds the conversations of the preparation. The lab remembers your choice for each preparation. The list offers only providers with at least the confidence "Medium"; see "Select a minimum confidence level" under [Options](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-BeyondFacts-Lab#options).

The model also needs a context window of at least 32,000 tokens, because the guide of the lab alone takes about 20,000. The lab refuses a smaller model and asks you to select another provider. A model whose context window AI Studio doesn't know is accepted; you can enter its window under "Override Model Limits", see [[Providers and Models|Providers-and-Models]].

## Material

Beside the steps, the area "Material" holds files for your preparation: documents such as notes, a talk draft, a paper, or the invitation, recordings such as an interview, and images such as a poster. It stays in view while you scroll through a conversation; in a narrow window, it stands below the step. Material applies to all steps: the lab reads it in every conversation of the preparation and asks you about it.

- Drag files anywhere onto the page of the lab, or click the paperclip in the area and choose them. The lab takes documents such as PDF, Word, Excel, PowerPoint, OpenDocument, Markdown, and text files, audio and video files, and images in the formats JPEG, PNG, WebP, GIF, BMP, and TIFF.
- The lab reads each file once, when you add it, and keeps its text in the preparation, or a copy of an image. A later change to the file on your computer doesn't reach the lab: remove the material and add the file again. A file whose content the material holds already, the lab doesn't add twice.
- Of each material, the lab keeps at most about 100,000 tokens of text, more than a conversation ever takes of one material. The size of the file doesn't matter: a large presentation full of pictures may hold only a few pages of text. Of a longer text, the lab keeps the beginning and says "The lab keeps only the beginning of '…': a conversation never takes more of one material."
- Under each material, the list shows its size and the day you added it; under an image, it shows the pixels of the copy instead of the size. "Some parts of it could not be read." means that the lab got only part of its text, and "Only its beginning was kept." that it kept only the beginning of a long text.
- AI Studio removes hidden instructions from the text before the lab reads it, from the transcript of a recording as well, as it does for attachments, see [Protection against prompt injection](https://github.com/MindWorkAI/AI-Studio/wiki/Privacy-and-Security#protection-against-prompt-injection). "Suspicious passages removed: …" says how many passages it removed. Images reach the model as they are, as in the chat.
- "Remove material" removes a material after asking you. The file on your computer stays as it is.

**Recordings.** The lab has audio and video files transcribed by the transcription provider of AI Studio, see [Transcription providers](https://github.com/MindWorkAI/AI-Studio/wiki/Providers-and-Models#transcription-providers), and keeps only the transcript. This provider needs at least the confidence which the lab requires of the provider of a preparation; otherwise, the lab says "Recordings need a transcription provider with at least the confidence '…'. Please select one in the transcription settings of AI Studio."

- Before it uploads anything, the lab names the provider in "Transcribe recordings" and asks you.
- It prepares the audio on your computer and uploads it in one piece. A provider which accepts files only up to a certain size may therefore refuse a long recording; the lab then says "AI Studio could not transcribe the recording '…': …" with the reason.
- While the transcription runs, the area shows "Transcribing '…'; a long recording takes a while". The lab tells the model that a transcript may contain mistakes.

**Images.** The lab keeps a copy of each image, scaled down to at most 2,560 pixels on its longest side and saved anew as JPEG or PNG. Saving anew drops the metadata of the file, such as the place where a photo was taken. HEIC, AVIF, and SVG files can't go to a model, so the lab doesn't take them.

- When the model of the preparation accepts images, they go along with the first message of every conversation, as many as the model takes at once, in the order you added them.
- Otherwise, the list says under an image "The selected model cannot see images; it learns only the name of this one." or "The selected model takes no more images at once; it learns only the name of this one." The image stays in the material: with a provider whose model accepts it, it goes along again.

Under "Notes on how to use your materials" in the step "Knowledge and uncertainty", you can tell the lab how to use your material, for example, that one paper is the basis for the content. When the lab draws on a material, it names it. What the material says about empty fields of "Your details", the lab offers you as suggestions, see [Suggestions for your details](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-BeyondFacts-Lab#suggestions-for-your-details).

**Which provider may see it.** Every message of a step sends your material to the provider of the preparation, and the lab uploads each recording to the transcription provider of AI Studio once, when you add it. So add only what you may process with these providers.

**How much the model reads.** Every message of a step carries your material, together with the guide and your details. Each image which goes along takes about 1,600 tokens of the context window of the model first. Of what is left free, the text of your material gets at most half, so that room stays for the conversation, and at most about 100,000 tokens; when AI Studio doesn't know the context window, it gets about 10,000 tokens. When your material is longer, the lab shares the room out evenly: a short material comes whole, and of the long ones, the lab sends only the beginning and tells the model so. Under such a material, the list says "Only its first … % fits into the context window of the selected model." or "Nothing of it fits into the context window of the selected model; the model learns only its name." When AI Studio doesn't know the context window, it says instead "AI Studio does not know the context window of the selected model, so the lab sends only its first … %. You can enter the window under 'Override Model Limits' in the settings of the provider.", see [[Providers and Models|Providers-and-Models]]. A provider whose model reads more at once gets more of your material.

When AI Studio can't read a material, for example because a newer version of AI Studio stored it, the list shows "Material which cannot be opened". AI Studio leaves its files unchanged, and you can remove it.

## Suggestions for your details

Below the form "Your details", the lab suggests values for empty fields, which you take over or dismiss. Until you take a suggestion over, your details stay as they are.

- In "Event details", "Goals and roles", and "Knowledge and uncertainty", the lab looks through your material for such values as soon as you click "Start the conversation", while it writes its first answer. "Suggest from the material" below the form lets it look again, for example, after you added material. Meanwhile, the form says "The lab looks through the material for values of your details", and "Stop" ends the search. Without material, or once every field which takes a suggestion holds a value, the button is unavailable. When the material holds nothing for your empty fields, the lab says "The lab found nothing in the material for the empty fields of your details in the step '…'."
- "Create work state" suggests values as well, from the conversation, your details, and your material, see [The work state](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-BeyondFacts-Lab#the-work-state).
- The suggestions appear under "Suggestions for your details": "Take over" enters a value into its field, and "Dismiss" removes the suggestion. With two or more suggestions, "Take over all" takes over every one of them at once. A new suggestion for a field replaces an earlier one; those for the other fields stay.

**What the lab suggests.** From your material, the lab is meant to suggest facts such as the date, the place, or the format only where the material states them, and to condense content such as the short description of your contribution, core theses, or uncertainties from it, naming the material it draws on. It is meant to suggest goals only from an assignment in the material, such as an invitation, marked as such, and nothing for your "Notes on how to use your materials". Check every suggestion all the same. For a field with a choice, such as "Is the event public?" or the "Suggestions" in "Goals and roles", the lab suggests options of the field. It never suggests anything for your "Personal involvement".

The conversation of the step knows the suggestions which wait: instead of asking for such a detail again, it is meant to refer you to the suggestion.

## The conversation

Below "Your details", each step has a "Conversation" with the lab. It asks about your preparation along the guide "(Geistes-)Wissenschaft im öffentlichen Diskurs" by Lara Wüster:

- "Start the conversation" lets the lab begin: it takes up what your details already say and asks for what is missing. In "Event details", "Goals and roles", and "Knowledge and uncertainty", it also sums up what your material says about the step, and the lab looks through the material for values of your empty fields at the same time, see [Suggestions for your details](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-BeyondFacts-Lab#suggestions-for-your-details). You can also write first, under "Your message", and send it as in the chat: with the arrow at the end of the field, or with the "Shortcut to send input" of the "Chat Options".
- "Stop" ends the answer the lab is writing.
- "Start over" deletes the conversation of the step after asking you. Your details stay as they are.
- You can copy each message, and export each answer of the lab ("Export message").

Each step keeps its conversation, so you can continue it later. Deleting the preparation deletes its conversations as well.

**What the lab knows.** With every message, the lab reads your details of all steps and your material, so a change under "Your details" or to your material counts from your next message on. Your "Personal involvement" in "Values and perspectives" reaches only the conversation of that step, and so do your card sort and your stories from other perspectives from AI Studio v26.12.1 on, see [The value card sort](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-BeyondFacts-Lab#the-value-card-sort) and [Another reality](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-BeyondFacts-Lab#another-reality). From AI Studio v26.12.1 on, the lab also reads the work states you confirmed, never a draft; the section "Personal involvement" of a work state, too, reaches only the conversation of "Values and perspectives". The conversations never search the web themselves, never read your data sources, and use no profile. From AI Studio v26.12.1 on, they can read web pages whose addresses stand in the conversation, such as your "Link to the event" or a link you write, when the model can use tools and the tool "Read Web Page" is available; the web search is left to the research of the lab and to the window "Another reality", see [Research on the web](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-BeyondFacts-Lab#research-on-the-web). What it can't know, such as the current positions of other participants, it notes as an open point for you to research.

**Language.** The lab answers in the language of AI Studio, or in the language you write in. In German, it addresses you as "Form of address" in the app settings sets, see [App Options](https://github.com/MindWorkAI/AI-Studio/wiki/Settings#app-options).

**Length.** Below the conversation, the lab shows how many tokens of the context window of the model it takes. Once it takes most of the window, the lab tells you that it will offer to compress the conversation. When AI Studio doesn't know the context window of the model, the lab shows only the tokens of the conversation and never asks.

**Requires AI Studio v26.12.1 or newer.** Once the conversation with your message would take 95 percent of the window or more, or leave no room for the answer, the lab asks before sending it:

- "Compress chat" lets the AI summarize the conversation of the step, and the summary takes the place of the earlier messages. Your last message and the last answer of the lab stay as they are, and so does the message you were about to send: it stays in the field, and you send it afterward. In the dialog "Compress Conversation", you can give the summary a focus. The lab keeps no copy of the earlier messages. The dialog offers this only when compressing makes enough room for your message; otherwise, it says why compressing would not help.
- "Send anyway" sends your message as it is. The lab offers it only while the answer still has room: it sends no message after which the model would lose the beginning of the conversation and the guide of the lab first.
- "Cancel" leaves your message in the field. You can also start the conversation over, or select a provider whose model reads more at once.

The [settings of chat compression](https://github.com/MindWorkAI/AI-Studio/wiki/Using-the-Chat#settings-of-chat-compression) apply to the lab as well, and the gear at the top of the notice opens them. With either way of compressing automatically, the lab compresses the conversation without asking and then sends your message. With "Send the message without asking", it sends your message as long as the answer still has room. The share of the window from which the lab asks, the model which writes the summary, and the focus come from these settings as well.

## The work state

**Requires AI Studio v26.12.1 or newer.** Below the conversation, each step has a "Work state": what the step yielded, in sections that fit the step, such as "Established findings" and "Uncertainties and limits" in "Knowledge and uncertainty". The later steps build on the work states you confirmed.

- "Create work state" lets the lab write a draft from the conversation, your details, and your material; "Stop" ends the writing. The lab is meant to record only what you said, entered, or agreed to, and to leave a section empty while the conversation hasn't clarified it; check the draft all the same.
- You check and edit each section of the draft. "Confirm" makes it the work state the later steps build on; "Discard draft" removes the draft.
- A confirmed work state stays open to change: "Edit" turns it into a draft again, and "Withdraw" takes it back, so that the later steps no longer build on it; its text stays as a draft.
- "Create anew" lets the lab write a new draft, which replaces an earlier draft. A confirmed work state stays until you confirm the new draft.

**Suggestions for your details.** While writing the draft, the lab also suggests values for empty fields of "Your details", where the conversation or your material gives them clearly. The work state then says "The lab suggests values for empty fields of your details. You find the suggestions below the form 'Your details', where you take them over.", see [Suggestions for your details](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-BeyondFacts-Lab#suggestions-for-your-details).

**Outdated work states.** When you confirm the work state of an earlier step for the first time or anew, or withdraw it, each work state of a later step that you confirmed before counts as outdated: the step shows "Outdated", and the lab asks you to check its work state. "Confirm again" confirms it as it is. When you change "Your details" of a step after confirming its work state, the step shows the weaker notice "Details changed".

Beside the steps, below the material, "Work states confirmed by you" lists your confirmed work states and marks the outdated ones. Deleting the preparation deletes its work states as well.

## Research on the web

**Requires AI Studio v26.12.1 or newer.** In the step "Strategy", research agents of the lab look into your event on the web, under "Research". Each topic has an agent of its own, because one answer of a model may call tools only a limited number of times:

| Topic | What the agent looks for |
|---|---|
| "The event" | Organizer, format and schedule, moderation, and earlier editions of the event |
| "Participants" | Who else speaks or moderates, and in which role: a list with the institution and a source for each person, from which the lab can research individual participants in depth |
| "Debate and framing" | How the topic is discussed in public: positions, points of dispute, and the framing of others |

**What the agents receive.** The agents receive only the public details about the event, which the form of "Event details" marks with a symbol: "Format of the event", "Topic of the event", "Date and time", "Place", "Other participants", and "Link to the event". Your other details, your material, your work states, and your conversations stay in your preparation and never reach a search. Above the research, the step lists the details the agents receive. So enter in these fields only what is public anyway. The search for a story in the window "Another reality" receives only the perspective you enter there and, unless the event is not public, the "Topic of the event", see [Another reality](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-BeyondFacts-Lab#another-reality).

**Events which are not public.** Under "Is the event public?" in "Event details", you say whether the event is public. The lab asks about it in the conversation when your details and your material leave it open. When you choose "Not public", for example for an internal meeting or a closed examination, the lab never researches the event, because its details aren't public either:

- The form says "The event is not public. Therefore, the lab does not research it on the web, and none of your details reach a search, not even those marked with a symbol."
- Instead of the research, the step "Strategy" says "The event is not public. Therefore, the lab does not research it on the web, and none of your details reach a search. If the event is public after all, change this in the step 'Event details'." It shows no earlier research either, and its conversation no longer reads it. When you choose "Public" again, the earlier research returns.
- When the lab suggests whether the event is public, from your material or with the work state of "Event details", the research doesn't start on its own until you decide: take the suggestion over and then confirm the work state of "Event details", or dismiss it and start the research in "Strategy".

While the field is empty, the lab researches as described below.

**Starting the research.** The agents start on their own once you confirm the work state of "Event details", provided you entered a public detail, didn't choose "Not public", and the lab can research; the lab then says "The lab now researches the event on the web, with the public details about it only. You find the result in the step 'Strategy'." They research each topic which has no research yet or whose public details changed since. You can also start them yourself:

- "Start the research", or "Research all topics again" once there is research, lets the three agents research at the same time.
- Each topic has a panel of its own, and only one is open at a time. Its header shows "Not researched yet", "Researching", "Researched on …", or "Outdated". "Research this topic" or "Research this topic again" lets the agent of that topic research anew; "Stop" ends its research.
- A panel shows what the agent found, with its sources as links. Below, "Queries sent to the web search" lists each query that left AI Studio, and "Web pages opened" each page the agent read. While the agent researches anew, the panel shows only its progress; the earlier research stays stored and returns if the new one brings no result. While "Participants" is researched anew, the research on individual participants waits for the new list.
- A finished research replaces the earlier one of its topic. When you change a public detail afterward, the panel shows "The public details changed since this research. You can research this topic again."
- Each search returns the texts of its result pages, and all results of one agent share a limited budget of text, so the agents ask for few results per search. When an agent uses up its searches and pages before it writes a result, the earlier research stays, and the lab says "The research agent used up its searches and pages before it wrote a result. Please try again, or try another provider."

**The list of participants.** The agent of "Participants" starts from "Other participants". Where you enter only a function, such as the editor-in-chief of a newspaper, it looks up who holds that function now and names the page which shows it. When an institution hosts the event itself, such as a press conference of a university, the list may add up to three people of its leadership, marked as likely involved but not confirmed; their research doesn't claim that they take part, and the conversation of "Strategy" asks you whether they do.

**Research on individual participants.** Below the topics, "Research on individual participants" lets you choose whom of the list of participants the lab researches in depth. The research never starts on its own; you start it for the people you choose:

- Click the names of the list to choose them; below, the step counts how many you chose. If your own name is on the list, leave it unchosen. A list of up to five people counts as chosen as a whole.
- For a longer list, nobody is chosen at first, and the lab suggests up to five people as soon as the list is there; "Suggest a selection" asks again. For this suggestion, the model of the preparation reads your details of the first three steps, but it searches nothing, and the lab accepts only names from the list. Check the suggestion, and change it as you like.
- "Research the chosen people" starts the research of each chosen person who has no complete and current research yet. For each person, three agents work one after the other, and each one builds on what the earlier ones found: "Profile" (who the person is: their function, professional career, and education), "Positions" (what the person has said in public on the topic of the event), and "Public appearances" (how the person argues in speeches, interviews, and discussions). At most three agents work at once; the others wait.
- Each person you chose or researched has a panel of its own, and only one is open at a time. Its header shows "Not researched yet", "Waiting for a free agent", "Researching: …", "Researched on …", "Outdated", or "Incomplete". The panel shows the entry of the person in the list and what each stage found, with its sources as links and, like a topic, its queries and the web pages it opened. "Research this person" or "Research this person again" lets the agents research this person anew; "Stop" ends the research. While the agents research a person anew, the panel shows only the stages of the new research. A research which stops early keeps the stages already done.

The agents of a person receive only the name and the list entry of the person, the public details about the event, and what the earlier stages found. They look only for public, professional information and public statements on the topic, summarize in their own words with a source for each statement, and quote at most single short sentences. They note nothing private, create no personality profiles, and judge nobody; when they can't tell for sure whether they found the right person, they say so. The lab stores these summaries with their sources, but no full texts, transcripts, or videos. When the research on "Participants" finds a new list, the earlier selection no longer applies, and for a long list the lab suggests anew; the research on a person who is no longer on the list stays out of the conversation.

**What the agents need.** They use the provider of the preparation and the tools "Web Search" and "Read Web Page" of AI Studio, see [Setting up tools](https://github.com/MindWorkAI/AI-Studio/wiki/Tools-in-the-Chat#setting-up-tools). "Web Search" has to be set up and switched on, the model has to be able to use tools, and the provider needs the minimum confidence of the tool. Otherwise, the step names the reason, such as "The tool 'Web Search' is not set up yet. Therefore, the lab cannot research the event on the web. To let the lab research, set the tool up in the tool settings." Your organization may switch the tools off.

**Your consent.** Before the agents search the web, the lab asks you once, in the dialog "Allow tools for work in the background". It names the tools, repeats what the agents receive, and says that your other details, your material, your work states, and your conversations never reach a search. Without your consent, no research starts. The lab asks wherever a search starts: when you confirm the work state of "Event details", under "Research", for the chosen people, and for a story in "Another reality". Your decision holds for the preparation until you quit AI Studio. The lab asks only when your settings would have you confirm a web search; see [Confirming tool calls](https://github.com/MindWorkAI/AI-Studio/wiki/Tools-in-the-Chat#confirming-tool-calls). When "Allow a tool for the rest of the chat or for the assistant?" is off, whether you or your organization switched it off, nobody can give this consent, and the lab can't research.

**A search service in a few minutes.** If you don't have a search service yet, Tavily is the quickest way: in the settings of "Web Search", "Create account" opens its website, the account needs no credit card, and you copy its API key into "Tavily API Key"; see [Web Search](https://github.com/MindWorkAI/AI-Studio/wiki/Tools-in-the-Chat#web-search). Its 1,000 free requests a month are enough for the lab: each agent calls its tools at most 15 times, so even a complete research on the event and on five participants stays below them.

**What the conversation does with it.** The conversation of "Strategy" reads the research, together with its date, and it tells you when the research is outdated or missing. It also reads the research on individual participants who are still on the list, and learns which of it is outdated or incomplete. The conversation of "Test situation" reads only the research on the people you choose for the simulation there, see [Simulated participants](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-BeyondFacts-Lab#simulated-participants); the other conversations don't read the research. Treat the research as a starting point: check its sources before you rely on it. Deleting the preparation deletes its research as well.

## Simulated participants

**Requires AI Studio v26.12.1 or newer.** In the step "Test situation", the lab plays through critical questions and opposing positions with you. Under "Your details", the section "Simulation" lets you choose with "Whom the lab simulates" whether the lab simulates generic counterparts or participants of your event whom it researched in depth:

| Choice | What the lab does |
|---|---|
| "Generic counterparts, no specific person" | It asks critical questions as they could come up at the event, without simulating a specific person. A new preparation starts with this choice. |
| "One person from the research" | It simulates one participant in their role at the event, based on the research on them. |
| "Panel discussion with up to three people" | It simulates a panel discussion with up to three participants, each in their role at the event, and adds a moderation if none of them moderates. |
| "Press conference with up to five people" | It simulates a press conference on your contribution with up to five participants, each in their role at the event, and adds questions from the press if none of them asks any. |

**Whom you can choose.** The lab simulates only participants whom it researched in depth in the step "Strategy" and whose public positions the research documents, see [Research on the web](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-BeyondFacts-Lab#research-on-the-web). With one of the last three choices, the section lists them; click their names to choose them. For "One person from the research", your last click counts; for a panel discussion or a press conference, you can choose up to three or five people. While you have chosen nobody, while nobody can be simulated yet, or when the event is not public, the section says so, and the lab simulates generic counterparts. A change of your choice counts from your next message on, like any change under "Your details".

**How the lab simulates them.** The simulated people argue only with the positions their research documents, in the lab's own words. The lab invents no quotes and no private details; when you ask about something their research doesn't cover, the lab says so outside the role instead of inventing a position. It marks each contribution of a simulated person as a simulation, and a role which no research covers, such as the moderation or the press, as no real person. The section names whom the lab simulates, and that these people never said what the lab lets them say. When the research on a person is outdated or incomplete, or the list marks them as likely involved but not confirmed, the lab points that out in its first message.

**Answering by voice.** At the event, you answer out loud and have no time to polish your words. So dictate your answers in the simulation instead of typing them: you practice phrasing an answer on the spot, and the lab evaluates what you would actually say. With a keyboard shortcut, you start and stop the recording while your cursor stays in "Your message"; then paste the text with Ctrl+V or Cmd+V and send it, see [[Voice Input|Voice-Input]]. Your recording goes to the transcription provider of AI Studio, not to the provider of the preparation, so choose one which may learn about your unpublished research, for example one on your own computer.

**Feedback and ending.** With generic counterparts, the lab gives you feedback after every answer. A simulation of researched people runs without feedback until you end it; write "Pause" to get brief feedback in between. Once the lab has answered, "End and evaluate the exercise" below "Your message" ends the exercise, with any choice, and the lab evaluates it: what already works, the hardest questions with approaches to answering them, and where you should practice further. You can also ask for that in your own words.

**Context window.** The research on the simulated people goes along with every message and takes room in the context window of the model. The section shows about how many tokens it takes. When AI Studio knows the context window and it is likely too small for the guide of the lab, your material, and the conversation besides, the section shows an error, and the conversation sends nothing until you choose fewer people or another provider. When AI Studio doesn't know the context window, the section only warns you; below the conversation, you then see how many tokens the conversation takes, the research included, see [The conversation](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-BeyondFacts-Lab#the-conversation).

## Your materials

**Requires AI Studio v26.12.1 or newer.** The last step, "Results and materials", offers five materials below its work state, under "What would you like to take away?". Each material has a panel of its own, and only one is open at a time. The header of a panel shows where the material stands, such as "Draft", "Confirmed", or "Outdated", and the info symbol beside its name says what it contains:

| Material | What it contains |
|---|---|
| "Reflection folder" | All your confirmed work states, your material, the open questions, and your revisions, word for word; on request with the conversations as an appendix |
| "Position paper" | One page on what you stand for and why: your key statements, your reasons, the trade-offs between values, and the limits of your expertise |
| "Conversation guide" | The opening, your key messages, questions to others, and wordings for uncertainty or disagreement, for a talk, a pitch, a hearing, or a panel |
| "Questions and answers" | Critical questions from the test situation, your approaches to answering them, and the points on which you have no reliable answer |
| "Open points and next steps" | What you still have to research, clarify with others, or decide yourself before you appear |

- "Create all materials in parallel" above the panels creates all five at once, and the model writes four of them at the same time. When a material already has a draft, the lab asks before it replaces it.
- "Create" in a panel writes a draft of that material. AI Studio puts the reflection folder together from your confirmed work states word for word, without a model. The model of the preparation writes the other four from your confirmed work states, your details, your material, and the conversation of the last step; "Stop" ends the writing.
- The draft shows as a preview. "Edit" lets you change its text, and "Show preview" shows it again. "Confirm" makes it the version you export; "Discard draft" removes the draft.
- A confirmed material offers "Export", whose menu lists the formats: Word, OpenDocument, and LaTeX, and Markdown and HTML. All of them but Markdown need Pandoc, see [[Pandoc and File Formats|Pandoc-and-File-Formats]]. Word offers your Word templates as well, which need no Pandoc; see [[Document Templates|Document-Templates]]. With "Add a notice to AI-generated content?" in the [[Settings]], the document ends with the notice that AI generated it.
- "Edit" turns a confirmed material into a draft again. "Create anew" writes a new draft, which replaces an earlier draft; the confirmed version stays until you confirm the new draft.

**What the materials build on.** Only confirmed work states count, never drafts. While a step has no confirmed work state, a notice above the materials names it: the lab writes the materials all the same, leaves the topics of that step open instead of guessing, and lists the step among the open points. When you confirm a work state for the first time or anew, or withdraw it, after the lab wrote a material, the material says that a work state changed: create it anew, or check whether it still fits.

**Personal disclosures.** The reflection folder leaves out your "Personal involvement" unless you switch on "Include personal disclosures?" in its panel before you create it; "Create all materials in parallel" follows these switches, too. The same switch decides about your stories from the window "Another reality": with it, the folder holds each story with its kind, its perspective, and for a summary its author and work; without it, the folder only counts the stories of each kind. It never holds their links, nor what their search received or opened. "Add the conversations as an appendix?" adds the conversations of the steps; without "Include personal disclosures?", it leaves out the conversation of "Values and perspectives", which may contain personal disclosures. The model which writes the other four materials doesn't get your "Personal involvement".

Deleting the preparation deletes its materials as well.

## Sharing with the research team

**Requires AI Studio v26.12.1 or newer.** You can share a preparation with the research team of the lab around Lara Wüster (TUM), so that it can develop the lab further. Sharing is voluntary. "Share with the research team" above the preparation opens the dialog at any time. The lab also opens it once you confirm the work state of "Results and materials" for the first time, and then thanks you first.

**What the file holds.** Your details, your confirmed work states, and the conversations of all steps as you saw them, as well as the four materials which the model wrote and you confirmed. A few lines describe the session: the version of AI Studio, the date, how many documents, recordings, and images you added, on which topics the lab researched, how many people it researched in depth, and which simulation the test situation used, with the number of simulated people but without their names. The step "Values and perspectives" counts the stories of each kind you read in the window "Another reality". The file never holds the name of the preparation, your material or its file names, the research on the web, drafts, the reflection folder, the date, the place, and the web page of the event, the links of your stories and what their search received or opened, or the guidelines of your organization. Your "Personal involvement", your stories, and the conversation of "Values and perspectives" stay out unless you switch on "Include personal disclosures?"; with it, the file holds each story with its kind, its perspective, and for a summary its author and work.

**What AI Studio removes.** Before you share, AI Studio replaces what its rules recognize with placeholders, such as "[Person 1]" or "[Link]": links, e-mail addresses, paths of files and folders, phone numbers, and the names and terms you enter in the dialog:

- "Your name" and "Names of other people, one per line": the lab suggests the names of other participants it knows, from "Other participants", from the research on the participants, and from the confirmed work states. Check them, and add your own name. A name is replaced with its titles, in the genitive, with umlauts written out or left out, and as it appears in web addresses, such as `anna-mueller`; its first and its last name are replaced on their own as well, as long as they begin with a capital letter. A part which several people share becomes "[Person]".
- "Further terms, one per line": everything else which points to you or to the event, such as your institution, the name of the event, or a place.

The rules can miss something, such as a name you didn't enter, a description which gives you away, or a phone number written in an unusual way. Therefore, "Create preview" shows the result in a field which you can edit; when you leave the field, AI Studio anonymizes your changes once more. "What AI Studio replaced" lists each placeholder with what it replaced. The dialog stores nothing, neither the names nor the preview.

**Sending it.** "Create export" saves the preview as a Markdown file, a plain text which every text editor opens, so that the research team gets every session in the same format. "Prepare the mail to the research team" opens your mail program with the address of the research team, a subject, and a short text; attach the file there, and send the mail. Your mail program sends it from your own address, so the research team sees who sends it: AI Studio anonymizes only the content of the file. The research institution stores your pseudonymized data so that nobody can link it to you or to your sender address.

## Guidelines from your organization

**Requires AI Studio v26.12.1 or newer.** Your organization can set guidelines for public appearances, such as to contact the press office before every public event. Only your IT department sets them, through a configuration of AI Studio; the options of the lab offer no field for them. Without such guidelines, nothing of this section shows.

- "Guidelines from your organization" above "Your preparations" shows them word for word. The area opens whenever you open the lab, and you can close it.
- The conversations of the steps know them as information: along with the first message of each conversation, the lab hands them to the model, marked as guidelines of your organization, and the conversation points them out where they matter, for example in the strategy. They add to the rules of the lab: where they contradict them, the rules of the lab apply, and the conversation points out the contradiction. The conversation "Is the lab right for my task?" and the research on the web don't get them.
- The material "Open points and next steps" ends with them, word for word, in its preview and in the export.
- Sharing with the research team leaves them out, since they would reveal your organization.

When your organization changes its guidelines, the lab shows the new ones right away, and the conversations of the steps know them from their next message on.

## Options

The gear on the tile or on the page opens "Assistant: BeyondFacts Lab Options":

- "Select a minimum confidence level": your preparations usually contain unpublished research, so the lab accepts only providers with at least the confidence "Medium", whatever you choose here. You can raise the minimum, for example, to use only self-hosted models; see [[Provider Confidence|Provider-Confidence]].
- "Preselected provider": the provider that new preparations and the conversation "Is the lab right for my task?" start with. A preparation keeps the provider you select for it, as long as its confidence suffices.
- "Show Expert Settings": settings for whoever develops the lab further, see [Testing changed prompts](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-BeyondFacts-Lab#testing-changed-prompts). You don't need them to prepare an appearance. **Requires AI Studio v26.12.1 or newer.**

Your organization may set these options for you.

## Testing changed prompts

**Requires AI Studio v26.12.1 or newer.** The lab follows instructions for the model, its prompts, which come with AI Studio. Whoever develops the lab further, such as the research team behind it, can try changed prompts without a new version of AI Studio:

1. Open the options of the lab and click "Show Expert Settings".
2. Click "Copy the built-in prompts into the test folder". AI Studio copies the prompts of your version into the folder `beyondFactsLab/promptOverrides` of its data folder; a file that is already there stays as it is. "Open test folder" shows the folder.
3. Change a file. `Prompts/core.md` holds what all steps share, `Prompts/steps` holds one file per step, named after its topic, such as `goals.md`, `Prompts/onboarding.md` holds the conversation "Is the lab right for my task?", `Prompts/work-state.md` holds the request for a work state, `Prompts/field-suggestions.md` the request for the suggestions from the material, `Prompts/results` holds the requests for the four materials the model writes, `Prompts/research` holds the request for the research agents with one file per topic, the request for the research on individual participants in `person.md` with one file per stage, and the request for the suggestion whom to research in `participant-selection.md`, `Prompts/simulation` holds the rules for the simulation of researched participants in `persona.md` and one file for each choice which simulates people, `Prompts/stories` holds the requests of the window "Another reality", `perspective.md` for the suggestion of a perspective, `scene.md` for a fictional scene, and `literature.md` for the search for a published text, `Prompts/snippets` holds the instruction for the form of address and the one for the guidelines of your organization, which the lab sends only when your organization has set guidelines, and `Knowledge/beyondfacts-paper.md` holds the guide.
4. Switch on "Use prompts from the test folder?".

From your next message on, a file in the test folder replaces the prompt of the same name; every other prompt comes from AI Studio. An empty file replaces nothing, and the lab ignores files with other names; the Markdown files among them it names in a further notice, for example, the copy of a prompt which has another name in a newer version. The values of the card sort always come from AI Studio. While a file differs from the prompt it replaces, each step and the conversation "Is the lab right for my task?" show the notice "The lab currently uses experimental instructions from its test folder." Switch the option off to return to the prompts of AI Studio; your files stay.

Placeholders such as `{{DETAILS}}` work only where the lab fills them: in `Prompts/core.md`, `Prompts/onboarding.md`, `Prompts/work-state.md`, `Prompts/field-suggestions.md`, `Prompts/research/research.md`, `Prompts/research/person.md`, `Prompts/research/participant-selection.md`, and the files in `Prompts/results` and `Prompts/stories`, the same ones as in the built-in prompts. When a file holds a placeholder the lab doesn't fill there, the lab sends nothing and names the file and the placeholder.

Your copies don't follow updates of AI Studio. To start from the prompts of a new version, copy them into an empty test folder. Backups of AI Studio include the test folder. Your organization may switch the option off.

## Where to go next

- [[Assistants]]
- [[Provider Confidence|Provider-Confidence]]
- [[Tools in the Chat|Tools-in-the-Chat]]
- [[Voice Input|Voice-Input]]