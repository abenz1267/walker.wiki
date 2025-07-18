You can extend Walker by adding a plugin to `plugins` in your config.

```go
type Plugin struct {
	GeneralModule    `koanf:",squash"`
	Cmd              string            `koanf:"cmd"`
	CmdAlt           string            `koanf:"cmd_alt"`
	Entries          []util.Entry      `koanf:"entries"`
	LabelColumn      int               `koanf:"label_column"`
	Matching         util.MatchingType `koanf:"matching"`
	RecalculateScore bool              `koanf:"recalculate_score,omitempty"`
	ResultColumn     int               `koanf:"result_column"`
	Separator        string            `koanf:"separator"`
	Src              string            `koanf:"src"`
	SrcOnce          string            `koanf:"src_once"`
	Terminal         bool              `koanf:"terminal"`
	Parser           string            `koanf:"parser"`
	KvSeparator      string            `koanf:"kv_separator"`
	Output           bool              `koanf:"output"`
	Keywords         []string          `koanf:"keywords"`
}

type Entry struct {
	Categories        []string     `mapstructure:"categories,omitempty" json:"categories,omitempty"`
	Class             string       `mapstructure:"class,omitempty" json:"class,omitempty"`
	DragDrop          bool         `mapstructure:"drag_drop,omitempty" json:"drag_drop,omitempty"`
	DragDropData      string       `mapstructure:"drag_drop_data,omitempty" json:"drag_drop_data,omitempty"`
	Env               []string     `mapstructure:"env,omitempty" json:"env,omitempty"`
	Exec              string       `mapstructure:"exec,omitempty" json:"exec,omitempty"`
	ExecAlt           string       `mapstructure:"exec_alt,omitempty" json:"exec_alt,omitempty"`
	HideText          bool         `mapstructure:"hide_text,omitempty" json:"hide_text,omitempty"`
	Icon              string       `mapstructure:"icon,omitempty" json:"icon,omitempty"`
	Image             string       `mapstructure:"image,omitempty" json:"image,omitempty"`
	InitialClass      string       `mapstructure:"initial_class,omitempty" json:"initial_class,omitempty"`
	Label             string       `mapstructure:"label,omitempty" json:"label,omitempty"`
	MatchFields       int          `mapstructure:"match_fields,omitempty" json:"match_fields,omitempty"`
	MatchedLabel      string       `mapstructure:"matched_label,omitempty" json:"matched_label,omitempty"`
	MatchedSub        string       `mapstructure:"matched_sub,omitempty" json:"matched_sub,omitempty"`
	Matching          MatchingType `mapstructure:"matching,omitempty" json:"matching,omitempty"`
	Path              string       `mapstructure:"path,omitempty" json:"path,omitempty"`
	Prefer            bool         `mapstructure:"prefer,omitempty" json:"prefer,omitempty"`
	RecalculateScore  bool         `mapstructure:"recalculate_score,omitempty" json:"recalculate_score,omitempty"`
	ScoreFinal        float64      `mapstructure:"score_final,omitempty" json:"score_final,omitempty"`
	ScoreFuzzy        float64      `mapstructure:"score_fuzzy,omitempty" json:"score_fuzzy,omitempty"`
	Searchable        string       `mapstructure:"searchable,omitempty" json:"searchable,omitempty"`
	Searchable2       string       `mapstructure:"searchable2,omitempty" json:"searchable2,omitempty"`
	Sub               string       `mapstructure:"sub,omitempty" json:"sub,omitempty"`
	Terminal          bool         `mapstructure:"terminal,omitempty" json:"terminal,omitempty"`
	TerminalTitleFlag string       `mapstructure:"terminal_title_flag,omitempty" json:"terminal_title_flag,omitempty"`
	Value             string       `mapstructure:"value,omitempty" json:"value,omitempty"`
}
```
External plugins can return either: json or lines of k/v pairs.

Example for a plugin calling an external command with json:

```toml
[[plugins]]
name = "pictures"
prefix = ""
src = "node ~/dotfiles/walker/.config/walker/plugins/images/script2.cjs"
switcher_only = true
theme = "basic_with_pictures"
theme_base = ["samurai"]
parser = "kv"
```

where `script.cjs` would contain:

```javascript
const fs = require("node:fs");
const path = require("node:path");

const folderPath = "/home/andrej/Pictures";

const isFile = (fileName) => {
  return fs.lstatSync(fileName).isFile();
};

const res = fs
  .readdirSync(folderPath)
  .map((fileName) => {
    return path.join(folderPath, fileName);
  })
  .filter(isFile);

res.forEach((i) => {
  console.log(
    `image=${i};label=${i};exec=xdg-open ${i};exec_alt=wl-copy < ${i};drag_drop=true;drag_drop_data=${i};class=pic;matching=1;`,
  );
});
```

You can also create plugins without calling any external:

```toml
[[plugins]]
name = "kill"
prefix = "k:"
src_once = "ps -u $USER -o comm= | sort -u"
cmd = "pkill -f %RESULT%"
```

This will call `src_once` and cache the result. This input will be used to generate the entries for Walker. On activation `cmd` will be run.

`cmd` and `cmd_alt` can contain `%RESULT%`, which will be expanded to the result. 
`src` and `src_once` can contain `%TERM%`, which will be expanded to the search-term.

If not specified, stdin/out will be used.

## Example: Power Menu
```toml
[[plugins]]
keep_sort = false
name = "power"
placeholder = "Power"
recalculate_score = true
show_icon_when_single = true
switcher_only = true

[[plugins.entries]]
exec = "shutdown now"
icon = "system-shutdown"
label = "Shutdown"

[[plugins.entries]]
exec = "reboot"
icon = "system-reboot"
label = "Reboot"

[[plugins.entries]]
exec = "playerctl --all-players pause & hyprlock"
icon = "system-lock-screen"
label = "Lock Screen"
```

## Example: Calculator

```json
    {
      "name": "calc",
      "prefix": "=",
      "src": "NO_COLOR=\"true\" rink",
      "cmd": "wl-copy",
      "matching": 1
    }
```

## Single-File Plugins

Plugins can also be placed in `~/.config/walker/plugins`, f.e:

```bash
#!/bin/bash

info() {
    echo 'placeholder = "Wallpapers"
name = "wallpapers"
switcher_only = true
parser = "kv"
src_once = "yes"
theme = "wallpapers"
theme_base = ["samurai"]'
}

entries() {
Sel=$(find -L "/home/andrej/Documents/ArchInstall/wallpapers/" -type f \( -iname "*.jpg" -o -iname "*.jpeg" -o -iname "*.png" -o -iname "*.gif" -o -iname "*.webp" \))

while IFS= read -r path; do
    echo "label=${path##*/};exec=swww img $path -t none;wal -t -s -i $path && killall -SIGUSR2 waybar && swaync-client -rs;image=$path;recalculate_score=true;value=$path"
done <<< "$Sel"
}

# Main script execution
case "$1" in
    info)
        info
        ;;
    entries)
        entries
        ;;
    *)
        echo "Usage: $0 {info|entries}"
        exit 1
        ;;
esac
```

This can be anything executable, or Javasript or Lua. It just needs to provide 2 functions: `info` and `entries`. So `yourplugin info` and `yourplugin entries`.