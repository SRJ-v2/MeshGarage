**English** | [Русский](../../ru/reference/ai-agents.md)

# AI agents

An AI agent can work in MeshGarage for you. It opens models, arranges them on the board, checks meshes and textures, and measures models. It also highlights problem areas, takes screenshots of the board, and reports what it finds. You describe the task in plain words, and the agent completes the steps. For this purpose, MeshGarage includes the program `mgcli.exe`. The program is in the application folder, next to `MeshGarage.exe`.

The agent can be a cloud language model, such as Claude, ChatGPT, or Gemini. It can also be a local model that runs on your computer, for example in LM Studio or Ollama.

Agent access to the board is turned off by default. If an agent starts MeshGarage, access is on until you close the application. Only programs on the same computer can connect. MeshGarage itself sends nothing over the network.

![The AI Agents page of the Preferences window.](../img/reference/ai-agents_preferences.webp)

## What an agent can do

- Read a model file without opening MeshGarage: the polygon count, the size and units, materials, UV layouts, textures, and animation.
- Run the mesh check and name every mesh error and warning that it finds, together with its location on the model.
- Check a whole folder of models. For example, look through every miniature in a set for walls that are too thin to print.
- Open models on the board, group, sort, and rename them, switch them between Clay and PBR, and set the lights and the view of a model.
- Highlight triangles or objects on a model, place rulers, and write notes with arrows next to the model.
- Build scenes: position the objects and place one model on another.
- Save the board, a sorted project, and images of the board.

Here are some example tasks:

- "Open the models in this folder, check the mesh of each one, and put a note next to every model that has errors."
- "Is this character ready for a game engine? Check the vertex count of every object, the materials, the UVs, and the bone weights."
- "Find the textures of these models and list the files that are missing."

## Allow agent access

1. Click **Menu**, and then select **Preferences**.
2. Open the **AI Agents** page.
3. Select the **Allow Agent Control** checkbox.

   The line under the checkbox shows that MeshGarage is waiting for commands.

## Connect a command-line agent

Use this method for agents such as Claude Code, Codex, or Gemini CLI.

1. On the **AI Agents** page, in the **Command Line** group, click **Copy**.

   The path to the program `mgcli.exe` is copied to the clipboard.

2. Paste the path into the agent's chat, and ask the agent to connect to MeshGarage with this program.
3. When the agent confirms the connection, give it a task.

The agent requests the list of commands from `mgcli.exe` itself.

## Connect through MCP

Use this method for programs such as Claude Desktop, Cursor, or LM Studio.

1. On the **AI Agents** page, in the **MCP Server** group, click **Copy**.
2. Add the copied entry to the MCP settings of the program in which the agent runs. You can also paste the entry into the agent's chat and ask the agent to connect to MeshGarage.
3. If the program asks for a restart, restart it. Then give the agent a task.

Both methods use `mgcli.exe` and give the agent the same capabilities.

## Local language model

A local language model runs on your computer. After you download it, it needs no subscription and no network connection, and it sends nothing outside the computer.

You need a language model that supports tool calling and a program that runs it. Any program that can connect to a local MCP server (the STDIO type) works, for example LM Studio, Jan, or AnythingLLM.

### Connect in any program

1. In the program for language models, download a model from the list in [Models to choose from](#models-to-choose-from).
2. Set the context length to at least 12,000 tokens, and then load the model.

   With a lower value, the context might have no room for the MeshGarage commands and their results. By default, the context length in LM Studio is only 4,096 tokens. To change the context length, turn on **Manually choose model load parameters** in the list of models, and then select the model. Increase **Context Length**, move the **GPU Offload** slider to the maximum, and load the model.

3. In MeshGarage, on the **AI Agents** page, select the **Allow Agent Control** checkbox.
4. In the **MCP Server** group, click **Copy**.
5. Paste the copied entry into the MCP settings of the program that runs the language model.

   If the program shows fields to fill in instead, select the STDIO type. In the command field, paste the path to `mgcli.exe` from the **Command Line** group. In the arguments field, type `mcp`.

6. Turn on the `meshgarage` server if the program has not done so itself.
7. Start a new chat and type the task.

Where the entry goes depends on the program:

| Program | What to do |
|---|---|
| LM Studio 0.3.17 or later | In MeshGarage, click **Add to LM Studio**, and then click **Add** in the LM Studio window. You do not need to copy the entry. Then turn on `meshgarage` in the **Integrations** list to the right of the chat: right after it is added, it is off. |
| Jan | Open **Settings** > **MCP Servers** and click **Add MCP Server**. Type the name `meshgarage` and select the **STDIO** type. Paste the path to `mgcli.exe` into the **Command** field and type `mcp` in the **Arguments** field. Click **Save**, and then turn on the server. In the settings of the language model, under **Capabilities**, turn on **Tools**. Otherwise, the model cannot use the MeshGarage commands. |
| AnythingLLM 1.8.0 or later | Open the **Agent Skills** page. When you open it for the first time, AnythingLLM creates the file `%APPDATA%\anythingllm-desktop\storage\plugins\anythingllm_mcp_servers.json`. Paste the entry into this file, save it, and click **Refresh** on the same page. Start each task in the chat with `@agent`. |

If the settings file is empty or contains only an empty `mcpServers` section, replace all of its content with the copied entry. If it already lists other servers, do not replace its content. Inside `mcpServers`, add only the part of the entry that starts with `"meshgarage"` and ends with the first closing brace `}`. Separate this part from the other servers with a comma.

In LM Studio, you can also paste the entry by hand. In the right sidebar, in the **Integrations** section, click **Install** and select **Edit mcp.json**.

The connection was tested in LM Studio 0.4.14. The server was added with **Add to LM Studio** and **Add** and turned on in the **Integrations** list. The language model then completed a task in the chat. LM Studio asks you to confirm each command with the **Proceed** button. The steps for Jan and AnythingLLM come from the documentation of these programs as of December 2026 and were not tested in the programs themselves.

### Use a language model without an agent program

The program `mgcli.exe` can itself exchange messages with a language model that runs in LM Studio or Ollama. This method needs no MCP settings.

1. Prepare the language model:
   - In LM Studio, load the model with a context length of at least 12,000 tokens. Then open the **Developer** tab and turn on the local server.
   - In Ollama, download the model. Then, in the settings of the Ollama app, use the slider to set a context length of at least 12,000 tokens, for example 16,000. On graphics cards with less than 24 GB of memory, the default context length in Ollama is only 4,096 tokens.
2. In MeshGarage, on the **AI Agents** page, select the **Allow Agent Control** checkbox.
3. In the **Command Line** group, click **Copy**.
4. Open Windows PowerShell and type the following command:

   ```
   & "<path to mgcli.exe>" agent chat --provider lmstudio --model openai/gpt-oss-20b
   ```

   Replace `<path to mgcli.exe>` with the copied path. Keep the quotation marks. After `--model`, type the name of your model. If the model runs in Ollama, type `ollama` instead of `lmstudio`.

5. Press `Enter`, and then type the task in plain words.

   The language model completes the steps on your board and answers in the terminal. Before the language model opens, creates, or saves a board, changes the preferences, or closes MeshGarage, `mgcli.exe` asks for your permission. To allow the action, type `y` and press `Enter`.

6. To end the conversation, type `/exit`.

### Models to choose from

You can download these open language models for free in LM Studio and Ollama. All of them are released under the Apache 2.0 license and support tool calling.

| Video memory | Model | Name in LM Studio | Name in Ollama | Size |
|---|---|---|---|---|
| 8 GB | Ministral 3 8B | `mistralai/ministral-3-8b` | `ministral-3:8b` | 6.1 GB |
| 8 GB | Gemma 4 E4B | `google/gemma-4-e4b` | `gemma4:e4b` | 6.3 GB |
| 12 GB | Qwen3.5 9B | `qwen/qwen3.5-9b` | `qwen3.5:9b` | 6.6 GB |
| 12 GB | Gemma 4 12B | `google/gemma-4-12b` | `gemma4:12b` | 7.6 GB |
| 12 GB | gpt-oss-20b | `openai/gpt-oss-20b` | `gpt-oss:20b` | 12.1 GB |
| 24 GB | Qwen3.6 27B | `qwen/qwen3.6-27b` | `qwen3.6:27b` | 17.5 GB |
| 24 GB | Gemma 4 26B | `google/gemma-4-26b-a4b` | `gemma4:26b` | 18 GB |

The sizes are those in LM Studio. There, `gpt-oss-20b` fit entirely in 12 GB of video memory, although its size is listed as 12.1 GB. The sizes differ slightly in Ollama: for example, `gpt-oss-20b` takes up 13.8 GB and needs 16 GB of video memory. The required amount of video memory is estimated from the size of the model.

Only `gpt-oss-20b` was tested with MeshGarage. The other models were chosen from the LM Studio and Ollama catalogs in December 2026. Other models work too, including newer ones, if their description mentions tool calling (tool use, tools).

Choose a language model that fits entirely in video memory. If part of it runs on the processor, you wait dozens of times longer for an answer. MeshGarage needs video memory too, so the language model answers more slowly while the board is open.

### What to expect from a local model

The model `gpt-oss-20b` was tested in LM Studio 0.4.14 on a laptop. Its NVIDIA GeForce RTX 4080 graphics card has 12 GB of video memory.

| Task | Result |
|---|---|
| Check a model file: report the number of polygons and vertices, the materials, and the mesh errors | The language model completed the task in every attempt. It gave the correct number of polygons, vertices, and materials. Some of its comments on the numbers were inaccurate. |
| Open a model on the board, switch it to Clay, check the mesh, highlight polygons, and save a screenshot, all in one task | The language model did not complete all the steps in any of the five attempts. It stopped halfway or reported a step that it had not done. |
| The same five steps, each as a separate task | In one attempt out of three, the language model completed all the steps. In the other two, it completed four out of five. |

To get more reliable results from a local model, do the following:

- Give it one small task at a time. For example, first ask it to open the model, then to check the mesh, and then to take a screenshot.
- Compare its answer with what you see on the board.

## Working together with an agent

- You can watch what the agent does, because each step happens on your board.
- You can undo most actions of the agent on the board with `Ctrl+Z`. Each of them counts as one undo step. Orbiting a model in its card, highlighting, loading an HDRI map, panning and zooming the board, changing the objects of a scene, and opening another board are not recorded in the undo history. To remove the highlighting, ask the agent to do so.
- The agent learns about the board from the data that MeshGarage returns. It can also take a screenshot of the board, but it can use the screenshot only if it supports image files. The agent has no access to the screen of your computer.
- The agent can open another board in place of the current one, or save the current board to a file. If the board matters to you, save it before the agent starts.

## Privacy

- The program `mgcli.exe` exchanges data with MeshGarage only on your computer.
- What an agent sends to its provider depends on the agent. The data can include screenshots of the board and information about the models. Before you give an agent models that are covered by a nondisclosure agreement, read the terms of use of that agent. A local language model itself sends nothing outside the computer. But the program that runs it might connect to the network or send usage statistics to its developer, so check the settings of that program.

## If the agent cannot connect

| Symptom | Cause and fix |
|---|---|
| The agent reports that MeshGarage does not respond | The **Allow Agent Control** checkbox is cleared, or MeshGarage is closed. Start MeshGarage and select the checkbox. |
| The agent opens another MeshGarage window | The **Allow Agent Control** checkbox is cleared in the window that you use. Close the new window and select the checkbox. |
| The checkbox is selected, but the agent has no access to your board | The agent uses the `mgcli.exe` of another copy of MeshGarage, for example of the previous version. Each `mgcli.exe` works only with the MeshGarage in its own folder. On the **AI Agents** page of the MeshGarage that you use, click **Copy** and give the agent the new path or entry. |
| The **AI Agents** page reports that the program `mgcli.exe` was not found | The file is missing from the application folder. Install MeshGarage again, or unpack the portable version again. |
| The agent's program does not show MeshGarage in its list | The MCP entry was not saved, or the program was not restarted. Add the entry again and restart the program. |
| Nothing opens when you click **Add to LM Studio** | LM Studio is not installed on this computer, or its version is earlier than 0.3.17. Install or update LM Studio and click the button again. You can also click **Copy** and paste the entry into the MCP settings by hand. |
| A local model stops halfway through a task | The model made a mistake in a command, or the context ran out of room. Make sure that the context length is at least 12,000 tokens. Split the task into parts and start a new chat. |

## See also

- [Preferences](preferences.md)
- [Check a mesh](../inspect/mesh-analysis.md)
- [3D print checks](../print/print-checks.md)

---

[← Supported formats](../reference/formats.md) | [Contents](../README.md) | [License →](../reference/license.md)
