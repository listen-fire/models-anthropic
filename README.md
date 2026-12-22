# listen-fire module for Anthropic models

You connect a listen-fire program to Anthropic models through this module. This repository is where the module lives: its code is in `modules/models-anthropic`.

Once the modules list has an entry for Anthropic models, you add it to a listen-fire project by name.

```
listen-fire add models=@lf/anthropic
```

`add` finds the module in [the modules list](https://github.com/listen-fire/modules), which records where each module is published and the checksum of every release.

The module may send requests to `api.anthropic.com`. This is `lf.reaches` in `modules/models-anthropic/package.json`.

The module is published as a WebAssembly file to GitHub's container registry, at `ghcr.io/listen-fire/models-anthropic`. This is `publishTo` in `modules/models-anthropic/package.json`. To see what a publish would do before anything is published, build the module with `corepack pnpm build:component` in its folder, then run this from the root folder:

```
listen-fire modules publish modules/models-anthropic --dry-run --to ghcr.io/listen-fire/models-anthropic
```

The dry run prints the module's name and version, the adapter protocol it needs, the hosts it may send requests to, and the size and checksum of its file. It publishes nothing.

The module fills the host role `models`, so it is written `models=@lf/anthropic` wherever a module's name is typed.

A release becomes addable by name when its line is in the modules list. [CONTRIBUTING.md](CONTRIBUTING.md) says how, and how to fix the module.
