This page shows how you prepare AI Studio for the work of your colleagues: which assistants they see, which chat templates, profiles, and policies they get, what the start page tells them, which assistant plugins you approve, which Word and PowerPoint templates they use, how the Slide Assistant uses your corporate design, and which prompt guide the Prompt Optimizer follows.

## Assistants

### Hiding assistants

Hide the built-in assistants your organization doesn't need:

```lua
CONFIG["SETTINGS"]["DataApp.HiddenAssistants"] = { "BIAS_DAY_ASSISTANT", "JOB_POSTING_ASSISTANT" }
```

The values are `GRAMMAR_SPELLING_ASSISTANT`, `ICON_FINDER_ASSISTANT`, `REWRITE_ASSISTANT`, `PROMPT_OPTIMIZER_ASSISTANT`, `TRANSLATION_ASSISTANT`, `AGENDA_ASSISTANT`, `CODING_ASSISTANT`, `TEXT_SUMMARIZER_ASSISTANT`, `SWOT_ANALYSIS_ASSISTANT`, `EMAIL_ASSISTANT`, `LEGAL_CHECK_ASSISTANT`, `SYNONYMS_ASSISTANT`, `MY_TASKS_ASSISTANT`, `JOB_POSTING_ASSISTANT`, `BIAS_DAY_ASSISTANT`, `ERI_ASSISTANT`, `DOCUMENT_ANALYSIS_ASSISTANT`, `SLIDE_BUILDER_ASSISTANT`, `LOG_VIEWER_ASSISTANT`, `VISUAL_BRIEFING_ASSISTANT`, `BATCH_PROCESSING_ASSISTANT`, `BEYOND_FACTS_LAB_ASSISTANT` (requires AI Studio v26.12.1 or newer), `MODEL_COMPARISON_ASSISTANT` (requires AI Studio v26.12.1 or newer), and `I18N_ASSISTANT`. The list is always locked, and a configuration with a higher priority replaces it as a whole.

### Disabling categories of assistants

**Requires AI Studio v26.12.1 or newer.** `DataApp.HiddenAssistants` covers only the built-in assistants. To keep whole categories off the devices of your colleagues, for example, entertainment plugins from the internet, disable the categories:

```lua
CONFIG["SETTINGS"]["DataApp.DisabledAssistantCategories"] = { "ENTERTAINMENT", "GAMING" }
CONFIG["SETTINGS"]["DataApp.DisabledCustomAssistantCategories"] = { "Fun & Games" }
```

- An assistant of a disabled category disappears everywhere: from the "Assistants" page, from the "Send to ..." menu, and from links and direct chat launchers that would open it. On the "Plugins" page, its switch stays off and locked. The Assistant Builder no longer offers the category and rejects drafts that name it.
- `DataApp.DisabledAssistantCategories` takes the keys of the categories: `COMMON`, `BUSINESS`, `EDUCATION`, `SOFTWARE_DEVELOPMENT`, `AI_STUDIO_DEVELOPMENT`, `INDUSTRY`, `UTILITY`, `GAMING`, `ENTERTAINMENT`, `SOCIAL`, `SHOPPING`, `TRAVEL`, `HEALTH`, `FITNESS`, `FOOD`, `PARTY`, `SPORTS`, `NEWS`, `WEATHER`, `MUSIC`, `POLITICAL`, `SCIENCE`, `TECHNOLOGY`, `ART`, `FICTION`, `WRITING`, `CONTENT_CREATION`, and `CUSTOM`. `COMMON` is the category "General"; it disables `CORE` as well, since both share that heading. `CUSTOM` disables every category a plugin names itself.
- `DataApp.DisabledCustomAssistantCategories` takes the names of single custom categories, compared without regard to case.
- An assistant plugin with several categories stays available while one of them is not disabled.
- Assistant plugins your organization deployed itself are never disabled by their categories: those below `.config` or `.config-tests`, and those marked with `DEPLOYED_USING_CONFIG_SERVER = true` whose code you approved in `DataAssistantPluginAudit.EnterpriseApprovedPlugins`; see [Security audits and approvals](https://github.com/MindWorkAI/AI-Studio/wiki/Assistants-and-Templates#security-audits-and-approvals). The marker alone doesn't count, since any plugin from the internet can set it.
- Both lists are always locked, and a configuration with a higher priority replaces them as a whole. Older versions of AI Studio ignore them, so every device needs v26.12.1 or newer.

The built-in assistants have one category each, the one they appear under on the "Assistants" page:

| Category | Built-in assistants |
|---|---|
| `COMMON` ("General") | `TEXT_SUMMARIZER_ASSISTANT`, `TRANSLATION_ASSISTANT`, `GRAMMAR_SPELLING_ASSISTANT`, `REWRITE_ASSISTANT`, `PROMPT_OPTIMIZER_ASSISTANT`, `SYNONYMS_ASSISTANT`, `MODEL_COMPARISON_ASSISTANT`, and the "Assistant Builder" |
| `BUSINESS` ("Business") | `EMAIL_ASSISTANT`, `SWOT_ANALYSIS_ASSISTANT`, `DOCUMENT_ANALYSIS_ASSISTANT`, `BATCH_PROCESSING_ASSISTANT`, `MY_TASKS_ASSISTANT`, `AGENDA_ASSISTANT`, `JOB_POSTING_ASSISTANT`, `LEGAL_CHECK_ASSISTANT`, `ICON_FINDER_ASSISTANT`, `SLIDE_BUILDER_ASSISTANT`, `VISUAL_BRIEFING_ASSISTANT` |
| `EDUCATION` ("Learning & Reflecting") | `BIAS_DAY_ASSISTANT`, `BEYOND_FACTS_LAB_ASSISTANT` |
| `SOFTWARE_DEVELOPMENT` ("Software Development") | `CODING_ASSISTANT`, `ERI_ASSISTANT` |
| `AI_STUDIO_DEVELOPMENT` ("AI Studio Development") | `I18N_ASSISTANT`, `LOG_VIEWER_ASSISTANT` |

So disabling `COMMON` also removes the "Assistant Builder". To remove single built-in assistants instead, use `DataApp.HiddenAssistants`.

### Collapsed and hidden categories

**Requires AI Studio v26.12.1 or newer.** Users can collapse and hide categories on the "Assistants" page; that choice stays theirs. You can preset, though, whether AI Studio keeps offering the assistants of such categories elsewhere, for example, in the "Send to ..." menu:

```lua
CONFIG["SETTINGS"]["DataAssistantsPage.CollapsedCategoryAssistants"] = "KEEP_OFFERING"
CONFIG["SETTINGS"]["DataAssistantsPage.HiddenCategoryAssistants"] = "TREAT_AS_ABSENT"
```

| Setting | Values | Default |
|---|---|---|
| `DataAssistantsPage.CollapsedCategoryAssistants` | `KEEP_OFFERING` or `TREAT_AS_ABSENT` | `KEEP_OFFERING` |
| `DataAssistantsPage.HiddenCategoryAssistants` | `KEEP_OFFERING` or `TREAT_AS_ABSENT` | `TREAT_AS_ABSENT` |

Both are locked unless you add `.AllowUserOverride = true`, for example, `CONFIG["SETTINGS"]["DataAssistantsPage.HiddenCategoryAssistants.AllowUserOverride"] = true`.

### Inputs of assistants which users leave

**Requires AI Studio v26.12.1 or newer.** When users switch to the chat or to another assistant and come back, assistants still show their inputs, their options, and their last result, until users reset the assistant, send a new text to it with "Send to ...", or quit AI Studio. AI Studio keeps them in memory only and never writes them to disk. You can preset whether assistants do so:

```lua
CONFIG["SETTINGS"]["DataAssistantsPage.InputsWhenLeaving"] = "DISCARD_INPUTS"
```

| Setting | Values | Default |
|---|---|---|
| `DataAssistantsPage.InputsWhenLeaving` | `KEEP_INPUTS` or `DISCARD_INPUTS` | `KEEP_INPUTS` |

With `DISCARD_INPUTS`, assistants behave as before v26.12.1: an assistant starts anew whenever users open it. An assistant which still works when users leave it keeps working and shows its result when they come back, either way. The setting is locked unless you add `CONFIG["SETTINGS"]["DataAssistantsPage.InputsWhenLeaving.AllowUserOverride"] = true`.

### Preview features

Some assistants and functions are previews. `DataApp.PreviewVisibility` sets the level of previews users may choose from, and `DataApp.EnabledPreviewFeatures` switches previews on. The second one adds up across your configurations:

```lua
CONFIG["SETTINGS"]["DataApp.EnabledPreviewFeatures"] = { "PRE_RAG_2024", "PRE_VISUAL_BRIEFING_ASSISTANT_2026" }
```

| Value | Preview |
|---|---|
| `PRE_RAG_2024` | Data sources and Semantic Search (beta), including the ERI Server Assistant |
| `PRE_META_ASSISTANT_V1` | The Assistant Builder (beta) |
| `PRE_VISUAL_BRIEFING_ASSISTANT_2026` | The Visual Briefing Assistant (beta) |
| `PRE_MAILBOXES_2026` | Mailboxes as data sources (prototype); needs `PRE_RAG_2024` as well |
| `PRE_MATHEMATICS_2026` | The tool collection `mathematics` (prototype), see [Tools and Web Access](https://github.com/MindWorkAI/AI-Studio/wiki/Tools-and-Web-Access). **Requires AI Studio v26.11.1 or newer.** |
| `PRE_BEYOND_FACTS_LAB_2026` | The BeyondFacts Lab (prototype), see [The BeyondFacts Lab](https://github.com/MindWorkAI/AI-Studio/wiki/Assistants-and-Templates#the-beyondfacts-lab). **Requires AI Studio v26.12.1 or newer.** |

### Minimum confidence of assistants

Every assistant has settings of its own, behind the gear on its tile, including a minimum confidence for its provider. Users set most of them. You can manage the minimum for these:

| Assistant | Setting | Applies |
|---|---|---|
| Batch Processing | `DataBatchProcessing.MinimumProviderConfidence` | Only while `DataBatchProcessing.PreselectOptions` is `true`; lock that as well |
| Assistant Builder | `DataAssistantBuilder.MinimumProviderConfidence` | Only while `DataAssistantBuilder.PreselectOptions` is `true`; lock that as well |
| Prompt Optimizer | `DataPromptOptimizer.MinimumProviderConfidence` | Only while `DataPromptOptimizer.PreselectOptions` is `true`; lock that as well. **Requires AI Studio v26.11.1 or newer.** |
| Model Comparison | `DataModelComparison.MinimumProviderConfidence` | Only while `DataModelComparison.PreselectOptions` is `true`; lock that as well. It applies to both compared models and to the judge. **Requires AI Studio v26.12.1 or newer.** |
| Visual Briefing | `DataVisualBriefing.MinimumProviderConfidence` | Always |
| Document Analysis | `MinimumProviderConfidence` in each policy, see below | Always for that policy |
| BeyondFacts Lab | `DataBeyondFactsLab.MinimumProviderConfidence` | Always, but never below `MEDIUM`, see below. **Requires AI Studio v26.12.1 or newer.** |

For every other assistant, use the global minimum, see [[Confidence and Data Security|Confidence-and-Data-Security]]. The example plugin lists further preselections of these assistants, such as their default provider or the output language.

The [[Model Comparison|Assistant-Model-Comparison]] assistant preselects two models: `DataModelComparison.PreselectedProvider`, which every new preset and comparison series starts with as its first model, and `DataModelComparison.PreselectedJudgeProvider` for the judge. Each takes the ID of a provider from `CONFIG["LLM_PROVIDERS"]`, an empty text for the provider preselected for the whole app, or `00000000-0000-0000-0000-000000000000` for no model, which is the default. A preselected judge also switches the judge on. Both apply only while `DataModelComparison.PreselectOptions` is `true`. **Requires AI Studio v26.12.1 or newer.**

### The pause of the Batch Processing Assistant

Before the next file starts, the [[Batch Processing|Assistant-Batch-Processing]] assistant waits for a random number of whole seconds between a lower and an upper bound, both included. The pause spares your AI servers while many colleagues process their folders.

| Setting | Values | Default |
|---|---|---|
| `DataBatchProcessing.MinimumDelaySeconds` | 6 to 300 seconds | 6 |
| `DataBatchProcessing.MaximumDelaySeconds` | 6 to 300 seconds. **Requires AI Studio v26.12.1 or newer;** older versions ignore it | 10 |

```lua
CONFIG["SETTINGS"]["DataBatchProcessing.MinimumDelaySeconds"] = 12
CONFIG["SETTINGS"]["DataBatchProcessing.MaximumDelaySeconds"] = 30
```

You may set one bound or both. A bound you lock wins, and AI Studio adjusts the other one to it; should you lock the upper bound below the lower one, the lower bound wins, and AI Studio notes this in its log. A value outside 6 to 300 seconds locks nothing and ends up as a warning in the log. A locked bound applies to every run, whether or not `DataBatchProcessing.PreselectOptions` is `true`, and users see it with a lock.

With `.AllowUserOverride`, a bound is only a default, which users may change and which applies only while `DataBatchProcessing.PreselectOptions` is `true`. **Requires AI Studio v26.12.1 or newer;** older versions treat a lower bound with `.AllowUserOverride` as locked.

### The BeyondFacts Lab

**Requires AI Studio v26.12.1 or newer.** The BeyondFacts Lab guides researchers step by step through the preparation of a challenging appearance, such as a panel discussion or an interview; see [[BeyondFacts Lab|Assistant-BeyondFacts-Lab]]. It is a prototype: users see it only when they may choose prototypes and switch on `PRE_BEYOND_FACTS_LAB_2026`. Its preparations usually hold unpublished research, so the lab never accepts a provider below the confidence `MEDIUM`. You can manage these settings:

| Setting | Values | Default |
|---|---|---|
| `DataBeyondFactsLab.MinimumProviderConfidence` | A confidence level; a value below `MEDIUM` has no effect, and `HIGH` leaves only self-hosted models in the built-in confidence schemes | `MEDIUM` |
| `DataBeyondFactsLab.PreselectedProvider` | The ID of a provider from `CONFIG["LLM_PROVIDERS"]`, which new preparations and the conversation "Is the lab right for my task?" start with | none |
| `DataBeyondFactsLab.AllowPromptOverrides` | `true` or `false`: whether files in the test folder of the lab replace its prompts, see [Testing changed prompts](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-BeyondFacts-Lab#testing-changed-prompts); it serves the further development of the lab, and preparing an appearance doesn't need it. Set it to `false` to keep users with the prompts which come with AI Studio | `false` |
| `DataBeyondFactsLab.OrganizationRules` | Guidelines of your organization for public appearances, in Markdown, with at most 2,000 characters; the lab ignores longer text, see below | none |

**Guidelines for public appearances.** `DataBeyondFactsLab.OrganizationRules` gives your researchers guidelines for public appearances, such as to contact the press office before every public event. The lab shows them word for word in a panel of their own, ends the material "Open points and next steps" with them, and hands them to the conversations of the steps as information, along with the first message. They inform; they don't instruct the model: the lab never puts them into the system prompt, and where they contradict the rules of the lab, the rules of the lab apply, and the conversation points out the contradiction. Neither the conversation "Is the lab right for my task?" nor the research on the web gets them, and sharing a session with the research team leaves them out. The options of the lab offer no field for them, so only a configuration plugin sets them. A change reaches the lab right away; the conversations know it from their next message on. Without guidelines, the prompts of the lab don't mention them at all, so that smaller models get no instructions they don't need.

```lua
CONFIG["SETTINGS"]["DataBeyondFactsLab.OrganizationRules"] = [[
- Before every public event, contact the press office: press@example.org
- Speak on behalf of the institute only after consulting your head of department.
]]
```

The steps of a preparation also need a model with a context window of at least 32,000 tokens, because the guide of the lab alone takes about 20,000. The lab refuses a smaller model there, and accepts one whose context window AI Studio doesn't know; describe the window of your own models as in [Describing your own models](https://github.com/MindWorkAI/AI-Studio/wiki/Providers-and-API-Keys#describing-your-own-models). The conversation "Is the lab right for my task?", in which users find out whether the lab fits their task, leaves out the guide and runs with any model. The conversations of the lab use no data sources, and they never search the web themselves: the conversations of the steps only read web pages whose addresses stand in them, and research agents of their own search the web, see [[Tools and Web Access|Tools-and-Web-Access]].

## Chat templates

A chat template starts a chat with a system prompt, optionally a predefined message, an example conversation, attached files, tools, data sources, a provider, a profile, and a workspace. The example plugin shows every field of `CONFIG["CHAT_TEMPLATES"]`. Easiest is to build the template in AI Studio and export it, see [[Testing and Exporting Configurations|Testing-and-Exporting-Configurations]].

### Tools and data sources

Leaving a field out and leaving it empty mean different things:

| The template says | A chat started with it |
|---|---|
| No `ToolIds` | Starts with the tools the user chose as their chat default |
| `ToolIds` present but empty | Starts without any tool |
| No `DataSourceOptions` | Starts with the data source options of the user's chat default |
| `DataSourceOptions` present | Starts with exactly these, including how the sources are searched |

`RetrievalMode` in `DataSourceOptions` decides how the chat searches its data sources:

- `SEMANTIC_SEARCH` (the default for templates): the AI searches the data sources itself, through the tool `semantic_search`, whenever a question calls for it. This needs a model that can use tools, and the tool must not be switched off.
- `EVERY_MESSAGE`: AI Studio searches the data sources with every message, before the AI answers.

The data source IDs in an exported template stay as they are, because they point to the data sources of your organization. Check them against `CONFIG["DATA_SOURCES"]`: an ID that resolves to nothing is ignored.

### Provider, profile, and workspace

| The template says | A chat started with it |
|---|---|
| `ProviderId` | Starts with that provider, if it exists and meets the confidence required for chats |
| `ProfileId` | Starts with that profile, if it exists. `00000000-0000-0000-0000-000000000000` means no profile. Ignored when `AllowProfileUsage` is `false`. |
| `WorkspaceName` | Goes into that workspace, which AI Studio creates when needed, instead of becoming a disappearing chat |

These are preselections, not locks: users can change the provider and the profile, and move the chat. Use IDs of providers and profiles from your configurations, which are the same on every device. A template exported from the app carries the IDs of the exporting computer, and the export starts with a comment saying so: replace them.

## Profiles

A profile tells the AI who the user is and what they want. Roll out profiles in `CONFIG["PROFILES"]` with `Id`, `Name`, `NeedToKnow`, and `Actions`. `DataApp.PreselectedProfile` and `DataChat.PreselectedProfile` preselect one. An empty text, `""`, locks `DataApp.PreselectedProfile` to no profile. **Requires AI Studio v26.11.1 or newer.** Older versions ignore the empty text and leave the choice to the user.

## Document analysis policies

The Document Analysis Assistant analyzes documents by policies. Roll out policies in `CONFIG["DOCUMENT_ANALYSIS_POLICIES"]`:

```lua
CONFIG["DOCUMENT_ANALYSIS_POLICIES"][#CONFIG["DOCUMENT_ANALYSIS_POLICIES"]+1] = {
    ["Id"] = "7b8c9d0e-1f2a-4b3c-8d4e-5f6a7b8c9d0e",
    ["PolicyName"] = "Compliance summary",
    ["PolicyDescription"] = "Summarizes obligations and deadlines in contracts.",
    ["AnalysisRules"] = [===[
        Focus on obligations, deadlines, and required actions.
        Flag ambiguous or missing information.
    ]===],
    ["OutputRules"] = [===[
        Write a Markdown report with the headings Obligations, Deadlines, and Open Questions.
    ]===],
    ["MinimumProviderConfidence"] = "MEDIUM",
    ["AllowedToolIds"] = {},
    ["HidePolicyDefinition"] = false,
}
```

- `MinimumProviderConfidence` keeps providers below that level away from this policy.
- `AllowedToolIds` is a limit, not a preselection: tools that aren't listed can't be used with this policy. An empty or missing list means no tools.
- `PreselectedProvider` and `PreselectedProfile` preselect a provider or a profile of your configuration.
- `HidePolicyDefinition = true` shows users only the document selection, not the rules. This keeps the assistant simple, but it doesn't keep the rules a secret.
- A chat which continues an analysis gets the whole policy as its system prompt, also with `HidePolicyDefinition = true`, and users can read it there. **Requires AI Studio v26.11.1 or newer.**

The Batch Processing Assistant can use these policies as well.

## The start page

| What | How |
|---|---|
| Your own introductions | `CONFIG["INTRODUCTIONS"]`: panels with `Id`, `Title`, `Version`, `Index`, and `Markdown` |
| Notices users must accept | `CONFIG["MANDATORY_INFOS"]`: `Id`, `Title`, `Version`, `Markdown`, `AcceptButtonText`, and `RejectButtonText`. AI Studio asks again when the version, the title, or the text change. |
| A prompt for the user's API key | `CONFIG["USER_API_KEY_PROMPT"]`, see [Providers and API Keys](https://github.com/MindWorkAI/AI-Studio/wiki/Providers-and-API-Keys) |
| The built-in panels | `DataApp.ShowQuickStartGuide`, `DataApp.ShowIntroduction`, `DataApp.ShowLastChangelog`, `DataApp.ShowVision` |
| The page AI Studio opens with | `DataApp.StartPage`: `HOME`, `CHAT`, `ASSISTANTS`, `INFORMATION`, `PLUGINS`, `SUPPORTERS`, or `SETTINGS` |

## Assistant plugins

Assistant plugins are assistants written in Lua, by your organization or by others. You can roll them out in your configuration archive, see [[Configuration Server|Configuration-Server]], or with your device management into the regular plugin folder, marked with `DEPLOYED_USING_CONFIG_SERVER = true`.

### Security audits and approvals

Before an assistant plugin can be enabled, AI Studio has an LLM check it for risks, a security audit. Instead, your organization can approve a plugin. An approval refers to the content of the plugin through a hash, not to its ID: when any Lua file of the plugin changes, the approval no longer applies.

```lua
CONFIG["SETTINGS"]["DataAssistantPluginAudit.EnterpriseApprovedPlugins"] = {
    {
        ["PluginHash"] = "0123456789ABCDEF0123456789ABCDEF0123456789ABCDEF0123456789ABCDEF",
        ["DisplayName"] = "Translation assistant of Example Organization",
        ["Comment"] = "Approved for internal rollout",
        ["ApprovedBy"] = "AI governance board",
        ["ApprovedAtUtc"] = "2026-10-01T09:30:00Z",
    }
}
```

- **Getting the hash:** the security card of the plugin in AI Studio shows its "Current hash". With the source code of AI Studio, the command `dotnet run --project app/Build -- assistant-plugin-hash "<plugin folder>" --lua-snippet` prints it together with a ready Lua fragment.
- **Only your configurations may approve.** AI Studio honors approvals only from configurations below `.config`, which your server deployed, or `.config-tests`, which you staged for a test. It ignores approvals in other configuration plugins, because an approval switches off a safety check in your name.
- **Approvals add up.** A department configuration can approve further plugins without repeating the approvals of the base configuration.

### Enabling a plugin for your colleagues

An approval says that a plugin is safe; whether it is enabled is a second decision. Two optional fields of an approval make it for your colleagues:

| `Activate` | `AllowUserOverride` | Result |
|---|---|---|
| Not set | Any | Approved. Everybody enables the assistant themselves. |
| `true` | `true` | AI Studio enables the assistant once. Users may switch it off again, and their decision lasts. |
| `true` | Not set | AI Studio enables the assistant and keeps it enabled. The switch on the "Plugins" page is locked. |

AI Studio enables only plugins that your organization actually rolled out: below `.config` or `.config-tests`, or marked with `DEPLOYED_USING_CONFIG_SERVER`. A copy of the same plugin that a user placed themselves stays approved, but isn't enabled for them. When several configurations approve the same plugin, one asking for the activation is enough, and users may switch it off only if every configuration that asks for it allows that.

### Settings for audits and plugins

| Setting | Effect |
|---|---|
| `DataAssistantPluginAudit.RequireAuditBeforeActivation` | Whether a plugin needs an audit or an approval before it can be enabled |
| `DataAssistantPluginAudit.PreselectedProvider` | The provider that runs the audits. Up to v26.11.1, it was called `DataAssistantPluginAudit.PreselectedAgentProvider`, see [Names before v26.12.1](https://github.com/MindWorkAI/AI-Studio/wiki/Confidence-and-Data-Security#names-before-v26121). |
| `DataAssistantPluginAudit.MinimumProviderConfidence` | The confidence every provider that runs an audit must reach, see [AI tasks](https://github.com/MindWorkAI/AI-Studio/wiki/Confidence-and-Data-Security#ai-tasks). **Requires AI Studio v26.12.1 or newer.** |
| `DataAssistantPluginAudit.MinimumLevel` | The audit result a plugin must reach |
| `DataAssistantPluginAudit.BlockActivationBelowMinimum` | Whether a plugin below that level can't be enabled at all |
| `DataAssistantPluginAudit.AutomaticallyAuditAssistants` | Whether AI Studio audits plugins on its own |
| `DataApp.AllowUserToImportPlugins` | Whether users may import plugin archives |
| `DataApp.AllowUserToSharePlugins` | Whether users may share their plugins as archives |

## Document templates

**Requires AI Studio v26.12.1 or newer.** Document templates are the Word and PowerPoint templates of your organization, from which users choose for the documents they create, see [[Document Templates|Document-Templates]]:

- Word documents and templates (`.docx`, `.dotx`) appear in the export menus of chat answers and of the BeyondFacts Lab, and in the Batch Processing Assistant for its Word result files. The document keeps the styles, the page layout, the headers and footers, and the logos of the template. Two AI tasks fill its fields, such as the date and the subject of a letter, and put the answer where the template expects it, see [Filling document templates](https://github.com/MindWorkAI/AI-Studio/wiki/Confidence-and-Data-Security#filling-document-templates); without them, the answer goes into the placeholder of the content of a prepared template, or else replaces the sample text of the template.
- PowerPoint presentations and templates (`.pptx`, `.potx`) appear in the Slide Assistant, see [The Slide Assistant in your corporate design](https://github.com/MindWorkAI/AI-Studio/wiki/Assistants-and-Templates#the-slide-assistant-in-your-corporate-design).
- Placeholders of AI Studio, such as `{{content}}` or `{{meeting.date}}`, tell the AI exactly what goes where in both kinds of templates. A Word template whose placeholders tell where the answer goes needs no analysis, so no text of it reaches a model. Have the authors of your templates prepare them so, see [[Template Placeholders|Template-Placeholders]].

```lua
CONFIG["DOCUMENT_TEMPLATES"] = {}

CONFIG["DOCUMENT_TEMPLATES"][#CONFIG["DOCUMENT_TEMPLATES"]+1] = {
    ["Id"] = "2c9d4e6f-8a1b-4c3d-9e5f-6a7b8c9d0e1f",
    ["Name"] = "Report",
    ["FilePath"] = "templates/Report.dotx",
}
```

- Users find your templates in the settings, under "Configure Document Templates", with a building icon. They can use and view them, but can't change or delete them.
- Ship the file with your plugin: put it next to your `plugin.lua`, or in a folder below it, and name it relative to the plugin. The path must stay inside the plugin folder, with no `..` and no link pointing out of it. A missing file or a rejected path ends up as a warning in the log, and AI Studio leaves the template out.
- An absolute path, for example, on a network share, works as well, as long as every device can read it, in a Flatpak from inside its sandbox. AI Studio doesn't check such a file when it reads your configuration; users who can't reach it see a warning in the settings.
- A path is absolute only on the systems that read it so. macOS and Linux read `S:\Templates\Letter.dotx` as a path inside your plugin, and Windows reads `/Volumes/Templates/Letter.dotx` as one outside of it; either way, AI Studio leaves the template out. When your devices run different systems, ship the template with your plugin, or give each system a configuration of its own.
- The text of a template, without its pictures and videos, has to fit into the memory of the device. With 16 GB of memory, that is about 136 MB, far more than usual templates take.

The answer takes the styles that Word knows by their built-in names, such as `heading 1`, `List Paragraph`, `Quote`, or `Hyperlink`, and its tables take the style your template sets for new tables. A style your template lacks gets a plain definition, so define these styles in your template.

Two settings preselect one of the document templates of your configuration by its `Id`. An `Id` that names no document template of the right kind counts as no template, and an empty one sets no template.

| Setting | Effect |
|---|---|
| `DataSlideBuilder.PreselectedDocumentTemplate` | The PowerPoint template of the Slide Assistant, see [Template](https://github.com/MindWorkAI/AI-Studio/wiki/Assistants-and-Templates#template) |
| `DataBatchProcessing.ResultDocumentTemplate` | The Word template of the result files of the Batch Processing Assistant, when they are Word files. With it, AI Studio writes them without Pandoc. It applies while `DataBatchProcessing.PreselectOptions` is `true`. |

Both are always a default which users can change, in the settings as well as in the assistant, as they do with profiles and chat templates. You can't lock them, and AI Studio ignores an `AllowUserOverride` of theirs, noting this in the log.

```lua
CONFIG["SETTINGS"]["DataBatchProcessing.ResultFileFormat"] = "MICROSOFT_WORD"
CONFIG["SETTINGS"]["DataBatchProcessing.ResultDocumentTemplate"] = "2c9d4e6f-8a1b-4c3d-9e5f-6a7b8c9d0e1f"
```

Users can also import document templates that colleagues exported, see [[Testing and Exporting Configurations|Testing-and-Exporting-Configurations]]. `DataApp.AllowUserToImportDocumentTemplate = false` locks that.

## The Slide Assistant in your corporate design

The Slide Assistant plans slides for the layouts of a PowerPoint template (`.pptx` or `.potx`) and creates PowerPoint files in its design. OpenDocument templates can't serve as a template yet.

### Template

Add the template to the document templates of your configuration, and preselect it by its `Id`, see [Document templates](https://github.com/MindWorkAI/AI-Studio/wiki/Assistants-and-Templates#document-templates):

```lua
CONFIG["DOCUMENT_TEMPLATES"][#CONFIG["DOCUMENT_TEMPLATES"]+1] = {
    ["Id"] = "7b3e1d9a-4c2f-4e8b-a6d5-1f0c9e8b7a62",
    ["Name"] = "Corporate design",
    ["FilePath"] = "Corporate.potx",
}

CONFIG["SETTINGS"]["DataSlideBuilder.PreselectedDocumentTemplate"] = "7b3e1d9a-4c2f-4e8b-a6d5-1f0c9e8b7a62"
CONFIG["SETTINGS"]["DataSlideBuilder.PreselectOptions"] = true
```

- **Requires AI Studio v26.12.1 or newer;** for older versions, see [Template path before v26.12.1](https://github.com/MindWorkAI/AI-Studio/wiki/Assistants-and-Templates#template-path-before-v26121).
- Users choose the template from their PowerPoint document templates, where yours shows a building icon.
- Your template is always a default: users may choose another one, and you can't lock it, see [Document templates](https://github.com/MindWorkAI/AI-Studio/wiki/Assistants-and-Templates#document-templates).
- The template is one of the preselections of the Slide Assistant, so it applies only while preselections are on. Lock `DataSlideBuilder.PreselectOptions` to `true` so that nobody works without it.
- A missing template isn't fatal. When your template can't be read at the moment, or is too large for the memory of the device, the assistant says so, and users choose another template, or none to plan an outline only. An `Id` which names no PowerPoint template of your configuration counts as no template.
- Every device downloads the whole configuration archive, template included, at every start and with every change of your configuration.

Further preselections, each with `AllowUserOverride`:

| Setting | Effect |
|---|---|
| `DataSlideBuilder.PreselectedFooterText` | The footer text of the slides |
| `DataSlideBuilder.PreselectedMaxBulletPointsPerSlide` | At most 1 to 7 bullet points per slide, or `0` to let the LLM decide by the room of each layout |
| `DataSlideBuilder.PreselectedKeepEmptyPicturePlaceholders` | `true` keeps picture placeholders that have no picture, for users who insert their own pictures |
| `DataSlideBuilder.PreselectedLayouts` | Which layout of your template to use for which kind of slide, such as `TITLE`, `CHAPTER`, or `CONTENT`, each by the layout's name in the slide master. The example plugin lists all kinds of slides. |
| `DataSlideBuilder.PreselectedTemplateSlideUses` | What to do with the slides of your template, by their number: `OMIT` (the default), `KEEP`, or `EDIT` |

#### Template path before v26.12.1

Up to v26.11.1, the Slide Assistant took the path of the file in `DataSlideBuilder.TemplatePath`, relative to your plugin or absolute, and asked users for a file. AI Studio v26.12.1 and newer still read that setting at least until May 2027, as a default which users can change, like the new one, and the log names the new setting:

- They take the document template of your configuration with the same file, or add one named after the file.
- **While your devices run different versions, set both settings.** v26.11.1 knows only the path. v26.12.1 and newer take the `Id` when a configuration sets both.
- **Once every device runs v26.12.1 or newer,** remove the path.

```lua
-- v26.11.1 reads the first two lines, v26.12.1 and newer the last one:
CONFIG["SETTINGS"]["DataSlideBuilder.TemplatePath"] = "Corporate.potx"
CONFIG["SETTINGS"]["DataSlideBuilder.TemplatePath.AllowUserOverride"] = true
CONFIG["SETTINGS"]["DataSlideBuilder.PreselectedDocumentTemplate"] = "7b3e1d9a-4c2f-4e8b-a6d5-1f0c9e8b7a62"
```

### Picture library

The Slide Assistant can choose pictures and icons from a folder. The LLM reads only the file names, so clear names such as `rocket-launch.jpg` help. Only PNG and JPEG files count. A file whose name, or the name of one of its folders, starts with `icon` counts as an icon. From a folder with more than 5,000 pictures, the LLM gets a random 5,000 each time.

```lua
CONFIG["SETTINGS"]["DataSlideBuilder.PreselectedPictureLibraryPath"] = "Pictures"
CONFIG["SETTINGS"]["DataSlideBuilder.PreselectedPictureLibraryPath.AllowUserOverride"] = true
```

The same rules apply as for the template. For a large library, a network share is the better place, because every device downloads your whole archive.

## The Prompt Optimizer with your prompt guide

The Prompt Optimizer improves prompts along a guideline. Instead of its default guide, it can follow the prompt guide of your organization, for example, a Markdown, PDF, or Word document. **Requires AI Studio v26.11.1 or newer.**

Put the guide next to your `plugin.lua`, or in a folder below it, and name it relative to the plugin:

```lua
CONFIG["SETTINGS"]["DataPromptOptimizer.PreselectedCustomPromptGuidePath"] = "Prompting-Guide.md"
CONFIG["SETTINGS"]["DataPromptOptimizer.PreselectOptions"] = true
```

- Without `AllowUserOverride`, the guide is locked: users can neither switch it off nor load another one in the assistant, which then shows "Use the prompt recommendations from the prompt guide of your organization." With `DataPromptOptimizer.PreselectedCustomPromptGuidePath.AllowUserOverride` set to `true`, your guide is preselected, and users may choose another one.
- The guide is one of the preselections of the Prompt Optimizer, so it applies only while preselections are on. Lock `DataPromptOptimizer.PreselectOptions` to `true` so that nobody works without it.
- A locked empty path makes everybody use the default guide.
- The path must stay inside the plugin folder. An absolute path, for example, on a network share, works as well, as long as every device can read it.
- The assistant reads the current content of the guide whenever somebody opens it or clicks "Reset". When a locked guide can't be read, the assistant doesn't optimize and shows "The prompt guide of your organization could not be loaded."

The example plugin lists the further preselections of the Prompt Optimizer, such as the language of the optimized prompt and the provider, each with `AllowUserOverride`.

## Where to go next

- [[Tools and Web Access|Tools-and-Web-Access]]
- [[Enterprise IT|Enterprise-IT]]
