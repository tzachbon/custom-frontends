# Custom frontends for T3 Code

- [Voice Call](#voice-call): talk to any chat out loud.
- [Agent Map](#agent-map): see every session's side chats and subagents in the sidebar.

These are two separate frontends, and T3 Code runs one at a time. Both are unofficial and based on the T3 Code source code. They are not affiliated with, endorsed by, or maintained by T3 Tools, Inc.

Built from T3 Code 0.1.18. If you are still on 0.1.17, the same commands install the build for it.

After installing one, open **View -> Use Custom Frontend...** in T3 Code and paste the folder the command prints. On Windows and Linux, tap **Alt** to show the menu.

A custom frontend runs with your T3 Code permissions: it can read your chats and run commands. The full source of both is in [patches](patches), so you can read it first.

### Go back to the normal T3 Code

Choose **View -> Restore Bundled Frontend**. Your chats stay as they are. The menu works even if the custom page is blank.

### When T3 Code updates

Each build is made for one T3 Code version. After T3 Code updates, run:

```sh
npx t3extensions update
```

If there is no build for your version yet, go back to the normal T3 Code until there is one. Found something broken? [Open an issue](https://github.com/tzachbon/t3code-custom-frontends/issues).

## Voice Call

![A voice call from the first click to the finished change](previews/voice-call.gif)

```sh
npx t3extensions install https://raw.githubusercontent.com/tzachbon/t3code-custom-frontends/main/t3/voice-call.json
```

- Click the sound wave in the message box and start talking, in a new chat or an open one. The voice greets you first.
- Ask what happened in the chat, or ask for work. The voice speaks as that chat's own agent, Codex or Claude, which does the work and tells you when it's done.
- Drag the call anywhere in the chat. Double-click it to send it back. With the keyboard, focus the character and use the arrow keys.
- Mute your microphone and the agent's voice separately. Captions stay on.
- The call stays with the chat you started it in, even when you open another one.

You need Node.js and a Codex CLI signed in with ChatGPT on the same PC. The sound comes from OpenAI's voice model. Your voice, the chat's recent messages and its project, branch, plan and latest steps go to OpenAI, even in Claude chats. It uses an experimental part of Codex, so a Codex update can break it. The voice can't approve actions or answer on-screen questions for you.

The character is adapted from [Particle Agent](https://21st.dev/@movin/components/particle-agent) by Ahmed Raza ([movin.design](https://movin.design), [@movindesign_](https://x.com/movindesign_)), MIT License.

## Agent Map

![Side chats and nested subagents in the sidebar](previews/agent-map-1.webp)

```sh
npx t3extensions install https://raw.githubusercontent.com/tzachbon/t3code-custom-frontends/main/t3/agent-map.json
```

### Side chats and subagents in the sidebar

- A chevron opens or closes each session, subagent and group (groups need Thread groups turned on in Settings, Labs). Collapse all and Expand all sit next to the search bar.
- Side chats come first. Click one to open it beside its main chat. The row of the one you have open is highlighted, like its main chat's.
- Subagents sit below in smaller text, nested under the agent that started them, however deep they go.
- Hover a side chat and click the check mark to settle it. To settle all of a chat's side chats at once, right-click the chat and choose "Settle all side chats".
- Settled ones wait behind a count until you click it. Hover a settled side chat there to un-settle it.

![A side chat open beside its main chat](previews/agent-map-2.webp)

The nested subagent list follows a design by [@nathanclark](https://x.com/nathanclark/status/2130445090837704962).

### Workflow runs as a graph

![Workflow graph](previews/agent-map-3.webp)

- Shows each step's status, model and duration, with parallel steps and review rounds grouped.
- Open it with "Show workflows for this chat" in the command palette. "Workflow overview" lists the runs from every chat.
- Reads T3 Code workflow runs, and [Srulik Toolkit](https://github.com/tzachbon/srulik-toolkit) graph runs saved as `run.jsonl` in the chat's folder. When several main chats share a folder, its Srulik Toolkit runs appear only in the overview.

## Build from source

Each patch applies to the `v0.1.18` tag of [pingdotgg/t3code](https://github.com/pingdotgg/t3code). The patches for 0.1.17 are [here](https://github.com/tzachbon/t3code-custom-frontends/tree/23912c1/patches).

```sh
git clone --depth 1 --branch v0.1.18 https://github.com/pingdotgg/t3code.git
cd t3code
git apply ../patches/agent-map.patch # or voice-call.patch
pnpm install --frozen-lockfile
(cd apps/web && VITE_HTTP_URL= VITE_WS_URL= vp build)
```

Release archives leave out source maps.

## License

[MIT](LICENSE). The original code is copyright T3 Tools Inc. The Particle Agent character is copyright Ahmed Raza, MIT License.
