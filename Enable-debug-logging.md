Debug logs can be enabled in the following way:

- Navigate to `Help | Diagnostic Tools | Debug Log Settings...`
  - ![image](https://github.com/user-attachments/assets/230e10c2-178e-46db-aa29-ce27fb8280f6)
- Add log level instructions for Copilot, for example: `com.github.copilot:trace` or `com.github.copilot:debug`
  - ![image](https://github.com/user-attachments/assets/05e006f6-1918-478e-b093-cb07811f5fd9)
- Reproduce the issue and collect `idea.log` (`Help | Show Log in Finder/Explorer` or `Help | Collect Logs and Diagnostic Data`)


Logging levels
- debug (correlates to fine)
- trace (correlates to finer)
- all (all messages are logged, so it is a logging level of maximal granularity)

More from [JetBrains](https://youtrack.jetbrains.com/articles/SUPPORT-A-43/How-to-enable-debug-logging-in-IntelliJ-IDEA).