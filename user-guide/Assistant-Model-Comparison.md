Deutsch: [[Assistent Modellvergleich|Assistent-Modellvergleich]]

**Requires AI Studio v26.12.1 or newer.** The "Model Comparison" assistant compares two models blindly: you judge what they write without knowing which model wrote it. Open "Assistants" → "Model Comparison" and choose what you want to find out:

- "Answer Variance": both models answer the same request, once or many times in a row. You learn which model answers better, and how much its answers vary.
- "Everyday Tasks": you work on a task of your own with one model, and then with the other. You learn which model helps you more with your daily work.

"Switch mode" at the top of the assistant leads back to this choice. The choice itself already shows "Results of all comparisons" and the gear of the options at the top.

## Answer Variance

### Presets

In the mode "Answer Variance", you always work in a preset. It keeps the models, the judge with your expectations, your request, the material, and the number of runs, so that you can run the same comparison again later, for example once a new model is available. AI Studio saves your changes by itself. The first time you open this mode, it creates a preset for you.

- The list at the top switches between your presets, and "Add preset" adds another one.
- Under "Preset name", you rename the selected preset. A name has 6 to 60 characters, and no two presets share one.
- "Delete this preset" removes the selected preset.

### Running a comparison

1. Under "Models", choose the "First model" and the "Second model". You can also choose the same model twice to see how much its answers vary. When "Show provider's confidence level?" is on, the shield next to each model opens the "Confidence Card" of its provider.
2. Choose the "Number of runs". Each run sends your request to both models again, so more runs show how consistently they answer.
3. Under "Your request", enter "Your question or task". Under "Material (optional)", add a text which both models work on, such as a document to summarize; "Load material from a file" reads it from a file.
4. Optional: open "Judge (optional)", switch on "Ask a judge?", and choose a "Judge model". A third model then compares both answers of each run. Under "Your expectations, values, and goals", describe what a good answer is to you; see [Your expectations for the judge](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-Model-Comparison#your-expectations-for-the-judge).
5. Click "Compare".

Both models receive your request and the material, and nothing else: no tools, no data sources, no mailboxes, and no web pages. To compare how well two models help you with those, use the mode "Everyday Tasks".

Each run shows both answers side by side as "Answer A" and "Answer B", in random order. Below them, under "Which answer is better?", choose "Answer A is better" below the first column, "Answer B is better" below the second one, or "Both are equally good" between them. "Skip this run" and "Skip remaining votes" continue without your vote; they appear only when the comparison has more than one run. In a narrow window, the answers stand one below the other, each followed by its button.

Once all runs are done, AI Studio shows which model wrote which answer: your votes, the verdicts of the judge, and each run with both answers and their times. The judge never learns which model wrote which answer, and you see its verdicts only at the end, so that they don't sway your votes.

## Everyday Tasks

A benchmark can't tell you which model helps you best with your own work. In the mode "Everyday Tasks", you work on real tasks with both models, with follow-up questions, tools, and data sources, and decide which chat helped you more. A comparison series collects these tasks over days or weeks, until you want to see the result.

### Starting a comparison series

1. Click "New comparison series".
2. Enter the "Name of the series", which no other series may have, and choose two different models as the "First model" and the "Second model". As in the mode "Answer Variance", the shield next to each model opens the "Confidence Card" of its provider.
3. Optional: open "Judge (optional)", switch on "Ask a judge?", and choose a "Judge model". After your own decision, it reads both chats of a task and gives its own verdict. Under "Your expectations, values, and goals", describe what a good answer is to you; see [Your expectations for the judge](https://github.com/MindWorkAI/AI-Studio/wiki/Assistant-Model-Comparison#your-expectations-for-the-judge).
4. Under "Profile, tools, and data sources", choose a profile, the tools, and, if you use data sources, the data sources. Both models work with the same choice, so AI Studio offers only what both of them may use: the model with the lower confidence decides, and the tool selection lists the other tools with the reason.
5. Click "Create series".

When both models can search the data sources themselves, they do so with "Semantic Search", whenever a question calls for it. Otherwise, AI Studio searches the data sources with every message, for both models alike. Either way, neither model gets passages which the other one has to look for itself.

### Starting a series from an existing one

"Start a new series with this setup", next to a series in the list or at the top of an opened series, opens the same dialog with the models, the judge with your expectations, the profile, the tools, and the data sources of that series. Its name gets a number, such as Weekly reports (2), since every series needs a name of its own. Change what you like, for example, replace one model with a new one, and click "Create series". The tasks stay in their series. Parts which are no longer available, such as a deleted profile or a provider which uses another model now, are left out, and the dialog tells you which.

### Renaming a series

"Rename series", next to a series in the list or next to the name of an opened series, gives the series a new name. As for a new series, no other series may have it.

### Working on a task

"How a task works" at the top of a series sums up these steps. It stays open until you decided your first task.

"Setup of this series" shows the profile, the tools, and the data sources of the series, and whether the models search the data sources themselves ("Semantic Search") or AI Studio searches them with every message ("classic RAG"). While you work on a task, this line stays at the top of the page together with the heading of the task, which names the chat you are in, such as "Task 1: chat 2", and "Discard task", also when you scroll through a long chat. Keep it in mind when you decide: if an answer cites sources it doesn't need, classic RAG may have brought them in rather than the model.

1. Open the series and click "Start a task". AI Studio chooses at random which model you work with first.
2. Work on your task as in a chat: ask follow-up questions, attach files, and let the model use its tools. You can attach images only when both models can read them.
3. Click "I'm done with this model". The other model receives your first message with its files right away, and you work on the same task with it.
4. Click "I'm done with this model" again. Both chats appear side by side as "Chat 1" and "Chat 2", in a narrow window one below the other. Choose "Chat 1 helped more" below the first chat, "Chat 2 helped more" below the second one, or "Both helped equally" between them.
5. If the series has a judge, it reads both chats now. When it gave no usable verdict, or you left the series before it was done, "Ask the judge" asks it again.

The chat of a task doesn't show how much of the context window of the model it takes, since that would tell the models apart. Once the conversation fills the window, the input field turns off, and below it, AI Studio says: "This conversation fills the context window of the model. Finish this chat with “I'm done with this model”, and test what is left in a new task." A message which no longer fits together with the conversation isn't sent; shorten it, or remove some of its files.

Then choose "Test another task", or "Show the result". You can also stop and continue another day: "Back to all series" leads to the list of your series, and "Open" brings you back to where you left off. "Discard task" removes a task with both its chats, and it doesn't count toward the result.

When the provider of one of the two models is deleted, or uses another model than when the series began, you can't start another task in that series. Start a new series with its setup instead, and choose the model anew.

### The result

"Show the result" tells you which model answered in which chat, and shows:

- how often each model won, as a chart and as a table, and whether one of them is already clearly better;
- how often the model in the first chat won, and how often the one in the second chat: in the second chat, you know the task better, which may help that model;
- how often the judge chose the same as you;
- "Your effort with each model": how many messages you wrote on average, and how long you worked with it, each as a chart and together in a table. For the time, AI Studio takes the median, so that a chat left open overnight doesn't distort it.

Once you saw the result, you are no longer blind. The result shows the tasks you decide afterward apart, and they count neither for the result of the series nor for the results of all comparisons. Therefore, "Test another task" asks you each time whether to go on in this series anyway. To compare blindly again, start a new series with the setup of this one. "Hide the result" hides the result again.

## Your expectations for the judge

What makes an answer good is up to you, not up to an AI. Without your guidance, a judge decides by what it learned in training: by the values, preferences, and bias of those who trained it, e.g., of a provider in the US or in China. Is a long, detailed answer better than a short one? Should an answer name its sources? Only you can say. Therefore, in both modes, describe to the judge under "Your expectations, values, and goals" what you expect, what matters to you, and what you want to achieve, for example: I prefer short answers which get to the point. The judge applies your description to every run and every task in the same way, before any preference of its own.

When you leave "Describe your expectations, values, and goals to the judge" empty, a warning tells you that the judge then decides by its own standards. To compare anyway, switch on "I confirm that I have read and understood the above"; the switch then says "Yes, an AI may decide for me what is good and right". Without one of the two, neither "Compare" nor "Create series" starts, and AI Studio opens "Judge (optional)" for you.

A preset keeps your description together with the judge. A comparison series fixes it like its models, so that all verdicts of a series follow the same standards, and "Start a new series with this setup" takes it over. Your confirmation lasts only until you close AI Studio, and every new series asks for it again.

## Results of all comparisons

"Results of all comparisons" at the top of the choice of mode and of both modes shows what all your comparisons say about the models. Choose whether to count "All results", or only "Answer Variance" or "Everyday Tasks". A comparison series counts only once you saw its result, and only with the tasks you decided before.

- "Your votes": how often each model won by your votes. Under "Assessment", a model is "Clearly better", "Clearly worse", or "Not yet clear". With few comparisons, chance plays a large part, so a model counts as clearly better only when the "Likely range" of its "Share of wins" lies entirely above one half.
- "Pairs": how two models fared against each other, by your votes and by the verdicts of the judges, as a chart and as a table.
- "Judges": how often each judge chose the same as you, and how the judges rank the models.
- "Speed": how long each model took until the first token and until the complete answer. Only the mode "Answer Variance" measures this.

At the bottom of the dialog, you delete what you chose to count. AI Studio asks you first:

- "All results": "Delete all results and comparison series" deletes the stored results of the mode "Answer Variance" and all your comparison series with their chats, also those whose result you haven't seen yet. This way, you start over.
- "Answer Variance": "Delete the results of “Answer Variance”" deletes only the stored results of this mode.
- "Everyday Tasks": "Delete all comparison series" deletes all your comparison series with their chats, also those whose result you haven't seen yet, since the results of this mode come from the series themselves.

Your presets stay in any case. You delete a single series in the list of your series.

## Options

The gear at the top of the choice of mode and of both modes opens "Assistant: Model Comparison Options". The options apply while "Preselect Model Comparison options?" is on:

- "Select a minimum confidence level": the confidence which every compared model and every judge needs.
- "Preselected model": every new preset and every new comparison series starts with this model as its first model, for example the model you work with every day and want to test new models against. "No model preselected" leaves the choice to you, and "Use app default" takes the provider preselected for the whole app.
- "Preselected judge model": the same for the judge. A preselected judge model also switches the judge on; without one, the judge stays off until you switch it on.
- "Preselected preset": the mode "Answer Variance" opens with this preset.

## What AI Studio keeps

AI Studio keeps your presets, the results of the mode "Answer Variance", and your comparison series with their chats. These results keep only a short preview of your question, not the answers. All of them are part of your data backups; see [[Backup and Restore|Backup-and-Restore]].

## Tips

- Compare the models on several different requests and tasks: many runs of the same request tell you a lot about that request, but little about others.
- Both models of a series get the same instruction not to name themselves, and AI Studio leaves out the provider in its messages. If a provider reports an error in its own words, that text may still name it.
- Choose a judge model that reads long texts, since it reads both chats of a task at once.

## Where to go next

- [[Assistants]]
- [[Providers and Models|Providers-and-Models]]
- [[Backup and Restore|Backup-and-Restore]]