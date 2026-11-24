Deutsch: [[Werkzeuge im Chat|Werkzeuge-im-Chat]]

AI models can use **tools** on their own: when you ask something a model can't answer from what it knows, it searches the web or reads a page, and answers with the sources it used. You decide which tools a model may use, and you can watch what it does.

## The tools

| Tool | What it does |
|---|---|
| "Web Search" | Searches the web with one of your search services and reads the best matching pages. Needs setting up first. |
| "Read Web Page" | Loads a web page and reads its content. |
| "Search Confluence" | Finds pages in your organization's Confluence wiki. Needs setting up first. |
| "Semantic Search" | Lets the AI search the data sources of your chat itself. It works on its own whenever a chat has data sources; see [Data Sources](https://github.com/MindWorkAI/AI-Studio/wiki/Data-Sources). |
| "Mathematics" | A prototype: lets the AI calculate exactly and work with formulas, right on your computer; see [Mathematics](https://github.com/MindWorkAI/AI-Studio/wiki/Tools-in-the-Chat#mathematics-prototype). |
| "Mailboxes" | A prototype: lets the AI search, read, and count the mails in your mailboxes; see [Mailboxes](https://github.com/MindWorkAI/AI-Studio/wiki/Mailboxes). |

An answer may call tools up to 15 times.

## Which models can use tools

Not every model can use tools. In the provider selection, an icon "Tool calling possible" marks the models that can. For other models, the tool selection explains why it's not available.

If you're sure that a model can use tools although AI Studio doesn't know it, switch it on in the settings of the provider: "Show Expert Settings" → "Override Model Capabilities" → "Tool calling". See [[Providers and Models|Providers-and-Models]].

## Choosing tools in the chat

1. In the chat, click "Select tools" in the toolbar.
2. Choose the tools the AI may use in this chat.

The chat keeps your choice. While an answer is being written, you can't change the tools; your choice applies again from the next message.

To start every new chat with certain tools, open "Chat Options" with the gear icon and choose them under "Default tools for chat". A chat template can bring tools of its own, too.

While the AI uses a tool, a box shows "Using tool:" and its name. After the answer, a wrench button lists each tool call with its arguments and its result; see [[Using the Chat|Using-the-Chat]].

**Requires AI Studio v26.11.2 or newer.** In later messages, the AI knows which tools it called for its earlier answers, with which arguments, and which web pages it used as sources. It doesn't keep what the tools returned, though: when it needs that content again, it calls the tool again. A web page which a tool found and an answer used, for example a result of "Web Search", stays readable for "Read Web Page" in the same chat, also after you restart AI Studio and while "Free Address Choice" is off.

## Mathematics (prototype)

**Requires AI Studio v26.11.1 or newer.** Language models often guess digits, and they state results they never checked. With "Mathematics", the AI computes instead. Mathematics is a prototype, so switch it on first:

1. Open "Settings" → "App Options".
2. Under "Preview feature visibility", choose "Show also prototype features: these are works in progress; expect bugs and missing features".
3. Under "Select preview features", choose "Mathematics: Let the AI calculate exactly and work with formulas, right on your computer".
4. In the chat, choose "Mathematics" under "Select tools".

"Mathematics" holds two tools:

- "Calculate" computes a value exactly where possible, so fractions stay fractions, and otherwise to up to 100 significant digits. It also checks whether both sides of an equation agree.
- "Compute Symbolically" simplifies, expands, and factors formulas, differentiates and integrates them, takes limits, and solves equations.

Everything is computed on your computer, and nothing is sent anywhere, so the tools work with providers of every confidence level. A computation may take up to 10 seconds, and an expression may have up to 2,000 characters.

### What you can rely on

- A decimal carries only the digits the computation vouches for. A numerical integral, for example, has about 14 digits, and the AI is told that it's approximate.
- "Compute Symbolically" checks each result numerically where possible. The AI learns whether the check passed or failed.
- When both sides of an equation agree numerically, that supports the equation but doesn't prove it.
- The AI can still make a mistake when it turns your question into a formula. After the answer, the wrench button shows each expression the tools computed, so you can compare it with what you meant.

### What it can do

"Yes" means the tools do it on their own. "With the AI" means they compute exactly, but the AI has to know the formula, look it up with "Web Search", or write the task out. "Not yet" means that it doesn't work today.

| Task | Possible | How |
|---|---|---|
| Arithmetic with fractions, large integers such as 100!, and complex numbers | Yes | Exactly |
| Roots, powers, logarithms, trigonometric functions, factorials, and binomial coefficients | Yes | Up to 100 digits |
| Greatest common divisor, least common multiple, and sums such as 1 + 2 + … + n | Yes | Exactly; a sum only when it has a closed form, such as a sum of powers |
| Definite integrals, also over infinite intervals | Yes | Numerically, with about 14 digits |
| Checking an equation, for example, ∫₀^∞ x³/(eˣ−1) dx = π⁴/15 | Yes | Numerically; exactly when both sides are fractions |
| Simplifying, expanding, and factoring polynomials | Yes | With a numerical check |
| Derivatives, also of higher order | Yes | With a numerical check |
| Antiderivatives, integrals in closed form, and limits | Yes, when the tool finds a closed form | With a numerical check where possible |
| One equation in one unknown: polynomials up to degree four, many trigonometric equations, and inequalities | Yes | Exactly, including complex solutions |
| Interest, compound interest, and loan payments | With the AI | The AI knows the formula or looks it up; the tool computes exactly |
| The interest rate of a single payment, or of up to four payment dates | With the AI | Solved exactly |
| Mean, standard deviation, and normal or binomial probabilities of a few values | With the AI | The AI writes out the formula |
| Sums without a closed form, for example, 1 + 1/2 + … + 1/100 | With the AI | The AI writes out the terms |
| Formulas of physics, chemistry, and engineering | With the AI | The AI supplies the constants and converts the units; the tools know no units |
| Maxima and minima of a function | With the AI | Derivative, then solve; the AI may have to factor first |
| Vectors and matrices, for example, determinants, inverses, or linear systems | Not yet | |
| Systems of several equations | Not yet | |
| Equations without a closed form, for example, eˣ = 3x, polynomials of degree five and higher, or the yield of a longer series of payments | Not yet | The AI can only narrow down a solution by trying values |
| Infinite series, multiple integrals, differential equations, and series expansions | Not yet | |
| Larger data sets, regression, curve fitting, and simulations | Not yet | |
| Units, dates, and times | Not yet | |
| Plots | Not yet | |

## Setting up tools

Open "Settings" → "Tool Settings". The table lists every tool with its "Status": a green check means it's ready, a warning icon means it still needs settings. The gear icon in the "Settings" column opens the settings of a tool.

### Web Search

Web Search needs at least one search service and a "Default Language":

- "SearXNG": a free search engine that you or your organization run. Enter its address under "SearXNG URL". The instance must offer its results in the JSON format. Public SearXNG instances usually don't, and they block automated requests, so they don't work with AI Studio.
- "Staan": a European search index. You need an API key; the first requests are free.
- "Tavily": a search service with 1,000 free requests per month. You need an API key.

AI Studio keeps the API keys of the search services in the credential store of your operating system. With several services, "Use Of Several Search Services" decides whether AI Studio asks them one after another, all at once, or only the "Preferred Search Service".

"Default Language" is required, because many search services return nothing without a language. Choose "Any language" if you don't want to restrict the results. Further settings limit the number of results, the waiting times, and how much text AI Studio reads from the pages. A "Default Safe Search Policy" filters explicit results; search services that can't filter them aren't used while a policy is set.

### Read Web Page

Read Web Page works without setting up. Its settings cover special cases:

- "Free Address Choice": off by default. The AI then reads only addresses that stand in the chat, such as in your messages, attached documents, or the results of other tools. Switch it on to let the AI choose addresses itself.
- "Allowed Private Hosts": for security reasons, AI Studio doesn't read pages on private or VPN addresses, such as your intranet. List the hosts it may read anyway, for example, `intranet.example.org, *.example.org`. Such pages need a provider with the confidence level "High".

### Search Confluence

Enter the HTTPS address of your wiki under "Confluence Base URL". It works with Confluence Data Center; Confluence Cloud isn't supported yet. For a wiki on a private address, AI Studio signs in with your operating system account, and you should also add its host to the "Allowed Private Hosts" of Read Web Page, which opens the pages found.

Search Confluence always needs a provider with the confidence level "High".

## Switching tools off and minimum confidence

- "Enabled": switch off tools you never need. They then appear in no tool selection, and the AI can't use them.
- "Minimum provider confidence": a tool runs only with providers at this level or higher. See [[Provider Confidence|Provider-Confidence]].

Your organization may switch tools off or set their minimum. A lock then shows why.

## Where a chat may send data

Once a chat contains internal content, such as an internal web page, a page of your Confluence wiki, a passage from your data sources, or a mail, a web search could carry this content to third parties, for example, inside a search query. AI Studio therefore restricts what such a chat may still do. There are three levels:

- "Only services configured in AI Studio": the chat reads no other web pages and doesn't search the web.
- "Configured services and addresses from the chat": the chat may also read web pages whose addresses stand in the chat. It doesn't search the web. This is the default.
- "No restriction": the chat may use every tool you chose.

You set the level for internal pages in the settings of Read Web Page, under "Where a chat may send data after reading internal pages", and for each data source and each mailbox in its settings. Mailboxes start with "Only services configured in AI Studio", because mails come from strangers; see [[Mailboxes]]. After several sources, the strictest level counts. When a tool is blocked in a chat for this reason, the tool selection explains why. A new chat without this content can use the tool again.

## Protection against hidden instructions

Web pages may contain hidden instructions meant to make the AI do something you didn't ask for. AI Studio removes such instructions from the results of tools before the AI sees them, and tells you. See [Attachments](https://github.com/MindWorkAI/AI-Studio/wiki/Attachments#protection-against-hidden-instructions).

## Tools in assistants

Most assistants hide the tool selection; the [[Coding|Assistant-Coding]] assistant and the [[Slide Assistant|Slide-Assistant]] show it. In the options of an assistant, "Show tool selection in this assistant?" shows or hides it, and "Default tools for this assistant" chooses the tools it starts with. Some assistants, such as [[Document Analysis|Assistant-Document-Analysis]], take their tools from a policy instead.

## Limits

Each answer has two limits for tools:

- Up to 15 tool calls. Every call counts, even one that failed or was blocked.
- Up to 300,000 characters across the results of all tool calls of the answer, about 75,000 to 100,000 tokens depending on the language.

Once a limit is reached, the AI can't call any more tools. It then answers with the results it already has, and the answer still lists the sources. Your next message starts with the full limits again.

Each tool also limits how much text a single call returns. AI Studio shortens longer results.

| Tool | Text per call | Setting |
|---|---|---|
| "Web Search" | 100,000 characters for all pages of a search together | "Maximum Total Content Characters", up to 200,000 |
| "Read Web Page" | 30,000 characters of the page | "Maximum Content Characters", up to 100,000 |
| "Search Confluence" | 30,000 characters of search results | None |
| "Semantic Search" | 100,000 characters of passages | None |
| "Search Mails" | 100,000 characters of mails | None |
| "Read Mail" | 30,000 characters of a mail or an attachment | None |

With the default settings, three web searches can already use up the 300,000 characters. If that isn't enough for a question, ask about its parts in separate messages. Or lower the settings above: each call then returns less text, so more calls fit.

## Where to go next

- [[Data Sources|Data-Sources]]: let the AI search your own documents.
- [[Voice Input|Voice-Input]]: dictate instead of typing.
