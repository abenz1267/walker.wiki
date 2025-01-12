Description about specific modules will be found in their according sub-section

## For all

```go
type GeneralModule struct {
	AutoSelect         bool        `mapstructure:"auto_select"`
	Blacklist          []Blacklist `mapstructure:"blacklist"`
	Delay              int         `mapstructure:"delay"`
	EagerLoading       bool        `mapstructure:"eager_loading"`
	History            bool        `mapstructure:"history"`
	Icon               string      `mapstructure:"icon"`
	KeepSort           bool        `mapstructure:"keep_sort"`
	MinChars           int         `mapstructure:"min_chars"`
	Name               string      `mapstructure:"name"`
	Placeholder        string      `mapstructure:"placeholder"`
	Prefix             string      `mapstructure:"prefix"`
	Refresh            bool        `mapstructure:"refresh"`
	ShowIconWhenSingle bool        `mapstructure:"show_icon_when_single"`
	ShowSubWhenSingle  bool        `mapstructure:"show_sub_when_single"`
	SwitcherOnly       bool        `mapstructure:"switcher_only"`
	Theme              string      `mapstructure:"theme"`
	ThemeBase          []string    `mapstructure:"theme_base"`
	Typeahead          bool        `mapstructure:"typeahead"`
	Weight             int         `mapstructure:"weight"`

	// internal
	HasInitialSetup bool `mapstructure:"-"`
	IsSetup         bool `mapstructure:"-"`
}

type Blacklist struct {
	Regexp string `mapstructure:"regexp"`
	Label  bool   `mapstructure:"label"`
	Sub    bool   `mapstructure:"sub"`

	// internal
	Reg *regexp.Regexp `mapstructure:"-"`
}
```

## Applications

```go
type Applications struct {
	GeneralModule `mapstructure:",squash"`
	Actions       ApplicationActions `mapstructure:"actions"`
	Cache         bool               `mapstructure:"cache"`
	ContextAware  bool               `mapstructure:"context_aware"`
	PrioritizeNew bool               `mapstructure:"prioritize_new"`
	ShowGeneric   bool               `mapstructure:"show_generic"`
}

type ApplicationActions struct {
	Enabled          bool `mapstructure:"enabled"`
	HideCategory     bool `mapstructure:"hide_category"`
	HideWithoutQuery bool `mapstructure:"hide_without_query"`
}
```

## AI

```go
type AI struct {
	GeneralModule `mapstructure:",squash"`
	Anthropic     Anthropic `mapstructure:"anthropic"`
}

type Anthropic struct {
	Model     string   `mapstructure:"model"`
	MaxTokens int      `mapstructure:"max_tokens"`
	Prompts   []Prompt `mapstructure:"prompts"`
}

type Prompt struct {
	Label  string `mapstructure:"label"`
	Prompt string `mapstructure:"prompt"`
}
```

In order to use the AI module, you need a valid Anthropic API key set as an envar `ANTHROPIC_API_KEY`.

You can set various prompts in your config, f.e.:

```json
    "ai": {
      "switcher_only": false,
      "anthropic": {
        "prompts": [
          {
            "label": "Go Dev",
            "prompt": "You are a seasoned Go developer. Keep your answers short and precise."
          },
          {
            "label": "Assistant",
            "prompt": "You are a helpful general assistant. Keep your answers short and precise."
          }
        ]
      }
    },
```

Upon selecting a prompt, you can simply start chatting. See keybinds on the readme.


## Windows

```go
type Windows struct {
	GeneralModule `mapstructure:",squash"`
}
```

## Bookmarks

```go
type Bookmarks struct {
	GeneralModule `mapstructure:",squash"`
	Groups        []BookmarkGroup `mapstructure:"groups"`
	Entries       []BookmarkEntry `mapstructure:"entries"`
}

type BookmarkGroup struct {
	Label            string          `mapstructure:"label"`
	Prefix           string          `mapstructure:"prefix"`
	IgnoreUnprefixed bool            `mapstructure:"ignore_unprefixed"`
	Entries          []BookmarkEntry `mapstructure:"entries"`
}

type BookmarkEntry struct {
	Label    string   `mapstructure:"label"`
	Url      string   `mapstructure:"url"`
	Keywords []string `mapstructure:"keywords"`
}
```

## Clipboard

```go
type Clipboard struct {
	GeneralModule `mapstructure:",squash"`
	ImageHeight   int `mapstructure:"image_height"` // height of images in the clipboard
	MaxEntries    int `mapstructure:"max_entries"` // max. amount of entries
}
```

The `clipboard` module will not work, if Walker isn't run as a service.

## Commands

```go
type Commands struct {
	GeneralModule `mapstructure:",squash"`
}
```

## Custom Commands

```go
type CustomCommands struct {
	GeneralModule `mapstructure:",squash"`
	Commands      []CustomCommand `mapstructure:"commands"`
}

type CustomCommand struct {
	Name     string `mapstructure:"name"`
	Cmd      string `mapstructure:"cmd"`
	CmdAlt   string `mapstructure:"cmd_alt"`
	Terminal bool   `mapstructure:"terminal"`
}
```

## Emojis

```go
type Emojis struct {
	GeneralModule `mapstructure:",squash"`
	ShowUnqualified bool `mapstructure:"show_unqualified"`
}
```

## Finder

```go
type Finder struct {
	GeneralModule   `mapstructure:",squash"`
	IgnoreGitIgnore bool `mapstructure:"ignore_gitignore"`
	Concurrency     int  `mapstructure:"concurrency"`
}
```

## Runner

```go
type Runner struct {
	GeneralModule `mapstructure:",squash"`
	ShellConfig   string   `mapstructure:"shell_config"` // location of your shell config
	Excludes      []string `mapstructure:"excludes"` // exlude from entries
	Includes      []string `mapstructure:"includes"` // exclusive list of entries
	GenericEntry  bool     `mapstructure:"generic_entry"` // display generic entry to run anything
}
```

## SSH

```go
type SSH struct {
	GeneralModule `mapstructure:",squash"`
	HostFile      string `mapstructure:"host_file"`
	ConfigFile    string `mapstructure:"config_file"`
}
```

Usage of a `SSH Host` entry: `<query> <username>`. If you search for `myh root` and select the according entry, `ssh root@myhost.com` will be run.

Usage of `SSH Config` entry: just run it. No username needed, as it's defined in your config.

## Switcher

```go
type Switcher struct {
	GeneralModule `mapstructure:",squash"`
}
```

## Websearch

```go
type Websearch struct {
	GeneralModule `mapstructure:",squash"`
	Entries       []WebsearchEntry `mapstructure:"entries"`
}

type WebsearchEntry struct {
	Name         string `mapstructure:"name"`
	Url          string `mapstructure:"url"`
	Prefix       string `mapstructure:"prefix"`
	SwitcherOnly bool   `mapstructure:"switcher_only"`
}

```

Supported search engines: google, duckduckgo, ecosia and yandex.

## Dmenu

```go
type Dmenu struct {
	GeneralModule `mapstructure:",squash"`
	Separator     string `mapstructure:"separator"` // column separator
	LabelColumn   int    `mapstructure:"label_column"` // column to use as label
}
```

## Symbols

```go
type Symbols struct {
	GeneralModule `mapstructure:",squash"`
	AfterCopy     string `mapstructure:"after_copy"`
}
```

## XDG-Desktop-Portal-Hyprland (xdph) Share Picker

```go
type XdphPicker struct {
	GeneralModule `mapstructure:",squash"`
}
```

To use this as your screen-share-picker, you have to:

```
# <cfg>/hypr/xdph.conf
screencopy {
    custom_picker_binary=/picker/script/location
}
```

where

```
# pickerscript
walker -n --modules xdphpicker
```

and ofc `chmod +x` the script.

## Translation

```go
type Translation struct {
	GeneralModule `koanf:",squash"`
	Providers     []string `koanf:"providers"`
}
```

Right now the only provider is "googlefree". Others might be added in the future.

### Providers
- google (free): `googlefree`
- deepl (free, required api key `DEEPL_AUTH_KEY`): `deeplfree`


### Usage
- `<query>` => translate `<query>` to setup locale
- `<src>><query>` => f.e. `de>hallo` => translate `hallo` to setup locale
- `<query>><dest>` => f.e. `hallo>fr` => translate `hallo` to french
- `<src>><query>><dest>` => f.e. `de>hallo>fr` => translate `hallo` from `de` to `fr`

