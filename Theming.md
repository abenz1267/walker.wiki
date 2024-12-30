Walker has support for custom theming. Themes are separated into 2 files: a layout file and a style file, f.e. "kanagawa.json" and "kanagawa.css". If not present, the default css/layout will be used.

Default themes will be written to `~/.config/walker/themes/` so you can use those for reference.

```go
type UI struct {
	Anchors         *Anchors `mapstructure:"anchors"`
	Fullscreen      *bool    `mapstructure:"fullscreen"`
	IgnoreExclusive *bool    `mapstructure:"ignore_exclusive"`
	Window          *Window  `mapstructure:"window"`

	// internal
	AlignMap        map[string]gtk.Align         `mapstructure:"-"`
	IconSizeMap     map[string]gtk.IconSize      `mapstructure:"-"`
	IconSizeIntMap  map[string]int               `mapstructure:"-"`
	JustifyMap      map[string]gtk.Justification `mapstructure:"-"`
	OrientationMap  map[string]gtk.Orientation   `mapstructure:"-"`
	ScrollPolicyMap map[string]gtk.PolicyType    `mapstructure:"-"`
}

func (u *UI) InitUnitMaps() {
	u.AlignMap = make(map[string]gtk.Align)
	u.AlignMap["fill"] = gtk.AlignFill
	u.AlignMap["start"] = gtk.AlignStart
	u.AlignMap["end"] = gtk.AlignEnd
	u.AlignMap["center"] = gtk.AlignCenter
	u.AlignMap["baseline"] = gtk.AlignBaseline
	u.AlignMap["baseline_fill"] = gtk.AlignBaselineFill
	u.AlignMap["baseline_center"] = gtk.AlignBaselineCenter

	u.IconSizeIntMap = make(map[string]int)
	u.IconSizeIntMap["inherit"] = -1
	u.IconSizeIntMap["normal"] = 16
	u.IconSizeIntMap["large"] = 32
	u.IconSizeIntMap["larger"] = 64
	u.IconSizeIntMap["largest"] = 128

	u.IconSizeIntMap = make(map[string]int)
	u.IconSizeIntMap["inherit"] = -1
	u.IconSizeIntMap["normal"] = 16
	u.IconSizeIntMap["large"] = 32

	u.JustifyMap = make(map[string]gtk.Justification)
	u.JustifyMap["left"] = gtk.JustifyLeft
	u.JustifyMap["right"] = gtk.JustifyRight
	u.JustifyMap["center"] = gtk.JustifyCenter
	u.JustifyMap["fill"] = gtk.JustifyFill

	u.OrientationMap = make(map[string]gtk.Orientation)
	u.OrientationMap["horizontal"] = gtk.OrientationHorizontal
	u.OrientationMap["vertical"] = gtk.OrientationVertical

	u.ScrollPolicyMap = make(map[string]gtk.PolicyType)
	u.ScrollPolicyMap["never"] = gtk.PolicyNever
	u.ScrollPolicyMap["always"] = gtk.PolicyAlways
	u.ScrollPolicyMap["automatic"] = gtk.PolicyAutomatic
	u.ScrollPolicyMap["external"] = gtk.PolicyExternal
}

type Widget struct {
	CssClasses *[]string `mapstructure:"css_classes"`
	HAlign     *string   `mapstructure:"h_align"`
	HExpand    *bool     `mapstructure:"h_expand"`
	Height     *int      `mapstructure:"height"`
	Hide       *bool     `mapstructure:"hide"`
	Margins    *Margins  `mapstructure:"margins"`
	Name       *string   `mapstructure:"name"`
	Opacity    *float64  `mapstructure:"opacity"`
	VAlign     *string   `mapstructure:"v_align"`
	VExpand    *bool     `mapstructure:"h_expand"`
	Width      *int      `mapstructure:"width"`
}

type BoxWidget struct {
	Widget      `mapstructure:",squash"`
	Orientation *string `mapstructure:"orientation"`
	Spacing     *int    `mapstructure:"spacing"`
}

type LabelWidget struct {
	Widget  `mapstructure:",squash"`
	Justify *string  `mapstructure:"justify"`
	XAlign  *float32 `mapstructure:"x_align"`
	YAlign  *float32 `mapstructure:"y_align"`
	Wrap    bool    `mapstructure:"wrap"`
}

type ImageWidget struct {
	Widget    `mapstructure:",squash"`
	IconSize  *string `mapstructure:"icon_size"`
	PixelSize *int    `mapstructure:"pixel_size"`
	Theme     *string `mapstructure:"theme"`
}

type Anchors struct {
	Bottom *bool `mapstructure:"bottom"`
	Left   *bool `mapstructure:"left"`
	Right  *bool `mapstructure:"right"`
	Top    *bool `mapstructure:"top"`
}

type Margins struct {
	Bottom *int `mapstructure:"bottom"`
	End    *int `mapstructure:"end"`
	Start  *int `mapstructure:"start"`
	Top    *int `mapstructure:"top"`
}

type Window struct {
	Widget `mapstructure:",squash"`
	Box    *Box `mapstructure:"box"`
}

type Box struct {
	BoxWidget `mapstructure:",squash"`
	Scroll    *Scroll        `mapstructure:"scroll"`
	AiScroll  AiScroll      `mapstructure:"ai_scroll"`
	Revert    *bool          `mapstructure:"revert"`
	Search    *SearchWrapper `mapstructure:"search"`
}

type AiScroll struct {
	Widget           `mapstructure:",squash"`
	Content          AiWrapper `mapstructure:"content"`
	OverlayScrolling bool      `mapstructure:"overlay_scrolling"`
	HScrollbarPolicy string    `mapstructure:"h_scrollbar_policy"`
	VScrollbarPolicy string    `mapstructure:"v_scrollbar_policy"`
}

type AiWrapper struct {
	Widget `mapstructure:",squash"`
}

type BarWrapper struct {
	BoxWidget `mapstructure:",squash"`
	Position  string          `mapstructure:"position"` // "start", "between" or "end"
	Entry     BarEntryWrapper `mapstructure:"entry"`
}

type BarEntryWrapper struct {
	BoxWidget `mapstructure:",squash"`
	Icon      ImageWidget `mapstructure:"icon"`
	Label     LabelWidget `mapstructure:"label"`
}

type Scroll struct {
	Widget           `mapstructure:",squash"`
	List             *ListWrapper `mapstructure:"list"`
	OverlayScrolling *bool        `mapstructure:"overlay_scrolling"`
	HScrollbarPolicy *string      `mapstructure:"h_scrollbar_policy"`
	VScrollbarPolicy *string      `mapstructure:"v_scrollbar_policy"`
}

type SearchWrapper struct {
	BoxWidget `mapstructure:",squash"`
	Revert    *bool          `mapstructure:"revert"`
	Input     *SearchWidget  `mapstructure:"input"`
	Prompt    PromptWidget  `mapstructure:"prompt"`
	Spinner   *SpinnerWidget `mapstructure:"spinner"`
}

type PromptWidget struct {
	LabelWidget `mapstructure:",squash"`
	Text        string `mapstructure:"text"`
}

type SearchWidget struct {
	Widget `mapstructure:",squash"`
	Icons  *bool `mapstructure:"icons"`
}

type SpinnerWidget struct {
	Widget `mapstructure:",squash"`
}

type ListWrapper struct {
	Widget      `mapstructure:",squash"`
	Item        *ListItemWidget `mapstructure:"item"`
	Grid        bool           `mapstructure:"grid"`
	Orientation *string         `mapstructure:"orientation"`
	MinHeight   *int            `mapstructure:"min_height"`
	MinWidth    *int            `mapstructure:"min_width"`
	MaxHeight   *int            `mapstructure:"max_height"`
	MaxWidth    *int            `mapstructure:"max_width"`
	AlwaysShow  *bool           `mapstructure:"always_show"`
}

type ListItemWidget struct {
	BoxWidget       `mapstructure:",squash"`
	Revert          bool                  `mapstructure:"revert"`
	ActivationLabel ActivationLabelWidget `mapstructure:"activation_label"`
	Icon            ImageWidget           `mapstructure:"icon"`
	Text            TextWrapper           `mapstructure:"text"`
}

type ActivationLabelWidget struct {
	LabelWidget `mapstructure:",squash"`
	Overlay     bool `mapstructure:"overlay"`
}

type TextWrapper struct {
	BoxWidget `mapstructure:",squash"`
	Label     *LabelWidget `mapstructure:"label"`
	Revert    *bool        `mapstructure:"revert"`
	Sub       *LabelWidget `mapstructure:"sub"`
}
```