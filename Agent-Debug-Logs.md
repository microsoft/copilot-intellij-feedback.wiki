To start using agent debug logs, start by enabling it in `Settings` -> `GitHub Copilot` -> `Chat` -> `Enable Agent Debug File Logging`

<img width="584" alt="image" src="https://github.com/user-attachments/assets/92ebec57-c469-469e-8952-0ada2a076fe6" />

As agent debug logs is only supported by the Copilot CLI agent provider, make sure you are in a Copilot CLI session. Open it in the top right corner of GitHub Copilot Chat.

<img height="587" alt="image" src="https://github.com/user-attachments/assets/a3f255c0-50f9-417a-a14e-6e27482a7e71" />

Agent debug logs will show in the center of your JetBrains IDE. Click on the session you want to investigate.

<img width="591" alt="image" src="https://github.com/user-attachments/assets/ac705692-172a-48f6-b88a-657d06bc18c7" />

An overview page will show summaries of model turn, tool calls, token usage, etc. Click on `View Log` to view detailed logs.

<img width="588" alt="image" src="https://github.com/user-attachments/assets/0ea6c16b-b150-4893-8429-add29c55136b" />

The detailed logs shows information for model turns, tool calls, subagent invocations, and other useful information.

<img width="555" alt="image" src="https://github.com/user-attachments/assets/6d1adc2b-5041-4167-9434-6b61666d9499" />

To better locate what you are looking for, You can filter by data type

<img width="586" alt="image" src="https://github.com/user-attachments/assets/a3c11269-fa5f-420a-bfc6-8b340d896628" />

or create filters by text or timestamp.

Filter text by inputting keywords you are looking for, or exclude logs with keywords by using the `!` prefix, e.g., `!view` would hide logs containing the view keyword.

Filter timestamp by using the `before:` or `after:` prefix.

<img width="574" alt="image" src="https://github.com/user-attachments/assets/938a3ff0-f484-4d0d-a19f-884e93645278" />

You can click on a specific log item to view more details.

<img width="556" alt="image" src="https://github.com/user-attachments/assets/fc79bedd-2590-4e5f-b5a0-191f61ce9c24" />
