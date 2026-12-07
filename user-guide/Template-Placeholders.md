Deutsch: [[Vorlagen-Platzhalter]]

**Placeholders** of AI Studio, such as `{{meeting.date}}` or `{{minutes.content}}`, tell the AI exactly what goes where in your Word and PowerPoint templates. You write them into a template as ordinary text, the AI fills each one with what your text says, and in a prepared template, everything else stays as your template has it. **Requires AI Studio v26.12.1 or newer.**

## Writing a placeholder

A placeholder is a name between two pairs of braces: `{{date}}`, `{{recipient.address}}`, or `{{agendaItem.title}}`. You find all names at the end of this page and in the app: in "Settings", under "Configure Document Templates", the question mark next to the introduction shows the rules, the kinds of values, examples, and all placeholders, with a search field. A button next to each placeholder and each example copies it to the clipboard, so that you can paste it into your template.

- Letter case doesn't matter, and spaces inside the braces are allowed: `{{ Meeting.Date }}` works as well.
- The names are in English, also in a template in another language. They never change, so a prepared template keeps working with later versions.
- Format a placeholder as its value should look, such as bold or in the font of a heading: a value takes the look of its placeholder. Parts of the content, which a placeholder of the kind Content takes, keep the styles of the template instead.
- A name which AI Studio doesn't know stays in the document as it is, so that you notice a typing error.

Each placeholder has a kind, which says what kind of value it takes:

| Kind | What the placeholder takes |
|---|---|
| Text | One line, e.g., a subject. |
| Lines | Several lines, e.g., a postal address. |
| List | Entries such as names: within a sentence separated by commas, alone in a paragraph one per line. |
| Date | A date, written in the language of the document. |
| Time | A time of day, written in the language of the document. |
| Number | A number or an amount, as the content writes it. |
| Content | Parts of the content, taken over word for word. The placeholder stands alone in a paragraph, which may also lie in a table cell or a text box. |
| Automatic | AI Studio makes it itself, without the AI, e.g., the table of contents of a Word document. |

## Prepared and partly prepared templates

The AI fills each placeholder with what your text says. A value goes into every place of its placeholder, such as the date of a meeting in the text and in a header. What happens to the rest of a Word template depends on whether its placeholders tell where your text goes:

- **Prepared:** a placeholder of the kind Content, such as `{{content}}`, or the fields of a table row, such as `{{agendaItem.title}}`, tell where your text goes. AI Studio reads the placeholders and needs no analysis of the template, see [Filling a Word template](https://github.com/MindWorkAI/AI-Studio/wiki/Document-Templates#filling-a-word-template). So the first export goes as fast as every later one, and no text of the template reaches a model, only the names of its placeholders and what they mean. Everything without a placeholder stays as your template has it, form fields and content controls included.
- **Partly prepared:** the placeholders take only details, such as the date, the author, or the version, while the main part of the template shows sample text, e.g., headings, lists, and tables. Then the AI analyzes the rest of the template once, as it does for a template without placeholders, and replaces its sample text with your text, while AI Studio fills the placeholders. Like the analysis of any template, it reads the text of the template.
- **Not prepared:** a template without a placeholder which AI Studio can fill goes through the analysis as a whole.

"Check placeholders" tells you whether a Word template is prepared or partly prepared, see [Checking a template](https://github.com/MindWorkAI/AI-Studio/wiki/Template-Placeholders#checking-a-template). A PowerPoint template is never analyzed: the Slide Assistant plans its slides for the layouts of the template.

## Placeholders in Word templates

Placeholders of the kinds Text, Lines, List, Date, Time, and Number work everywhere: in the text, in tables, in headers and footers, and in text boxes.

- **Content:** a placeholder of the kind Content, such as `{{content}}` or `{{minutes.decisions}}`, stands alone in a paragraph of the text of the document, of a table cell there, or of a text box there, since the parts of your text take its place: paragraphs, lists, and tables. It can't stand in a header or a footer, and each one takes the content only once in a template. A text box keeps its size and hides what doesn't fit, so give it short parts, such as a summary, or have Word resize it to fit its text.
- **Table of contents:** `{{toc}}`, alone in a paragraph of the text, but not in a text box, becomes a table of contents. When you open the document, Word may ask whether to update its fields; choose "Yes" to fill it.
- **Chapter and section:** `{{chapter.title}}` and `{{section.title}}` show the heading of the current chapter and section, e.g., in the header of a novel or a report. They work wherever values work, but not in a table row which repeats. AI Studio inserts them as fields, and Word shows on every page the heading of the chapter in which the page lies. The chapters are the top headings which follow the heading your text starts with, e.g., the `##` headings of a text with `# Title` and `## Chapter 1`; without such a heading at its start, they are the top headings of your text. The sections are the headings one level below the chapters. When your text has no heading of that level, the place stays empty. In the text of the document, rather than in a header or a footer, Word may ask on opening whether to update the fields; choose "Yes".
- **Table rows:** the fields of a table row, marked "(table row)" in the tables below, such as `{{agendaItem.title}}` or `{{lineItem.amount}}`, stand together in one row of a table in the text of the document, not in a table inside another one. AI Studio repeats this row for each entry, with its formatting and its fixed text, such as "Responsible: `{{actionItem.responsible}}`". All other rows of the table stay, such as a header row or a row of totals. A field which an entry doesn't fill stays empty, and without any entry, the row goes. Each kind of entry, such as agenda items or tasks, takes one row, and a row holds the fields of one kind only.
- **Content controls:** placeholders work inside the content controls of Word as well, unless a control is bound to a property of the document; the control then shows the value instead of its prompt text. A table whose rows repeat may lie in a content control, too. A table row which is itself a content control, such as an entry of a repeating section, takes no placeholder, nor does a footnote or an endnote: the check reports such placeholders.
- **Placeholders without a value:** a placeholder for which your text gives no value follows the setting "Fields the model did not fill" of "AI Task: Filling Document Templates" in the [[Settings]]: "Mark the sample text in yellow" leaves the placeholder in the document, marked in yellow; "Keep the sample text" leaves it unmarked; "Leave the field empty" removes it.

When the AI doesn't fill the template, because you switched "Fill the fields of Word templates?" off, no model may see your text, or the model gave no usable reply, AI Studio still uses the placeholders: `{{content}}`, or else the first placeholder of the kind Content in the text, preferably one outside a text box, takes your whole text, `{{date}}` takes today's date, `{{toc}}` becomes the table of contents, and `{{chapter.title}}` and `{{section.title}}` show the headings of your text. All other placeholders stay without a value, as the setting above says. A template without a placeholder of the kind Content gets your text in place of its sample text, like a template without placeholders, and its placeholders, e.g., the date in a header, are filled in the same way.

## Placeholders in PowerPoint templates

The [[Slide Assistant|Slide-Assistant]] fills placeholders in three places:

- in the text boxes of the slide master and the slide layouts, such as a footer with the name of the project, which every slide shows;
- in any text on the slides of your template which the presentation keeps, see "Slides of the template" in the Slide Assistant;
- in the "(Optional) Footer" which you write in the Slide Assistant.

Each placeholder takes one value for the whole presentation. When the prompt text of a placeholder in a slide layout, which PowerPoint shows until somebody types, is exactly one placeholder of AI Studio, such as `{{minutes.decisions}}`, the AI learns what this field of the layout is meant for. Fields of table rows, `{{toc}}`, `{{chapter.title}}`, and `{{section.title}}` work only in Word.

Slides are shown rather than filled in later, so a slide shows no placeholder for which your text gives no value: AI Studio removes it, and the assistant names the placeholders it removed.

## Checking a template

In "Your Document Templates", "Check placeholders" next to a Word or PowerPoint template shows what AI Studio finds in it, also for the templates of your organization:

- "Placeholders which AI Studio fills", each with its kind and a button which copies it. For a Word template, a note below says whether its placeholders tell where your text goes, so that AI Studio needs no analysis, or whether the AI analyzes the rest of the template once, see [Prepared and partly prepared templates](https://github.com/MindWorkAI/AI-Studio/wiki/Template-Placeholders#prepared-and-partly-prepared-templates).
- "Placeholders which AI Studio cannot fill", each with its place, such as "Header or footer" or "Slide 3", and the reason, such as a typing error in the name, or a placeholder of the kind Content in a header. These placeholders stay in the template as they are. Correct them in Word or PowerPoint, then check the template again.

A placeholder counts only as plain text: when a link, a line break, a tracked change, or a field runs through it, the check reports it. Then delete the placeholder and type it anew.

The check also reports an expression which looks like a placeholder but isn't one, such as `{{meeting_date}}` with an underscore or `{{meeting date}}` with a space. AI Studio leaves such an expression as it is. A name consists of the letters A to Z and digits, starts with a letter, and separates its parts with dots, such as `{{meeting.date}}`.

## Examples

**A letter**, one paragraph per line: the address of the recipient takes as many lines as it has, place and date share a line, and `{{content}}` stands alone in its paragraph, where the text of the letter goes.

```text
{{recipient.address}}
{{place}}, {{date}}
{{subject}}
{{letter.salutation}}
{{content}}
{{letter.closing}}
{{signatory.name}}
```

**Several placeholders within one sentence:** AI Studio writes the date and the times in the language of the document, and the words around them stay.

```text
Meeting on {{meeting.date}} from {{meeting.start}} to {{meeting.end}}
```

**A list within a sentence** separates its entries with commas. Alone in its paragraph, it shows one entry per line.

```text
Participants: {{meeting.participants}}
```

**Minutes in a Word template:** a header row and one row whose left cell holds the title and the text of an agenda item, each in a paragraph of its own, while the right cell takes only the tasks, often none. AI Studio repeats the second row for each agenda item and keeps the header row.

| Item | Tasks |
|---|---|
| `{{agendaItem.title}}`<br>`{{agendaItem.content}}` | `{{agendaItem.actions}}` |

**An invoice in a Word template:** AI Studio repeats the row of the items for each item, keeps the header row, and fills the rows of the totals below.

| Item | Quantity | Price | Amount |
|---|---|---|---|
| `{{lineItem.description}}` | `{{lineItem.quantity}}` | `{{lineItem.unitPrice}}` | `{{lineItem.amount}}` |
| Net | | | `{{total.net}}` |
| Tax | | | `{{total.tax}}` |
| Total | | | `{{total.gross}}` |

**A text box in the slide master of a PowerPoint template:** every slide shows the name of the project and the date. The footer which you write in the Slide Assistant takes placeholders as well.

```text
{{project.name}} · {{date}}
```

**The prompt text of a placeholder in a slide layout:** when it is exactly one placeholder of AI Studio, the AI learns what this field of the layout is meant for.

```text
{{minutes.decisions}}
```

## All placeholders

The kind of each placeholder says what it takes, see [Writing a placeholder](https://github.com/MindWorkAI/AI-Studio/wiki/Template-Placeholders#writing-a-placeholder). "(table row)" marks the fields of a table row, which work only in Word.

### General

| Placeholder | Kind | Meaning |
|---|---|---|
| `{{title}}`, `{{subtitle}}` | Text | Title and subtitle of the document |
| `{{subject}}` | Text | Subject line, e.g., of a letter |
| `{{date}}` | Date | Date of the document |
| `{{place}}` | Text | Place where the document is written, e.g., before the date of a letter |
| `{{content}}` | Content | Main content: everything which no other placeholder takes. Without the AI, the whole content goes here. |
| `{{summary}}`, `{{abstract}}` | Content | Summary and abstract |
| `{{keywords}}` | List | Keywords |
| `{{notes}}` | Content | Notes and remarks |
| `{{toc}}` | Automatic | Table of contents, which AI Studio inserts as a field of Word |
| `{{chapter.title}}`, `{{section.title}}` | Automatic | Headings of the current chapter and section, e.g., in a header: Word shows them on every page |
| `{{authors}}`, `{{reviewers}}`, `{{approvers}}` | List | Authors, reviewers, and the people who approve the document |
| `{{creator}}` | Text | Person who prepared the document and answers for it, besides the other authors |
| `{{distributionList}}`, `{{attachments}}` | List | Further recipients and attachments |
| `{{references}}` | Content | List of references or sources |
| `{{version}}`, `{{status}}` | Text | Version and status, e.g., draft |
| `{{classification}}` | Text | Classification or confidentiality, e.g., internal |
| `{{fileNumber}}` | Text | File or case number under which the organization files the matter |
| `{{ourReference}}`, `{{yourReference}}` | Text | References of the sender and of the recipient, e.g., in a letter |
| `{{yourReferenceDate}}` | Date | Date of the message of the recipient which the document answers |
| `{{deadline}}` | Date | Deadline which the document sets |

### Letters and contacts

| Placeholder | Kind | Meaning |
|---|---|---|
| `{{sender.name}}`, `{{sender.role}}`, `{{sender.organization}}`, `{{sender.department}}` | Text | Sender with role, organization, and department |
| `{{sender.address}}` | Lines | Postal address of the sender |
| `{{sender.email}}`, `{{sender.phone}}` | Text | Email address and phone number of the sender |
| `{{recipient.name}}`, `{{recipient.organization}}`, `{{recipient.department}}` | Text | Recipient with organization and department |
| `{{recipient.address}}` | Lines | Postal address of the recipient, as on an envelope |
| `{{recipient.email}}` | Text | Email address of the recipient |
| `{{letter.salutation}}`, `{{letter.closing}}` | Text | Salutation and closing of a letter |
| `{{signatory.name}}`, `{{signatory.role}}` | Text | Person who signs the document, with role |
| `{{contact.details}}` | Lines | Contact details as one block |
| `{{contact.name}}`, `{{contact.email}}`, `{{contact.phone}}`, `{{contact.department}}` | Text | Contact person with email address, phone number, and department |

### Organization and payment

| Placeholder | Kind | Meaning |
|---|---|---|
| `{{organization.name}}`, `{{organization.website}}` | Text | Name and website of the organization which issues the document |
| `{{organization.address}}` | Lines | Postal address of the organization |
| `{{organization.taxNumber}}` | Text | National tax number, e.g., Steuernummer (DE), EIN (US), ABN (AU), business number (CA), or unified social credit code (CN) |
| `{{organization.vatId}}` | Text | VAT or GST registration, e.g., VAT ID (EU), VAT number (UK), GSTIN (IN), GST/HST number (CA), or registration number starting with T (JP) |
| `{{organization.registerNumber}}` | Text | Number in a commercial or company register, e.g., of Companies House or a corporate number (JP) |
| `{{customer.vatId}}` | Text | VAT ID of the customer, e.g., for the reverse charge in the EU |
| `{{payment.bankDetails}}` | Lines | Bank details as one block, as the content writes them: the most robust choice in every country |
| `{{payment.accountHolder}}` | Text | Holder or beneficiary of the bank account |
| `{{payment.bankName}}`, `{{payment.bankBranch}}` | Text | Bank and branch |
| `{{payment.bankAddress}}` | Lines | Postal address of the bank, e.g., for international transfers |
| `{{payment.iban}}`, `{{payment.bic}}` | Text | IBAN and BIC, which is also called SWIFT code |
| `{{payment.accountNumber}}` | Text | Account number as its country writes it, e.g., CLABE (MX), CBU or CVU (AR), or CCI (PE) |
| `{{payment.routingCode}}` | Text | National code of the bank, e.g., ABA routing number (US), sort code (UK), institution and transit number (CA), BSB (AU), IFSC (IN), CNAPS code (CN), bank and branch code (JP), or Bankleitzahl (DE) |
| `{{payment.accountType}}` | Text | Type of the bank account, e.g., checking or savings |
| `{{payment.alias}}` | Text | Alias for instant payments, e.g., PIX key (BR), UPI ID (IN), PayNow (SG), or alias CBU (AR) |
| `{{payment.reference}}` | Text | Payment reference |
| `{{payment.terms}}` | Lines | Terms of payment |
| `{{payment.dueDate}}` | Date | Date by which the payment is due |

### Meetings and minutes

| Placeholder | Kind | Meaning |
|---|---|---|
| `{{meeting.title}}`, `{{meeting.type}}`, `{{meeting.number}}` | Text | Topic, kind, and number of the meeting |
| `{{meeting.date}}` | Date | Date of the meeting or event |
| `{{meeting.start}}`, `{{meeting.end}}` | Time | Start and end of the meeting |
| `{{meeting.location}}` | Text | Place, room, or link of the meeting |
| `{{meeting.chair}}`, `{{meeting.minuteTaker}}` | Text | Chair and minute taker |
| `{{meeting.participants}}`, `{{meeting.absentees}}`, `{{meeting.guests}}` | List | Participants, absentees, and guests |
| `{{meeting.agenda}}` | Content | Agenda |
| `{{meeting.invitationDate}}`, `{{meeting.nextDate}}` | Date | Date of the invitation and of the next meeting |
| `{{minutes.number}}` | Text | Number of the minutes |
| `{{minutes.content}}` | Content | What was reported and discussed in the meeting |
| `{{minutes.decisions}}` | Content | Decisions of the meeting |
| `{{actionItems}}` | Content | Tasks as one list |
| `{{agendaItem.number}}`, `{{agendaItem.title}}`, `{{agendaItem.presenter}}` | Text (table row) | Number, title, and presenter of an agenda item |
| `{{agendaItem.content}}` | Content (table row) | What was reported and discussed about an agenda item |
| `{{agendaItem.decisions}}`, `{{agendaItem.actions}}` | Lines (table row) | Decisions, tasks, and notes of an agenda item, often empty |
| `{{agendaItem.responsible}}` | Text (table row) | Who is responsible for the tasks of an agenda item |
| `{{agendaItem.dueDate}}` | Date (table row) | When the tasks of an agenda item are due |
| `{{actionItem.number}}`, `{{actionItem.task}}`, `{{actionItem.responsible}}`, `{{actionItem.status}}` | Text (table row) | Number, description, responsible person, and status of a task |
| `{{actionItem.dueDate}}` | Date (table row) | When a task is due |
| `{{participant.name}}`, `{{participant.organization}}`, `{{participant.role}}`, `{{participant.attendance}}` | Text (table row) | Name, organization, role, and attendance of a participant |

### Reports, projects, and science

| Placeholder | Kind | Meaning |
|---|---|---|
| `{{report.number}}`, `{{report.period}}` | Text | Number and period of a report |
| `{{project.name}}`, `{{project.acronym}}`, `{{project.number}}` | Text | Name, acronym, and number of the project |
| `{{project.grantNumber}}`, `{{project.funder}}`, `{{project.lead}}` | Text | Grant number, funder, and lead of the project |
| `{{project.start}}`, `{{project.end}}` | Date | Start and end of the project |
| `{{section.introduction}}`, `{{section.methods}}`, `{{section.results}}`, `{{section.discussion}}` | Content | Chapters whose headings the template gives: introduction, methods, results, and discussion |
| `{{section.conclusion}}`, `{{section.outlook}}`, `{{section.acknowledgements}}`, `{{section.appendix}}` | Content | Further chapters whose headings the template gives: conclusion, outlook, acknowledgements, and appendix |
| `{{review.recommendation}}` | Text | Recommendation of a review, e.g., accept |
| `{{review.summary}}`, `{{review.strengths}}`, `{{review.weaknesses}}`, `{{review.comments}}` | Content | Summary, strengths, weaknesses, and comments of a review |
| `{{milestones}}`, `{{risks}}`, `{{revisions}}` | Content | Milestones, risks, and the history of revisions, each as one block |
| `{{milestone.name}}`, `{{milestone.status}}` | Text (table row) | Name and status of a milestone |
| `{{milestone.date}}` | Date (table row) | Date of a milestone |
| `{{risk.description}}`, `{{risk.probability}}`, `{{risk.impact}}`, `{{risk.mitigation}}` | Text (table row) | Description, probability, impact, and mitigation of a risk |
| `{{revision.version}}`, `{{revision.author}}`, `{{revision.changes}}` | Text (table row) | Version, author, and changes of a revision |
| `{{revision.date}}` | Date (table row) | Date of a revision |

### Laboratory and experiments

| Placeholder | Kind | Meaning |
|---|---|---|
| `{{experiment.title}}`, `{{experiment.number}}`, `{{experiment.location}}` | Text | Name, number, and laboratory of the experiment |
| `{{experiment.date}}` | Date | Date of the experiment |
| `{{experiment.operator}}`, `{{experiment.supervisor}}`, `{{experiment.witness}}` | Text | Person who carries out the experiment, person responsible, and witness |
| `{{experiment.hypothesis}}` | Text | Hypothesis of the experiment |
| `{{experiment.objective}}`, `{{experiment.setup}}`, `{{experiment.materials}}` | Content | Objective, setup, and materials and devices of the experiment |
| `{{experiment.procedure}}`, `{{experiment.parameters}}`, `{{experiment.observations}}` | Content | Procedure, parameters, and observations of the experiment |
| `{{experiment.results}}`, `{{experiment.deviations}}`, `{{experiment.safety}}` | Content | Results, deviations from the plan, and notes on safety |
| `{{experiment.samples}}` | List | Samples of the experiment |
| `{{labNotebook.number}}`, `{{labNotebook.page}}` | Text | Laboratory notebook and page |

### Quotes, orders, and invoices

| Placeholder | Kind | Meaning |
|---|---|---|
| `{{invoice.number}}`, `{{invoice.servicePeriod}}` | Text | Number of the invoice and date or period of the service |
| `{{invoice.date}}` | Date | Date of the invoice |
| `{{quote.number}}` | Text | Number of the quote |
| `{{quote.date}}`, `{{quote.validUntil}}` | Date | Date of the quote and date until which it is valid |
| `{{order.number}}`, `{{customer.number}}` | Text | Number of the order and of the customer |
| `{{order.date}}`, `{{delivery.date}}` | Date | Date of the order and of the delivery |
| `{{delivery.address}}` | Lines | Delivery address |
| `{{lineItems}}` | Content | Items as one block |
| `{{lineItem.position}}`, `{{lineItem.description}}`, `{{lineItem.unit}}` | Text (table row) | Position, description, and unit of an item |
| `{{lineItem.quantity}}`, `{{lineItem.unitPrice}}`, `{{lineItem.taxRate}}`, `{{lineItem.amount}}` | Number (table row) | Quantity, unit price, tax rate, and amount of an item |
| `{{total.net}}`, `{{total.tax}}`, `{{total.taxRate}}`, `{{total.gross}}`, `{{total.discount}}` | Number | Net total, taxes, tax rate, gross total, and discount |
| `{{total.currency}}` | Text | Currency of the amounts |
| `{{total.calculation}}` | Content | How the total is calculated |

### Courts and contracts

| Placeholder | Kind | Meaning |
|---|---|---|
| `{{court.name}}`, `{{court.division}}` | Text | Court with its chamber or division |
| `{{case.number}}`, `{{case.title}}`, `{{case.subject}}`, `{{case.value}}` | Text | Docket number, title, subject, and amount in dispute of a case |
| `{{case.claimant}}`, `{{case.defendant}}`, `{{case.claimantCounsel}}`, `{{case.defendantCounsel}}` | Text | Parties of a case and their counsel |
| `{{case.judges}}`, `{{case.witnesses}}`, `{{case.experts}}` | List | Judges, witnesses, and experts |
| `{{case.hearingDate}}` | Date | Date of the hearing |
| `{{case.facts}}`, `{{case.motions}}`, `{{case.evidence}}` | Content | Facts, motions, and evidence of a case |
| `{{case.reasoning}}`, `{{case.ruling}}` | Content | Reasoning and operative part of a decision |
| `{{client.name}}`, `{{client.number}}`, `{{attorney.name}}`, `{{attorney.firm}}` | Text | Client with number, attorney, and law firm |
| `{{contract.number}}`, `{{contract.title}}`, `{{contract.noticePeriod}}`, `{{contract.remuneration}}`, `{{contract.signingPlace}}` | Text | Number, title, period of notice, remuneration, and place of signing of a contract |
| `{{contract.parties}}` | Lines | Parties of a contract, one per line |
| `{{contract.start}}`, `{{contract.end}}`, `{{contract.signingDate}}` | Date | Start, end, and date of signing of a contract |
| `{{contract.subject}}`, `{{contract.clauses}}` | Content | Subject matter and clauses of a contract |

### Medicine

| Placeholder | Kind | Meaning |
|---|---|---|
| `{{patient.name}}`, `{{patient.id}}`, `{{patient.insurer}}`, `{{patient.insuranceNumber}}`, `{{patient.caseNumber}}` | Text | Patient with number, health insurer, insurance number, and case number |
| `{{patient.dateOfBirth}}` | Date | Date of birth of the patient |
| `{{patient.address}}` | Lines | Postal address of the patient |
| `{{medical.department}}`, `{{medical.physician}}`, `{{medical.referringPhysician}}`, `{{medical.followUp}}` | Text | Ward, physician in charge, referring physician, and when the patient comes back |
| `{{medical.admissionDate}}`, `{{medical.dischargeDate}}` | Date | Admission and discharge |
| `{{medical.history}}`, `{{medical.findings}}`, `{{medical.diagnoses}}`, `{{medical.procedures}}` | Content | Medical history, findings, diagnoses, and procedures |
| `{{medical.therapy}}`, `{{medical.medication}}`, `{{medical.labResults}}`, `{{medical.recommendation}}` | Content | Therapy, medication, laboratory results, and recommended further procedure |
| `{{medical.allergies}}` | List | Allergies |

### Security and public administration

| Placeholder | Kind | Meaning |
|---|---|---|
| `{{security.releasability}}`, `{{security.copyNumber}}`, `{{security.originator}}` | Text | Releasability marking, copy number, and issuing office of a classified document |
| `{{authority.name}}`, `{{authority.department}}`, `{{authority.officer}}` | Text | Authority with its department and the officer in charge |
| `{{application.number}}` | Text | Number of an application |
| `{{application.date}}` | Date | Date of an application |
| `{{applicant.name}}` | Text | Name of the applicant |
| `{{applicant.address}}` | Lines | Postal address of the applicant |
| `{{notice.legalBasis}}`, `{{notice.fee}}` | Text | Legal basis and fee of an administrative decision |
| `{{notice.ruling}}`, `{{notice.reasoning}}` | Content | Ruling and reasoning of an administrative decision |

### Business trips

| Placeholder | Kind | Meaning |
|---|---|---|
| `{{trip.destination}}`, `{{trip.purpose}}` | Text | Destination and purpose of a business trip |
| `{{trip.start}}`, `{{trip.end}}` | Date | Start and end of a business trip |
| `{{trip.travelers}}` | List | People who travel |
| `{{trip.costs}}` | Content | Costs of a business trip |

### Universities and teaching

| Placeholder | Kind | Meaning |
|---|---|---|
| `{{university.name}}`, `{{university.faculty}}`, `{{university.institute}}` | Text | University, faculty, and chair or institute |
| `{{student.name}}`, `{{student.id}}`, `{{student.program}}`, `{{student.degree}}`, `{{student.semester}}` | Text | Name, student ID, degree program, degree, and semester of a student |
| `{{course.title}}`, `{{course.number}}`, `{{course.term}}`, `{{course.lecturer}}`, `{{course.credits}}` | Text | Title, number, term, lecturer, and credits of a course |
| `{{thesis.title}}`, `{{thesis.type}}`, `{{thesis.supervisor}}` | Text | Title, kind, and supervisor of a thesis |
| `{{thesis.examiners}}` | List | Examiners of a thesis |
| `{{thesis.submissionDate}}`, `{{thesis.defenseDate}}` | Date | Submission and defense of a thesis |
| `{{exam.grade}}`, `{{exam.examiner}}` | Text | Grade and examiner of an exam |
| `{{exam.date}}` | Date | Date of an exam |
