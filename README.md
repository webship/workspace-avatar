# @webship.co/workspace-avatar

<!-- links:start -->
**Links:** [npm](https://www.npmjs.com/package/@webship.co/workspace-avatar) · [GitHub](https://github.com/webship/workspace-avatar) · [Issues](https://github.com/webship/workspace-avatar/issues) · [Releases](https://github.com/webship/workspace-avatar/releases) · [Docs](https://webship.co/docs/webship-workspace/1.0.x/plugins/avatar) · [Webship Workspace](https://webship.co/docs/webship-workspace/1.0.x)
<!-- links:end -->

The **Avatars** workspace of the [Webship Workspace](https://github.com/webship/workspace) dashboard:
the `avatars/` folder (type `code`), its settings file (`core/config/workspace.avatars.settings.yml`),
its commands and its docs, as a plugin.

## Install

```bash
cd ~/workspace
bash core/scripts/plugins.sh --require @webship.co/workspace-avatar
bash core/scripts/plugins.sh --activate avatar --with-needs     # puts `avatars` on the workspaces list of settings.yml
bash core/scripts/plugins.sh --install avatar      # the folder, its settings file (once), its commands, its docs (once)
```

Or the same steps with the core's command line, from the workspace: `webship-workspace plugin require avatar --with-needs`, then `plugin activate`, `plugin install` (and `plugin configure`) with the same name.

The settings file and the docs are placed once and never overwritten: they hold what you put there.
`--deactivate` takes the workspace off the list; the folder and its content stay.

## What it needs

The AI items land in the four AI folders, so the manifest needs them (`needs`): `ai-agents`, `ai-skills`, `ai-commands`, `ai-prompts`. `--activate avatar` and `--install avatar` stop while one is missing and name it; with `--with-needs` they are required, activated and installed first.

## The AI items

The plugin carries its own AI items (`ai/` in the package, the manifest's `ai` block), written for the work this folder is for. `--install` places each one in the workspace folder of its kind, when that folder is an active workspace folder; `--uninstall` removes them, and keeps one that was edited in its folder.

| Item | Kind | Lands in | What it is for |
| --- | --- | --- | --- |
| `avatars-character-maker` | Agent | `ai-agents/avatars-character-maker.md` | Builds and furnishes a talking AI character in `avatars/`: the project, its characters (body, voice, persona), its voices, the agent that is its mind; records every licence, spends no credits unasked |
| `avatars-workflow` | Skill | `ai-skills/avatars-workflow/` | How work is done in `avatars/`: what may be used, the project, a voice, the character, its mind; every command with its flags, the `avatar` settings keys |
| `/avatars-add-character` | Command | `ai-commands/avatars-add-character.md` | `/avatars-add-character <project> <id> <name> [model]`: checks the project and the licence of the body, adds the character with a free voice and says what it used |
| `avatars-build-a-character` | Prompt | `ai-prompts/avatars-build-a-character.md` | A new session that builds a talking AI character: a body it may use, a free voice and a mind |

From its folder an item is installed into the AI CLI (Claude Code by default) like any other: the folder's page on the dashboard, or `bash cmd-tools-ai-items.sh <name> --install` in the AI folder (`--to dev/<project>` for one project). A prompt is not installed: the New screen form lists it as the start of a new session. The body of every item is plain Markdown any AI CLI can follow; Claude Code is the default shape (the frontmatter, the launch line of a prompt). Every command, flag, settings key and path an item names is checked by `tests/items.test.ts`; the shape of the items is the one of the reference, [`docs/plugin-items-pattern.md` of the WordPress plugin](https://github.com/webship/workspace-wordpress/blob/1.0.x/docs/plugin-items-pattern.md).

## The commands

| Command |
| --- |
| `cmd-avatar-project.sh` |
| `cmd-tools-avatar-agent.sh` |
| `cmd-tools-avatar-catalog.sh` |
| `cmd-tools-avatar-character.sh` |
| `cmd-tools-avatar-voice.sh` |
| `cmd-tools-avatar-speech.sh` |
| `cmd-tools-reclaim.sh` |
| `cmd-tools-remove.sh` |
| `cmd-tools-screen.sh` |

The bash functions these commands call live in the dashboard's `core/scripts/functions`, except
`cmd-tools-avatar-speech.sh`, whose functions and arguments ship here (`scripts/`).

## Characters in the AI Assistant

Every character of an avatar project in `avatars/` is offered as the assistant's avatar beside the
Druplicon, with its model, its moves, its agent and its free voice read from its project at run time and
never copied into the dashboard (the base after 1.0.10). The character file, a project's own moves and
how to have a new move written: [docs/characters.md](docs/characters.md).

## The board

The assistant's board becomes a working board: shapes, text, pictures, moving and erasing, pages, four
looks, a PNG to download and **To the workspace** (`designs/boards/`). It stays in the browser until
someone saves it. The tools and what is kept where: [docs/board.md](docs/board.md).

## The camera

Show the assistant something: the camera button in the avatar's tools opens a window with the preview
and **Camera on**; **Look at this** sends one still picture with the next thing you ask, and it is
deleted when the answer comes. Opened only by a press, never recorded, switched by `camera.enabled`.
What goes where: [docs/camera.md](docs/camera.md).

## The reading window

The avatar's reading window gets the sites of this workspace, a page's sections, **Read section**,
**Section to the board**, and for your own sites **Picture to the board** and **Test this site** (the
project's Webship-js tests, through its folder's own testing command). A site out on the web is only
read. What it will and will not do: [docs/browser.md](docs/browser.md).

## What the assistant can do here

The assistant is told, at each turn, what it can do in this workspace for development, testing, design,
video production, audio production and documents: the commands that are in the folders of each role
right now, and the rules that go with them. Nothing is promised that is not there. What it is told on
your machine is at `/fragments/p/avatar/roles`: [docs/roles.md](docs/roles.md).

## Speech for the AI Assistant

Talk to the assistant and hear it answer, speech to speech: Hold to talk, Keep listening (hands-free,
cut at a silence), a live text while you speak, the words sent as your turn, the answer spoken sentence
by sentence, and a conversation that goes on turn after turn. Talk over the voice and it stops to listen;
say "stop" and it ends. English only, free, and switched part
by part in `core/config/plugin.avatar.settings.yml`. With the local models
(`bash avatars/cmd-tools-avatar-speech.sh -a install`) the audio never leaves the machine. How it
works, where the audio goes for each engine, the licences and what was measured: [docs/speech.md](docs/speech.md).

It needs a dashboard that offers the `scripts`, `uploads`, `assistant-answer` and `assistant-ear`
capabilities (the base after 1.0.10); on an older one the folder works and speech is simply not there.

## Languages

The strings this plugin draws are in `i18n/en.json`, written from the sources by the core's extractor, and translated in `i18n/ar.json`, which the manifest's `translations` ships. On a dashboard drawn in Arabic the plugin's menus, pages and settings labels are in Arabic; an older dashboard shows the English text.

After changing a text a person reads, run `WORKSPACE_APP=<core>/core/workspace-app npm run i18n` and add its translation to each catalog: `npm test` fails on a string that is not in the catalogs.

## Sponsor

Webship-js, its step packs, Webship Workspace and its plugins are free and open source. If they help your team, please [sponsor Webship](https://webship.co/sponsor). Sponsorship keeps them working with every new release of the platforms they test.
