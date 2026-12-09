# 3. Disconnect App Service live logs after 30 minutes by default

- Status: Accepted
- Date: 2026-12-09

## Context

azlogtail streams App Service logs with `az webapp log tail`. The Azure CLI opens a long-lived HTTP connection to the app's SCM (Kudu) site at `/logstream`, and keeps it open until the process exits.

Users often leave a log window open after they stop reading it. Pausing with `Space` does not help, because it stops only the display. One team reported that while an SCM log stream was open, slot swaps and restarts were followed by spikes in the app's response-time metric, which triggered latency alerts. We have not confirmed that the open stream causes these spikes, or whether closing the stream at another time avoids them.

## Decision

An App Service live stream disconnects after a fixed time, 30 minutes by default.

- `streamLive` in `stream.go` runs `streamAzure` under a context with that timeout. The cause `streamTimeoutError` tells a timeout apart from quitting.
- The limit applies even while logs are arriving, so the time a stream stays open is predictable.
- After the timeout, received logs stay on screen and the header shows `SCM TIMED OUT`. The process exits with status 0.
- Reconnecting is manual: select the web app again, or run the command again.
- `--stream-timeout` changes the limit, and `--stream-timeout 0` removes it. The flag is rejected for Container Apps and jobs, which do not use the SCM site.

## Consequences

- A forgotten window holds the SCM connection for at most 30 minutes by default.
- Users who watch one app for longer must reconnect, or pass `--stream-timeout 0`.
- This bounds the connection time only. If disconnecting itself affects the metric, a timeout moves that effect to a different moment instead of removing it.

## Alternatives considered

| Option | Why not |
| --- | --- |
| Make the limit opt-in | The users who most need it are the ones who forget the window is open. They would not pass a flag. |
| Reconnect automatically after the timeout | The stream would stay open in effect, which defeats the purpose. |
| Disconnect after a period without new logs | A busy app would never disconnect, and a quiet app would disconnect while someone waits for the next log. |
| Read logs from Log Analytics instead of SCM | Needs diagnostic settings and read access, and logs arrive minutes late. It may suit reviewing logs after a release, but it does not replace a live view. |
