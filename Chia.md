## Chia

Visit the Settings | Farming page to view and edit the Chia configuration file via the Machinaris WebUI as shown here:

There are many settings in this file.  Here are some of the more important ones:
* log_filename: log/debug.log => Where log output, must be this file for log monitoring. Full in-container path is: `/root/.chia/mainnet/log/debug.log`
* log_stdout: False => Ensures Chia log output goes to the debug.log file, rather than stdout in Docker container.  This is required for log monitoring!
* log_level: INFO => INFO or lower is required for log monitoring.  Setting this to WARN or higher will break both alerts and challenge display.