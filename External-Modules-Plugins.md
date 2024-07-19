You can add external modules/plugins to walker, f.e:

```json
  "external": [
    {
      "name": "calc",
      "prefix": "=",
      "src": "node /home/andrej/dotfiles/walker/.config/walker/plugins/rink/script.cjs"
    }
```

The definition for a module is:

```go
type Module struct {
	Prefix            string `json:"prefix,omitempty"` // prefix for module
	Name              string `json:"name,omitempty"` // module name
	SrcOnce           string `json:"src_once,omitempty"` // cmd that will run on start
	SrcOnceRefresh    string `json:"src_once_refresh,omitempty"` // set to avoid potentially stale data when running as service
	Src               string `json:"src,omitempty"` // cmd that will be run on input
	Cmd               string `json:"cmd,omitempty"` // cmd that will be run on selection
	CmdAlt            string `json:"cmd_alt,omitempty"` // cmd that will be run on alt+enter
    CmdToScript       bool   `json:"cmd_to_script,omitempty"` // will create content of `cmd` as bash script to be used
    CmdAltToScript    bool   `json:"cmd_alt_to_script,omitempty"` // equivalent for cmd_alt
	SpecialLabel      string `json:"special_label,omitempty"` // special label for activation mode
	History           bool   `json:"history,omitempty"` // include in history or not
	SwitcherExclusive bool   `json:"switcher_exclusive,omitempty"` // module only available via switcher
        Terminal          bool   `json:"terminal,omitempty"` // run commands from module in terminal
}
```

The definition for an entry, f.e. if you return your own results, is:

```go
type Entry struct {
	Label            string       `json:"label,omitempty"`
	Sub              string       `json:"sub,omitempty"`
	Exec             string       `json:"exec,omitempty"`
	RawExec          []string     `json:"raw_exec,omitempty"`
	Terminal         bool         `json:"terminal,omitempty"`
	Piped            Piped        `json:"piped,omitempty"`
	Icon             string       `json:"icon,omitempty"`
	IconIsImage      bool         `json:"icon_is_image,omitempty"`
	DragDrop         bool         `json:"drag_drop,omitempty"`
	DragDropData     string       `json:"drag_drop_data,omitempty"`
	Image            string       `json:"image,omitempty"`
	HideText         bool         `json:"hide_text,omitempty"`
	Categories       []string     `json:"categories,omitempty"`
	Searchable       string       `json:"searchable,omitempty"`
	MatchFields      int          `json:"match_fields,omitempty"`
	Class            string       `json:"class,omitempty"`
	History          bool         `json:"history,omitempty"`
	Matching         MatchingType `json:"matching,omitempty"`
	RecalculateScore bool         `json:"recalculate_score,omitempty"`
	ScoreFinal       float64      `json:"score_final,omitempty"`
	ScoreFuzzy       float64      `json:"score_fuzzy,omitempty"`
	Used             int          `json:"-"`
	DaysSinceUsed    int          `json:"-"`
	SpecialLabel     string       `json:"special_label,omitempty"`
	LastUsed         time.Time    `json:"-"`
}
```

Example Plugin: https://github.com/abenz1267/walker/blob/master/rink.example.plugin.cjs

You can also add external modules without writing a plugin, f.e.:

```json
{
  "name": "filesystem",
  "prefix": "/",
  "src": "fd --base-directory /home/andrej/ %TERM%",
  "cmd": "xdg-open file:///home/andrej/%RESULT%"
}
```

This will execute `src` on input, take the result and transform the `cmd` accordingly. So in that example selecting an entry will run the `cmd`, in this case f.e. `xdg-open file:///home/andrej/somefile.md`.

The result needs to be a line-separated list. `fd` returns a line-separated list of results it found. Walker will create an entry for every resulting item.

**If you don't need to run the src on input, use `src_once`. This will load and cache the output on start.**


**IMPORTANT**

If `src` doesn't contain `%TERM%` the input will be passed to the src via stdin.

If `cmd` doesn't contain `%RESULT%` the result will be passed to the cmd via stdin.