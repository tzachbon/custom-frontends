# Custom frontends for T3 Code

Two unofficial custom frontends based on the T3 Code source code. They are not affiliated with, endorsed by, or maintained by T3 Tools, Inc.

Both are built from T3 Code 0.1.17. T3 Code runs one custom frontend at a time.

## Side Chats

Lists each session's side chats and subagents under it in the sidebar.

![Side Chats](previews/side-chats-1.webp)

- Side chats come first. Click one to open it beside its main chat.
- Subagents sit below in smaller text, nested under the agent that started them.
- Settled ones wait behind a count until you click it.
- Collapse all and Expand all sit next to the search bar.

The nested subagent list follows a design by [@nathanclark](https://x.com/nathanclark/status/2130445090837704962).

## Workflow Graphs

Draws a chat's workflow runs as a graph in the right panel.

![Workflow Graphs](previews/workflow-graphs-2.webp)

- Shows each step's status, model and duration, with parallel steps and review rounds grouped.
- Open it with "Show workflows for this chat" in the command palette. "Workflow overview" lists the runs from every chat.
- Reads T3 Code workflow runs, and [Srulik Toolkit](https://github.com/tzachbon/srulik-toolkit) graph runs saved as `run.jsonl` in the chat's folder.

## Build from source

Each patch applies to the `v0.1.17` tag of [pingdotgg/t3code](https://github.com/pingdotgg/t3code).

```sh
git clone --depth 1 --branch v0.1.17 https://github.com/pingdotgg/t3code.git
cd t3code
git apply ../patches/side-chats.patch
pnpm install --frozen-lockfile
(cd apps/web && VITE_HTTP_URL= VITE_WS_URL= vp build)
```

Release archives leave out source maps.

## License

[MIT](LICENSE). The original code is copyright T3 Tools Inc.
