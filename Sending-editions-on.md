# Sending editions on

An edition can be pushed to four places. All of it is **opt-in**: a run sends nothing
anywhere unless you ask for it, either with `--distribute` on the command line or by setting
`auto_send: true` in your config.

| Channel | Needs |
| --- | --- |
| **Slack** | An incoming webhook URL |
| **Teams** | An incoming webhook URL |
| **Generic webhook** | Any URL that accepts a POST |
| **RSS** | A local file, optionally with a `base_url` so links resolve |

## Configuring it

In `newsroom/config.yaml`:

```yaml
distribution:
  auto_send: false
  channels:
    - type: slack
      webhook_env: SLACK_WEBHOOK_URL
    - type: rss
      base_url: "https://your-host.example/editions"
```

## Secrets stay out of the file

Notice `webhook_env` rather than `webhook`. Each channel names an **environment variable**
that holds its URL. The secret never goes in the config file, which matters because a
newsroom is a folder people commit to git.

Set it the usual way for your shell before running:

```
export SLACK_WEBHOOK_URL="https://hooks.slack.com/services/..."
```

## From the command line

```
late-edition run --distribute
```

Or send an edition that has already been filed:

```
late-edition distribute
```
