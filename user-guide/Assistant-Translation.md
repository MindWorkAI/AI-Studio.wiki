Deutsch: [[Assistent Übersetzung|Assistent-Übersetzung]]

The "Translation" assistant translates a text or a whole document into another language. A document keeps its formatting as far as possible. With live translation, it translates a text while you type.

## A document or a text

**Requires AI Studio v26.12.1 or newer.**

When you open the assistant, it asks what you want to translate: "Translate document" or "Translate text". The button next to the gear icon switches between the two at any time; its tooltip says where it leads, "Switch to document translation" or "Switch to text translation". "Reset" keeps your choice.

In the options, "How should the translator start?" decides whether the assistant asks you each time, "Ask every time", which is the default, starts right away, "Always start with a document" or "Always start with a text", or begins with what you chose last, "Start with the last choice". The assistant remembers your last choice, made with the cards or with the button next to the gear icon, until you quit AI Studio; after a restart, it asks again.

When you come back to the assistant, e.g., from a chat, it starts as these options say, and your document or text is still there. If the assistant is still working, or finished while you were away, it shows that work right away.

## How to translate a text

1. Open "Assistants" → "Translation", and choose "Translate text".
2. Paste the text into "Your input". You can also load it from a file with "Use file content as input", or from a web page with "Read content from web?"; see [[Assistants]].
3. Choose the "Target language". "Other" lets you enter any language under "Custom target language".
4. Choose a provider, and click "Translate".

## Live translation

For a text, switch on "Live translation", and the assistant translates on its own as soon as you pause typing. It translates only when the text has changed. After changing just the target language, click "Translate".

How long the assistant waits after your last keystroke, you set in the options under "How fast should the live translation react?", from 500 to 3,000 milliseconds. The default is 1,500 milliseconds. Each live translation is a request to your provider, so a short delay causes more requests.

## The result

The result contains only the translation. Parts of the text that are already in the target language stay as they are. If the text contains instructions, the assistant is told to translate them instead of following them.

## How to translate a document

**Requires AI Studio v26.12.1 or newer.**

1. Open "Assistants" → "Translation", and choose "Translate document".
2. Under "Document", select the file, or drag it onto the field: a Word document (.docx), a PowerPoint presentation (.pptx), a LaTeX document (.tex), a Markdown file (.md), or a web page (.html, .htm).
3. Choose the "Target language" and a provider, and click "Translate document".

The assistant sends the document to the model in many small parts and shows how many sections are done. Each section keeps its place: a paragraph stays a paragraph, and a table cell stays a table cell. Links, bold type, footnotes, and the like move along with their words.

Then the assistant shows the "Translated document": how many sections it translated, and what stays as it is in this kind of file. AI Studio asks right away where to save the new file; if you close that dialog, or want another copy, click "Save translated document". The original stays unchanged, so AI Studio asks you to choose another file if you pick the original. In a Word document or a presentation, the new text carries the target language for the spell check; a web page notes it for browsers and screen readers.

The summary also counts sections that stayed unchanged: those in which the [check for prompt injection](https://github.com/MindWorkAI/AI-Studio/wiki/Privacy-and-Security#protection-against-prompt-injection) found suspicious content, and those for which the model gave no usable answer. If the model didn't keep all of the formatting of some sections, such as a link or bold type, a warning tells you how many; their words are complete all the same.

## What stays as it is

The assistant translates the words of a document and leaves everything else alone:

- **Word:** charts, SmartArt, comments, the alternative texts of pictures, and the properties of the document, such as its title. New text often needs more room, so check text boxes and table cells of a fixed size.
- **PowerPoint:** charts, SmartArt, the alternative texts of pictures, the properties of the presentation, and the masters and layouts of the slides. Check the text boxes on your slides for room.
- **LaTeX:** formulas, code, drawings, comments, the preamble apart from the title, and text in commands which the document defines itself. The language settings, e.g., of babel or polyglossia, stay unchanged, and a language with another script may need further packages.
- **Markdown:** code, formulas, link targets, and embedded HTML.
- **Web pages:** scripts, styles, code, preformatted text, and embedded graphics.

In Word and PowerPoint, paragraphs keep their direction, so text in a language written from right to left, such as Arabic or Hebrew, may need adjustments.

Markdown files, LaTeX documents, and web pages have to be saved in UTF-8, or in UTF-16 or UTF-32 with a byte order mark (BOM), a short mark at the beginning of the file which many text editors write when you save in Unicode. The new file keeps the encoding of the original, its mark included. The assistant refuses a file in another encoding, or a file without such a mark which declares another encoding for itself, such as the charset of a web page or the inputenc option in LaTeX: new text would damage its special characters. Save the file in UTF-8 first, e.g., with a text editor.

## Large documents

How large a document may be depends on the memory of your computer: AI Studio uses up to a quarter of it for one document, and at most 512 MB of text. Only the text counts. For a Markdown file, a LaTeX document, or a web page, that is the whole file. For a Word document or a presentation, it is the unpacked size of its text parts, which is far smaller than the file when the file holds pictures or videos. If a document is too large, the assistant tells you when you start, and you can split it into smaller files.

| Memory of the computer | Markdown | LaTeX | Web page | Text parts of Word or PowerPoint |
|---|---|---|---|---|
| 4 GB | 18 MB | 29 MB | 11 MB | 34 MB |
| 16 GB | 74 MB | 117 MB | 45 MB | 136 MB |
| 64 GB | 297 MB | 468 MB | 182 MB | 512 MB |

## Options

In "Assistant: Translator Options", you can:

- choose how the assistant starts, see above;
- set the speed of the live translation;
- "Hide the web content reader?": for a simpler form;
- "Preselect translator options?": start with your preferred target language, live translation, web content reader, and content cleaner.

## Tips

- Open a translated document in the program it belongs to before you pass it on, and compile a LaTeX document once.
- To translate and summarize in one step, use the [[Text Summarizer|Assistant-Text-Summarizer]] with a target language.
- To improve a text in its own language, use [[Rewrite & Improve|Assistant-Rewrite-and-Improve]].

## Where to go next

- [[Assistants]]
- [[Grammar & Spelling|Assistant-Grammar-and-Spelling]]
