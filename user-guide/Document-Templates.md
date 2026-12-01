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

Word templates serve the export of a chat answer, the export of a material of the [[BeyondFacts Lab (prototype)|Assistant-BeyondFacts-Lab]], and the result files of the [[Batch Processing|Assistant-Batch-Processing]] assistant.

1. Open the export menu of an answer, "Export AI response", and point at "Microsoft Word (.docx)".
2. Choose one of your Word templates. "Export without template" writes the document with Pandoc instead; see [[Pandoc and File Formats|Pandoc-and-File-Formats]].
3. Choose where to save the document.

The document keeps the cover page of the template, together with what follows it up to the text, such as a table of document properties or a table of contents. The answer replaces the sample text of the template and takes its styles:

- The headings take the heading styles of the template. The top heading level of the answer becomes the first level of the template, so that your chapters look and are numbered as in the template.
- When the first page of the template has a title box, the heading the answer starts with goes into it.
- Lists and tables take the list and table styles of the template.

When you open the document, Word may ask whether to update its fields. Choose "Yes" to fill the table of contents.

Some parts of an answer have no counterpart in a template: formulas stay in the notation of LaTeX, a picture is replaced by its description, and footnotes follow the text as a list. Without a template, Pandoc writes formulas as Word equations and footnotes at the foot of the page.

An export into a template needs neither Pandoc nor Microsoft Word. Its text, without its pictures, has to fit into the memory of your computer: on a computer with 16 GB of memory, a template may take about 136 MB without its pictures, far more than usual templates do. Otherwise, AI Studio tells you before you choose where to save.

## PowerPoint templates

The [[Slide Assistant|Slide-Assistant]] offers your PowerPoint templates under "PowerPoint template". A template you chose there with an older version keeps working: AI Studio adds it to your document templates, named after its file.

## Editing, deleting, and importing

In "Your Document Templates", each template has "Edit" and "Delete". Deleting a template removes it from the list; the file stays where it is. With "Import Document Template", you add a template that someone shared with you as text. Its file must be reachable from your computer, for example, on a network drive.

## Templates of your organization

Your organization may provide document templates. They show a building icon. You can use them and view them with "View", but you can't change or delete them. Your organization may also preselect a template for the Slide Assistant and the Batch Processing assistant, which you can still change, or switch off importing. For IT departments, see [Assistants and Templates](https://github.com/MindWorkAI/AI-Studio/wiki/Assistants-and-Templates#document-templates).

## Where to go next

- [[Pandoc and File Formats|Pandoc-and-File-Formats]]: all formats you can export to.
- [[Slide Assistant|Slide-Assistant]]: slides in the design of your PowerPoint template.
- [[Batch Processing|Assistant-Batch-Processing]]: many Word files in your template at once.
