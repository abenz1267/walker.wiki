Config can be written in toml, json or yaml. On first launch the default config will be written to `~/.config/walker/config.json`. You don't have to configure every value, only the ones you want to overwrite.

If you want the default config to be generated in toml/yaml, do `WALKER_CONFIG_TYPE=toml walker`.

All config options:

```go
type Config struct {
	ActivationMode      ActivationMode `mapstructure:"activation_mode"`
	AsWindow            bool           `mapstructure:"as_window"`
	Bar                 Bar            `mapstructure:"bar"`
	Builtins            Builtins       `mapstructure:"builtins"`
	CloseWhenOpen       bool           `mapstructure:"close_when_open"`
	DisableClickToClose bool           `mapstructure:"disable_click_to_close"`
	Keys                Keys           `mapstructure:"keys"`
	Disabled            []string       `mapstructure:"disabled"`
	Events              Events         `mapstructure:"events"`
	ForceKeyboardFocus  bool           `mapstructure:"force_keyboard_focus"`
	HotreloadTheme      bool           `mapstructure:"hotreload_theme"`
	IgnoreMouse         bool           `mapstructure:"ignore_mouse"`
	AppLaunchPrefix     string         `mapstructure:"app_launch_prefix"`
	List                List           `mapstructure:"list"`
	Locale              string         `mapstructure:"locale"`
	Monitor             string         `mapstructure:"monitor"`
	Plugins             []Plugin       `mapstructure:"plugins"`
	Search              Search         `mapstructure:"search"`
	Terminal            string         `mapstructure:"terminal"`
	TerminalTitleFlag   string         `mapstructure:"terminal_title_flag"`
	Theme               string         `mapstructure:"theme"`
	ThemeBase           []string       `mapstructure:"theme_base"`
	Timeout             int            `mapstructure:"timeout"`
}

type Keys struct {
	AcceptTypeahead     string              `mapstructure:"accept_typeahead"`
	ActivationModifiers ActivationModifiers `mapstructure:"activation_modifiers"`
	TriggerLabels       string              `mapstructure:"trigger_labels"`
	Ai                  AiKeys              `mapstructure:"ai"`
	Close               string              `mapstructure:"close"`
	Next                string              `mapstructure:"next"`
	Prev                string              `mapstructure:"prev"`
	RemoveFromHistory   string              `mapstructure:"remove_from_history"`
	ResumeQuery         string              `mapstructure:"resume_query"`
	ToggleExactSearch   string              `mapstructure:"toggle_exact_search"`
}

type ActivationModifiers struct {
	KeepOpen  string `mapstructure:"keep_open"`
	Alternate string `mapstructure:"alternate"`
}

type AiKeys struct {
	ClearSession     string `mapstructure:"clear_session"`
	CopyLastResponse string `mapstructure:"copy_last_response"`
	ResumeSession    string `mapstructure:"resume_session"`
	RunLastResponse  string `mapstructure:"run_last_response"`
}

type Bar struct {
	Entries []BarEntry `mapstructure:"entries"`
}

type BarEntry struct {
	Exec   string `mapstructure:"exec"`
	Icon   string `mapstructure:"icon"`
	Label  string `mapstructure:"label"`
	Module string `mapstructure:"module"`
}

type Builtins struct {
	Applications   Applications   `mapstructure:"applications"`
	AI             AI             `mapstructure:"ai"`
	Bookmarks      Bookmarks      `mapstructure:"bookmarks"`
	Calc           Calc           `mapstructure:"calc"`
	Clipboard      Clipboard      `mapstructure:"clipboard"`
	Commands       Commands       `mapstructure:"commands"`
	CustomCommands CustomCommands `mapstructure:"custom_commands"`
	Dmenu          Dmenu          `mapstructure:"dmenu"`
	Emojis         Emojis         `mapstructure:"emojis"`
	Finder         Finder         `mapstructure:"finder"`
	Runner         Runner         `mapstructure:"runner"`
	SSH            SSH            `mapstructure:"ssh"`
	Switcher       Switcher       `mapstructure:"switcher"`
	Symbols        Symbols        `mapstructure:"symbols"`
	Websearch      Websearch      `mapstructure:"websearch"`
	Windows        Windows        `mapstructure:"windows"`
}

type ActivationMode struct {
	Disabled bool   `mapstructure:"disabled"`
	Labels   string `mapstructure:"labels"`
	UseAlt   bool   `mapstructure:"use_alt"`
	UseFKeys bool   `mapstructure:"use_f_keys"`
}

type Search struct {
	Delay           int    `mapstructure:"delay"`
	Placeholder     string `mapstructure:"placeholder"`
	ResumeLastQuery bool   `mapstructure:"resume_last_query"`
}

type List struct {
	Cycle               bool `mapstructure:"cycle"`
	MaxEntries          int  `mapstructure:"max_entries"`
	ShowInitialEntries  bool `mapstructure:"show_initial_entries"`
	SingleClick         bool `mapstructure:"single_click"`
	VisibilityThreshold int  `mapstructure:"visibility_threshold"`
}
```