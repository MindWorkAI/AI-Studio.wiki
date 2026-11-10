This section is for people who extend AI Studio or connect it to their own systems. It is still growing. Until it is complete, these documents in our repository describe the topics:

## Connecting your own data: ERI

The External Retrieval Interface (ERI) lets AI Studio search the data of your organization through a server that you run. AI Studio decides by the security policy of the server which AI providers may see its data.

- The [specification of ERI](https://mindworkai.org/swagger-ui.html) as an OpenAPI document. AI Studio implements version 1.
- The [ERI repository](https://github.com/MindWorkAI/ERI) with a reference implementation.
- The [[ERI Server|Assistant-ERI-Server]] assistant in AI Studio generates the code of an ERI server for your data, as a preview feature.
- Rolling out ERI data sources to your colleagues is described on [[Confidence and Data Security|Confidence-and-Data-Security]].

## Writing assistant plugins

Assistant plugins are assistants written in Lua, with their own forms and prompts. The [reference for assistant plugins](https://github.com/MindWorkAI/AI-Studio/blob/main/app/MindWork%20AI%20Studio/Plugins/assistants/README.md) describes every component, with a [template](https://github.com/MindWorkAI/AI-Studio/blob/main/app/MindWork%20AI%20Studio/Plugins/assistants/plugin.lua) and an [example](https://github.com/MindWorkAI/AI-Studio/tree/main/app/MindWork%20AI%20Studio/Plugins/assistants/examples). The Assistant Builder in AI Studio creates such plugins from a description.

A plugin also decides which system prompt a chat gets when a user sends its result to "New Chat": the default prompt of AI Studio, the system prompt of the plugin, or a prompt written for the chat. Without a choice, the chat gets the default prompt of AI Studio. The reference describes the keys `ChatSystemPrompt` and `CustomChatSystemPrompt` in its section [Continuing in a Chat](https://github.com/MindWorkAI/AI-Studio/blob/main/app/MindWork%20AI%20Studio/Plugins/assistants/README.md#continuing-in-a-chat). **Requires AI Studio v26.11.1 or newer.**

Every prop which takes an icon accepts a Lucide icon as `"lucide:"` followed by its name on [lucide.dev](https://lucide.dev/icons/), such as `"lucide:house"`. AI Studio itself uses Lucide icons, so such a plugin looks like the rest of the app. The names of MudBlazor icons, such as `"Icons.Material.Filled.Home"`, keep working. The reference describes both in its section [Icons](https://github.com/MindWorkAI/AI-Studio/blob/main/app/MindWork%20AI%20Studio/Plugins/assistants/README.md#icons). **Requires AI Studio v26.11.2 or newer.**

How organizations approve and roll out plugins is on [[Assistants and Templates|Assistants-and-Templates]].

## Describing models

Organizations that run models of their own describe their abilities in a model plugin. The [example model plugin](https://github.com/MindWorkAI/AI-Studio/blob/main/app/MindWork%20AI%20Studio/Plugins/models/plugin.lua) explains every field, and [[Providers and API Keys|Providers-and-API-Keys]] how to roll one out. How AI Studio itself knows what a model can do is described in [Models.md](https://github.com/MindWorkAI/AI-Studio/blob/main/documentation/Models.md).

## Tools

The tools that AI models use, such as web search, are part of AI Studio. Third parties can't add tools of their own yet. [Tools.md](https://github.com/MindWorkAI/AI-Studio/blob/main/documentation/Tools.md) explains how tools are built inside AI Studio.

## Building AI Studio and contributing

- [Build.md](https://github.com/MindWorkAI/AI-Studio/blob/main/documentation/Build.md) shows how to build AI Studio from source.
- [CONTRIBUTING.md](https://github.com/MindWorkAI/AI-Studio/blob/main/CONTRIBUTING.md) explains how to contribute.
