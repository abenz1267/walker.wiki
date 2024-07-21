You can extend Walker by adding a plugin to `plugins` in your config.

```go
type Plugin struct {
	GeneralModule  `mapstructure:",squash"`
	Name           string `mapstructure:"name"`
	SrcOnce        string `mapstructure:"src_once"`
	SrcOnceRefresh bool   `mapstructure:"src_once_refresh"`
	Src            string `mapstructure:"src"`
	Cmd            string `mapstructure:"cmd"`
	CmdAlt         string `mapstructure:"cmd_alt"`
	Terminal       bool   `mapstructure:"terminal"`
}

type GeneralModule struct {
	Placeholder  string `mapstructure:"placeholder"`
	SpecialLabel string `mapstructure:"special_label"`
	Prefix       string `mapstructure:"prefix"`
	SwitcherOnly bool   `mapstructure:"switcher_only"`
	IsSetup      bool   `mapstructure:"-"`
}
```

Example for a plugin calling an external command:

```json
    {
      "name": "calc",
      "prefix": "=",
      "src": "node ~/somewhere/script.cjs %TERM%"
    },
```

where `script.cjs` would contain:

```javascript
"use strict";
const os = require("os");

const args = process.argv.slice(2);
const term = args.join(" ");

if (term.length < 3) {
  console.log([]);
  return;
}

const { spawnSync } = require("child_process");
const { stderr } = require("process");
const ls = spawnSync("rink", [term]);

if (ls.stderr.toString() !== "") {
  return [{}];
}

const res = ls.stdout.toString();
const lines = res.split(os.EOL);

if (lines[1].includes("No such unit")) {
  console.log([]);
  return;
}

if (lines[1].includes("Expected")) {
  console.log([]);
  return;
}

console.log(
  JSON.stringify([
    {
      label: lines[1],
      sub: "rink",
      exec: `echo '${lines[1]}' | wl-copy`,
      class: "calc",
      matching: 1,
    },
  ]),
);
```

You can also create plugins without calling any external:

```json
    {
      "name": "nvim",
      "prefix": "~",
      "terminal": true,
      "src_once": "ls -1a ~/.local/share/nvim/sessions",
      "src_once_refresh": true,
      "cmd": "nvim -S ~/.local/share/nvim/sessions/%RESULT%"
    }
```

This will call `src_once` and cache the result. This input will be used to generate the entries for Walker. On activation `cmd` will be run.

`cmd` and `cmd_alt` can contain `%RESULT%`, which will be expanded to the result. 
`src` and `src_once` can contain `%TERM%`, which will be expanded to the search-term.

If not specified, stdin/out will be used.