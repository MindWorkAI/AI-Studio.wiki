AI models in AI Studio can use tools on their own: they search the web, read web pages, search your Confluence wiki, search the data sources of a chat, or calculate. This page shows how you switch tools on and off, how you configure them, which calls users confirm, and how you keep internal content from leaving through them.

## The tools

| ID | Tool | Default minimum confidence |
|---|---|---|
| `web_search` | Web Search | `VERY_LOW` |
| `read_web_page` | Read Web Page | `VERY_LOW` |
| `search_confluence` | Search Confluence, for Confluence Data Center | `HIGH`, always |
| `semantic_search` | Semantic Search in the data sources of a chat | `NONE` |
| `mailboxes` | The tool collection for mailboxes (prototype): search, read, and count mails | `VERY_LOW` |
| `mathematics` | The tool collection for mathematics (prototype): calculate exactly and compute symbolically, on the device only. **Requires AI Studio v26.11.1 or newer.** | `NONE` |

Some tools only make sense together and form a **tool collection**, such as `mailboxes` or `mathematics`. Wherever your configuration names tools, use the ID of the collection for them.

Users select tools per chat and per assistant. `semantic_search` isn't selected: it offers itself whenever a chat has data sources.

## Switching tools on and off

```lua
-- No tools at all:
CONFIG["SETTINGS"]["DataTools.EnableTools"] = false

-- Single tools or collections off:
CONFIG["SETTINGS"]["DataTools.DisabledToolIds"] = { "web_search" }
```

- With `EnableTools = false`, AI Studio hides the tool selection in chats and assistants.
- `DisabledToolIds` is always locked. Users can't switch on a tool you switched off. AI Studio ignores unknown IDs, so you can list a tool before it exists.
- Switching off `semantic_search` makes AI Studio search the data sources of a chat with every message instead.
- Users can switch off further tools themselves in "Tool Settings", for example, the Confluence search when they have no Confluence. That's their choice and not part of your configuration.

## Minimum confidence per tool

```lua
CONFIG["SETTINGS"]["DataTools.MinimumProviderConfidenceByToolId"] = {
    ["web_search"] = "LOW",
    ["read_web_page"] = "LOW",
    ["search_confluence"] = "HIGH",
    ["semantic_search"] = "NONE",
}
```

A provider below the minimum of a tool can't use it. `search_confluence` always requires `HIGH`, whatever you set. `semantic_search` needs no minimum of its own: it offers a provider only the data sources whose level the provider meets. The table is locked as a whole unless you add `DataTools.MinimumProviderConfidenceByToolId.AllowUserOverride = true`.

## Confirming tool calls

**Requires AI Studio v26.12.1 or newer.** Before a call of a tool which requires confirmation runs, AI Studio shows it to the user, who runs it, allows the tool for the rest of the chat, or declines it; see [Confirming tool calls](https://github.com/MindWorkAI/AI-Studio/wiki/Tools-in-the-Chat#confirming-tool-calls). Older versions don't ask at all and ignore the settings below.

```lua
CONFIG["SETTINGS"]["DataTools.ToolApprovalMode"] = "ASK_FOR_EVERY_TOOL"
CONFIG["SETTINGS"]["DataTools.AllowApprovingToolsForWholeChat"] = false
```

| `ToolApprovalMode` | What users confirm |
|---|---|
| `ASK_FOR_TOOLS_REQUIRING_APPROVAL` (default) | Every call of the tools which require confirmation, see [Which tools require confirmation](https://github.com/MindWorkAI/AI-Studio/wiki/Tools-and-Web-Access#which-tools-require-confirmation). |
| `ASK_FOR_EVERY_TOOL` | Every call of every tool. |
| `NEVER_ASK` | No call. The restrictions of [Internal content and outbound data](https://github.com/MindWorkAI/AI-Studio/wiki/Tools-and-Web-Access#internal-content-and-outbound-data) still apply. |

`AllowApprovingToolsForWholeChat`, `true` by default, lets users allow a tool for the rest of a chat. It also lets assistants which work in the background, such as the Batch Processing assistant, the SWOT analysis, the Slide Assistant, and the research of the BeyondFacts Lab, ask once before they start whether their tools may run. With `false`, users confirm every single call, an allowance they gave a chat before stops counting, and these assistants run without the tools which require confirmation; the BeyondFacts Lab then can't research at all.

Both settings are locked unless you add `.AllowUserOverride = true`, for example, `DataTools.ToolApprovalMode.AllowUserOverride = true`. Your value then becomes a default which users can change in "Tool Settings".

If your organization wants every single call confirmed, set `ToolApprovalMode` to `ASK_FOR_EVERY_TOOL` and `AllowApprovingToolsForWholeChat` to `false`, and tell your users that assistants which work in the background then do without tools.

### Which tools require confirmation

Whether a tool needs confirmation depends on where its data goes: a web search is a matter of course for many organizations, while a search of the mailboxes sends queries to a provider in the cloud when your mails live there, but stays on your own servers when you run them yourself. So users and you decide it for each tool or tool collection. Without a decision, these defaults apply:

- `web_search` and `read_web_page` require confirmation, since they send what the AI wrote to third parties. `read_web_page` doesn't ask for an address which stands in the chat, such as one the user wrote or one a search returned; with `ASK_FOR_EVERY_TOOL`, it asks for every address all the same.
- Every other tool doesn't, such as `search_confluence`, `semantic_search`, `mailboxes`, and `mathematics`.

To decide single tools for your users:

```lua
CONFIG["SETTINGS"]["DataTools.ToolApprovalByToolId"] = {
    ["mailboxes"] = "REQUIRED",
    ["web_search"] = "NOT_REQUIRED",
}
```

- The values are `REQUIRED` and `NOT_REQUIRED`. AI Studio refuses a plugin whose table holds any other value, and the log says why.
- You decide only the tools you name. Users decide the others themselves, with the switch "Calls of this tool require your confirmation" in the settings of each tool.
- The tools you name are locked unless you add `DataTools.ToolApprovalByToolId.AllowUserOverride = true`. Your values then become defaults which users can change.
- The table applies only while `ToolApprovalMode` is `ASK_FOR_TOOLS_REQUIRING_APPROVAL`.

## Configuring tools

Tool settings are keys of the form `"<tool ID>.<field name>"`, and their values are always text. Two tables decide how firmly a value applies:

- `DataTools.LockedToolSettings`: users can't change the value.
- `DataTools.DefaultToolSettings`: the value is preset, and a value the user saves wins.

```lua
CONFIG["SETTINGS"]["DataTools.LockedToolSettings"] = {
    ["web_search.searxng.baseUrl"] = "https://searxng.intra.example.org/",
    ["web_search.defaultLanguage"] = "de-DE",
    ["read_web_page.freeAddressChoice"] = "OFF",
    ["read_web_page.allowedPrivateHosts"] = "intra.example.org, *.intra.example.org",
    ["read_web_page.internalPageOutboundDataRestriction"] = "ONLY_LINKS_FROM_CHAT",
    ["search_confluence.baseUrl"] = "https://wiki.intra.example.org/confluence/",
}

CONFIG["SETTINGS"]["DataTools.DefaultToolSettings"] = {
    ["web_search.maxResults"] = "5",
    ["web_search.defaultSafeSearch"] = "MODERATE",
}
```

**API keys of tools**, such as those of Staan or Tavily, can be rolled out only encrypted (see [[Providers and API Keys|Providers-and-API-Keys]]) and only in `LockedToolSettings`. AI Studio refuses a key in plain text and logs a warning. A key the user entered stays untouched and returns when you stop rolling out yours.

The example plugin lists every field. The most important ones:

### Web Search

- **Search services:** SearXNG, Staan, and Tavily. With more than one, `web_search.backendStrategy` decides what happens, and `web_search.primaryBackend` which one AI Studio asks first.
- **SearXNG** needs an instance of your own: AI Studio reads its results as JSON, which public instances usually don't offer. Enable `json` in `search.formats` of the instance's `settings.yml`.
- `web_search.defaultLanguage` is required, for example, `de-DE`, or `all` for no language.

### Read Web Page

- `read_web_page.freeAddressChoice`: with `OFF`, the AI reads only addresses that appear in the chat, written by the user or returned by a tool. With `ON`, it may also choose addresses itself.
- `read_web_page.allowedPrivateHosts`: private or VPN hosts the AI may read, separated by commas, such as `intra.example.org, *.intra.example.org`. Public pages don't need to be listed. AI Studio never reads private addresses that aren't listed here.
- `read_web_page.internalPageOutboundDataRestriction`: where a chat may send data once it read internal content, see below.
- `read_web_page.documentAccess`: **Requires AI Studio v26.12.1 or newer.** From where the AI reads documents such as PDF, Word, PowerPoint, Excel, or OpenDocument files: `OFF` for web pages and text formats only, `ONLY_CONFIGURED_SERVICES` for documents of the Confluence wiki and the allowed private hosts, which is the default, `ONLY_LINKS_FROM_CHAT` for these and documents whose address stands in the chat, or `UNRESTRICTED` for documents from every address. Documents of the wiki and the allowed private hosts are internal: they require a provider with `HIGH` confidence, even on a wiki with a public address, and raise the chat to `HIGH`.
- `read_web_page.maxDocumentMegabytes`: **Requires AI Studio v26.12.1 or newer.** The largest document the AI may download, in megabytes: `50` by default, at most `200`. AI Studio keeps the document in its folder for temporary files only while it reads its text, unless it attaches the document to the chat, see `read_web_page.attachDocuments`. AI Studio downloads a document as long as its data keeps arriving: `read_web_page.timeoutSeconds`, `60` by default, at most `240`, then limits the wait for the server and the longest pause in the data, not the whole download.
- `read_web_page.maxContentCharacters`: how many characters of a page or document the AI gets, at most `100000`. The default is `80000` since AI Studio v26.12.1, and `30000` before. A document which AI Studio attaches to the chat in full isn't cut.
- `read_web_page.attachDocuments`: **Requires AI Studio v26.12.1 or newer.** Whether AI Studio attaches a document the AI read to the user's message in full, as if the user had attached the file: `OFF`, `ONLY_PUBLIC_DOCUMENTS`, which leaves out the internal documents of the Confluence wiki and the allowed private hosts, or `ALL_DOCUMENTS`, the default. AI Studio refuses an unknown value instead of guessing: Read Web Page then counts as not set up, the AI doesn't get it, and "Tool Settings" names the value. AI Studio attaches a document only in a chat, not in an assistant, and only when it knows the context window of the model and the whole text fits into it, up to `DataChatCompression.ContextWindowThresholdPercent`; otherwise, the AI gets the document cut at `maxContentCharacters` for the current answer only. For a model AI Studio doesn't know, such as one you run yourself, state the window through `CONTEXT_WINDOW` in the `CapabilityOverrides` of its provider, see [Describing your own models](https://github.com/MindWorkAI/AI-Studio/wiki/Providers-and-API-Keys#describing-your-own-models). For each document it doesn't attach, the log of AI Studio names the reason as `NotAttachedReason` in the line `Completed web page retrieval`, such as `UNKNOWN_CONTEXT_WINDOW` or `DOES_NOT_FIT`. An attached document doesn't count toward the 300,000 characters of tool results per answer. The chat keeps a copy below its folder in the data directory, which a backup takes along, and a later "Read Web Page" call for the same address uses that copy instead of downloading the document again. With `ONLY_PUBLIC_DOCUMENTS`, no internal document lands in the folders of chats.

`web_search` and `search_confluence` read the documents among their results under `documentAccess` and `maxDocumentMegabytes` as well, and only while `read_web_page` is switched on. A result of `web_search` lies on a public address, so as a rule `web_search` reads it only with `UNRESTRICTED`. AI Studio never opens or runs a downloaded file: it refuses programs, installers, and app packages, whatever their name claims.

### Search Confluence

- Works with Confluence Data Center; Confluence Cloud isn't supported yet.
- `search_confluence.baseUrl` is the HTTPS address of the wiki, with its context path, such as `https://wiki.intra.example.org/confluence/`.
- Selecting Search Confluence also selects Read Web Page, which opens the pages found. If your wiki has a private or VPN address, add its host to `read_web_page.allowedPrivateHosts`.
- For a wiki with a private address, AI Studio signs in with the user's operating system account.
- **Requires AI Studio v26.12.1 or newer:** the search reads its best results right away, wiki pages and attachments alike, so the AI needs no call of `read_web_page` for each of them. `search_confluence.readTopHits` sets how many, `5` by default, `0` to `10`, where `0` switches this off. `search_confluence.maxTotalContentCharacters` is the text of all of them together, `100000` by default, at most `200000`, and `search_confluence.allPagesRetrievalTimeoutSeconds` the time for reading them, `60` by default, at most `120`; both use the names and values of `web_search`. Only results within the wiki are read, with the sign-in of the search, so they need no entry in `read_web_page.allowedPrivateHosts`. Switching `read_web_page` off switches reading the results off as well.

## Internal content and outbound data

A web search, or an address the AI writes itself, could carry internal content to third parties. That's why a chat restricts its tools once it read internal content: a page with a private or VPN address, a page of your Confluence wiki, or a search of that wiki. `read_web_page.internalPageOutboundDataRestriction` sets the level:

| Level | What the chat may still do |
|---|---|
| `ONLY_CONFIGURED_SERVICES` | Read only pages of your wiki and of the allowed private hosts. No web search. |
| `ONLY_LINKS_FROM_CHAT` (default) | Also read pages whose addresses stand in the chat. No web search, and no addresses the AI chooses outside your wiki and the allowed hosts. |
| `UNRESTRICTED` | No restriction beyond those of each tool. |

Lock it to `ONLY_CONFIGURED_SERVICES` when the AI mustn't even choose which of the given links to follow. Data sources and mailboxes restrict a chat in the same way, see [[Confidence and Data Security|Confidence-and-Data-Security]].

The conversations of the BeyondFacts Lab are restricted to at least `ONLY_LINKS_FROM_CHAT` from the start, also when the level is `UNRESTRICTED`, because a preparation may hold unpublished research. The lab searches the web in a research of its own, which receives only the public details about the event, and in the window "Another reality", whose search for a published text receives only a perspective the user enters and, for a public event, its topic. Switching Web Search off, or raising its minimum confidence above that of the provider, switches both off as well; the window then writes fictional scenes instead. See [Research on the web](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-BeyondFacts-Lab#research-on-the-web) and [Another reality](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-BeyondFacts-Lab#another-reality). **Requires AI Studio v26.12.1 or newer.**

## Exporting tool settings

You can set a tool up in "Tool Settings" and export it, see [[Testing and Exporting Configurations|Testing-and-Exporting-Configurations]]. The export asks more than others:

1. Choose the areas to export. For Web Search, SearXNG, Staan, Tavily, and General are separate areas; select General for the language, the strategy, and the preferred service.
2. Choose "Locked settings" or "Editable defaults".
3. Optionally include encrypted API keys. They always go into `LockedToolSettings`.
4. Decide whether to include the minimum confidence of the tool.
5. **Requires AI Studio v26.12.1 or newer:** decide whether to include whether the tool requires confirmation. It goes into `DataTools.ToolApprovalByToolId`, see [Which tools require confirmation](https://github.com/MindWorkAI/AI-Studio/wiki/Tools-and-Web-Access#which-tools-require-confirmation).
6. Paste the fragment after `CONFIG["SETTINGS"] = {}` in your plugin.

The fragments extend the tables instead of replacing them, so you can combine several. A later line like `CONFIG["SETTINGS"]["DataTools.LockedToolSettings"] = { … }` would replace what came before, so put the fragments after it.

## Where to go next

- [[Confidence and Data Security|Confidence-and-Data-Security]]
- [[Enterprise IT|Enterprise-IT]]
