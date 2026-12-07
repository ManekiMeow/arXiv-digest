# arXiv quant-ph → Slack digest

Posts a filtered digest of the daily arXiv quant-ph announcements to a Slack
channel at a nominal **07:07 Europe/Berlin, Monday–Friday**, filtered by keyword
themes and a watched-author list.

## Setup (about five minutes)

1. **Create a repo** and drop these files in at the top level:

   ```
   digest.py
   config.py
   test_digest.py
   pyproject.toml
   uv.lock
   .github/workflows/digest.yml
   ```

   A private repo is fine — Actions minutes are free for both public and
   private personal repos.

2. **Add the webhook as a secret.** In the repo: *Settings → Secrets and
   variables → Actions → New repository secret*.

   - Name: `SLACK_WEBHOOK_URL`
   - Value: your `https://hooks.slack.com/services/...` URL

   Do not put it in `config.py` — `config.py` reads it from the environment
   precisely so it never lands in git history.

3. **Test before scheduling.** Go to *Actions → arXiv quant-ph digest → Run
   workflow*. Leave **dry_run** checked: it prints the Block Kit payload to the
   job log without posting to Slack. Uncheck it once the output looks right and
   the message lands in the channel.

That's it. The schedule takes over the next weekday morning.

## Announcement timing and retries

The digest reads the [quant-ph RSS issue](https://rss.arxiv.org/rss/quant-ph).
arXiv's [RSS specification](https://info.arxiv.org/help/rss_specifications.html)
defines the channel `pubDate` as the announcement date and identifies each
version and announcement type. Papers are selected by that issue, not by upload
time: an older submission or revision still appears when arXiv announces it.

The DST guard selects either 05:07 UTC (summer) or 06:07 UTC (winter), both
07:07 Berlin, after the expected RSS refresh. A second cron at 08:37 UTC
retries the same issue. GitHub may run either late. If RSS is stale, malformed
or contains items from a different issue, the job exits without posting or
marking the issue covered. A dated, valid empty issue can report no matches.

After Slack accepts the digest, `state.json` records that issue and stores
versioned IDs for deduplication (pruned after eight days). Old state IDs remain
usable, but a legacy run timestamp does not count as issue coverage. Scheduled
and manual live runs both skip a delivered issue. The cache key is unique per
run attempt so retries restore the latest available state.

RSS contains one issue. The same-day catch-up does not recover older days if
both runs miss the feed. Review [arXiv's dated announcements](https://arxiv.org/catchup/quant-ph)
for past dates, or use a saved RSS issue with `--from-file` for a dry-run preview.
This change does not replay old batches or alter Slack delivery settings.

## Two filter notes worth a look

Both are judgement calls in your original config, not bugs — flagging them
because they showed up in testing:

- **`feedforward` in the Synthetic dimensions theme is broad.** In the sample
  render it pulled in *"Fast Nondestructive Readout for High-Clock-Rate Atom
  Array Quantum Processor"* — a neutral-atom hardware paper with no synthetic
  dimension in it. Mid-circuit feedforward is common phrasing in hardware
  papers.
- **`learning` in the Quantum learning theme is very broad**, and the excludes
  (`quantum machine learning`, `qml`, `variational quantum`) only catch some of
  the overflow. Expect general ML-flavoured papers in that bucket.
- Minor: the Squeezed light includes have `squeezing` but not `squeezed` on its
  own, so *"arbitrarily squeezed thermal noise"* only matched via `quadrature`.
  Adding `squeezed` would widen it.

## Running locally

```bash
uv sync --locked
uv run --locked python test_digest.py
uv run --locked python digest.py --dry-run --from-file fixtures/rss_quant-ph.xml
# Preview the current issue without posting:
uv run --locked python digest.py --dry-run
```

The live digest reads `ARXIV_RSS_URL` (defaults to quant-ph),
`INCLUDE_REPLACEMENTS` (on by default) and `SLACK_WEBHOOK_URL`.
Themes and the watched-author list are at the top of `digest.py`.
