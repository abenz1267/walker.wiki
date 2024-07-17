This is a list of all available configuration values in json (incl. examples):

```json
{
  "placeholder": "Search...", // Placeholder-Text displayed in the input
  "ignore_mouse": false, // ignore mouse interactions like hover and clicks
  "terminal": "foot", // terminal cmd to use
  "force_keyboard_focus": true, // as it says
  "shell_config": "/home/andrej/.zshrc", // location of your shell's configuration file
  "ssh_host_file": "", // location of your ssh-host file, defaults to `~/.ssh/known_hosts`
  "enable_typeahead": false, // enables the typeahead functionality
  "show_initial_entries": true, // show application entries without any input
  "disable_up_history": false, // disable history when pressing up-arrow in top position
  "fullscreen": false, // make walker fullscreen
  "scrollbar_policy": "automatic", // GTK scrollbar policy: never, always, automatic, external
  "websearch": {
   "engines": ["google", "duckduckgo", "ecosia", "yandex"]
  },
  "hyprland": {
    "context_aware_history": false // consider open windows when calculating score. open window => lower score
  },
  "special_labels": {
    "discord;internet messenger": "1", // Format for custom special labels is: `"<entry label>;<entry sub>": "<special label>"`.
  },
  "applications": {
    "enable_cache": false, // cache parsed desktop files.
    "ignore_actions": false,
  },
  "activation_mode": {
    "disabled": false, // disable mode altogether
    "use_f_keys": false, // use F-Keys instead of letters for labels
    "use_alt": false // use alt instead of ctrl to start AM
  },
  "search": {
    "delay": 0, // debounce in milliseconds
    "hide_icons": false, // hide icons
    "margin_spinner": 10, // margin of the spinner in px
    "hide_spinner": false // hide the spinner
  },
  "runner": {
    "excludes": ["rm"], // array of cmds to be exluded from the runner
    "includes": ["shutdown", "htop"] // exclusive list of cmds for the runner
  },
  "clipboard": {
    "max_entries": 10, // max amount of clipboard history entries
    "image_height": 300 // img height in px
  },
  "align": {
    "ignore_exlusive": true,
    "width": 400,
    "horizontal": "center",
    "vertical": "start",
    "anchors": {
      "top": false,
      "left": false,
      "bottom": false,
      "right": false
    },
    "margins": {
      "top": 20,
      "bottom": 0,
      "end": 0,
      "start": 0
    }
  },
  "list": {
    "height": 300,
    "width": 100,
    "margin_top": 10,
    "always_show": true,
    "hide_sub": false, // hide sub-text of an entry
    "fixed_height": false,
  },
  "orientation": "vertical", // vertical or horizontal
  "icons": {
    "theme": "", // GTK Icon Theme
    "hide": false,
    "size": 28,
    "image_height": 200
  },
  "modules": [
    {
      "name": "runner",
      "prefix": "", // prefix to use the module
      "switcher_exclusive": true, // module is only accessible via the switcher module
    }
  ]
}
```