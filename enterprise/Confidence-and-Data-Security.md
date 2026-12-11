AI Studio decides with four independent controls which provider may see which data, and what a chat may still do once it has seen internal content:

| Control | Question it answers | Applies to |
|---|---|---|
| **Confidence** | How much do you trust a provider? | Every kind of provider, per provider type |
| **Data security** | May this provider see the content of a confidential data source? | Single provider entries |
| **Outbound data restriction** | Where may a chat still send data after the AI found internal content? | Tools in a chat |
| **Prohibition** | May AI Studio contact this provider at all? | Provider types, see [Providers and API Keys](https://github.com/MindWorkAI/AI-Studio/wiki/Providers-and-API-Keys) |

Keep them apart when you plan: each one has its own settings, and one doesn't replace another.

## Confidence

### Levels

Each provider has a confidence level. From lowest to highest: "Untrusted", "Unknown", "Very Low", "Low", "Moderate", "Medium", "High".

The level belongs to the **type** of a provider, not to a single entry: all providers of the type `OPEN_AI` share one level, and so do all self-hosted providers, whichever server software they use. AI gateways such as LiteLLM and Requesty are types of their own, not self-hosted providers.

### Schemes

A confidence scheme assigns the levels. Choose one with `DataConfidence.ConfidenceScheme`:

| Scheme | Self-hosted | Other providers |
|---|---|---|
| `TRUST_ALL` (default) | High | Medium |
| `TRUST_USA_EUROPE` | High | Medium for providers based in the USA or Europe, Low for the others |
| `TRUST_USA` | High | Medium for providers based in the USA, Low for the others |
| `TRUST_EUROPE` | High | Medium for providers based in Europe, Low for the others |
| `TRUST_ASIA` | High | Medium for providers based in Asia, Low for the others |
| `LOCAL_TRUST_ONLY` | High | Very Low for every other type, AI gateways included |
| `CUSTOM` | Your table | Your table |

The settings page of AI Studio shows which level each provider gets under each scheme.

With `CUSTOM`, you set the level of each provider type in `DataConfidence.CustomConfidenceScheme`. A type you leave out gets "Unknown". The example plugin lists all provider keys:

```lua
CONFIG["SETTINGS"]["DataConfidence.ConfidenceScheme"] = "CUSTOM"
CONFIG["SETTINGS"]["DataConfidence.CustomConfidenceScheme"] = {
    ["SELF_HOSTED"] = "HIGH",
    ["LITE_LLM"] = "HIGH",
    ["<PROVIDER_KEY>"] = "<LEVEL>",
    -- … one line for every other provider type you want to allow
}
```

`DataConfidence.ShowProviderConfidence` decides whether users see the levels in the app.

### Minimum confidence

A minimum keeps providers below a level away from a task. AI Studio then offers only providers that meet it.

- **For the whole app:** `DataConfidence.EnforceGlobalMinimumConfidence = true` with `DataConfidence.GlobalMinimumConfidence`, one of `VERY_LOW`, `LOW`, `MODERATE`, `MEDIUM`, or `HIGH`. It applies everywhere, in the chat as well as in every assistant.
- **For single places, a higher one:**
  - Assistants have a minimum in their settings. You can manage it centrally for the Batch Processing Assistant, the Visual Briefing Assistant, the Assistant Builder, the Prompt Optimizer, and for each document analysis policy, and since AI Studio v26.12.1 also for the Model Comparison assistant and the BeyondFacts Lab, see [[Assistants and Templates|Assistants-and-Templates]]. For the other assistants, only users set it.
  - Tools have a minimum each, see [[Tools and Web Access|Tools-and-Web-Access]].
  - AI tasks, which AI Studio hands to a model on its own, have a minimum each, see [AI tasks](https://github.com/MindWorkAI/AI-Studio/wiki/Confidence-and-Data-Security#ai-tasks).
  - Each local data source and each mailbox has a required level, which users set. You can't set it centrally.
- **The highest minimum wins** wherever several apply.
- **A chat remembers.** Once content that requires a certain level reached a chat, for example, passages from a local data source, the chat keeps requiring that level.

```lua
CONFIG["SETTINGS"]["DataConfidence.EnforceGlobalMinimumConfidence"] = true
CONFIG["SETTINGS"]["DataConfidence.GlobalMinimumConfidence"] = "MEDIUM"
```

### AI tasks

**Requires AI Studio v26.12.1 or newer.** AI Studio hands some tasks to a model on its own, the AI tasks, whose settings panels start with "AI Task:": it cleans web pages which an assistant reads, and in classic RAG, which searches the data sources with every message, it selects the data sources and validates the passages it found. It also audits assistant plugins, see [Security audits and approvals](https://github.com/MindWorkAI/AI-Studio/wiki/Assistants-and-Templates#security-audits-and-approvals), summarizes a chat which grows too long, see [Chat compression](https://github.com/MindWorkAI/AI-Studio/wiki/Confidence-and-Data-Security#chat-compression), and analyzes and fills a Word template when users export into it, see [Filling document templates](https://github.com/MindWorkAI/AI-Studio/wiki/Confidence-and-Data-Security#filling-document-templates). Each task has a provider and a minimum confidence of its own:

| Task | Provider and minimum | Applies |
|---|---|---|
| Text content cleaner | `DataTextContentCleaner.PreselectedProvider`, `DataTextContentCleaner.MinimumProviderConfidence` | Only while `DataTextContentCleaner.PreselectOptions` is `true`; lock that as well |
| Data source selection | `DataDataSourceSelection.PreselectedProvider`, `DataDataSourceSelection.MinimumProviderConfidence` | Only while `DataDataSourceSelection.PreselectOptions` is `true`; lock that as well |
| Retrieval context validation | `DataRetrievalContextValidation.PreselectedProvider`, `DataRetrievalContextValidation.MinimumProviderConfidence` | Only while `DataRetrievalContextValidation.PreselectOptions` is `true`; lock that as well |
| Security audit of assistant plugins | `DataAssistantPluginAudit.PreselectedProvider`, `DataAssistantPluginAudit.MinimumProviderConfidence` | Always |
| Chat compression | `DataChatCompression.PreselectedProvider`, `DataChatCompression.MinimumProviderConfidence` | Always; the minimum only to the provider of the task |
| Analysis of document templates | `DataDocumentStructureAnalysis.PreselectedProvider`, `DataDocumentStructureAnalysis.MinimumProviderConfidence` | Always |
| Filling of document templates | `DataDocumentTemplateFilling.PreselectedProvider`, `DataDocumentTemplateFilling.MinimumProviderConfidence` | Always |

- **Without a provider of its own,** a task uses another one: the text content cleaner the provider of the assistant, the data source selection, the retrieval context validation, and chat compression the provider of the chat, both tasks of document templates the provider selected in the chat or assistant of the content to export, and the security audit the provider preselected for the whole app. When that one doesn't qualify, the text content cleaner, both tasks of classic RAG, and both tasks of document templates use the provider preselected for the whole app, and the security audit the provider which the user chooses for the audit.
- **The minimum applies to every provider a task uses,** also to the one it falls back on, together with the global minimum. A provider which may not see the data sources of a chat never selects or validates them. Chat compression is the exception: the provider of the chat saw the whole chat already, so the minimum of chat compression never keeps it from writing the summary.
- Name the provider with its ID from `CONFIG["LLM_PROVIDERS"]`. Before v26.12.1, the tasks had no minimum of their own, and your organization couldn't manage the text content cleaner.

```lua
CONFIG["SETTINGS"]["DataTextContentCleaner.PreselectOptions"] = true
CONFIG["SETTINGS"]["DataTextContentCleaner.MinimumProviderConfidence"] = "MEDIUM"
CONFIG["SETTINGS"]["DataAssistantPluginAudit.MinimumProviderConfidence"] = "HIGH"
```

#### Chat compression

**Requires AI Studio v26.12.1 or newer.** When a chat grows too long for the context window of its model, AI Studio offers to compress it: a model summarizes the earlier messages, and the conversation continues with the summary, see [Compressing a chat](https://github.com/MindWorkAI/AI-Studio/wiki/Using-the-Chat#compressing-a-chat). A model with a large context window summarizes long chats in fewer steps, which makes a dedicated provider worthwhile when your colleagues chat with small local models. The provider must be allowed in the chat, with its confidence and the data security of its data sources, and reach the minimum, and its model needs a context window of at least 8,192 tokens, as far as AI Studio knows the window; otherwise, the provider of the chat writes the summary, and the dialog tells the user why. The chat always continues with its own provider.

| Setting | Values | Default |
|---|---|---|
| `DataChatCompression.PreselectedProvider` | The ID of a provider from `CONFIG["LLM_PROVIDERS"]`; empty for the provider of the chat | Empty |
| `DataChatCompression.MinimumProviderConfidence` | A confidence level, which applies only to this provider | `NONE` |
| `DataChatCompression.ContextWindowFullBehavior` | `ASK`, `COMPRESS_INTO_NEW_CHAT`, `COMPRESS_AND_REPLACE`, or `SEND_WITHOUT_ASKING`: what AI Studio does before sending a message which fills the context window | `ASK` |
| `DataChatCompression.ContextWindowThresholdPercent` | 50 to 95: the share of the context window from which AI Studio steps in | 95 |
| `DataChatCompression.MaxSummaryTokens` | 1,024 to 32,768: the most tokens a summary takes, and never more than a quarter of the context window | 8,192 |
| `DataChatCompression.PreselectedFocus` | What the summary should pay particular attention to, filled into the dialog of compressing | Empty |

```lua
CONFIG["SETTINGS"]["DataChatCompression.PreselectedProvider"] = "4f6b3a8e-2d4c-4b1a-9e5f-7a8b9c0d1e2f"
CONFIG["SETTINGS"]["DataChatCompression.MinimumProviderConfidence"] = "HIGH"
CONFIG["SETTINGS"]["DataChatCompression.ContextWindowFullBehavior"] = "COMPRESS_INTO_NEW_CHAT"
CONFIG["SETTINGS"]["DataChatCompression.ContextWindowFullBehavior.AllowUserOverride"] = true
```

Each setting is locked unless you add `.AllowUserOverride`; then it is only a default, which users may change. A number outside its range locks nothing and ends up as a warning in the log. Assistants cannot compress their request, so with either way of compressing, they ask the user; with `SEND_WITHOUT_ASKING`, they send without asking. The BeyondFacts Lab and chats without workspaces always replace the earlier messages, since they cannot continue in a new chat.

#### Filling document templates

**Requires AI Studio v26.12.1 or newer.** When users export content into a Word template, such as an answer of the chat or the result of an assistant, two AI tasks fill it, see [Filling a Word template](https://github.com/MindWorkAI/AI-Studio/wiki/Document-Templates#filling-a-word-template):

- **The analysis** runs once per template file, unless placeholders prepare the template, see below. It gets an outline of the template, such as its fields, their labels, and the beginnings of its paragraphs, but no content of the users, and finds out what the fields and parts mean. AI Studio keeps the result in the data folder until the file changes, until no export used it for 90 days, or until an update of AI Studio reads templates in a new way; a backup leaves it out. Deleting a template deletes its result as well. A template with more than 400 paragraphs and tables gets no analysis: the content takes the place of its sample text.
- **Prepared templates** need no analysis: when placeholders of AI Studio, such as `{{content}}` or the fields of a table row, tell where the content goes, no text of the template reaches a model, only the names of its placeholders and what they mean. A template whose placeholders take only details, such as `{{date}}`, goes through the analysis for the rest. See [[Template Placeholders|Template-Placeholders]].
- **The filling** runs with each export. It gets the content to export and the result of the analysis, and tells AI Studio which values go into which fields and where the content goes. It may write parts of the content anew where they don't fit the template as they are, unless `AdaptContent` forbids it. It keeps to the restrictions of the chat or assistant the content comes from, such as the confidence its data sources require: a provider which may not see the content never fills a template. After the export, AI Studio names the parts of the content which the AI left out, so that users notice when something is missing.
- **Three minimum confidences** apply to the provider of the filling, for every source of content alike: `DataDocumentTemplateFilling.MinimumProviderConfidence`; `DataDocumentStructureAnalysis.MinimumProviderConfidence` whenever the template went through the analysis, since the filling then gets text of the template, such as labels and sample rows; and the minimum confidence of the chat or assistant the content comes from.
- **Without a usable result,** for example, when no provider qualifies or a small model answers with broken JSON, the export writes the content into the placeholder of the content of a prepared template, or else in place of the sample text of the template, and tells the user why.

| Setting | Values | Default |
|---|---|---|
| `DataDocumentTemplateFilling.IsEnabled` | `true` fills Word templates; `false` only replaces the sample text of the template with the content | `true` |
| `DataDocumentTemplateFilling.UnfilledFields` | `CLEAR`, `KEEP_SAMPLE`, or `HIGHLIGHT_SAMPLE`: whether a field which the AI didn't fill becomes empty, keeps its sample text, or keeps it marked in yellow | `HIGHLIGHT_SAMPLE` |
| `DataDocumentTemplateFilling.AdaptContent` | `true` lets the AI bring parts of the content into the form of the template, such as split a table into the fields of the template, without changing what they say; `false` takes the content over word for word | `true` |
| `DataDocumentStructureAnalysis.PreselectedProvider`, `DataDocumentTemplateFilling.PreselectedProvider` | The ID of a provider from `CONFIG["LLM_PROVIDERS"]`; empty for the provider selected in the chat or assistant of the content | Empty |
| `DataDocumentStructureAnalysis.MinimumProviderConfidence`, `DataDocumentTemplateFilling.MinimumProviderConfidence` | A confidence level, which applies to every provider of the task | `NONE` |

```lua
CONFIG["SETTINGS"]["DataDocumentStructureAnalysis.MinimumProviderConfidence"] = "MEDIUM"
CONFIG["SETTINGS"]["DataDocumentTemplateFilling.MinimumProviderConfidence"] = "MEDIUM"
CONFIG["SETTINGS"]["DataDocumentTemplateFilling.UnfilledFields"] = "HIGHLIGHT_SAMPLE"
CONFIG["SETTINGS"]["DataDocumentTemplateFilling.UnfilledFields.AllowUserOverride"] = true
```

Each setting is locked unless you add `.AllowUserOverride`; then it is only a default, which users may change. Templates may be confidential themselves, so set a minimum for the analysis as well when your templates mustn't reach every provider; it applies to the filling of an analyzed template, too.

#### Names before v26.12.1

Up to v26.11.1, seven of these settings had "Agent" in their names. AI Studio v26.12.1 and newer still read the former names, with their `.AllowUserOverride` companions, at least until May 2027, and the log names the new name of each.

| Name up to v26.11.1 | Name from v26.12.1 |
|---|---|
| `DataAgentDataSourceSelection.PreselectAgentOptions` | `DataDataSourceSelection.PreselectOptions` |
| `DataAgentDataSourceSelection.PreselectedAgentProvider` | `DataDataSourceSelection.PreselectedProvider` |
| `DataAgentRetrievalContextValidation.EnableRetrievalContextValidation` | `DataRetrievalContextValidation.EnableRetrievalContextValidation` |
| `DataAgentRetrievalContextValidation.PreselectAgentOptions` | `DataRetrievalContextValidation.PreselectOptions` |
| `DataAgentRetrievalContextValidation.PreselectedAgentProvider` | `DataRetrievalContextValidation.PreselectedProvider` |
| `DataAgentRetrievalContextValidation.NumParallelValidations` | `DataRetrievalContextValidation.NumParallelValidations` |
| `DataAssistantPluginAudit.PreselectedAgentProvider` | `DataAssistantPluginAudit.PreselectedProvider` |

- **While your devices run different versions, set both names.** v26.11.1 knows only the former name. v26.12.1 and newer take the new name when a configuration sets both.
- **Once every device runs v26.12.1 or newer,** remove the former names.

```lua
-- v26.11.1 reads the first line, v26.12.1 and newer the second:
CONFIG["SETTINGS"]["DataAssistantPluginAudit.PreselectedAgentProvider"] = "4f6b3a8e-2d4c-4b1a-9e5f-7a8b9c0d1e2f"
CONFIG["SETTINGS"]["DataAssistantPluginAudit.PreselectedProvider"] = "4f6b3a8e-2d4c-4b1a-9e5f-7a8b9c0d1e2f"
```

## Data security of data sources

Confidence is a level; data security is a yes or no. It answers one question: may this provider see the content of a data source that must stay inside your organization?

- An **external data source** on an ERI server has a security policy: `ALLOW_ANY` or `SELF_HOSTED`. The ERI server can also demand `SELF_HOSTED` itself.
- With `SELF_HOSTED`, only **trusted providers** see its content: every self-hosted provider, and every provider entry that your configuration lists in `DataSourceSecuritySettings.TrustedProviderIds`, by its `Id`:

  ```lua
  CONFIG["SETTINGS"]["DataSourceSecuritySettings.TrustedProviderIds"] = {
      "4f6b3a8e-2d4c-4b1a-9e5f-7a8b9c0d1e2f",
  }
  ```

- Once such content reached a chat, the chat stays limited to trusted providers.
- A provider needs both: it must be trusted, and it must meet the confidence that applies.

**Trusting a provider doesn't raise its confidence.** That's on purpose: the list says "this cloud service counts as internal for our data", the confidence says "this is how much we trust its models in general". When you want a contracted cloud service to handle everything your own servers handle, you need both: list its entries in `TrustedProviderIds`, and give its type the level of your own servers in a `CUSTOM` scheme.

## Where a chat may send data

Content from your data sources may contain instructions meant for the AI, for example, in a document from outside. Every data source therefore decides where a chat may still send data once the AI found something in it:

| Level | What the chat may still do |
|---|---|
| `ONLY_CONFIGURED_SERVICES` | Use only services configured in AI Studio, such as your data sources, your Confluence, or the allowed private hosts of the tool Read Web Page. No other web pages, no web search. |
| `ONLY_LINKS_FROM_CHAT` | Also read web pages whose addresses stand in the chat, written by the user or returned by a tool. No web search, and no addresses the AI chooses itself. New data sources start here. |
| `UNRESTRICTED` | Use every tool the user selected. |

- `DataSourceSecuritySettings.MinimumOutboundDataRestriction` sets the least strict level any data source may have. A data source set to a less strict level gets yours whenever its passages reach a chat, and its dialog no longer offers the less strict levels.
- An external data source with the security policy `SELF_HOSTED` always gets `ONLY_CONFIGURED_SERVICES`.
- Only data sources whose passages actually reached the AI count. A search that found nothing leaves the chat as it was.
- A chat keeps the level it got. The levels restrict tools, not providers.

```lua
CONFIG["SETTINGS"]["DataSourceSecuritySettings.MinimumOutboundDataRestriction"] = "ONLY_LINKS_FROM_CHAT"
```

Internal web pages that the tool Read Web Page fetches have a level of their own, see [[Tools and Web Access|Tools-and-Web-Access]].

## Rolling out data sources on ERI servers

Data sources are a preview feature. Enable it for your users with `PRE_RAG_2024` in `DataApp.EnabledPreviewFeatures`. You can roll out data sources on ERI servers, the external retrieval interface of AI Studio. Local files and folders exist on one device only and can't be rolled out.

```lua
CONFIG["DATA_SOURCES"] = {}

CONFIG["DATA_SOURCES"][#CONFIG["DATA_SOURCES"]+1] = {
    ["Id"] = "6a1d2c3b-4e5f-4a6b-8c7d-9e0f1a2b3c4d",
    ["Name"] = "Project archive",
    ["Type"] = "ERI_V1",
    ["Hostname"] = "https://eri.intra.example.org",
    ["Port"] = 443,
    ["AuthMethod"] = "TOKEN",
    ["Token"] = "ENC:v2:<the encrypted token from your export>",
    ["SecurityPolicy"] = "SELF_HOSTED",
    ["OutboundDataRestriction"] = "ONLY_CONFIGURED_SERVICES",
    ["SelectedRetrievalId"] = "<retrieval process ID from the ERI server>",
    ["MaxMatches"] = 10,
}
```

- `SecurityPolicy` is required: `ALLOW_ANY` or `SELF_HOSTED`.
- `AuthMethod` is `NONE`, `TOKEN`, or `USERNAME_PASSWORD`. With `USERNAME_PASSWORD`, `UsernamePasswordMode` decides whether everybody uses a shared username (`SHARED_USERNAME_AND_PASSWORD`) or their own operating system username with a shared password (`OS_USERNAME_SHARED_PASSWORD`).
- Encrypt tokens and passwords as described on [[Providers and API Keys|Providers-and-API-Keys]].
- The username, the token, and the password travel to the ERI server in HTTP headers, which carry ASCII only. Spaces inside a username or password are fine; AI Studio removes spaces and line breaks around them. A data source whose username, token, or password contains any other character, such as an umlaut or an invisible character, is left out, and the log names the kind of character, but not the value. Requires AI Studio v26.12.1 or newer.
- `DataApp.AllowUserToImportERIDataSource` decides whether users may import ERI data sources that others exported.

## Attached files that change later

A chat reads a file attached to a message once, when the message is sent first, and keeps its text. Later messages send the AI that same text, even when the file changed or is gone. Users can switch this in the chat options; you can set it with `DataChat.ReadChangedAttachmentsAgain`: with `true`, AI Studio reads a changed file again for the next message.

## Mailboxes (prototype)

Mailboxes are a prototype: enable `PRE_MAILBOXES_2026` together with `PRE_RAG_2024` in `DataApp.EnabledPreviewFeatures`. Users add a mailbox as a data source, with their own username and password for an IMAP server. AI Studio synchronizes it every 16 minutes and keeps a local index, which the tool collection `mailboxes` searches and reads. What users see is described on [[Mailboxes]].

| Setting | Effect |
|---|---|
| `DataApp.AllowUserToAddMailbox` | `false` keeps users from adding mailboxes. Mailboxes they added before stay. |
| `DataMailboxes.MinimumOutboundDataRestriction` | The least strict outbound level a mailbox may have. New mailboxes start with `ONLY_CONFIGURED_SERVICES`, because mails come from strangers. |
| `DataMailboxes.AllowOnlyOrganizationMailServers` | `true` allows mailboxes only on the mail servers your configurations offer. Users then choose one of them, and can't change its host, port, or encryption. A mailbox on another server stops synchronizing at once, and the AI no longer reads it; its index stays. |
| `CONFIG["MAILBOX_PROVIDERS"]` | Your mail servers, offered in the mailbox dialog ahead of the well-known providers: `Id` (a GUID), `Name`, and `Host`, and optionally `TransportSecurity` (`SSL_ON_CONNECT`, the default, or `STARTTLS`), `Port` (by default 993 or 143, matching the encryption), `UsernameHint`, and `HelpUrl`. Requires AI Studio v26.12.1 or newer: optionally `PasswordEncoding`, the name of the encoding your mail server expects for usernames and passwords with characters beyond ASCII, such as `windows-1252`, `windows-1254`, or `shift_jis`; any encoding .NET knows which keeps ASCII as it is, so neither UTF-16, UTF-32, UTF-7, nor the EBCDIC code pages. Every mailbox on that server signs in with it, also one added before, and users can't change it. Without the field, users choose the encoding themselves, `utf-8` by default. AI Studio leaves out an entry with an invalid field as a whole. |
| `DataTools.DisabledToolIds` with `mailboxes` | Keeps the AI from reading any mailbox. |

Every mailbox also requires a confidence level of its own, which both the chat provider and the embedding provider must meet.

## Where to go next

- [[Providers and API Keys|Providers-and-API-Keys]]
- [[Enterprise IT|Enterprise-IT]]
