Deutsch: [[Dokumentvorlagen]]

A **document template** is a Word or PowerPoint file whose design your documents take: its styles, page layout, headers and footers, and logos. You add the templates of your organization once and choose one whenever you export an answer to Word or create slides. **Requires AI Studio v26.11.2 or newer.**

## Adding a template

1. Open "Settings", and click "Configure Document Templates". The dialog "Your Document Templates" opens.
2. Click "Add Document Template".
3. Enter a "Document Template Name" of at most 40 characters, and choose the "Template file": a Word document or template (`.docx`, `.dotx`), or a PowerPoint presentation or template (`.pptx`, `.potx`).
4. Click "Add".

AI Studio remembers where the file is and doesn't copy it. When your organization replaces the template at the same place, your next export uses the new version. If the file can't be found, for example, because a network drive is offline, the list shows a warning next to it.

Wherever you choose a template, "Manage your templates" opens this dialog as well.

## Exporting into a Word template

Word templates serve the export of a chat answer, of the result of an assistant, and of a material of the [[BeyondFacts Lab (prototype)|Assistant-BeyondFacts-Lab]], and the result files of the [[Batch Processing|Assistant-Batch-Processing]] assistant.

1. Open the export menu of an answer, "Export AI response", and point at "Microsoft Word (.docx)".
2. Choose one of your Word templates. "Export without template" writes the document with Pandoc instead; see [[Pandoc and File Formats|Pandoc-and-File-Formats]].
3. Choose where to save the document. The file of the template itself can't take the document: AI Studio then asks you to export again and choose another file.
4. The AI fills the template, see [Filling a Word template](https://github.com/MindWorkAI/AI-Studio/wiki/Document-Templates#filling-a-word-template). A notification at the bottom left shows how far it is. Meanwhile, you can go on in another chat or assistant, and "Cancel" in the notification stops the export.

The answer takes the styles of the template:

- The headings take the heading styles of the template. The top heading level of the answer becomes the first level of the template, so that your chapters look and are numbered as in the template. When the template numbers its headings and the answer numbers them as well, such as "1. Introduction", the number of the answer goes, so that no heading shows two numbers.
- Lists and tables take the list and table styles of the template.
- Lines which the answer draws between its parts go, since a template divides its text by its headings.

When you open the document, Word may ask whether to update its fields. Choose "Yes" to fill the table of contents and the other lists of the document, such as a list of figures or an index.

Some parts of an answer have no counterpart in a template: formulas stay in the notation of LaTeX, a picture is replaced by its description, and footnotes follow the text as a list. Without a template, Pandoc writes formulas as Word equations and footnotes at the foot of the page.

An export into a template needs neither Pandoc nor Microsoft Word. Its text, without its pictures, has to fit into the memory of your computer: on a computer with 16 GB of memory, a template may take about 136 MB without its pictures, far more than usual templates do. Otherwise, AI Studio tells you before you choose where to save.

## Filling a Word template

The AI fills a Word template as you would fill it yourself:

- It fills the fields of the template, such as the date, the recipient, and the subject of a letter: form fields, content controls, bookmarks, text boxes, or a table cell next to a label.
- It puts the answer where the template expects text, such as the body of a letter or the chapters of a report. Everything around it stays as the template has it, such as the cover page, the sections, the headers and footers, and the logos. So do the table of contents and the other lists which Word fills from the document, such as a list of figures or an index: they keep no entries of the sample text, and Word lists those of the answer once it updates the fields.
- It fills a table whose rows show samples, such as entries with notes beside them, row by row: the rows at its top which name the columns stay, and so do the rows at its end which close it, such as a row of totals; the sample rows go. The labels above the columns and the sample rows tell the AI what goes into which column, e.g., the text of an item into one, and only notes or tasks into the other, and it takes the text over word for word. So give such a table labels or sample rows which show what each column takes. When the page runs in columns and such a table is wider than the widest of them, its section runs in a single column, so that the table isn't cut off.
- It may leave out parts of the answer which don't belong into the document, such as a remark addressed to you, or a value it already wrote into a field. After the export, a message tells you how many parts it left out and how up to three of them begin, so that you notice when something is missing.
- It may bring parts of the answer into the form the template expects, such as split a table into the fields of the template, or turn a bold line into a heading. It changes only the form and keeps every statement, name, number, and date. Everything else it takes over word for word.
- When you switched on "Add a notice to AI-generated content?" in the [[Settings]], the notice follows the last part of the answer, before its footnotes; in a form which takes only values, it ends the document. The AI never sees the notice, so it can neither move it nor leave it out.

Before the first export into a template which isn't prepared with placeholders, the AI finds out what its fields and parts mean, which takes a moment longer. AI Studio keeps this analysis until the file of the template changes, so later exports go faster. After 90 days without an export into the template, or once an update of AI Studio reads templates in a new way, the next export analyzes it again. If the AI misread a template, click "Analyze again" next to it in "Your Document Templates", and the next export analyzes it anew.

A template with more than 400 paragraphs and tables is too long for the analysis: the answer then takes the place of its sample text, and AI Studio tells you so. A placeholder such as `{{content}}` tells AI Studio where the answer goes without an analysis.

A template prepared with placeholders of AI Studio needs no analysis when a placeholder such as `{{content}}`, or the fields of a table row, tell where the answer goes. When its placeholders take only details, such as `{{date}}` or `{{creator}}`, the AI analyzes the rest of the template once and replaces its sample text with the answer, while AI Studio fills the placeholders. "Check placeholders" next to a template shows which placeholders AI Studio fills and whether the template needs the analysis. See [[Template Placeholders|Template-Placeholders]].

Fields which the answer doesn't fill, such as the reference number of a letter, keep their sample text, marked in yellow, so that you find them quickly in Word. The marking also shows in print, until you edit these fields. The same holds for a field into which the AI put a value that AI Studio can't write there; a message names such fields after the export.

When the AI can't fill the template, for example, because no model may see the answer, or the model gave no usable reply, AI Studio tells you why and writes the document without it: the answer replaces the sample text of the template, and when the first page has a title box, the heading the answer starts with goes into it. Placeholders of AI Studio in such a template, e.g., the date in a header, are filled as well. The [[Batch Processing|Assistant-Batch-Processing]] assistant fills each of its Word result files the same way; the table shows a note next to a file which the AI couldn't fill.

In the [[Settings]], two panels set up this work:

- "AI Task: Document Structure Analysis": the model which analyzes a template, and the minimum confidence it needs.
- "AI Task: Filling Document Templates": with "Fill the fields of Word templates?", you switch the filling off or on. With "Adapt the content to the template?", you decide whether the model may bring parts of the answer into the form of the template, or takes the answer over word for word. You also choose the model which fills a template, the minimum confidence it needs, and with "Fields the model did not fill" whether to "Mark the sample text in yellow", to "Keep the sample text", or to "Leave the field empty".

Without a model of their own, both tasks use the model selected in the chat or assistant you export from, otherwise the default provider of the app. So to have another model fill a template, select it in the chat before you export. The model which fills a template has to reach three minimum confidences: that of "AI Task: Filling Document Templates", that of "AI Task: Document Structure Analysis" when the AI analyzed the template, since the filling then sees text of the template, and that of the chat or assistant you export from. A model which falls short of one of them, or which the rules of your chat or assistant keep from the answer, never fills the template.

## PowerPoint templates

The [[Slide Assistant|Slide-Assistant]] offers your PowerPoint templates under "PowerPoint template". A template you chose there with an older version keeps working: AI Studio adds it to your document templates, named after its file.

Placeholders of AI Studio work in PowerPoint templates as well, such as `{{project.name}}` in a text box of the slide master; see [[Template Placeholders|Template-Placeholders]].

## Editing, deleting, and importing

In "Your Document Templates", each template has "Edit" and "Delete". Deleting a template removes it from the list, together with its analysis, unless another template uses the same file; the file stays where it is. With "Import Document Template", you add a template that someone shared with you as text. Its file must be reachable from your computer, for example, on a network drive.

## Templates of your organization

Your organization may provide document templates. They show a building icon. You can use them and view them with "View", but you can't change or delete them. Your organization may also preselect a template for the Slide Assistant and the Batch Processing assistant, which you can still change, or switch off importing. For IT departments, see [Assistants and Templates](https://github.com/MindWorkAI/AI-Studio/wiki/Assistants-and-Templates#document-templates).

## Where to go next

- [[Template Placeholders|Template-Placeholders]]: placeholders such as `{{date}}`, which tell the AI what goes where in your templates.
- [[Pandoc and File Formats|Pandoc-and-File-Formats]]: all formats you can export to.
- [[Slide Assistant|Slide-Assistant]]: slides in the design of your PowerPoint template.
- [[Batch Processing|Assistant-Batch-Processing]]: many Word files in your template at once.
