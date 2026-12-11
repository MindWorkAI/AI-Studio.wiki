Deutsch: [[Assistent Grammatik und Rechtschreibung|Assistent-Grammatik-und-Rechtschreibung]]

The "Grammar & Spelling" assistant checks a text or a whole document for mistakes in grammar and spelling. For a text, it shows you each correction; a document keeps its formatting as far as possible. It corrects only: it doesn't rephrase the text or improve its style.

## A document or a text

**Requires AI Studio v26.12.1 or newer.**

When you open the assistant, it asks what you want to check: "Check document" or "Check text". The button next to the gear icon switches between the two at any time; its tooltip says where it leads, "Switch to checking a document" or "Switch to checking a text". "Reset" keeps your choice.

In the options, "How should the grammar & spelling checker start?" decides whether the assistant asks you each time, "Ask every time", which is the default, starts right away, "Always start with a document" or "Always start with a text", or begins with what you chose last, "Start with the last choice". The assistant remembers your last choice, made with the cards or with the button next to the gear icon, until you quit AI Studio; after a restart, it asks again.

When you come back to the assistant, e.g., from a chat, it starts as these options say, and your document or text is still there. If the assistant is still working, or finished while you were away, it shows that work right away.

## How to check a text

1. Open "Assistants" → "Grammar & Spelling", and choose "Check text".
2. Paste the text into "Your input to check", or load it with "Load text from file".
3. Choose the "Language". With "Do not specify the language", the assistant uses the language of the text. "Other" lets you enter any language under "Custom language". When you choose a language, the assistant also rewrites each part of the text that is written in another language in the chosen one; names, quotations, and code stay as they are. **Requires AI Studio v26.12.1 or newer.** Older versions leave such text unchanged.
4. Choose a provider, and click "Proofread".

## The result

The assistant shows two things:

- **A comparison** of your text with the corrected one: inserted text, deleted text, and moved blocks are marked in color. A "Legend" explains the colors.
- **The corrected text** below it.

"Copy result" copies the corrected text, and "Send to ..." passes it on, for example, to [[Rewrite & Improve|Assistant-Rewrite-and-Improve]].

## How to check a document

**Requires AI Studio v26.12.1 or newer.**

1. Open "Assistants" → "Grammar & Spelling", and choose "Check document".
2. Under "Document", select the file, or drag it onto the field: a Word document (.docx), a PowerPoint presentation (.pptx), a LaTeX document (.tex), a Markdown file (.md), or a web page (.html, .htm).
3. Choose the "Language" as for a text; a chosen language rewrites parts in another language for a document as well. Choose a provider, and click "Check document".

The assistant sends the document to the model in many small parts and shows how many sections are done. Then it shows the "Corrected document": how many sections it corrected, and what stays as it is in this kind of file. AI Studio asks right away where to save the new file; if you close that dialog, or want another copy, click "Save corrected document". The original stays unchanged, so AI Studio asks you to choose another file if you pick the original.

A document gets no comparison. The summary also counts sections that stayed unchanged: those in which the [check for prompt injection](https://github.com/MindWorkAI/AI-Studio/wiki/Privacy-and-Security#protection-against-prompt-injection) found suspicious content, and those for which the model gave no usable answer. If the model didn't keep all of the formatting of some sections, such as a link or bold type, a warning tells you how many; their words are complete all the same.

What stays as it is in each kind of file, why Markdown files, LaTeX documents, and web pages have to be saved in UTF-8, and how large a document may be, the [Translation assistant](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-Translation#what-stays-as-it-is) describes; it works the same way.

## Options

In "Assistant: Grammar & Spelling Checker Options", you can:

- choose how the assistant starts, see above;
- "Preselect grammar & spell checker options?": start with your preferred language and provider.

## Tips

- Check the comparison before you use the corrected text: models occasionally correct something that was right. For a Word document, the comparison of documents in Word shows what changed.
- To also improve the style, use [[Rewrite & Improve|Assistant-Rewrite-and-Improve]].

## Where to go next

- [[Assistants]]
- [[Rewrite & Improve|Assistant-Rewrite-and-Improve]]
