---
title: "AI Agents"
weight: 10
params:
    menuPre: '<i class="fa-solid fa-robot"></i> '
---

Your own AI agent, such as Claude Desktop or Claude Code, can work with the log you have open in Data Studio. Ask it a question in your own words, and it reads the log to find the answer, then shows you on the plots.

It needs a Data Studio Licence, and the trial includes it. Data Studio doesn't come with an AI agent: you use your own, and its provider may charge you for it. Any agent that can use a local MCP server works.

## What you can ask

 - "Where does oil pressure drop below 3 bar with the engine above 4000 rpm?"
 - "What was the highest coolant temperature, and when?"
 - "Overlay yesterday's log and compare the two launches."
 - "Which lap was the best, and where did the others lose time?"
 - "Make a tab with everything that matters for fuel pressure."
 - "Make a channel for the difference between the front and rear wheel speeds."

| An agent can | An agent can't |
|---|---|
| Read the channels of the open log and its overlaid logs. | Change or delete a log. |
| List your recent logs, and open or overlay one. | Save a layout, or save over any other file. |
| List laps, once the track map has a start/finish line. | Read a video project, or change gauges. |
| Move the plots to a time. | Change Data Studio's options. |
| Add, change and remove plots and tabs. | Use Data Studio while it's closed. |
| Write maths scripts, and change the ones it wrote. | Change your own maths scripts. |

That's what it can do through Data Studio. Some agents, such as Claude Code, can also work with files on your PC by themselves, under their own settings.

{{% notice style="warning" title="Check what it tells you" %}}
AI agents make mistakes. Look at the plots at the times it gives you before you change a tune or a vehicle because of its answer.
{{% /notice %}}

## What is sent
What the agent reads from Data Studio is sent to its AI provider, under your agreement with them. That includes channel names and values, log names, lap times and the GPS position if the log has it. The log file isn't sent, only the parts the agent asks for. Nothing goes through Mectric.

Agents are off until you turn them on, so nothing can be read before then. If a log belongs to a customer, check that they're happy for it to be used this way.

## Turning it on
 1. In Data Studio, open File > Options... > AI Agents.
 2. Tick Allow Agents, and click OK on the message about where the data goes.
 3. Click OK to close Options. The status bar shows Agents On.

It stays on the next time you open Data Studio. Now set up your agent, which you only do once.

## Setting up Claude Desktop
 1. In Data Studio, open File > Options... > AI Agents and click Copy Configuration.
 2. In Claude Desktop, open Settings > Developer and click Edit Config. It shows you a file named `claude_desktop_config.json`.
 3. Open that file in Notepad. If it's empty or only has `{}`, replace all of it with what you copied. If it has anything else in it, see below.
 4. Save the file, then quit Claude Desktop completely and open it again. Closing its window may leave it running: if it has an icon beside the Windows clock, right-click that to quit.
 5. With a log open in Data Studio, ask "What log do I have open in Data Studio?"

Claude asks before it uses one of Data Studio's tools.

### If the file has something in it already
Keep what's there, and add only the `data-studio` part. If the file already has `mcpServers`, put it inside that, with a comma between it and the next one:

```json
{
  "mcpServers": {
    "data-studio": {
      "command": "C:\\Program Files\\Mectric MSE\\Data Studio\\DataStudioMcp.exe"
    },
    "another-server": {
      "command": "C:\\Another\\Server.exe"
    }
  }
}
```

If it has other settings but no `mcpServers`, add the whole `"mcpServers": { ... }` part beside them, inside the outer brackets and with a comma between.

## Setting up Claude Code
 1. In Data Studio, open File > Options... > AI Agents and click Copy Claude Code Command.
 2. Paste it into a terminal and run it once. It adds Data Studio for all your projects.
 3. Start Claude Code. `/mcp` shows whether `data-studio` is connected.

To remove it, run `claude mcp remove data-studio`.

## Other agents
Copy Configuration gives the `mcpServers` text that many other agents take in their settings. For one that asks for a command instead, give it the path of `DataStudioMcp.exe`, which is in the folder Data Studio is installed in. It takes no arguments.

## While it works
Everything an agent does happens in the Data Studio window you have open, so you can watch it. It works while Data Studio is minimised too. If Data Studio has a question open, such as Save Layout or Log Decode, the agent has to wait until you've answered it.

The status bar shows what's happening:

| Status bar | Description |
|---|---|
| Agents On | Agents are allowed, and none is connected. |
| The agent's name | It's connected. The cell turns blue while it's reading or changing something. |
| Other Window | Agents are using another Data Studio window. Click it to use this one. |
| Agents Failed | Agents can't connect. View > Event Log has the reason. |

Hover over it to see the last few things the agent did. Click it for Stop Agents, which turns Allow Agents off straight away.

## Undoing its changes
Layout > Undo Agent Changes puts your plots and maths scripts back as they were before the agent changed them. If you've made changes of your own since, it asks first, because those are undone too.

The agent never saves your layout. Save it yourself to keep what it made. After a save, Undo Agent Changes only goes back as far as the layout you saved.

## If it doesn't work

| Problem | What to do |
|---|---|
| Allow Agents can't be ticked | It needs a Data Studio Licence or the trial. |
| The agent doesn't know about Data Studio | Quit the agent completely and open it again. In Claude Desktop, check that Settings > Developer lists `data-studio`. If it doesn't, check the commas and brackets in the file. |
| The agent says Data Studio isn't open, or doesn't allow AI agents | Open Data Studio, and check that the status bar shows Agents On. |
| The agent says Data Studio is waiting for you | Answer the question that's open in Data Studio, then ask the agent to go on. |
| It can't find a log | Open the log yourself, or give the agent its whole path, such as `C:\Logs\Run 1.csv`. A log on a network path has to be opened by you the first time. |
| It can't list laps | The log needs GPS, and the track map needs a start/finish line. |
