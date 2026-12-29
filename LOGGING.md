# Bot Logging System

This Discord bot now includes comprehensive error logging to help monitor crashes and issues on your cloud server. The logging system uses Winston with daily log rotation and structured logging.

## Log Files

All logs are stored in the `logs/` directory:

- **`error-YYYY-MM-DD.log`** - Error-level logs only (rotates daily, kept for 30 days)
- **`combined-YYYY-MM-DD.log`** - All logs including info, warn, and error (rotates daily, kept for 14 days)

Uncaught exceptions and unhandled rejections are written to the error log. Console output goes to the systemd journal (see Running the Bot).

## Log Levels

The bot logs at different levels:
- **ERROR**: Serious errors that need attention
- **WARN**: Warning conditions
- **INFO**: General information (command executions, scheduler events)
- **DEBUG**: Detailed debugging information (only in development)

## Running the Bot

In production the bot runs as a systemd user service called `discord-ewm-bot`. It restarts after a crash and starts at boot. It does not watch files, so restart it after changing code. `ecosystem.config.js` is left over from PM2 and is not used.

### Managing the Service
```bash
systemctl --user status discord-ewm-bot
systemctl --user restart discord-ewm-bot
systemctl --user stop discord-ewm-bot
```

### Viewing Process Logs
Startup messages, crashes and restarts go to the systemd journal, which limits its own size.
```bash
# Follow live
journalctl --user -u discord-ewm-bot -f

# Since a given time
journalctl --user -u discord-ewm-bot --since "1 hour ago"
```

### Setting Up on a New Machine
Save this as `~/.config/systemd/user/discord-ewm-bot.service`:
```ini
[Unit]
Description=Discord bot: ewm-bot
After=network-online.target

[Service]
WorkingDirectory=%h/discord-bots/ewm-bot
ExecStart=/usr/bin/node src/index.js
Restart=always
RestartSec=5
KillSignal=SIGINT
Environment=NODE_ENV=production
MemoryMax=1G

[Install]
WantedBy=default.target
```

Then enable it:
```bash
loginctl enable-linger "$USER"
systemctl --user daemon-reload
systemctl --user enable --now discord-ewm-bot
```

Run the bot on one machine at a time, or both copies will respond.

## Environment Variables

Control logging behavior with environment variables:

- **`LOG_LEVEL`**: Set logging level (`error`, `warn`, `info`, `debug`) - defaults to `info`
- **`NODE_ENV`**: Environment (`production`, `development`) - affects log formatting

## What Gets Logged

### Automatic Logging
- **Bot initialization errors**
- **Command execution** (success/failure with user context)
- **Unhandled exceptions and promise rejections**
- **Discord.js errors**
- **Scheduler events**
- **Graceful shutdowns**

### Error Context
When errors occur, logs include:
- Error message and stack trace
- User ID and Guild ID (for commands)
- Command name
- Timestamp
- Additional contextual information

## Monitoring Best Practices

### Regular Checks
1. **Daily**: Check `error-YYYY-MM-DD.log` for new errors
2. **Weekly**: Review `combined-YYYY-MM-DD.log` for patterns
3. **Monthly**: Archive old logs if needed

### Alerts (Optional)
Consider setting up alerts for:
- New files in the `logs/` directory
- Log files exceeding certain sizes
- Specific error patterns

### Log Analysis
```bash
# Count errors by day
grep "ERROR" logs/error-*.log | grep -o "2024-[0-9][0-9]-[0-9][0-9]" | sort | uniq -c

# Find most common errors
grep "ERROR" logs/error-*.log | grep -o "Error: [^|]*" | sort | uniq -c | sort -nr | head -10

# Check for command failures
grep "Command execution failed" logs/combined-*.log
```

## Troubleshooting

### No Logs Appearing
1. Check if the `logs/` directory exists and is writable
2. Check that the service is running: `systemctl --user status discord-ewm-bot`
3. Check the journal: `journalctl --user -u discord-ewm-bot -n 100`

### Logs Too Large
- Logs automatically rotate daily
- Adjust retention periods in `src/utils/logger.js` if needed
- The systemd journal is managed separately and limits its own size

### Missing Error Details
- Ensure `LOG_LEVEL` is set appropriately
- Check that error handlers are properly catching exceptions
- Review the logger configuration in `src/utils/logger.js`

## Development vs Production

- **Development**: Colored console output, debug level logging
- **Production**: Logs to files and the systemd journal, info level and above

The logger automatically detects the environment and adjusts formatting accordingly.
