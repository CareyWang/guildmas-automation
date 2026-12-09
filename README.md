# Guildmas Automation: Naughty or Nice

A [Factory](https://factory.com) Guildmas "'Twas the Night" automation. Every night (and on demand via
`workflow_dispatch`), a GitHub Actions workflow checks out [CareyWang/sub-web](https://github.com/CareyWang/sub-web),
gathers repo health facts (dependency versions vs. latest, TODO/FIXME markers, recent commits, open PRs and issues),
and runs **Droid** (`droid exec`) to write a festive "Naughty or Nice" report. The report is shown in the job summary
and uploaded as the `naughty-or-nice-report` artifact.

- Trigger: schedule (nightly) + manual dispatch
- Model: BYOK custom model (`gpt-6.2-sol`) via an OpenAI-compatible endpoint; the API key lives in the
  `FACTORY_CUSTOM_API_KEY` Actions secret
- Workflow: [.github/workflows/naughty-or-nice.yml](.github/workflows/naughty-or-nice.yml)
