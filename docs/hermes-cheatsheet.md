# Hermes command cheatsheet

Already have Hermes installed? Try one named profile from the repository root.
For other runtimes, follow [Setup paths A–C](../SETUP.md).

## Install and start a persona

Check which names are taken with `hermes profile list`. Skip creation if
`shinon` already exists.

```sh
hermes profile create shinon
hermes profile show shinon
```

Open the profile directory shown by Hermes. Back up any existing `SOUL.md`,
then copy [Shinon's pack](../profiles/shinon/SOUL.md) there as `SOUL.md`.
For Japanese, use [the experimental translation](../profiles/shinon/SOUL.ja.md)
with the same destination filename.

```sh
hermes -p shinon model
hermes -p shinon chat
```

Skip the model picker if the profile is already configured. Ask “What do you
handle yourself, and who would help me study?” Expect Shinon to identify
Eugeo. Start a fresh chat after editing the SOUL.

## Route a task

**For a specialist conversation**, repeat the install steps with `eugeo` and
[Eugeo's pack](../profiles/eugeo/SOUL.md). Open `hermes -p eugeo chat` and
paste the handoff yourself. Include the sender and enough context for a
separate session.

> From Shinon to Eugeo — Help a beginner practice fractions. Ask one
> question at a time and wait for an answer.

**For a scoped subtask**, check the host's routes if you have
`advanced-delegation` enabled.

```sh
hermes -p shinon delegation config --show
```

If `model_map` lists `scout`, try asking Shinon “Delegate to scout to find
the setup links in README.md. Report headings and line numbers. Make no edits.”
The route selects a subagent model. It doesn't load a specialist SOUL.
See the [route table](../ARCHITECTURE.md#multi-lineage-delegation-model_map)
and `delegation.backends.model_map` in the [example config](../examples/config.yaml).

## Optional messaging gateway

For a standalone profile, run setup, restrict access to approved senders,
then test in the foreground.

```sh
hermes -p shinon gateway setup
hermes -p shinon gateway run
```

Send a private test message, check the bot's identity and stop with Ctrl+C.
If a [shared gateway](../SETUP.md#path-d--reference-hermes-core-authors-setup)
already serves the profile, use that service and avoid running a second
listener for the same bot. Keep credentials and allowlists private and
grant only the tools needed on each channel.
