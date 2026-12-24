# Agent Map for T3 Code

See every session's side chats and subagents in the sidebar.

![Side chats and nested subagents in the sidebar](previews/agent-map-1.webp)

An unofficial custom frontend based on the T3 Code source code. It is not affiliated with, endorsed by, or maintained by T3 Tools, Inc.

Built from T3 Code 0.1.17.

## Install

```sh
npx t3extensions install https://raw.githubusercontent.com/tzachbon/custom-frontends/main/t3/agent-map.json
```

Then in T3 Code, open **View -> Use Custom Frontend...** and paste the folder the command prints.

## Side chats and subagents in the sidebar

- A chevron opens or closes each session, subagent and group (groups need Thread groups turned on in Settings, Labs). Collapse all and Expand all sit next to the search bar.
- Side chats come first. Click one to open it beside its main chat.
- Subagents sit below in smaller text, nested under the agent that started them, however deep they go.
- Hover a side chat and click the check mark to settle it. To settle all of a chat's side chats at once, right-click the chat and choose "Settle all side chats".
- Settled ones wait behind a count until you click it. Hover a settled side chat there to un-settle it.

![A side chat open beside its main chat](previews/agent-map-2.webp)

The nested subagent list follows a design by [@nathanclark](https://x.com/nathanclark/status/2130445090837704962).

## Workflow runs as a graph

![Workflow graph](previews/agent-map-3.webp)

- Shows each step's status, model and duration, with parallel steps and review rounds grouped.
- Open it with "Show workflows for this chat" in the command palette. "Workflow overview" lists the runs from every chat.
- Reads T3 Code workflow runs, and [Srulik Toolkit](https://github.com/tzachbon/srulik-toolkit) graph runs saved as `run.jsonl` in the chat's folder. When several main chats share a folder, its Srulik Toolkit runs appear only in the overview.

## Build from source

The patch applies to the `v0.1.17` tag of [pingdotgg/t3code](https://github.com/pingdotgg/t3code).

```sh
git clone --depth 1 --branch v0.1.17 https://github.com/pingdotgg/t3code.git
cd t3code
git apply ../patches/agent-map.patch
pnpm install --frozen-lockfile
(cd apps/web && VITE_HTTP_URL= VITE_WS_URL= vp build)
```

Release archives leave out source maps.

## License

[MIT](LICENSE). The original code is copyright T3 Tools Inc.
