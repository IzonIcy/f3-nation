# Production alerting

Production errors post to the **`#prod-alerts`** Slack channel when they need
someone to look. The channel is not a log of every error: each alert should be
worth stopping for. Captured errors stay in PostHog error tracking, up to the
per-issue ingestion limit below. Server errors are also in Cloud Logging;
browser errors are not.

## When an alert fires

1. **Acknowledge it** with a reply in the alert's Slack thread ("looking"), so
   two people don't chase the same thing.
2. Open the issue from the alert's **View Issue** button and decide:
   - **Real and new:** open a GitHub issue (or fix it) and link it in the thread.
   - **Already known:** link the existing issue in the thread.
   - **Noise:** say why in the thread, then change PostHog so it stops (for
     example, a suppression rule for an error we can't fix) or raise the
     threshold, as described below.
3. Mark the PostHog issue **Resolved** once a fix ships. If it comes back, the
   reopened alert fires.
4. Cloud Monitoring alerts (titles start with "Production …") have no PostHog
   issue. Open the incident link in the alert, then search Cloud Logging in
   the project it names for the event or platform line it reports. A platform
   or pipeline incident stays open until 30 minutes after the series stops
   reporting. A repeated-error incident closes once a minute passes with no
   matching line.

Alert text comes from the exception, and anyone who can send a browser error
can write it, so don't follow links in it. Use the **View Issue** button.

## PostHog alerts

Configured in the PostHog project **F3 Monorepo**, from
[`scripts/posthog/alerts.config.json`](../scripts/posthog/alerts.config.json).
That file is the source of truth for what it lists: `apply` overwrites hand
edits to the spike and ingestion settings and to the alerts it manages (their
descriptions start with "Managed by scripts/posthog/alerts.mjs"). Other
PostHog settings, such as suppression rules, are left alone.

| Alert          | Fires when                                                                                               | Scope                                                      | On  |
| -------------- | -------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- | --- |
| Issue spiking  | One issue logs at least `threshold` exceptions in 5 minutes, and more than `multiplier`× its normal rate | All environments (see below)                               | Yes |
| Issue reopened | An issue marked Resolved happens again                                                                   | `environment = prod`                                       | Yes |
| New issue      | An error PostHog hasn't seen before appears                                                              | Server errors (`posthog-node`, `posthog-python`) in `prod` | No  |

### Spike detection

PostHog compares each issue's exceptions in the current 5-minute window with
its average over the previous 55 minutes. A window with none of that issue's
exceptions counts as zero if the issue already existed and the project logged
other exceptions then. An
issue with no recent history is compared with the project's average per
issue. An issue spikes when its count is at least the **threshold** and more
than **multiplier** times that baseline. After a spike, that issue stays
quiet for the **snooze** period.

These settings apply to the whole project, not per alert; their values are in
the config file. How to choose them:

- **Threshold:** map's browser errors arrive in small bursts all the time, so
  a low threshold fires most days. Set it high enough to skip those routine
  bursts while still catching incidents, such as a run of failing database
  queries.
- **Multiplier:** it rarely decides the outcome. Most issues have a baseline
  near zero, so the threshold does the filtering.
- **Snooze:** keeps a long incident to one alert per issue per snooze period.

Run the backtest (below) before changing any of them, and put its output in
the PR.

### Environments

Staging and preview (`branch`) environments report to the same PostHog
project. Reopened and new-issue alerts filter on `environment = prod`.
**Spiking alerts aren't filtered**: PostHog documents its spike event as not
filterable on exception properties such as `environment` (at most it carries
one sample exception's), and a filter there could drop real spikes. In practice non-production environments almost never cross the
threshold, because previews and staging see little traffic. If that changes,
add a PostHog suppression rule that drops `environment = branch` exceptions.

### Why not every new issue

The new-issue alert is off: map's browser errors create new issues often
enough to drown the channel. Server errors are less frequent, so it's
configured for server libraries in production only, but even that can be
about one a day. Turn it on if the team wants that level of detail; the backtest
prints how many it would have sent.

### Per-issue ingestion limit

PostHog keeps at most the configured number of exceptions per issue in each
window and drops the rest. This stops one runaway loop from using up the free-tier exception quota
and hiding every other error for the rest of the month. A large incident still
alerts (the spike fires well below the limit), and the issue still shows that
it hit the limit.

## Changing the settings

You need a PostHog **personal API key** with access to F3 Monorepo (Settings →
Personal API keys; scopes: error tracking, hog functions, integrations,
project and query, with write access to error tracking and hog functions).
Export it as `POSTHOG_CLI_API_KEY`, the variable `posthog-cli` also uses.

```bash
# How often a setting would have alerted over the last 30 days. Flags try
# values without editing the config; omit them to test the committed values.
node scripts/posthog/alerts.mjs backtest --threshold 15 --multiplier 5 --snooze 60
node scripts/posthog/alerts.mjs backtest --days 14

# Edit scripts/posthog/alerts.config.json, then:
node scripts/posthog/alerts.mjs plan    # shows what would change; changes nothing
node scripts/posthog/alerts.mjs apply   # writes it to PostHog
node scripts/posthog/alerts.mjs test    # posts a sample spiking alert to the channel
```

Commit the config change in a PR with the backtest output, so the reason for
the new value is recorded.

The backtest imitates PostHog's spike detector from exception history. It
groups events by when they happened, while PostHog groups them by when they
arrive, so its counts are close rather than exact. It can't backtest the
reopened alert, which depends on which issues people mark Resolved.

## Slack connection

PostHog posts through the PostHog Slack app, connected once under the
project's Settings → Integrations → Slack by someone who is both a PostHog
member and a Slack workspace admin. `#prod-alerts` is public, so the app needs
no invite. A private channel would need `/invite @PostHog`. Until Slack is
connected, `apply --settings-only` applies the spike and ingestion settings
without the alerts.

## Google Cloud Monitoring

Cloud Monitoring is the backstop for production failures that never reach
PostHog. Cloud Run writes some of them itself (the process ran out of memory,
or a request was dropped because no instance was free). The same alerts also
fire when one application event is logged many times in a few minutes, which
is the signal that something is looping. Both post to **`#prod-alerts`**, the
same channel as the PostHog alerts.

The policies live in **`f3data`**. That project is the metrics scope: it
already monitors itself, and it is granted read access to the metrics of every
other production app project. One scope means one Slack authorization and one
set of policies. The projects are:

| Project               | What runs there                |
| --------------------- | ------------------------------ |
| `f3-slackbot`         | Slackbot service and jobs      |
| `f3-api-app`          | API                            |
| `f3-map-app`          | Map                            |
| `f3-admin-portal`     | Admin                          |
| `f3-authentication`   | Auth                           |
| `f3-me-app`           | Me                             |
| `f3-region-pages-app` | Region pages                   |
| `f3data`              | Analytics jobs, and this scope |

Staging, preview, and sandbox projects are not members. The setup script
refuses a project id that contains `staging`, `preview`, `nonprod`, or
`sandbox`, and it refuses `f3-nation-dev`. Adding the seven production
projects to the `f3data` metrics scope lets every Monitoring Viewer on
`f3data` read those projects' metrics, including log-metric event labels.
Check who holds monitoring roles on `f3data` before running the script.

### Metrics

Each production project has three counters. They count log lines; they are
not log-match alerts. A log-match alert only sees logs that originate in its
own project, and a Slack notification channel belongs to one project, so a
log-match alert in `f3data` would miss every other app.

| Metric                            | Counts                                                                            |
| --------------------------------- | --------------------------------------------------------------------------------- |
| `app_error_count`                 | `severity>=ERROR` on a Cloud Run service or job                                   |
| `cloudrun_platform_failure_count` | Cloud Run's own out-of-memory, no-instance, non-zero exit, and failed-start lines |
| `error_pipeline_failure_count`    | `observability.capture_exception_failed` and `posthog.capture_exception_failed`   |

`app_error_count` keeps two labels, because the Logging API reads one field
per label. `event` is `jsonPayload.event` when that value is an event id
(`api.rpc.handler_error`). `message_event` is the leading event id on
`jsonPayload.message`, which is where the Slackbot logger puts it. A line
that matches neither stays unlabeled. The alert ignores unlabeled series, so
request logs (HTTP 5xx with no event id) and a pile of unrelated errors cannot
add up into one page. Most Slackbot error lines are free text with no leading
event id, so this alert only sees the Slackbot paths that log one (for example
`slack.api.handler_failed`). An alert on the total would fire constantly.

All three counters skip a Cloud Run job whose name ends in `-nonprod`.
`f3data` also runs `analytics-etl-nonprod`, and a nonprod failure must not
page `#prod-alerts`.

The definitions are `scripts/monitoring/metrics/*.json`.

### Policies

All three policies are in `f3data`. The numbers below are the ones in
`scripts/monitoring/policies/`. Change them there, then re-run the script.

| Policy                                | Fires when                                                                                                           | Window     |
| ------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | ---------- |
| Production repeated app errors        | The same event on one service or job reaches 30 lines in `f3-slackbot`, or 5 lines in any other project in the scope | 10 minutes |
| Production Cloud Run platform failure | One matching platform line                                                                                           | 30 minutes |
| Production error pipeline down        | One `console.error` from `@acme/observability` when a PostHog export fails                                           | 30 minutes |

Monitoring accepts only greater-than and less-than comparisons. The files use
`COMPARISON_GT` with 29, 4, and 0. For these integer counters that is 30 lines,
5 lines, and one line.

A service and a job are separate conditions inside the same policy, because a
Monitoring condition aggregates one resource type. That is still one policy
per kind of failure, not one policy per app. The higher threshold is the
project `f3-slackbot` exactly, not every project whose id starts with that
prefix.

The platform and pipeline policies sum matches over 30 minutes
(`alignmentPeriod` 1800s, `ALIGN_SUM`). They notify only when an incident
opens (`notificationPrompts` is `OPENED`) and do not send a close message.
Missing data does not close the incident (`evaluationMissingData` is
`EVALUATION_MISSING_DATA_NO_OP`). `autoClose` of 1800s closes it 30 minutes
after the series stops reporting. The 30-minute sum can keep that series
non-empty for up to another 30 minutes after the last matching line, so an
incident can stay open longer than 30 minutes. The repeated-error policy
stays on `EVALUATION_MISSING_DATA_INACTIVE`: its 10-minute window is the
rule, and treating missing data as a no-op would hold those incidents for
the extra 30-minute `autoClose`. This is not a notification cooldown: after
the incident closes, a new match opens a new incident and pages again. A
log-match alert's "time between notifications" cannot be used here, because
those alerts cannot see the other projects.

### Run the script

A GCP owner runs this from a machine that is already logged in to gcloud.
It creates or updates the metrics, the metrics-scope membership, and the
policies. Running it again updates the same objects.

```bash
scripts/monitoring/setup-prod-alerts.sh --dry-run
scripts/monitoring/setup-prod-alerts.sh
```

`--dry-run` prints each create or update and does not change Google Cloud. It
still looks up the Slack channel, so the channel has to exist.

The script does not create the Slack channel, print an access token, or send
a test message.

### Slack, once

The Slack channel type cannot be created from a script. A Slack workspace
admin does this once:

1. Open Cloud Monitoring for project `f3data`.
2. Go to Alerting → Edit notification channels → Slack.
3. Approve the Google Cloud Monitoring Slack app and choose `#prod-alerts`.
4. Run `scripts/monitoring/setup-prod-alerts.sh`.

Do not point a webhook notification channel at a Slack incoming webhook.
Slack rejects the payload Cloud Monitoring sends.

After the script succeeds, send a test notification from that channel's page
in the console and confirm it arrives in `#prod-alerts`.

Cloud Monitoring charges for alert conditions. The current rates are on
Google's [Observability pricing](https://cloud.google.com/stackdriver/pricing)
page. Keeping the failure kinds to these three policies is what holds that
cost down.
