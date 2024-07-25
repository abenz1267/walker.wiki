Description about specific modules will be found in their according sub-section

## Applications

```go
type Applications struct {
	GeneralModule `mapstructure:",squash"`
	Cache         bool `mapstructure:"cache"` // cache desktop entries or not
	Actions       bool `mapstructure:"actions"` // include desktop actions or not
	PrioritizeNew bool `mapstructure:"prioritize_new"` // if set, will put newly installed apps (<5min ago) on top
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
}
```

## Finder

```go
type Finder struct {
	GeneralModule `mapstructure:",squash"`
}
```

## Hyprland

```go
type Hyprland struct {
	GeneralModule       `mapstructure:",squash"`
	ContextAwareHistory bool `mapstructure:"context_aware_history"` // if set, the history will be further prioritized based on the currently open window. Window open => less priority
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
	Engines       []string `mapstructure:"engines"`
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

