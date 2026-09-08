# Access Copilot CLI Session Data

You can access session data for the Copilot CLI agent in the GitHub Copilot plugin for JetBrains IDEs by using either OpenTelemetry or the locally stored session files.

## Option 1: Use OpenTelemetry

The GitHub Copilot plugin for JetBrains IDEs supports exporting Copilot CLI agent events through OpenTelemetry.

1. In your JetBrains IDE, go to **Settings > Tools > GitHub Copilot > Chat**.
2. Configure the OpenTelemetry endpoint and related settings.
3. Restart the IDE.

After the restart, new events are automatically sent to the configured OpenTelemetry endpoint.

You can optionally set a custom service name, such as `jetbrains-copilot`. This makes it easier to identify and filter events from the GitHub Copilot plugin in your OpenTelemetry data warehouse.

<img alt="image" src="https://github.com/user-attachments/assets/ac61d651-0d7c-46a2-8d9e-e133e2170569" />


## Option 2: Read Local Session Files

The Copilot CLI agent automatically stores session events in the following location:

```text
~/.copilot/session-state/<session-id>/events.jsonl
```

Each session directory also contains a `workspace.yaml` file:

```text
~/.copilot/session-state/<session-id>/workspace.yaml
```

For sessions created through the GitHub Copilot plugin for JetBrains IDEs, the `client_name` metadata field in this file is set to `copilot-intellij`. Filter on this value to identify sessions created in a JetBrains IDE.

<img alt="image" src="https://github.com/user-attachments/assets/28e2d29f-7cb6-40bd-8687-1d15246443dc" />


> **Note:** Local session files do not use the OpenTelemetry format. Their location and schema may change in future versions of the GitHub Copilot plugin or Copilot CLI.