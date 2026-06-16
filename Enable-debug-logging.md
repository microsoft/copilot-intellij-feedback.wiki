## Enable verbose logs for Rider
- First of all, set env variable system wide: `GITHUB_COPILOT_DEBUG="true"`
- Navigate to `Help | Edit Custom Properties`
- Add a line `idea.log.trace.categories=#com.github.copilot`
  - ![image](https://github.com/user-attachments/assets/c3556c89-6b52-479d-8ce0-49d7ca5bb6d4)
- Restart Rider

## Enable verbose log for non-Rider IDEs

Debug logs can be enabled in the following way:
- First of all, set env variable system wide: `GITHUB_COPILOT_DEBUG="true"`
- Navigate to `Help | Diagnostic Tools | Debug Log Settings...`
  - ![image](https://github.com/user-attachments/assets/230e10c2-178e-46db-aa29-ce27fb8280f6)
- Add log level instructions for Copilot, for example: `com.github.copilot:trace`
  - ![image](https://github.com/user-attachments/assets/05e006f6-1918-478e-b093-cb07811f5fd9)

## Log file

Reproduce the issue and collect `idea.log` (`Help | Show Log in Finder/Explorer` or `Help | Collect Logs and Diagnostic Data`)

Note, there might also be idea.1.log, idea.2.log ... when logs are too long and get rotated. It's recommended to zip them all.

## Logging levels

- debug (correlates to fine)
- trace (correlates to finer)
- all (all messages are logged, so it is a logging level of maximal granularity)

## More

From [JetBrains](https://youtrack.jetbrains.com/articles/SUPPORT-A-43/How-to-enable-debug-logging-in-IntelliJ-IDEA).