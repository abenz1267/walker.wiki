Config can be written in toml, json or yaml. On first launch the default config will be written to `~/.config/walker/config.json`. You don't have to configure every value, only the ones you want to overwrite.

If you want the default config to be generated in toml/yaml, do `WALKER_CONFIG_TYPE=toml walker`.

All config options:

```go
type Config struct {
	ActivationMode ActivationMode `mapstructure:"activation_mode"`
	Builtins       Builtins       `mapstructure:"builtins"`
	Disabled       []string       `mapstructure:"disabled"`
	IgnoreMouse    bool           `mapstructure:"ignore_mouse"`
	List           List           `mapstructure:"list"`
	Plugins        []Plugin       `mapstructure:"plugins"`
	Search         Search         `mapstructure:"search"`
	Theme          string         `mapstructure:"theme"`
	ThemeBase      []string       `mapstructure:"theme_base"`
	Terminal       string         `mapstructure:"terminal"`

	// internal
	UI        *UI      `mapstructure:"-"`
	Available []string `mapstructure:"-"`
	IsService bool     `mapstructure:"-"`
}

type Builtins struct {
	Applications   Applications   `mapstructure:"applications"`
	Clipboard      Clipboard      `mapstructure:"clipboard"`
	Commands       Commands       `mapstructure:"commands"`
	CustomCommands CustomCommands `mapstructure:"custom_commands"`
	Dmenu          Dmenu          `mapstructure:"dmenu"`
	Emojis         Emojis         `mapstructure:"emojis"`
	Finder         Finder         `mapstructure:"finder"`
	Runner         Runner         `mapstructure:"runner"`
	SSH            SSH            `mapstructure:"ssh"`
	Switcher       Switcher       `mapstructure:"switcher"`
	Websearch      Websearch      `mapstructure:"websearch"`
	Windows        Windows        `mapstructure:"windows"`
}

type CustomCommands struct {
	GeneralModule `mapstructure:",squash"`
	Commands      []CustomCommand `mapstructure:"commands"`
}

type CustomCommand struct {
	Cmd      string `mapstructure:"cmd"`
	CmdAlt   string `mapstructure:"cmd_alt"`
	Name     string `mapstructure:"name"`
	Terminal bool   `mapstructure:"terminal"`
}

type GeneralModule struct {
	Delay              int      `mapstructure:"delay"`
	EagerLoading       bool     `mapstructure:"eager_loading"`
	History            bool     `mapstructure:"history"`
	ShowIconWhenSingle bool     `mapstructure:"show_icon_when_single"`
	Icon               string   `mapstructure:"icon"`
	KeepSort           bool     `mapstructure:"keep_sort"`
	Name               string   `mapstructure:"name"`
	MinChars           int      `mapstructure:"min_chars"`
	Placeholder        string   `mapstructure:"placeholder"`
	Prefix             string   `mapstructure:"prefix"`
	Refresh            bool     `mapstructure:"refresh"`
	SwitcherOnly       bool     `mapstructure:"switcher_only"`
	Theme              string   `mapstructure:"theme"`
	ThemeBase          []string `mapstructure:"theme_base"`
	Typeahead          bool     `mapstructure:"typeahead"`
	ShowSubWhenSingle  bool     `mapstructure:"show_sub_when_single"`
	Weight             int      `mapstructure:"weight"`

	// internal
	HasInitialSetup bool `mapstructure:"-"`
	IsSetup         bool `mapstructure:"-"`
}

type Finder struct {
	GeneralModule   `mapstructure:",squash"`
	IgnoreGitIgnore bool `mapstructure:"ignore_gitignore"`
	Concurrency     int  `mapstructure:"concurrency"`
}

type Commands struct {
	GeneralModule `mapstructure:",squash"`
}

type Switcher struct {
	GeneralModule `mapstructure:",squash"`
}

type Emojis struct {
	GeneralModule `mapstructure:",squash"`
}

type SSH struct {
	GeneralModule `mapstructure:",squash"`
	ConfigFile    string `mapstructure:"config_file"`
	HostFile      string `mapstructure:"host_file"`
}

type Websearch struct {
	GeneralModule `mapstructure:",squash"`
	Engines       []string `mapstructure:"engines"`
}

type Applications struct {
	GeneralModule `mapstructure:",squash"`
	Actions       bool `mapstructure:"actions"`
	Cache         bool `mapstructure:"cache"`
	PrioritizeNew bool `mapstructure:"prioritize_new"`
	ContextAware  bool `mapstructure:"context_aware"`
}

type Windows struct {
	GeneralModule `mapstructure:",squash"`
}

type ActivationMode struct {
	Disabled bool `mapstructure:"disabled"`
	UseAlt   bool `mapstructure:"use_alt"`
	UseFKeys bool `mapstructure:"use_f_keys"`
	Overlay  bool `mapstructure:"overlay"`
}

type Clipboard struct {
	GeneralModule `mapstructure:",squash"`
	ImageHeight   int `mapstructure:"image_height"`
	MaxEntries    int `mapstructure:"max_entries"`
}

type Dmenu struct {
	GeneralModule `mapstructure:",squash"`
	Separator     string `mapstructure:"separator"`
	LabelColumn   int    `mapstructure:"label_column"`
}

type Runner struct {
	GeneralModule `mapstructure:",squash"`
	Excludes      []string `mapstructure:"excludes"`
	Includes      []string `mapstructure:"includes"`
	ShellConfig   string   `mapstructure:"shell_config"`
	GenericEntry  bool     `mapstructure:"generic_entry"`
}

type Plugin struct {
	GeneralModule  `mapstructure:",squash"`
	Cmd            string            `mapstructure:"cmd"`
	CmdAlt         string            `mapstructure:"cmd_alt"`
	Matching       util.MatchingType `mapstructure:"matching"`
	Src            string            `mapstructure:"src"`
	SrcOnce        string            `mapstructure:"src_once"`
	SrcOnceRefresh bool              `mapstructure:"src_once_refresh"`
	Entries        []util.Entry      `mapstructure:"entries"`
	Terminal       bool              `mapstructure:"terminal"`
}

type Search struct {
	Delay              int    `mapstructure:"delay"`
	ForceKeyboardFocus bool   `mapstructure:"force_keyboard_focus"`
	Placeholder        string `mapstructure:"placeholder"`
}

type List struct {
	Cycle              bool `mapstructure:"cycle"`
	MaxEntries         int  `mapstructure:"max_entries"`
	ShowInitialEntries bool `mapstructure:"show_initial_entries"`
	SingleClick        bool `mapstructure:"single_click"`
}
```