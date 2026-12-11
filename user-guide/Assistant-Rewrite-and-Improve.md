Deutsch: [[Assistent Umformulieren und Verbessern|Assistent-Umformulieren-und-Verbessern]]

The "Rewrite & Improve" assistant rewrites a text or a whole document in a style you choose and improves it, including its spelling and grammar. It doesn't add information, and it returns only the improved text. A document keeps its formatting as far as possible.

## A document or a text

**Requires AI Studio v26.12.1 or newer.**

When you open the assistant, it asks what you want to improve: "Improve document" or "Improve text". The button next to the gear icon switches between the two at any time; its tooltip says where it leads, "Switch to improving a document" or "Switch to improving a text". "Reset" keeps your choice.

In the options, "How should the rewrite & improve assistant start?" decides whether the assistant asks you each time, "Ask every time", which is the default, starts right away, "Always start with a document" or "Always start with a text", or begins with what you chose last, "Start with the last choice". The assistant remembers your last choice, made with the cards or with the button next to the gear icon, until you quit AI Studio; after a restart, it asks again.

When you come back to the assistant, e.g., from a chat, it starts as these options say, and your document or text is still there. If the assistant is still working, or finished while you were away, it shows that work right away.

## How to improve a text

1. Open "Assistants" → "Rewrite & Improve", and choose "Improve text".
2. Paste the text into "Your input to improve", or load it with "Load text from file".
3. Choose the options you need:
   - "Language": the language whose rules the assistant follows. This doesn't translate the text. With "Do not specify the language", the assistant uses the language of the text.
   - "Writing style": for example, "Business (business emails, reports, presentations)", "Scientific (scientific papers, research reports)", or "Technical (manuals, documentation)". "Not specified" keeps the style of your text. "Changelog (release notes, version history)" turns the text into a list of changes in the past tense.
   - "Sentence structure": "Active voice" or "Passive voice".
4. Choose a provider, and click "Improve your text".

## The result

Like the [[Grammar & Spelling|Assistant-Grammar-and-Spelling]] assistant, it shows a comparison of your text with the new one, with inserted, deleted, and moved text marked in color, and the improved text below. If the text needs no changes, it comes back unchanged.

## How to improve a document

**Requires AI Studio v26.12.1 or newer.**

1. Open "Assistants" → "Rewrite & Improve", and choose "Improve document".
2. Under "Document", select the file, or drag it onto the field: a Word document (.docx), a PowerPoint presentation (.pptx), a LaTeX document (.tex), a Markdown file (.md), or a web page (.html, .htm).
3. Choose the "Language", the "Writing style", and the "Sentence structure" as for a text. Choose a provider, and click "Improve document".

The assistant improves the document paragraph by paragraph: every sentence stays in its paragraph, headings stay short, and the structure of the document is unchanged. It shows how many sections are done, and then the "Improved document": how many sections it improved, and what stays as it is in this kind of file. AI Studio asks right away where to save the new file; if you close that dialog, or want another copy, click "Save improved document". The original stays unchanged, so AI Studio asks you to choose another file if you pick the original.

A document gets no comparison. The summary also counts sections that stayed unchanged: those in which the [check for prompt injection](https://github.com/MindWorkAI/AI-Studio/wiki/Privacy-and-Security#protection-against-prompt-injection) found suspicious content, and those for which the model gave no usable answer. If the model didn't keep all of the formatting of some sections, such as a link or bold type, a warning tells you how many; their words are complete all the same.

What stays as it is in each kind of file, why Markdown files, LaTeX documents, and web pages have to be saved in UTF-8, and how large a document may be, the [Translation assistant](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-Translation#what-stays-as-it-is) describes; it works the same way.

## Options

In "Assistant: Rewrite & Improve Text Options", you can:

- choose how the assistant starts, see above;
- "Preselect rewrite & improve text options?": start with your preferred language, writing style, sentence structure, and provider.

## Tips

- How well the assistant rewrites depends on the model. Compare a few models for your kind of texts.
- To change only mistakes and leave the wording alone, use [[Grammar & Spelling|Assistant-Grammar-and-Spelling]].

## Where to go next

- [[Assistants]]
- [[Synonyms|Assistant-Synonyms]]
