# Cozy-Ui Roadmap

CSS Ui aims to become a full-frontend framework to help developers to create easily Cozy apps without pain by assembling frontend components ready-to-use.

It's split in 4 main parts:
- CSS Mixins: classes, mixins and helpers ready to be used in your stylesheets
- Components: frontend components commonly used
- Behaviors: JS libs ready to be assigned to your views to extends their behaviors
- Configs: distributed configurations for build toolchains


## CSS Mixins

CSS mixins are different sets of components and rules to apply to style your components. Mixins are written in [Stylus](http://stylus-lang.com/) (which is the styling language used by the cozy team) but is also exported as a complete plain CSS stylesheet that you can import and inherit if your prefer to use another styling language.

### Reset and setup
Reset is handled by embedding [normalize.css](https://github.com/necolas/normalize.css). The reset is embed when calling a `setup()` mixin which defines the based styling environement. The _normalize_ CSS isn't exported in the plain CSS version, you'll have to include it manually.

### Themes
Themes are sets of customized elements, like color palettes and environement rendering mode (like Apple with the Cocoa AppKit (standard render mode) and ProKit (reserved to Apple _Pro_ apps like Aperture or Final Cut)).

Themes are passed to the `setup()` mixin to generate the corresponding toolkit.

### Layouts
Layouts are the way the main sections are organized in the viewport. It defines a `layout()` mixin which accepts different options, such as:
- `drawer`: does the apps has a drawer (lateral panel) or not
- `toolbar`: does the _main_ section has a toolbar or not
- `panels`: the number of panel the main section can have

The layout is responsible of the responsive design of the main sections.

### Typo
Typo rules are defined to ensure a nice display for all texts elements, and fix vertical rhythm. I can take inspiration from Imperavi's [Kube Typo set](https://imperavi.com/kube/css/typography/).

### Grid
Grid ensure the horizontal rhythm inside the layout. It should be defined as base block in _flexbox_ basis width, and use a `column()` mixin the defined the basis with of the block.

Internally, it may have _spacers_ and _padders_ rules defined to keep gutters consistents accross all blocks.

### Animations and transitions
Cozy-ui can provides set of transitions and animations adapted for top modules or that can used directly on elements.

### Elements
Elements are small units used to build interfaces.

- **Spinner**: a loader, with an optional dimmer, using `aria-busy` by default
- **Icons**: an SVG sprite icons, callable with classes, applicable to different elements (buttons, badges…) with variants (`shaped`, `rounded`…)
- **Avatars**: a variant of icons, but used with an external ressource IMG instead of an element of the icons sprite
- **Tooltips**: small, contextual popup that flow out on user interactions (maybe use [aria-tips](https://github.com/m4dz/aria-tips))
- **Badges**: small visual chunks to display content classification (counters, etc). May have a `pointer` class to add a triangle pointer.

### Collections
Collections are way to display an homogeneous set of units.

- **Lists**: a list of elements. Can have dividers or not. Each item in the list acts as a sandboxed block (think as a flex-item to centerize contents)
- **Tree**: a tree (as in composite) view
- **Tables**: A tabular view, with headers, footers, borders, cell-collapsing, etc
- **Breadcrumb**: a navigation list (should be link) to indicate current position in a nivagtional tree
- **Menu**: groups and subgroups of items

### Modules
Modules are top components, defined as a widget element, which also uses an associated _Component_ JS part, and exposed an _API_ to let the app interact with the module.

- **Search**: a search bar, may have a collapsed dropdown to display associated filters.
- **Tags**:
  - _read_ mode: a block that display tags associated to the content. May have variants: `inline`, `compact`, `list`…
  - _write_ mode: an input field that provides typeahead and free-add tags
- **Dropdown**: a block that can be deploy on click to a trigger element, should contains related actions (menus, buttons, links…)
- **Popup**: a float block that pops and point to a related element on trigger event (click, hover…) that should contains contextual content
- **Modal**: a modal box that acts as a sanboxed container. May have a backdrop, can block other interactions, and can have actions toobar buttons
- **Autosuggest**: a typeahead input that display a keyboard navigable list of suggestions
- **DatePicker**: a date/time picker in a popup. Can be a one date/time or a range dates/times select


### Forms
Forms contains inputs elements.

- **Labels**: a block that display information to the related input. Should style the `<label>` tag
- **Errors**: how to display error messages in validation
- **Button**: buttons states (primary, secondary, error, w/ or w/o icon, disabled…)
- **Button Group**: a group of buttons, that inherits of the _button_ styles
- **Checkbox**: custom checkbox, w/ 3 states (`true`, `false`, `mixed`) defined by their value or by the [aria-checked](https://www.w3.org/TR/wai-aria/states_and_properties#aria-checked) attribute if present
- **Radio**: a custom radio button
- **Input**: text input with its states (placeholder, icon, disabled, error, labeled, buttoned…)
- **Textarea**: textarea input
- **Progress**: a progress bar that use the `<progress>` tag
- **Select**: a select element. Can have single or multiple choices
- **Combobox**: a select that also let user to add its own input to complete the base list (like w/ [`<datalist>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/datalist) tag)


## Components

Components are designed to be plugged on elements defined in the markup, and styled _via_ the previous mixins. They are VanillaJS chunks of code, ready to be embed in final builds, and that acts like jQuery plugins (but w/o the need of jQuery). Maybe we should use a webcomponent framework like [Bosonic](https://bosonic.github.io/) for this components.

- **Dropdown**: add JS interactions to dropdown (open, close, auto-positionning…)
- **Popup**: same as dropdown in floatting mode
- **Autosuggest**:
- **Datepicker**:


## Behaviors

Behaviors are smalls chunks of libraries that can be injected inside existing views (whatever is your view language/tool/framework) using `Object.assign`. This way it provides an API-like to access the component and interact with it. We should declare for each a `init` method that can be called by the instance view recipient to target the concerned DOM element and bind the behaviors.

As long as we use [Marionette](http://marionettejs.com/) as our main frontend framework, each behaviors should have a [Marionette behavior](http://marionettejs.com/docs/v2.4.4/marionette.behavior.html) wrapper to exposes it to Marionette ItemViews instances. We can imagine to do same things to other frameworks (React, VueJS) as long as we need them in our frontend apps development stack.

- **Search** : offers an API to send search terms / filters and get results, debounce input, etc
- **Tags**: offers an API to give existing tags collection, and hook to send updates
- **Form**: validation process and form result builder that exports a JS object that represent the form
- **Modal**: modal (dialog, confirm…) runtimes (oopen, close, handle reponses, block interactions on backdrop, etc)
- **Keyboard**: if your framework doesn't offers a pretty solution to deal with keyboard shortcuts, this behavior do the trick


## Configs
