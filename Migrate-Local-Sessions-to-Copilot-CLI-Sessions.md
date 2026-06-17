As we move to use Copilot CLI as the default GitHub Copilot for JetBrains agent harness, your existing local sessions will be preserved (Learn more about our decision to move to Copilot CLI as default harness in this [blog](https://devblogs.microsoft.com/java/github-copilot-for-jetbrains-is-moving-to-copilot-cli-as-the-default-agent-harness/)). However, to continue working on these local sessions, you will need to migrate them to Copilot CLI sessions.

Start by opening a local session and type `/migrate` into Copilot Chat, use `/migrate:workspace` to continue the session in Copilot CLI's workspace mode, use `/migrate:worktree` to continue the session in Copilot CLI's worktree mode. Both command should be followed by your prompt.

<img width="684" height="161" alt="slash-command-migrate" src="https://github.com/user-attachments/assets/50db9ec9-5214-4248-9319-08b4cf58af2d" />

Copilot will summarize the local session's chat history and start a new Copilot CLI session with the summary attached.

<img width="397" height="225" alt="migrate-local" src="https://github.com/user-attachments/assets/26ab5ae7-1235-46bb-b7ea-1fbb70cff2df" />

Go back to the session list and you will see a new Copilot CLI session running.

<img width="400" height="247" alt="migrate-session-list" src="https://github.com/user-attachments/assets/de0f6745-f3e3-4a02-8c41-c027536b7dd5" />

Click into the Copilot CLI session and you can see Copilot working on your request. You can view the session history summary by clicking on the `local-session-history.md` file.

<img width="401" height="320" alt="migrate-copilot-cli" src="https://github.com/user-attachments/assets/eb99c16f-4676-414f-9be6-5c709469b821" />
