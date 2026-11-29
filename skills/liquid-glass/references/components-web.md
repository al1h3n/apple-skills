# Every web component, as the showcase writes it

The liquid-rust showcase (`components.html`, source `LiquidRustExample/site/src/gallery/catalog.ts`) is
the reference look. Use a component **exactly as written here**: the same component, the same props,
its default look. Do not restyle it, rebuild it, or swap in a look you prefer ("lens" knob, own
colours, own blur): the defaults are Apple's iOS 27 kit; `mac` (or `size="mac"`) gives the macOS one.
Svelte 5 + `bits-ui-liquid-glass` below; SolidJS (`solid-liquid-glass`) has the same names with
`value` + `onValueChange` instead of `bind:`, and elements instead of snippets.

## Rules that make it look like the showcase

- **One `GlassLayer`** holds the page, with the picture behind the glass in `backdrop`. Engine glass
  only exists inside it; outside, the same components draw with CSS.
- **Import the CSS once**: `import 'bits-ui-liquid-glass/glass.css'` before your own CSS.
- **The accent**: set `--lg-accent` on `:root` (slider fill, focus ring, prominent buttons); never
  re-colour one component's parts.
- **Change glass with `tuning`**, never with CSS effects of your own (`bits-ui.md` "Tuning";
  `bugs.md` §1). Keep an app's choices in one `looks` module and use them by name.
- **Labels are yours, controls are the kit's**: a settings row is your text + the kit's control
  (`<span>Wi-Fi</span><Switch …/>`), not a restyled control with a label inside.
- **Lucide icons** in snippets and buttons (`@lucide/svelte/icons/<name>`), as the showcase does.
- **Check against the showcase**: open `components.html#<id>` next to your page; same size, knob,
  colours and motion, or you changed something you shouldn't have.

## Index

| Group | Components (id) |
|---|---|
| Foundations | Glass (`glass`), Glass group (`group`), Press, hold and pull (`feel`) |
| Controls | Button (`button`), Switch (`switch`), Slider (`slider`), Segmented control (`segmented`), Stepper (`stepper`), Checkbox and radio (`checkbox`), Text and search fields (`text-field`), Pop-up button (`popup`), Progress and page control (`progress`), Date picker (`calendar`) |
| Bars and navigation | Tab bar (`tab-bar`), Toolbar (`toolbar`), Sidebar (`sidebar`) |
| Surfaces | Menu (`menu`), Menu (Mac) (`mac-menu`), Context menu (`context-menu`), Edit menu (`edit-menu`), Popover (`popover`), Tooltip (`tooltip`), Alert (`alert`), Alert (Mac) (`mac-alert`), Action sheet (`action-sheet`), Sheet (`sheet`), Notification banner (`banner`) |
| Content | List and swipe actions (`list`), Empty state (`empty`), Widgets (`widgets`), Scroll edge (`scroll-edge`) |
| iPhone | Home Screen and Dock (`home-screen`), Control Center (`control-center`), Lock Screen buttons (`lock-screen`), iPad (`ipad`), Zoom navigation (`zoom-navigation`), iPhone Duo (`iphone-duo`) |
| Mac | Desktop, Dock and windows (`desktop`), Spotlight (`spotlight`), Siri (`siri`), Visual Intelligence (`visual-intelligence`), Control Center (Mac) (`mac-control-center`), Menu bar (`menu-bar`), Mac toolbar controls (`mac-controls`) |

## Foundations

### Glass · `glass` · iOS, iPadOS, macOS

Any element as Liquid Glass: Regular for controls and bars, the thicker panel for menus and sheets, Clear over media, the Dock’s thinnest glass.

```svelte
<script lang="ts">
  import { GlassLayer, Glass } from 'bits-ui-liquid-glass';
</script>

<GlassLayer backdrop="/wallpaper.jpg">
  <Glass kind="control" class="chip">Regular</Glass>
  <Glass kind="panel" radius={34}>Panel</Glass>
  <Glass kind="clear" radius={28}>Clear</Glass>
  <Glass kind="dock" radius={38}>Dock</Glass>
</GlassLayer>
```

| Prop | Type | Default | |
|---|---|---|---|
| `kind` | `'control' \| 'panel' \| 'clear' \| 'dock'` | `'control'` | Which glass. |
| `radius` | `number \| 'capsule'` | `the element’s border-radius` | Corner radius in px; continuous corners. |
| `tint` | `string` |  | A colour that tints the glass: the one primary action. |
| `interactive` | `boolean` | `false` | Swells under a press, lights up under the finger, leans after a sliding finger. |
| `legibility` | `'auto' \| 'backdrop' \| 'scheme' \| 'light' \| 'dark'` | `'auto'` | How it picks its light or dark face. |
| `from` | `GlassHandle` |  | Grow out of this glass and return into it (a menu from its button). |
| `tuning` | `TuningName \| MaterialTuning` |  | Changes the kind's material: `thinRim`, `flat`, `deep`, `loupe`, or your own values over the kind's (`bits-ui.md` "Tuning"). Also on `Widget` and the `glass` attachment. |

- Glass is for the layer above content: navigation, controls, surfaces that come and go. Content itself is not glass.
- Clear glass bends what is behind it and barely blurs it (iOS 27 devices), so use it over photos and wallpapers, never over text.
- Small glass turns light or dark with what is behind it; large glass follows the colour scheme.

### Glass group · `group` · iOS, iPadOS, macOS

Glass that sits close together fuses like drops of liquid: buttons sharing a bar, a field and the results that split from it.

```svelte
<script lang="ts">
  import { GlassLayer, GlassGroup, Button } from 'bits-ui-liquid-glass';
</script>

<GlassLayer backdrop="/wallpaper.jpg">
  <GlassGroup spacing={12}>
    <Button symbol aria-label="Back"><ChevronLeft /></Button>
    <Button symbol aria-label="Forward"><ChevronRight /></Button>
    <Button>Share</Button>
  </GlassGroup>
</GlassLayer>
```

| Prop | Type | Default | |
|---|---|---|---|
| `spacing` | `number` | `8` | Distance in px under which two shapes merge; 0 never. |

- Merging is for things that belong together. Press growth never fuses neighbours at normal toolbar spacing (iOS 27).
- Drag a button below toward the others to watch the neck form.

### Press, hold and pull · `feel` · iOS, iPadOS

A pressed control swells by a few points and lights up under the finger; slide off it and it leans after the finger, then springs back.

```svelte
<script lang="ts">
  import { GlassLayer, Button } from 'bits-ui-liquid-glass';
</script>

<GlassLayer design="27">
  <Button size="large">Hold and slide</Button>
</GlassLayer>
```

| Prop | Type | Default | |
|---|---|---|---|
| `design` | `'26' \| '27'` | `'27'` | On GlassLayer: which release’s look and feel; the latest unless 26 is asked for (its louder motion). |

- iOS 27 grows a 44 pt button by about 5 pt and lets go in 0.2 s. iOS 26 grew it by 15 pt with a bounce: switch on “iOS 26 feel” under the preview.
- With Reduce Motion the glass answers with light only.

## Controls

### Button · `button` · iOS, iPadOS, macOS

Glass buttons for bars and floating actions; filled, gray and plain buttons for content.

```svelte
<script lang="ts">
  import { Button } from 'bits-ui-liquid-glass';
</script>

<Button>Glass</Button>
<Button variant="prominent">Done</Button>
<Button variant="clear" symbol aria-label="Play"><Play /></Button>
<Button variant="filled">Continue</Button>
<Button variant="gray">Cancel</Button>
<Button variant="plain" destructive>Delete</Button>
```

| Prop | Type | Default | |
|---|---|---|---|
| `variant` | `'glass' \| 'prominent' \| 'clear' \| 'filled' \| 'gray' \| 'plain'` | `'glass'` | Glass kinds for bars; flat kinds for content. |
| `size` | `'small' \| 'medium' \| 'large'` | `'medium'` | 28, 34 or 50 pt tall (kit). |
| `symbol` | `boolean` | `false` | Round, for one symbol. |
| `destructive` | `boolean` | `false` | Red. |
| `tint` | `string` |  | Colour of a prominent button; default the accent. |

- One prominent or filled button per screen: the primary action.
- Symbol buttons need an aria-label. A finger target is 44 pt whatever the button’s size.

### Switch · `switch` · iOS, iPadOS, macOS

On or off. Held, the knob lifts into a clear lens you can drag across; let go, it travels to its side.

```svelte
<script lang="ts">
  import { Switch } from 'bits-ui-liquid-glass';
  let checked = $state(true);
</script>

<Switch bind:checked aria-label="Wi-Fi" />
<Switch mac checked aria-label="Show in menu bar" />
```

| Prop | Type | Default | |
|---|---|---|---|
| `checked` | `boolean` | `false` | Bindable in Svelte. |
| `onCheckedChange` | `(checked: boolean) => void` |  | A finger or the keyboard changed it. |
| `mac` | `boolean` | `false` | The Mac’s size and colour. |
| `disabled` | `boolean` | `false` |  |

- iPhone: 64 × 28, green when on. Mac: 54 × 24, the accent when on.
- A quick flick lands where the finger went, even before the knob catches up.

### Slider · `slider` · iOS, iPadOS, macOS

A value along a track. The knob keeps its distance to the finger and lifts into a lens while held; arrow keys work too.

```svelte
<script lang="ts">
  import { Slider } from 'bits-ui-liquid-glass';
  let value = $state(40);
  let rating = $state(3);
</script>

<Slider label="Volume" bind:value pull={1} motionBlur={1 / 60} />
<Slider label="Rating" min={0} max={5} step={1} bind:value={rating} />
```

| Prop | Type | Default | |
|---|---|---|---|
| `value` | `number` | `0` |  |
| `min / max / step` | `number` | `0 / 100 / 1` |  |
| `label` | `string` |  | Required: what it sets. |
| `pull` | `number` | `0.2` | How far the knob follows past an end, as a share of its width. |
| `motionBlur` | `number` | `0` | Exposure of a flung knob in seconds; 1/60 as macOS 27. |
| `onValueCommit` | `(value) => void` |  | The finger let go. |

- Show the value as a number that updates in place, not rolling digits.
- With few steps the knob stops on them; with many it moves freely and the value is rounded.
- Pulled past an end the knob follows, rubber-banded: the further you pull, the further it goes. `pull` sets how far (0.2 of its width by default; about 1 follows the pointer off the track, as macOS 27 does).
- macOS 27 blurs a flung knob along its path for a frame; `motionBlur={1 / 60}` does the same. Never with Reduce Motion.

### Segmented control · `segmented` · iOS, iPadOS, macOS

One of two to five options, all visible. Hold the selection and drag it: it lifts into a lens and slides.

```svelte
<script lang="ts">
  import { Segmented } from 'bits-ui-liquid-glass';
  let value = $state('week');
</script>

<Segmented label="View" bind:value options={[
  { value: 'day', label: 'Day' },
  { value: 'week', label: 'Week' },
  { value: 'month', label: 'Month' }
]} />
```

| Prop | Type | Default | |
|---|---|---|---|
| `options` | `{ value, label, disabled? }[]` |  |  |
| `label` | `string` |  | What the options choose between. |
| `glass` | `boolean` | `false` | The toolbar capsule. |
| `size` | `'regular' \| 'large'` | `'regular'` | 32 or 50 pt tall. |

- In content it is a flat track with a raised white segment; on a glass bar, a glass capsule with a tinted selection.
- For more options or long labels use a pop-up button.

### Stepper · `stepper` · iOS, iPadOS, macOS

A small number changed one step at a time; show the number beside it.

```svelte
<script lang="ts">
  import { Stepper } from 'bits-ui-liquid-glass';
  let value = $state(2);
</script>

<Stepper label="Guests" bind:value min={1} max={8} />
```

| Prop | Type | Default | |
|---|---|---|---|
| `value / min / max / step` | `number` |  |  |
| `label` | `string` |  | Required: names both buttons. |

- Kit: 92 × 32, two 46 pt halves with a separator.

### Checkbox and radio · `checkbox` · macOS

Independent choices and one-of-many choices with full labels, as on the Mac and the web.

```svelte
<script lang="ts">
  import { Checkbox, RadioList } from 'bits-ui-liquid-glass';
</script>

<Checkbox bind:checked>Show hidden files</Checkbox>
<RadioList label="Sort" bind:value options={[{ value: 'name', label: 'Name' }, { value: 'date', label: 'Date' }]} />
```

| Prop | Type | Default | |
|---|---|---|---|
| `checked / indeterminate` | `boolean` |  | Checkbox. |
| `options / value` | `…` |  | RadioList. |

- On iPhone use a switch for on and off, and a list with checkmarks for one of many.

### Text and search fields · `text-field` · iOS, iPadOS, macOS

A text field with a visible label and a useful error; a search field on a glass capsule for bars.

```svelte
<script lang="ts">
  import { TextField, SearchField } from 'bits-ui-liquid-glass';
</script>

<TextField label="Name" bind:value error={value.length > 20 ? 'Use 20 characters or fewer.' : undefined} />
<SearchField label="Search notes" bind:value={query} />
```

| Prop | Type | Default | |
|---|---|---|---|
| `label` | `string` |  | Required. |
| `hint / error` | `string` |  | TextField: help, or what is wrong. |

- Errors say what is wrong and how to fix it, and reach assistive technology.
- The search field belongs in a toolbar or at the bottom of an iPhone screen.

### Pop-up button · `popup` · iOS, iPadOS, macOS

Shows the current choice and opens a menu of the others, the chosen one checked.

```svelte
<script lang="ts">
  import { PopupButton } from 'bits-ui-liquid-glass';
</script>

<PopupButton label="Sort by" bind:value options={[
  { value: 'date', label: 'Date' },
  { value: 'name', label: 'Name' },
  { value: 'size', label: 'Size' }
]} />
```

| Prop | Type | Default | |
|---|---|---|---|
| `options / value` | `…` |  |  |
| `glass` | `boolean` | `false` | A glass capsule for a bar; the menu grows out of it. |
| `size` | `'ios' \| 'mac'` | `'ios'` |  |

- iOS: accent label with up-down chevrons. Mac: a 24 pt control, a glass capsule on a toolbar.

### Progress and page control · `progress` · iOS, iPadOS, macOS

How far a task has got, or that it is under way; dots for a few pages side by side.

```svelte
<script lang="ts">
  import { Progress, PageControl } from 'bits-ui-liquid-glass';
</script>

<Progress label="Uploading" value={60} />
<Progress label="Loading" />
<PageControl label="Photos" pages={5} bind:page />
```

| Prop | Type | Default | |
|---|---|---|---|
| `value` | `number \| null` |  | Progress; null for unknown. |
| `pages / page` | `number` |  | PageControl. |

- Leave the value out while the length of the wait is unknown.
- Page dots are for up to about ten pages; arrow keys move between them.

### Date picker · `calendar` · iOS, iPadOS, macOS

A month to pick a day from, on Regular glass: today in the accent, the chosen day filled.

```svelte
<script lang="ts">
  import { Calendar } from 'bits-ui-liquid-glass';
</script>

<Calendar label="Check-in" bind:value firstWeekday={1} />
```

| Prop | Type | Default | |
|---|---|---|---|
| `value` | `'YYYY-MM-DD'` |  |  |
| `firstWeekday` | `number` | `0` | 0 Sunday, 1 Monday. |
| `disabled` | `(day) => boolean` |  | Days that cannot be picked. |
| `locale` | `string` |  | Month and weekday names. |

- Arrow keys move by day and week, Page Up and Page Down by month. Days are YYYY-MM-DD strings, so time zones never shift them.

## Bars and navigation

### Tab bar · `tab-bar` · iOS, iPadOS

The top level of an app, floating over its content as one glass capsule. Hold the selection to drag it to another tab.

```svelte
<script lang="ts">
  import { TabBar, Tabs } from 'bits-ui-liquid-glass';
</script>

<TabBar label="Sections" {tabs} bind:value>
  {#snippet symbol(tab)}<Icon name={tab.value} />{/snippet}
  <Tabs.Content value="home">…</Tabs.Content>
</TabBar>
```

| Prop | Type | Default | |
|---|---|---|---|
| `tabs` | `{ value, label }[]` |  |  |
| `symbol` | `snippet / (tab, selected) => JSX` |  | Each tab’s symbol. |
| `size` | `'regular' \| 'compact'` | `'regular'` |  |

- iPhone: 62 pt tall, tabs 92 pt wide with a symbol and a one-word label. iPad and Mac: 44 pt, labels beside symbols (`size="compact"`).
- Three to five tabs.

### Toolbar · `toolbar` · iOS, iPadOS, macOS

The screen’s actions floating over its content: groups of related buttons share one capsule; one tab stop, arrow keys between.

```svelte
<script lang="ts">
  import { Toolbar, ToolbarGroup, ToolbarButton, Button, GlassGroup } from 'bits-ui-liquid-glass';
</script>

<Toolbar label="Note">
  <Button symbol aria-label="Back"><ChevronLeft /></Button>
  <ToolbarGroup>
    <ToolbarButton aria-label="Bold" active><Bold /></ToolbarButton>
    <ToolbarButton aria-label="Italic"><Italic /></ToolbarButton>
  </ToolbarGroup>
</Toolbar>
```

| Prop | Type | Default | |
|---|---|---|---|
| `label` | `string` |  | What the toolbar acts on. |
| `active` | `boolean` |  | ToolbarButton: the action is on. |

- Top toolbar buttons are 44 pt; bottom ones 48 pt with 12 pt gaps (iPhone kit).
- Content scrolling under the bar fades into it: see Scroll edge.

### Sidebar · `sidebar` · iPadOS, macOS

The sections of an app on iPad and the Mac, floating as one glass panel beside the content.

```svelte
<script lang="ts">
  import { Sidebar } from 'bits-ui-liquid-glass';
</script>

<Sidebar label="Mailboxes" heading="Mailboxes" {items} bind:value>
  {#snippet symbol()}<Inbox />{/snippet}
</Sidebar>
```

| Prop | Type | Default | |
|---|---|---|---|
| `items` | `{ value, label, href? }[]` |  |  |
| `size` | `'ios' \| 'mac'` | `'ios'` |  |

- iPad: 320 wide, 44 pt rows. Mac: 230 wide, 32 pt rows, 13 pt text.

## Surfaces

### Menu · `menu` · iOS, iPadOS

A short list of actions that grows out of its button: one shape, the button is the menu while it is open, and the menu lands back on it.

```svelte
<script lang="ts">
  import { Menu, MenuItem, MenuSeparator, Button } from 'bits-ui-liquid-glass';
</script>

<Menu>
  {#snippet trigger(props)}<Button {...props} symbol aria-label="Add"><Plus /></Button>{/snippet}
  <MenuItem onSelect={newNote}>New Note</MenuItem>
  <MenuItem onSelect={newFolder}>New Folder</MenuItem>
  <MenuSeparator />
  <MenuItem destructive onSelect={clear}>Delete All</MenuItem>
</Menu>
```

| Prop | Type | Default | |
|---|---|---|---|
| `trigger` | `snippet / (props) => JSX` |  | The control it opens from; spread props on it. |
| `align / side` | `…` | `'end' / 'bottom'` |  |
| `size` | `'ios' \| 'mac'` | `'ios'` | Mac menus drop below their control. |

- Rows are there from the first frame, soft while the menu grows and sharp as it lands.
- The press that opens it never chooses a row.

### Menu (Mac) · `mac-menu` · macOS

The compact Mac menu: 24 pt rows, 13 pt text, 12 pt corners, opening below its control.

```svelte
<script lang="ts">
  import { Menu, MenuItem, Button } from 'bits-ui-liquid-glass';
</script>

<Menu size="mac" align="start">
  {#snippet trigger(props)}<Button {...props} size="small">File</Button>{/snippet}
  <MenuItem>New Window</MenuItem>
</Menu>
```

| Prop | Type | Default | |
|---|---|---|---|
| `size` | `'mac'` |  |  |

- Keyboard shortcuts sit at the trailing edge.

### Context menu · `context-menu` · iOS, iPadOS, macOS

Actions on one thing, opened by a long press, a right click or the menu key. On iPhone the screen dims behind it.

```svelte
<script lang="ts">
  import { ContextMenu, MenuItem } from 'bits-ui-liquid-glass';
</script>

<ContextMenu>
  {#snippet target(props)}<div {...props} class="photo">Photo</div>{/snippet}
  <MenuItem>Copy</MenuItem>
  <MenuItem>Share…</MenuItem>
</ContextMenu>
```

| Prop | Type | Default | |
|---|---|---|---|
| `target` | `snippet / (props) => JSX` |  | The element it opens on. |
| `size` | `'ios' \| 'mac'` | `'ios'` |  |

- Home Screen quick actions are this menu on an app icon.

### Edit menu · `edit-menu` · iOS, iPadOS

A capsule of commands over a selection: Cut, Copy, Paste, Look Up.

```svelte
<script lang="ts">
  import { EditMenu } from 'bits-ui-liquid-glass';
</script>

<EditMenu bind:open anchor={selection} commands={[
  { label: 'Cut', onSelect: cut },
  { label: 'Copy', onSelect: copy },
  { label: 'Paste', onSelect: paste }
]} />
```

| Prop | Type | Default | |
|---|---|---|---|
| `anchor` | `HTMLElement` |  | What the commands act on. |
| `commands` | `{ label, onSelect }[]` |  |  |

- Kit: a 232 × 44 capsule with 15 pt labels and 18 pt separators.

### Popover · `popover` · iPadOS, macOS

A small panel beside the control that opened it, for a few related settings. It does not dim the screen.

```svelte
<script lang="ts">
  import { Popover, Button, Slider } from 'bits-ui-liquid-glass';
</script>

<Popover title="Text size">
  {#snippet trigger(props)}<Button {...props}>Aa</Button>{/snippet}
  <Slider label="Text size" min={0} max={6} step={1} bind:value />
</Popover>
```

| Prop | Type | Default | |
|---|---|---|---|
| `trigger` | `snippet / (props) => JSX` |  |  |
| `title` | `string` |  | A heading, when needed. |

- On iPhone the same content belongs in a sheet.

### Tooltip · `tooltip` · macOS, iPadOS

The name of a symbol-only control, on hover and on keyboard focus.

```svelte
<script lang="ts">
  import { Tooltip, Button } from 'bits-ui-liquid-glass';
</script>

<Tooltip text="Share">
  {#snippet trigger(props)}<Button {...props} symbol aria-label="Share"><Share /></Button>{/snippet}
</Tooltip>
```

| Prop | Type | Default | |
|---|---|---|---|
| `text` | `string` |  |  |
| `delay` | `number` | `600` | Milliseconds of hover. |

- Never the only place something is explained: touch has no hover.

### Alert · `alert` · iOS, iPadOS

Something to decide before going on. Rare: the title says what will happen, the buttons are verbs.

```svelte
<script lang="ts">
  import { Alert, Button } from 'bits-ui-liquid-glass';
</script>

<Button variant="filled" onclick={() => (open = true)}>Delete…</Button>
<Alert bind:open title="Delete this draft?" message="You can’t undo this." confirm="Delete Draft" destructive onconfirm={remove} />
```

| Prop | Type | Default | |
|---|---|---|---|
| `title / message` | `string` |  |  |
| `confirm / cancel` | `string` | `— / 'Cancel'` | Verbs. |
| `destructive` | `boolean` | `false` |  |
| `size` | `'ios' \| 'mac'` | `'ios'` |  |

- Kit: 300 wide, 34 pt corners, 48 pt capsule buttons. The default button is filled; a destructive one is red and never the default.

### Alert (Mac) · `mac-alert` · macOS

The Mac’s alert: 260 wide, the app’s icon above a bold 13 pt title, small capsule buttons.

```svelte
<script lang="ts">
  import { Alert } from 'bits-ui-liquid-glass';
</script>

<Alert size="mac" bind:open title="Move to Trash?" confirm="Move to Trash" destructive>
  {#snippet icon()}<Trash />{/snippet}
</Alert>
```

| Prop | Type | Default | |
|---|---|---|---|
| `icon` | `snippet / JSX` |  | Above the title. |

### Action sheet · `action-sheet` · iOS

A choice among a few actions on what is in front of the person, rising from the bottom, with Cancel set apart.

```svelte
<script lang="ts">
  import { ActionSheet } from 'bits-ui-liquid-glass';
</script>

<ActionSheet bind:open title="Photo" actions={[
  { label: 'Save to Files', onSelect: save },
  { label: 'Delete Photo', destructive: true, onSelect: remove }
]} />
```

| Prop | Type | Default | |
|---|---|---|---|
| `actions` | `{ label, destructive?, onSelect }[]` |  |  |
| `title / message / cancel` | `string` |  |  |

### Sheet · `sheet` · iOS, iPadOS

A task that rises over the screen and rests at one of its heights. Drag the grabber: it follows, carries on with your speed, or is thrown away.

```svelte
<script lang="ts">
  import { Sheet, Button } from 'bits-ui-liquid-glass';
</script>

<Sheet bind:open title="Filters" detents={[0.5, 0.92]}>
  …
</Sheet>
```

| Prop | Type | Default | |
|---|---|---|---|
| `detents` | `number[]` | `[0.5, 0.92]` | Heights as shares of the screen. |
| `detent` | `number` | `0` | Bindable. |

- Kit: 6 pt from the screen’s sides and bottom, 38 pt corners, a 60 × 4 grabber; the screen behind dims by 20 %.

### Notification banner · `banner` · iOS, iPadOS, macOS

News that arrives while the person is busy: it comes out of where notifications live as a small strip, opens, and goes back there.

```svelte
<script lang="ts">
  import { Banner } from 'bits-ui-liquid-glass';
</script>

<Banner bind:open duration={4000}>
  <AppIcon /> <strong>Saved to Library</strong>
</Banner>
```

| Prop | Type | Default | |
|---|---|---|---|
| `duration` | `number` | `4000` | Milliseconds; 0 until closed. |
| `kind` | `'clear' \| 'panel'` | `'panel'` |  |
| `size` | `'ios' \| 'mac'` | `'ios'` |  |

- Never slid in from outside the screen, never faded in (iOS 27). Announced politely to assistive technology.
- Mac: 344 × 77 at the top right.

## Content

### List and swipe actions · `list` · iOS, iPadOS, macOS

Grouped rows; swipe a row left for its actions, right for its leading ones. A long swipe runs the first.

```svelte
<script lang="ts">
  import { List, ListRow, SwipeRow } from 'bits-ui-liquid-glass';
</script>

<List heading="Inbox">
  <SwipeRow trailing={[{ label: 'Delete', color: '#ff383c', onSelect: remove }]}>
    <ListRow title="Ada" subtitle="Lunch on Friday?" />
  </SwipeRow>
</List>
```

| Prop | Type | Default | |
|---|---|---|---|
| `heading / note` | `string` |  | List. |
| `title / subtitle / value / href / trailing` | `…` |  | ListRow. |
| `leading / trailing` | `SwipeAction[]` |  | SwipeRow. |

- The actions are real buttons behind the row: reachable by keyboard and assistive technology without a swipe.
- Rows are content, not glass.

### Empty state · `empty` · iOS, iPadOS, macOS

What a screen shows before it has anything: what will be here and the one action that fills it.

```svelte
<script lang="ts">
  import { EmptyState, Button } from 'bits-ui-liquid-glass';
</script>

<EmptyState title="No drafts yet" message="Notes you start and don’t send are kept here.">
  {#snippet symbol()}<PencilLine />{/snippet}
  <Button variant="filled">Write a Note</Button>
</EmptyState>
```

| Prop | Type | Default | |
|---|---|---|---|
| `title / message / symbol` | `…` |  |  |

- Never just “No items”.

### Widgets · `widgets` · iOS, iPadOS, macOS

One glanceable fact on glass. The weather widget’s sky moves: the sun turns, clouds drift, rain and snow fall.

```svelte
<script lang="ts">
  import { Widget, WeatherWidget } from 'bits-ui-liquid-glass';
</script>

<WeatherWidget place="Cupertino" temperature={24} condition="clear" high={27} low={14} />
<Widget kind="clear" label="Steps: 6,204"><strong>6,204</strong> steps</Widget>
```

| Prop | Type | Default | |
|---|---|---|---|
| `condition` | `'clear' \| 'night' \| 'cloudy' \| 'rain' \| 'snow' \| 'storm'` |  | WeatherWidget. |
| `size / kind / tint / href` | `…` |  | Widget. |

- iPhone sizes: 165 × 165, 350 × 165, 350 × 365; 28 pt corners.
- Motion stops under Reduce Motion; every fact is also in the text.

### Scroll edge · `scroll-edge` · iOS, iPadOS, macOS

Content that scrolls under a bar fades into it instead of being cut: soft (blurred under a gradient) or hard (a near-opaque band).

```svelte
<script lang="ts">
  import { ScrollEdge } from 'bits-ui-liquid-glass';
</script>

<div class="scroller">
  <ScrollEdge edge="top" look="soft" />
  …content…
</div>
```

| Prop | Type | Default | |
|---|---|---|---|
| `edge` | `'top' \| 'bottom'` | `'top'` |  |
| `look` | `'soft' \| 'hard'` | `'soft'` |  |

- Soft on iPhone; hard on the Mac and wherever content must not show through.

## iPhone

Whole scenes the showcase composes from the components above; the code shows the parts that matter.

### Home Screen and Dock · `home-screen` · iOS

The status bar, widgets, icons and the Dock on its thinnest glass. Open an app and the wallpaper steps back; pull Control Center from the status bar; call Siri from the Assistant icon.

```svelte
<script lang="ts">
  import { GlassLayer, Dock, Button } from 'bits-ui-liquid-glass';
</script>

<GlassLayer zoom={open ? 1.1 : 1} blur={open ? 8 : 0}>
  <Dock label="Favourite apps">…</Dock>
</GlassLayer>
```

| Prop | Type | Default | |
|---|---|---|---|
| `zoom / blur / dim` | `number` |  | GlassLayer: the backdrop as a whole; changes glide. |
| `magnify` | `boolean` |  | Dock (Mac): icons under the pointer grow. |

- Dock: 368 × 103, 38 pt corners, the wallpaper nearly sharp through it, a wide bent band at its edge (iOS 27 devices).
- Closing an app zooms the wallpaper from 1.1 back to 1 over a second while the icons come forward (iOS 27.3).

### Control Center · `control-center` · iOS, iPadOS

Toggles on Clear glass: circles, capsules and squares, tinted with their colour when on.

```svelte
<script lang="ts">
  import { ControlModule } from 'bits-ui-liquid-glass';
</script>

<ControlModule label="Wi-Fi" bind:pressed tint="#0088ff">
  {#snippet symbol()}<Wifi />{/snippet}
</ControlModule>
```

| Prop | Type | Default | |
|---|---|---|---|
| `label / detail` | `string` |  |  |
| `size` | `'small' \| 'wide' \| 'large'` | `'small'` |  |
| `tint` | `string` | `'#0088ff'` | Its colour when on. |

- Modules: 70 × 70, 155 × 70 and 155 × 155 with 30 pt corners; 14 pt apart.

### Lock Screen buttons · `lock-screen` · iOS

The flashlight and camera: 58 pt circles of Clear glass over the wallpaper.

```svelte
<script lang="ts">
  import { Button } from 'bits-ui-liquid-glass';
</script>

<Button variant="clear" symbol size="large" aria-label="Flashlight"><Flashlight /></Button>
```

- Clear glass with bold white symbols: legibility comes from the glyph, not from frost.

### iPad · `ipad` · iPadOS

An iPad Pro 13" with iPadOS 27 in landscape: widgets, labelled icons and the Dock with recent apps. Hold an icon or a widget to edit the Home Screen and drag it anywhere; Notes opens in a window that moves, minimizes into the Dock and zooms, like the Mac’s.

```svelte
<script lang="ts">
  import { Window, Dock } from 'bits-ui-liquid-glass';
</script>

<Window title="Notes" sidebar={folders} onminimize={() => genie(win, iconRect, 'in')}>…</Window>
<Dock label="Dock">…</Dock>
```

| Prop | Type | Default | |
|---|---|---|---|
| `sidebar / inset` | `Snippet / boolean` |  | Window: a sidebar with the controls in it; inset floats it (26). |

- iPad Dock: 740 × 107 with 32 pt corners in the kit; app icons without labels, recent apps after a divider.
- Editing the Home Screen: hold half a second, everything jiggles, a dragged item lifts and the others make room; Done ends it.
- Windowed apps on iPad take the Mac’s controls: close, minimize, zoom; the same Window component draws both.

### Zoom navigation · `zoom-navigation` · iOS, iPadOS

A poster grows into its detail page and shrinks back into it: the list behind stays full size, nothing dims. On the full-bleed art, Back is a glass circle and the primary action takes the art’s own hue; scrolled, the title collapses into the bar over a soft edge.

```svelte
<script lang="ts">
  import { Button, ScrollEdge } from 'bits-ui-liquid-glass';
</script>

<Button symbol aria-label="Back" onclick={back}><ChevronLeft /></Button>
<Button variant="prominent" tint={film.hue}><Play />Play</Button>
<ScrollEdge edge="top" look="soft" />
```

| Prop | Type | Default | |
|---|---|---|---|
| `tint` | `string` |  | Button (prominent): the art’s hue instead of the accent. |

- Zoom navigation: the destination grows from the element that leads to it; Back (or a swipe) shrinks it into the same element.
- Over art, tint the primary action with the art’s hue, and the “⋯” circle with it; everything else stays clear glass with white labels.
- Scroll edge effects are soft and never darken like an overlay (HIG 2026). Two tabs plus search as its own circle.

### iPhone Duo · `iphone-duo` · iOS

The foldable iPhone in Apple’s iOS 27 kit: open, its inner display is tablet-like and the bars move to the side; closed, the outer display takes over. Drag the phone to turn it in 3D; fold it from flat to book to closed.

```svelte
<script lang="ts">
  import { TabBar, Glass } from 'bits-ui-liquid-glass';
</script>

<!-- Duo, inner display in landscape: the tab bar stands on the trailing edge -->
<Glass kind="control" radius="capsule" class="vertical-tabs">…</Glass>
```

- On the outer display and the inner display in landscape the status bar, toolbar and tab bar move to the trailing side, by the corner camera; the tab bar is 48 pt wide with 48 × 48 tabs.
- Partly folded, content leaves the band over the hinge; menus, alerts and sheets move off the fold by themselves.
- Lay out by size class, never by device: the same app runs on both displays.

## Mac

Whole scenes the showcase composes from the components above; the code shows the parts that matter.

### Desktop, Dock and windows · `desktop` · macOS

macOS 27 as it looks: the menu bar on the wallpaper, a Mail window with a floating sidebar and capsule toolbar groups, Notes behind it, and the Dock. Drag, minimize, zoom, close; open Control Center, Spotlight and Siri from the menu bar.

```svelte
<script lang="ts">
  import { Window, Dock, MenuBar, genie } from 'bits-ui-liquid-glass';
</script>

<Window bind:ref={win} title="Notes" onminimize={() => genie(win, iconRect, 'in')} />
<Dock label="Dock" size="mac" magnify>…</Dock>
```

| Prop | Type | Default | |
|---|---|---|---|
| `title / toolbar / inactive` | `…` |  | Window. |
| `onclose / onminimize / onzoom` | `() => void` |  | Window controls; those left out are disabled. |
| `genie(element, target, direction)` | `Promise<void>` |  | From the engine package: in or out of the Dock. |

- Window: no toolbar background. Items float as glass capsules over a hard scroll edge (content under the toolbar blurred and washed toward the window colour, ending in a straight line). The sidebar floats 8 pt inside the window with the controls in it.
- Traffic lights: 14 pt beads 9 pt apart; hovering any of them shows all three glyphs; grey in a window that is not in front.
- Dock: a 66 pt bar with 22 pt corners. Magnification grows icons upward from the baseline and pushes neighbours apart (2.4×, three icons each side, full size in 0.1 s); the bar widens, its height stays.
- Minimize is the Genie: the window pours into its icon through a funnel pinned at the icon in about half a second. Reduce Motion fades instead.
- Glass over a window (Spotlight, Control Center, Siri, menus) is drawn by CSS: the engine draws on a canvas under the page, so only CSS sees the window under it.
- App icons: made with LIGMA in the macOS 27 look (near-solid glyphs, crisp layers, a light line on each edge).

### Spotlight · `spotlight` · macOS

Search or Ask: a tall smoky glass field and the results in their own glass panel under it. Type to filter, arrows to move, Return to open.

```svelte
<script lang="ts">
  import { Glass } from 'bits-ui-liquid-glass';
</script>

<Glass kind="panel" radius="capsule">
  <input placeholder="Search or Ask" />
</Glass>
<Glass kind="panel" radius={26}>…results…</Glass>
```

- macOS 27: a 48 pt capsule and a results panel with 26 pt corners, both heavily frosted with a dark face of about 70 %; shortcuts at the trailing edge.
- Over windows it is drawn by CSS, which blurs the windows under it.

### Siri · `siri` · macOS, iOS

On the Mac a floating panel whose face ramps from near black at the top to translucent at the bottom; on iPhone a glow round the screen and a glass card at the bottom (see Home Screen).

```svelte
<script lang="ts">
  import { Glass, Button } from 'bits-ui-liquid-glass';
</script>

<Glass kind="panel" radius={26} style="background-image: linear-gradient(rgb(0 0 0 / .94), rgb(0 0 0 / .3))">…</Glass>
```

- Mac panel: about 290 × 410 with 26 pt corners; its dark face goes from about 98 % at the top to 30 % at the bottom, almost linearly.
- Close and expand are glass circles; the composer is a + circle, an Ask Siri field and a microphone.

### Visual Intelligence · `visual-intelligence` · macOS, iOS

Ask about anything on the screen: it dims, you drag a rectangle over what you mean, and frosted pills and a card answer next to it.

```svelte
<script lang="ts">
  import { Glass, Button } from 'bits-ui-liquid-glass';
</script>

<!-- veil, selection, then pills and a card in frosted glass -->
```

- The veil lands in one frame (white 0.99 to 0.53, settling at 0.58: about 42 % black); the selection stays at full brightness with a thin white edge.
- Pills about 24 pt tall in light frosted glass; the card grows from a small square in about 0.4 s, heavily frosted with 16 pt corners, a spinner, then the answer.

### Control Center (Mac) · `mac-control-center` · macOS

No panel: every module is its own Clear glass under the menu bar, on a four-column grid. Wi-Fi, Bluetooth and AirDrop, Now Playing, Focus, Display and Sound, four controls, Edit Controls.

```svelte
<script lang="ts">
  import { ControlModule, Slider, Glass } from 'bits-ui-liquid-glass';
</script>

<ControlModule label="Bluetooth" tint="#ffffff" bind:pressed={bluetooth}>
  {#snippet symbol()}<Bluetooth />{/snippet}
</ControlModule>
<Glass kind="clear" radius={28}>
  <Slider mac label="Display" bind:value={display} />
</Glass>
```

- A control that is on turns its disc white with the accent glyph.
- Every module swells and lights under a press; a slider’s knob lifts into a lens.
- The Sound module’s AirPlay button opens the outputs and Listening Mode.

### Menu bar · `menu-bar` · macOS

The app’s name and its menus at the top of the screen, straight on the wallpaper; menus open on glass, arrow keys move between them.

```svelte
<script lang="ts">
  import { MenuBar } from 'bits-ui-liquid-glass';
</script>

<MenuBar app={{ label: 'Notes', items: [...] }} menus={[{ label: 'File', items: [...] }]} />
```

| Prop | Type | Default | |
|---|---|---|---|
| `app` | `MenuBarMenu` |  | The front app: its name in bold. |
| `menus` | `{ label, items }[]` |  | Items: { label, shortcut?, destructive?, onSelect? } or 'separator'. |

- No bar of its own since macOS 26: white 13 pt Semibold text over the wallpaper.

### Mac toolbar controls · `mac-controls` · macOS

On a Mac toolbar: glass buttons and button groups, a glass segmented control, a pop-up button and search, all 24 or 36 pt tall; window controls at the leading edge.

```svelte
<script lang="ts">
  import { WindowControls, Button, Segmented, PopupButton, SearchField, Switch } from 'bits-ui-liquid-glass';
</script>

<WindowControls title="Finder" onclose={close} onminimize={minimize} onzoom={zoom} />
<Segmented glass label="View" options={views} />
<Switch mac checked aria-label="Show sidebar" />
```

- Content-area controls on the Mac are not glass: push buttons, checkboxes, switches in the accent colour.
