# Carbon React V11 → V12 changelog

Generated 2026-12-17T23:42:36.944Z from the live V11 and V12 Storybooks. Values are computed styles.

Components: 15 inherited · 4 new · 29 unchanged · 41 changed · 26 migrated · 4 removed

## Tokens

- added `--cds-button-icon-align-self`: flex-start
- added `--cds-button-justify-content`: space-between
- added `--cds-button-padding-inline`: calc(1rem - .0625rem)
- added `--cds-button-radius`: 0px
- added `--cds-button-radius-ee`: .5rem
- added `--cds-button-radius-es`: .5rem
- added `--cds-button-radius-se`: 0px
- added `--cds-button-radius-ss`: 999999px
- added `--cds-button-text-align`: start
- changed `--cds--side-panel--title-padding-bottom`: 1rem → calc(1rem + .5rem * var(--cds--side-panel--scroll-animation-progress))
- changed `--cds--side-panel--title-padding-right`: 2rem → 3.5rem
- changed `--cds-popover-border-radius`: 2px → .25rem

## Release notes (V12 Storybook: Getting Started/Changelog)

- **August 31, 2026**: New border-radius tokens have been introduced for various border-radius values. These tokens are accompanied by new visual updates made to input components such as TextInput, NumberInput, Search and more. Updates include rounded corners, a new gradient border, and some added margins and insets for surrounding buttons and menus.
- **August 5, 2026**: A new preview DatePicker has been added to @carbon/react as preview__DatePicker. It is built on the Temporal API and a framework-agnostic state machine shared with @carbon/web-components, replacing the Flatpickr-based implementation. Stories and documentation can be found in the Components/Preview/preview__DatePicker section of Storybook.
- **July 22, 2026**: Initial motion API has been added to @carbon/motion and @carbon/react packages. Stories along with documentation in the Overview page can be viewed in the Elements/Motion section of Storybook. The initial work covers definition of "surfaces" which are different motion animations we want to standardize (currently examples!) and new React wrapper components that implement the Motion library under the hood. There is an option to also utilize native CSS for the "reveal" surfaces.

## Changed (41)

### Breadcrumb

_Components · max 5.8% pixels, 3/5 stories differ_

- **Visual** Breadcrumb · .cds--tooltip-trigger__wrapper · line-height 0px → 18.0001px _(2 stories)_
- **Visual** Breadcrumb · .cds--popover · line-height 0px → 18.0001px _(2 stories)_
- **Visual** Breadcrumb · .cds--autoalign.cds--icon-tooltip.cds--popover-container.cds--tooltip · line-height 0px → 18.0001px (inherited from Popover, Tooltip) _(2 stories)_
- **Visual** Breadcrumb · .cds--tooltip-trigger__wrapper · line-height 0px → 16px (inherited from Tooltip)
- **Visual** Breadcrumb · .cds--popover · line-height 0px → 16px (inherited from Popover)
- **Visual** Breadcrumb · .cds--autoalign.cds--icon-tooltip.cds--popover-container.cds--tooltip · line-height 0px → 16px (inherited from IconButton)
- **Structure** Breadcrumb · .cds--autoalign.cds--overflow-menu__container element added (inherited from OverflowMenu) _(3 stories)_
- **Structure** Breadcrumb · .cds--overflow-menu__wrapper element removed (inherited from OverflowMenu) _(3 stories)_
- **Structure** Breadcrumb · .cds--autoalign.cds--menu.cds--menu--border.cds--menu--md.cds--menu--open.cds--menu--shown.cds--overflow-menu__bottom-start element added (inherited from Menu, OverflowMenu)
- **Structure** Breadcrumb · .cds--menu-item element added (inherited from Menu, OverflowMenu)
- **Structure** Breadcrumb · .cds--menu-item__label element added (inherited from Menu, OverflowMenu)
- **Structure** Breadcrumb · .cds--breadcrumb-menu-options.cds--overflow-menu-options.cds--overflow-menu-options--open element removed
- **Structure** Breadcrumb · .cds--overflow-menu-options__option element removed
- **Structure** Breadcrumb · .cds--overflow-menu-options__btn element removed
- **Structure** Breadcrumb · .cds--overflow-menu-options__option-content element removed

### Button

_Components · max 17.5% pixels, 10/25 stories differ_

- **Visual** Button · .cds--btn · padding 14px 63px 14px 15px → 14px 15px _(13 stories)_
- **Visual** Button · .cds--btn · border-radius 0px → 999999px (pill) _(9 stories)_
- **Visual** Button · .cds--btn · padding 14px 63px 14px 15px → 14px 23px _(6 stories)_
- **Visual** Button · .cds--btn · padding 14px 15px → 14px 23px _(3 stories)_
- **Visual** Button · .cds--btn.cds--skeleton · border-radius 0px → 999999px (pill)
- **Layout** Button · .cds--btn · width 123.97px → 91.97px (-32px) _(6 stories)_
- **Layout** Button · .cds--btn · width 75.97px → 91.97px (+16px) _(3 stories)_
- **Layout** Button · .cds--btn · width 96.33px → 64.33px (-32px)
- **Layout** Button · .cds--btn · width 106.48px → 74.48px (-32px)
- **Layout** Button · .cds--btn · width 172.25px → 140.25px (-32px)
- **Layout** Button · .cds--btn · width 132.13px → 100.13px (-32px)
- **Layout** Button · .cds--btn · width 110.64px → 78.64px (-32px)
- **Layout** Button · .cds--btn · width 111.64px → 79.64px (-32px)

### ComboBox

_Components · max 4.5% pixels, 7/8 stories differ_

- **Visual** ComboBox · .cds--autoalign.cds--combo-box.cds--list-box · background-color #f4f4f4 → transparent _(8 stories)_
- **Visual** ComboBox · .cds--text-input · border-radius 0px → 4px (inherited from TextInput) _(8 stories)_
- **Visual** ComboBox · .cds--autoalign.cds--combo-box.cds--list-box · border-radius 0px → 4px _(8 stories)_
- **Visual** ComboBox · .cds--autoalign.cds--combo-box.cds--list-box · border-top/right/left none → 1px solid transparent _(8 stories)_
- **Visual** ComboBox · .cds--autoalign.cds--combo-box.cds--list-box · background-image none → linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#e0e0e0 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) _(7 stories)_
- **Visual** ComboBox · .cds--text-input · border-bottom 1px solid #8d8d8d → none _(7 stories)_
- **Visual** ComboBox · .cds--autoalign.cds--combo-box.cds--list-box · border-bottom 1px solid #8d8d8d → 1px solid transparent _(7 stories)_
- **Visual** ComboBox · .cds--autoalign.cds--combo-box.cds--list-box · background-color #ffffff → transparent
- **Visual** ComboBox · .cds--autoalign.cds--combo-box.cds--list-box · background-image linear-gradient(0deg, #4589ff / 16% 0%, 15%, transparent 50%, transparent 100%) → linear-gradient(0deg, #4589ff / 16% 0%, 15%, transparent 50%, transparent 100%), linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#a6c8ff / 64% calc(100% - 4px), #4589ff 100%)
- **Visual** ComboBox · .cds--autoalign.cds--combo-box.cds--list-box · background-image none → linear-gradient(#ffffff, #ffffff), linear-gradient(#c6c6c6 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients)
- **Visual** ComboBox · .cds--text-input · border-bottom 1px solid transparent → none
- **Visual** ComboBox · .cds--btn · border-radius 0px → 999999px (pill) (inherited from Button)
- **Visual** ComboBox · .cds--btn · padding 14px 63px 14px 15px → 14px 23px (inherited from Button)
- **Layout** ComboBox · .cds--text-input · height 40px → 38px (-2px) (inherited from TextInput) _(8 stories)_
- **Layout** ComboBox · .cds--text-input · width 300px → 298px (-2px) (inherited from TextInput) _(6 stories)_
- **Layout** ComboBox · .cds--btn · width 113.81px → 81.81px (-32px) (inherited from Button)
- **Layout** ComboBox · .cds--btn · width 125.97px → 93.97px (-32px) (inherited from Button)
- **Layout** ComboBox · .cds--btn · width 153.92px → 121.92px (-32px) (inherited from Button)
- **Layout** ComboBox · .cds--btn · width 154.77px → 122.77px (-32px) (inherited from Button)
- **Layout** ComboBox · .cds--text-input · width 1196px → 1194px (-2px) (inherited from TextInput)
- **Layout** ComboBox · .cds--text-input · width 400px → 398px (-2px) (inherited from TextInput)
- **Story** ComboBox · story graduated from Feature Flag: components-combobox--floating-styles
- **Flag** ComboBox · feature flag enable-v12-dynamic-floating-styles: off in V11 → on by default in V12

### ComboButton

_Components · max 12.6% pixels, 5/5 stories differ_

- **Visual** ComboButton · .cds--btn · border-radius 0px → 999999px 0px 0px 999999px (pill) (inherited from Button) _(5 stories)_
- **Visual** ComboButton · .cds--btn.cds--combo-button__trigger · border-radius 0px → 0px 999999px 999999px 0px _(4 stories)_
- **Visual** ComboButton · .cds--btn · padding 14px 63px 14px 15px → 14px 23px (inherited from Button) _(4 stories)_
- **Visual** ComboButton · .cds--btn · display inline-flex → block
- **Visual** ComboButton · .cds--btn · padding 0px → 14px 23px (inherited from Button)
- **Layout** ComboButton · .cds--btn · width 172.25px → 140.25px (-32px) (inherited from Button) _(3 stories)_
- **Layout** ComboButton · .cds--btn · width 48px → 140.25px (+92.25px) (inherited from Button)
- **Layout** ComboButton · .cds--btn · width 155.77px → 123.77px (-32px) (inherited from Button)
- **Structure** ComboButton · .cds--combo-button__container.cds--combo-button__container--lg element added
- **Structure** ComboButton · .cds--combo-button__primary-action element added
- **Structure** ComboButton · .cds--autoalign.cds--icon-tooltip.cds--popover--auto-align.cds--popover--high-contrast.cds--popover--top.cds--popover-container.cds--tooltip element added (inherited from IconButton, Popover, Tooltip)
- **Structure** ComboButton · .cds--tooltip-trigger__wrapper element added (inherited from Tooltip)
- **Structure** ComboButton · .cds--btn.cds--btn--icon-only.cds--btn--lg.cds--btn--primary.cds--combo-button__trigger.cds--layout--size-lg element added
- **Structure** ComboButton · .cds--popover element added (inherited from Popover)
- **Structure** ComboButton · .cds--combo-button__container.cds--combo-button__container--lg element removed
- **Structure** ComboButton · .cds--combo-button__primary-action element removed
- **Structure** ComboButton · .cds--btn.cds--btn--lg.cds--btn--primary.cds--layout--size-lg element removed (inherited from Button)
- **Structure** ComboButton · .cds--autoalign.cds--icon-tooltip.cds--popover--auto-align.cds--popover--high-contrast.cds--popover--top.cds--popover-container.cds--tooltip element removed (inherited from IconButton, Popover, Tooltip)
- **Structure** ComboButton · .cds--tooltip-trigger__wrapper element removed (inherited from Tooltip)
- **Structure** ComboButton · .cds--popover element removed (inherited from Popover)
- **Story** ComboButton · story graduated from Feature Flag: components-combobutton--floating-styles
- **Flag** ComboButton · feature flag enable-v12-dynamic-floating-styles: off in V11 → on by default in V12

### ComposedModal

_Components · max 11.7% pixels, 9/9 stories differ_

- **Visual** ComposedModal · .cds--btn · border-radius 0px → 999999px (pill) (inherited from Button) _(9 stories)_
- **Visual** ComposedModal · .cds--btn · padding 14px 63px 14px 15px → 14px 23px (inherited from Button) _(9 stories)_
- **Visual** ComposedModal · .cds--btn.cds--modal-close · border-radius 0px → 999999px (pill) (inherited from Button) _(7 stories)_
- **Visual** ComposedModal · .cds--modal-header · margin 0px 0px 8px → 0px 0px 16px (inherited from Modal) _(7 stories)_
- **Visual** ComposedModal · .cds--modal-header · padding 16px 48px 0px 16px → 16px 64px 0px 16px (inherited from Modal) _(7 stories)_
- **Visual** ComposedModal · .cds--modal-header__heading.cds--type-beta · padding 0px 92.3906px 0px 0px → 0px 73.1875px 0px 0px (inherited from Modal, preview__Dialog) _(7 stories)_
- **Visual** ComposedModal · .cds--btn.cds--modal-close · padding 12px → 0px (inherited from Button) _(7 stories)_
- **Visual** ComposedModal · .cds--modal-container · border-radius 0px → 8px (inherited from Modal) _(6 stories)_
- **Visual** ComposedModal · .cds--btn · border-radius 0px → 0px 0px 0px 7px _(6 stories)_
- **Visual** ComposedModal · .cds--btn · border-radius 0px → 0px 0px 7px (inherited from Button) _(6 stories)_
- **Visual** ComposedModal · .cds--btn · padding 14px 63px 32px 15px → 14px 15px 32px _(6 stories)_
- **Visual** ComposedModal · .cds--text-input · background-color #ffffff → transparent (inherited from TextInput) _(5 stories)_
- **Visual** ComposedModal · .cds--select-input · background-color #ffffff → transparent (inherited from Select) _(5 stories)_
- **Visual** ComposedModal · .cds--text-input · background-image none → linear-gradient(#ffffff, #ffffff), linear-gradient(#c6c6c6 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from TextInput) _(5 stories)_
- **Visual** ComposedModal · .cds--select-input · background-image none → linear-gradient(#ffffff, #ffffff), linear-gradient(#c6c6c6 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from Select) _(5 stories)_
- **Visual** ComposedModal · .cds--text-input · border-bottom 1px solid #8d8d8d → 1px solid transparent (inherited from TextInput) _(5 stories)_
- **Visual** ComposedModal · .cds--select-input · border-bottom 1px solid #8d8d8d → 1px solid transparent (inherited from Select) _(5 stories)_
- **Visual** ComposedModal · .cds--text-input · border-radius 0px → 4px (inherited from TextInput) _(5 stories)_
- **Visual** ComposedModal · .cds--select-input · border-radius 0px → 4px (inherited from Select) _(5 stories)_
- **Visual** ComposedModal · .cds--text-input · border-top/right/left none → 1px solid transparent (inherited from TextInput) _(5 stories)_
- **Visual** ComposedModal · .cds--select-input · border-top/right/left none → 1px solid transparent (inherited from Select) _(5 stories)_
- **Visual** ComposedModal · .cds--popover-content.cds--tooltip-content · border-radius 2px → 4px (inherited from Popover, Tooltip) _(2 stories)_
- **Visual** ComposedModal · .cds--autoalign.cds--dropdown.cds--list-box · background-color #ffffff → transparent (inherited from Dropdown)
- **Visual** ComposedModal · .cds--autoalign.cds--list-box.cds--multi-select · background-color #ffffff → transparent (inherited from MultiSelect)
- **Visual** ComposedModal · .cds--autoalign.cds--dropdown.cds--list-box · background-image none → linear-gradient(#ffffff, #ffffff), linear-gradient(#c6c6c6 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from Dropdown)
- **Visual** ComposedModal · .cds--autoalign.cds--list-box.cds--multi-select · background-image none → linear-gradient(#ffffff, #ffffff), linear-gradient(#c6c6c6 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from MultiSelect)
- **Visual** ComposedModal · .cds--autoalign.cds--dropdown.cds--list-box · border-bottom 1px solid #8d8d8d → 1px solid transparent (inherited from Dropdown)
- **Visual** ComposedModal · .cds--autoalign.cds--list-box.cds--multi-select · border-bottom 1px solid #8d8d8d → 1px solid transparent (inherited from MultiSelect)
- **Visual** ComposedModal · .cds--autoalign.cds--dropdown.cds--list-box · border-radius 0px → 4px (inherited from Dropdown)
- **Visual** ComposedModal · .cds--autoalign.cds--list-box.cds--multi-select · border-radius 0px → 4px (inherited from MultiSelect)
- **Visual** ComposedModal · .cds--dialog.cds--modal-container · border-radius 0px → 8px (inherited from Modal, preview__Dialog)
- **Visual** ComposedModal · .cds--autoalign.cds--dropdown.cds--list-box · border-top/right/left none → 1px solid transparent (inherited from Dropdown)
- **Visual** ComposedModal · .cds--autoalign.cds--list-box.cds--multi-select · border-top/right/left none → 1px solid transparent (inherited from MultiSelect)
- **Visual** ComposedModal · .cds--dialog.cds--modal-container · margin 193.031px 256px → 189.031px 256px (inherited from Modal, preview__Dialog)
- **Layout** ComposedModal · .cds--btn · width 239.38px → 207.38px (-32px) (inherited from Button) _(9 stories)_
- **Layout** ComposedModal · .cds--btn.cds--modal-close · height 48px → 40px (-8px) (inherited from Button) _(7 stories)_
- **Layout** ComposedModal · .cds--btn.cds--modal-close · width 48px → 40px (-8px) (inherited from Button) _(7 stories)_
- **Layout** ComposedModal · .cds--modal-container · height 413.94px → 421.94px (+8px) (inherited from Modal) _(2 stories)_
- **Layout** ComposedModal · .cds--layer-two.cds--modal-content.cds--modal-scroll-content · height 534.02px → 526.02px (-8px) (inherited from Modal) _(2 stories)_
- **Layout** ComposedModal · .cds--modal-container · height 483.84px → 491.84px (+8px) (inherited from Modal)
- **Layout** ComposedModal · .cds--modal-container · height 129.98px → 137.98px (+8px) (inherited from Modal)
- **Layout** ComposedModal · .cds--dialog.cds--modal-container · height 413.94px → 421.94px (+8px) (inherited from Modal, preview__Dialog)
- **Layout** ComposedModal · .cds--dialog-container · height 413.94px → 421.94px (+8px) (inherited from preview__Dialog)
- **Structure** ComposedModal · .cds--popover-caret element removed (inherited from Popover) _(2 stories)_
- **Story** ComposedModal · story removed: enable-focus-wrap-without-sentinels

### ContainedList

_Components · max 0.4% pixels, 1/11 stories differ_

- **Visual** ContainedList · .cds--search-input · background-image none → linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#e0e0e0 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from Search)
- **Visual** ContainedList · .cds--search-magnifier · border-radius 0px → 4px (inherited from Tooltip)
- **Visual** ContainedList · .cds--tag · border-radius 16px → 2px
- **Visual** ContainedList · .cds--search-input · border-radius 0px → 4px (inherited from Search)
- **Visual** ContainedList · .cds--search-input · border-top/right/left none → 1px solid transparent (inherited from Search)
- **Visual** ContainedList · .cds--tooltip-trigger__wrapper · line-height 0px → 16px (inherited from Tooltip)
- **Visual** ContainedList · .cds--popover · line-height 0px → 16px (inherited from Popover)
- **Visual** ContainedList · .cds--autoalign.cds--icon-tooltip.cds--popover-container.cds--tooltip · line-height 0px → 16px (inherited from IconButton)
- **Visual** ContainedList · .cds--search-input · padding 0px 48px → 0px 8px 0px 48px
- **Structure** ContainedList · .cds--autoalign.cds--overflow-menu__container element added (inherited from OverflowMenu)
- **Structure** ContainedList · .cds--overflow-menu__wrapper element removed (inherited from OverflowMenu)

### DataTable

_Components · max 2.0% pixels, 7/26 stories differ_

- **Visual** DataTable · .cds--search-input · background-color #f4f4f4 → transparent (inherited from Search) _(8 stories)_
- **Visual** DataTable · .cds--search-input · background-image none → linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#e0e0e0 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from Search) _(8 stories)_
- **Visual** DataTable · .cds--search-input · border-radius 0px → 4px (inherited from Search) _(8 stories)_
- **Visual** DataTable · .cds--autoalign.cds--icon-tooltip.cds--popover-container.cds--tooltip · display inline-block → block (inherited from Popover, Tooltip) _(8 stories)_
- **Visual** DataTable · .cds--tooltip-trigger__wrapper · line-height 0px → 16px (inherited from Tooltip) _(8 stories)_
- **Visual** DataTable · .cds--popover · line-height 0px → 16px (inherited from Popover) _(8 stories)_
- **Visual** DataTable · .cds--autoalign.cds--icon-tooltip.cds--popover-container.cds--tooltip · line-height 0px → 16px (inherited from IconButton) _(8 stories)_
- **Visual** DataTable · .cds--btn.cds--overflow-menu · padding 8px 0px → 0px (inherited from OverflowMenu) _(8 stories)_
- **Visual** DataTable · .cds--btn · padding 14px 63px 14px 15px → 14px 23px (inherited from Button) _(6 stories)_
- **Visual** DataTable · .cds--search-input · border-bottom 1px solid #8d8d8d → 1px solid transparent (inherited from Search) _(5 stories)_
- **Visual** DataTable · .cds--search-input · border-top/right/left none → 1px solid transparent (inherited from Search) _(5 stories)_
- **Visual** DataTable · .cds--btn__icon · margin 1px 0px 0px 8px → 1.00004px 0px 1.00004px 8px (inherited from Button) _(2 stories)_
- **Visual** DataTable · .cds--search-input · padding 0px 48px → 0px 8px 0px 48px _(2 stories)_
- **Visual** DataTable · .cds--btn.cds--overflow-menu · border-radius 0px → 999999px (pill) (inherited from OverflowMenu)
- **Visual** DataTable · .cds--tooltip-trigger__wrapper · line-height 0px → 18.0001px
- **Visual** DataTable · .cds--popover · line-height 0px → 18.0001px
- **Visual** DataTable · .cds--autoalign.cds--icon-tooltip.cds--popover-container.cds--tooltip · line-height 0px → 18.0001px (inherited from Popover, Tooltip)
- **Visual** DataTable · .cds--search-input · padding 0px 32px → 0px 8px 0px 32px
- **Visual** DataTable · .cds--btn · padding 5.99996px 63px 5.99996px 15px → 5.99996px 15px
- **Layout** DataTable · .cds--btn · width 176.25px → 144.25px (-32px) (inherited from Button) _(5 stories)_
- **Layout** DataTable · .cds--search-input · width 971.75px → 1003.75px (+32px) (inherited from Search) _(2 stories)_
- **Layout** DataTable · .cds--btn · width 136.13px → 104.13px (-32px) (inherited from Button)
- **Layout** DataTable · .cds--search-input · width 987.75px → 1035.75px (+48px) (inherited from Search)
- **Layout** DataTable · .cds--btn · width 176.25px → 128.25px (-48px) (inherited from Button)
- **Layout** DataTable · .cds--table-column-menu · width 103.2px → 114.91px (+11.71px)
- **Structure** DataTable · .cds--autoalign.cds--overflow-menu.cds--overflow-menu__container.cds--toolbar-action element added (inherited from OverflowMenu) _(8 stories)_
- **Structure** DataTable · .cds--overflow-menu__wrapper element removed (inherited from OverflowMenu) _(8 stories)_
- **Structure** DataTable · .cds--autoalign.cds--overflow-menu__container element added (inherited from OverflowMenu)

### DatePicker

_Components · max 1.7% pixels, 8/9 stories differ_

> August 5, 2026: A new preview DatePicker has been added to @carbon/react as preview__DatePicker. It is built on the Temporal API and a framework-agnostic state machine shared with @carbon/web-components, replacing the Flatpickr-based implementation. Stories and documentation can be found in the Components/Preview/preview__DatePicker section of Storybook.

- **Visual** DatePicker · .cds--date-picker__input.cds--date-picker__input--md · background-color #f4f4f4 → transparent _(8 stories)_
- **Visual** DatePicker · .cds--date-picker__input.cds--date-picker__input--md · background-image none → linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#e0e0e0 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) _(7 stories)_
- **Visual** DatePicker · .cds--date-picker__input.cds--date-picker__input--md · border-bottom 1px solid #8d8d8d → 1px solid transparent _(7 stories)_
- **Visual** DatePicker · .cds--date-picker__input.cds--date-picker__input--md · border-radius 0px → 4px _(6 stories)_
- **Visual** DatePicker · .cds--date-picker__input.cds--date-picker__input--md · border-top/right/left none → 1px solid transparent _(6 stories)_
- **Visual** DatePicker · .cds--date-picker__input.cds--date-picker__input--md · background-color #ffffff → transparent _(3 stories)_
- **Visual** DatePicker · .cds--date-picker__input.cds--date-picker__input--md · background-image none → linear-gradient(#ffffff, #ffffff), linear-gradient(#c6c6c6 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) _(3 stories)_
- **Visual** DatePicker · .cds--date-picker__input.cds--date-picker__input--md · border-radius 0px → 4px 0px 0px 4px _(2 stories)_
- **Visual** DatePicker · .cds--date-picker__input.cds--date-picker__input--md · border-radius 0px → 0px 4px 4px 0px _(2 stories)_
- **Visual** DatePicker · .cds--date-picker__input.cds--date-picker__input--md · border-top/left none → 1px solid transparent _(2 stories)_
- **Visual** DatePicker · .cds--date-picker__input.cds--date-picker__input--md · border-top/right none → 1px solid transparent _(2 stories)_
- **Visual** DatePicker · .cds--date-picker__input.cds--date-picker__input--md · background-image linear-gradient(0deg, #4589ff / 16% 0%, 15%, transparent 50%, transparent 100%) → linear-gradient(0deg, #4589ff / 16% 0%, 15%, transparent 50%, transparent 100%), linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#a6c8ff / 64% calc(100% - 4px), #4589ff 100%)
- **Visual** DatePicker · .cds--date-picker__input.cds--date-picker__input--md · border-bottom 1px solid #4589ff → 1px solid transparent
- **Visual** DatePicker · .cds--label · border-radius 0px → 4px
- **Visual** DatePicker · .cds--date-picker__input.cds--skeleton · border-radius 0px → 4px 0px 0px 4px
- **Visual** DatePicker · .cds--date-picker__input.cds--skeleton · border-radius 0px → 0px 4px 4px 0px

### Dropdown

_Components · max 1.4% pixels, 5/9 stories differ_

- **Visual** Dropdown · .cds--autoalign.cds--dropdown.cds--list-box · border-radius 0px → 4px _(8 stories)_
- **Visual** Dropdown · .cds--autoalign.cds--dropdown.cds--list-box · border-top/right/left none → 1px solid transparent _(8 stories)_
- **Visual** Dropdown · .cds--autoalign.cds--dropdown.cds--list-box · background-color #f4f4f4 → transparent _(6 stories)_
- **Visual** Dropdown · .cds--autoalign.cds--dropdown.cds--list-box · background-image none → linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#e0e0e0 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) _(5 stories)_
- **Visual** Dropdown · .cds--autoalign.cds--dropdown.cds--list-box · border-bottom 1px solid #8d8d8d → 1px solid transparent _(5 stories)_
- **Visual** Dropdown · .cds--autoalign.cds--dropdown.cds--list-box · background-color #ffffff → transparent
- **Visual** Dropdown · .cds--autoalign.cds--dropdown.cds--list-box · background-image linear-gradient(0deg, #4589ff / 16% 0%, 15%, transparent 50%, transparent 100%) → linear-gradient(0deg, #4589ff / 16% 0%, 15%, transparent 50%, transparent 100%), linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#a6c8ff / 64% calc(100% - 4px), #4589ff 100%)
- **Visual** Dropdown · .cds--autoalign.cds--dropdown.cds--list-box · background-image none → linear-gradient(#ffffff, #ffffff), linear-gradient(#c6c6c6 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients)
- **Visual** Dropdown · .cds--dropdown.cds--skeleton · border-radius 0px → 4px
- **Layout** Dropdown · .cds--autoalign.cds--dropdown.cds--list-box · width 119.28px → 121.28px (+2px) _(2 stories)_
- **Story** Dropdown · story graduated from Feature Flag: components-dropdown--floating-styles
- **Flag** Dropdown · feature flag enable-v12-dynamic-floating-styles: off in V11 → on by default in V12

### FileUploader

_Components · max 4.5% pixels, 7/8 stories differ_

- **Visual** FileUploader · .cds--btn.cds--file-uploader-button · border-radius 0px → 999999px (pill) _(3 stories)_
- **Visual** FileUploader · .cds--file-browse-btn.cds--file__drop-container · border-radius 0px → 8px _(3 stories)_
- **Visual** FileUploader · .cds--btn.cds--file-uploader-button · padding 9.99996px 63px 9.99996px 15px → 9.99996px 19px _(3 stories)_
- **Visual** FileUploader · .cds--file__selected-file.cds--file__selected-file--md · border-radius 0px → 8px
- **Visual** FileUploader · .cds--file-close · border-radius 0px → 999999px (pill)
- **Visual** FileUploader · .cds--btn.cds--skeleton · border-radius 0px → 999999px (pill) (inherited from Button)
- **Visual** FileUploader · .cds--file__selected-file.cds--file__selected-file--md · gap 8px 0px undefined undefined → 8px 8px undefined undefined
- **Visual** FileUploader · .cds--file__state-container · gap normal normal undefined undefined → 8px 8px undefined undefined
- **Visual** FileUploader · .cds--file__state-container · padding 0px 12px 0px 0px → 0px 8px 0px 0px
- **Layout** FileUploader · .cds--btn.cds--file-uploader-button · width 147.77px → 107.77px (-40px) _(2 stories)_
- **Layout** FileUploader · .cds--btn.cds--file-uploader-button · width 130.28px → 90.28px (-40px)
- **Flag** FileUploader · feature flag enable-enhanced-file-uploader: off in V11 → opt-in

### Fluid Components

_Components · max 5.6% pixels, 28/36 stories differ_

- **Visual** Fluid Components · .cds--form-item · border-radius 0px → 4px _(10 stories)_
- **Visual** Fluid Components · .cds--text-input · border-radius 0px → 4px (inherited from TextInput) _(9 stories)_
- **Visual** Fluid Components · .cds--list-box.cds--skeleton · background-color #e8e8e8 → transparent (inherited from Dropdown) _(5 stories)_
- **Visual** Fluid Components · .cds--form-item · background-color #f4f4f4 → transparent _(5 stories)_
- **Visual** Fluid Components · .cds--list-box.cds--skeleton · background-image none → linear-gradient(#e8e8e8, #e8e8e8), linear-gradient(#e0e0e0 calc(100% - 4px), #c6c6c6 100%) (now drawn with gradients) (inherited from Dropdown) _(5 stories)_
- **Visual** Fluid Components · .cds--form-item · background-image none → linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#e0e0e0 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) _(5 stories)_
- **Visual** Fluid Components · .cds--form-item · border none → 1px solid transparent _(5 stories)_
- **Visual** Fluid Components · .cds--list-box.cds--skeleton · border-bottom 1px solid #c6c6c6 → 1px solid transparent (inherited from Dropdown) _(5 stories)_
- **Visual** Fluid Components · .cds--list-box.cds--skeleton · border-radius 0px → 4px (inherited from Dropdown) _(5 stories)_
- **Visual** Fluid Components · .cds--label.cds--skeleton · border-radius 0px → 4px (inherited from FormLabel) _(5 stories)_
- **Visual** Fluid Components · .cds--skeleton.cds--text-input · border-radius 0px → 4px (inherited from TextInput) _(5 stories)_
- **Visual** Fluid Components · .cds--list-box.cds--skeleton · border-top/right/left none → 1px solid transparent (inherited from Dropdown) _(5 stories)_
- **Visual** Fluid Components · .cds--autoalign.cds--combo-box.cds--list-box · background-color #f4f4f4 → transparent (inherited from ComboBox) _(4 stories)_
- **Visual** Fluid Components · .cds--autoalign.cds--dropdown.cds--list-box · background-color #f4f4f4 → transparent (inherited from Dropdown) _(4 stories)_
- **Visual** Fluid Components · .cds--form-item.cds--text-input-wrapper · background-color #f4f4f4 → transparent (inherited from TextInput) _(4 stories)_
- **Visual** Fluid Components · .cds--text-input · background-color #f4f4f4 → transparent (inherited from TextInput) _(4 stories)_
- **Visual** Fluid Components · .cds--select · background-color #f4f4f4 → transparent (inherited from Select) _(4 stories)_
- **Visual** Fluid Components · .cds--select-input · background-color #f4f4f4 → transparent (inherited from Select) _(4 stories)_
- **Visual** Fluid Components · .cds--autoalign.cds--list-box.cds--multi-select · background-color #f4f4f4 → transparent (inherited from MultiSelect) _(4 stories)_
- **Visual** Fluid Components · .cds--form-item · background-color #e8e8e8 → transparent _(4 stories)_
- **Visual** Fluid Components · .cds--text-input · background-image none → linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#e0e0e0 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from TextInput) _(4 stories)_
- **Visual** Fluid Components · .cds--form-item · background-image none → linear-gradient(#e8e8e8, #e8e8e8), linear-gradient(#e0e0e0 calc(100% - 4px), #c6c6c6 100%) (now drawn with gradients) _(4 stories)_
- **Visual** Fluid Components · .cds--text-input · border-bottom 1px solid #8d8d8d → 1px solid transparent (inherited from TextInput) _(4 stories)_
- **Visual** Fluid Components · .cds--form-item · border-bottom 1px solid #c6c6c6 → 1px solid transparent _(4 stories)_
- **Visual** Fluid Components · .cds--autoalign.cds--combo-box.cds--list-box · border-radius 0px → 4px (inherited from ComboBox) _(4 stories)_
- **Visual** Fluid Components · .cds--autoalign.cds--dropdown.cds--list-box · border-radius 0px → 4px (inherited from Dropdown) _(4 stories)_
- **Visual** Fluid Components · .cds--select-input__wrapper · border-radius 0px → 4px _(4 stories)_
- **Visual** Fluid Components · .cds--select-input · border-radius 0px → 4px (inherited from Select) _(4 stories)_
- **Visual** Fluid Components · .cds--autoalign.cds--list-box.cds--multi-select · border-radius 0px → 4px (inherited from MultiSelect) _(4 stories)_
- **Visual** Fluid Components · .cds--autoalign.cds--combo-box.cds--list-box · border-top/right/left none → 1px solid transparent (inherited from ComboBox) _(4 stories)_
- **Visual** Fluid Components · .cds--autoalign.cds--dropdown.cds--list-box · border-top/right/left none → 1px solid transparent (inherited from Dropdown) _(4 stories)_
- **Visual** Fluid Components · .cds--text-input · border-top/right/left none → 1px solid transparent (inherited from TextInput) _(4 stories)_
- **Visual** Fluid Components · .cds--select-input · border-top/right/left none → 1px solid transparent (inherited from Select) _(4 stories)_
- **Visual** Fluid Components · .cds--autoalign.cds--list-box.cds--multi-select · border-top/right/left none → 1px solid transparent (inherited from MultiSelect) _(4 stories)_
- **Visual** Fluid Components · .cds--form-item · border-top/right/left none → 1px solid transparent _(4 stories)_
- **Visual** Fluid Components · .cds--combo-box.cds--list-box.cds--multi-select · background-color #f4f4f4 → transparent (inherited from MultiSelect) _(3 stories)_
- **Visual** Fluid Components · .cds--autoalign.cds--combo-box.cds--list-box · background-image none → linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#e0e0e0 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from ComboBox) _(3 stories)_
- **Visual** Fluid Components · .cds--autoalign.cds--dropdown.cds--list-box · background-image none → linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#e0e0e0 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from Dropdown) _(3 stories)_
- **Visual** Fluid Components · .cds--select-input · background-image none → linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#e0e0e0 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from Select) _(3 stories)_
- **Visual** Fluid Components · .cds--combo-box.cds--list-box.cds--multi-select · background-image none → linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#e0e0e0 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from MultiSelect) _(3 stories)_
- **Visual** Fluid Components · .cds--autoalign.cds--list-box.cds--multi-select · background-image none → linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#e0e0e0 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from MultiSelect) _(3 stories)_
- **Visual** Fluid Components · .cds--text-input · border-bottom 1px solid #8d8d8d → none _(3 stories)_
- **Visual** Fluid Components · .cds--autoalign.cds--combo-box.cds--list-box · border-bottom 1px solid #8d8d8d → 1px solid transparent (inherited from ComboBox) _(3 stories)_
- **Visual** Fluid Components · .cds--date-picker__input.cds--date-picker__input--md · border-bottom 1px solid #8d8d8d → none _(3 stories)_
- **Visual** Fluid Components · .cds--autoalign.cds--dropdown.cds--list-box · border-bottom 1px solid #8d8d8d → 1px solid transparent (inherited from Dropdown) _(3 stories)_
- **Visual** Fluid Components · .cds--select-input · border-bottom 1px solid #8d8d8d → 1px solid transparent (inherited from Select) _(3 stories)_
- **Visual** Fluid Components · .cds--combo-box.cds--list-box.cds--multi-select · border-bottom 1px solid #8d8d8d → 1px solid transparent (inherited from MultiSelect) _(3 stories)_
- **Visual** Fluid Components · .cds--autoalign.cds--list-box.cds--multi-select · border-bottom 1px solid #8d8d8d → 1px solid transparent (inherited from MultiSelect) _(3 stories)_
- **Visual** Fluid Components · .cds--date-picker__input.cds--date-picker__input--md · border-radius 0px → 4px (inherited from DatePicker) _(3 stories)_
- **Visual** Fluid Components · .cds--combo-box.cds--list-box.cds--multi-select · border-radius 0px → 4px (inherited from MultiSelect) _(3 stories)_
- **Visual** Fluid Components · .cds--autoalign.cds--list-box__wrapper.cds--list-box__wrapper--fluid.cds--multi-select__wrapper · border-radius 0px → 4px (inherited from Dropdown, MultiSelect) _(3 stories)_
- **Visual** Fluid Components · .cds--date-picker__input.cds--date-picker__input--md · border-top/right/left none → 1px solid transparent (inherited from DatePicker) _(3 stories)_
- **Visual** Fluid Components · .cds--combo-box.cds--list-box.cds--multi-select · border-top/right/left none → 1px solid transparent (inherited from MultiSelect) _(3 stories)_
- **Visual** Fluid Components · .cds--search-input · background-color #f4f4f4 → transparent (inherited from Search) _(2 stories)_
- **Visual** Fluid Components · .cds--form-item.cds--password-input-wrapper.cds--text-input-wrapper · background-color #f4f4f4 → transparent (inherited from PasswordInput) _(2 stories)_
- **Visual** Fluid Components · .cds--password-input.cds--text-input · background-color #f4f4f4 → transparent (inherited from PasswordInput) _(2 stories)_
- **Visual** Fluid Components · .cds--search-input · background-image none → linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#e0e0e0 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from Search) _(2 stories)_
- **Visual** Fluid Components · .cds--password-input.cds--text-input · background-image none → linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#e0e0e0 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from PasswordInput) _(2 stories)_
- **Visual** Fluid Components · .cds--number__control-btn · border none → 1px solid transparent (inherited from NumberInput) _(2 stories)_
- **Visual** Fluid Components · .cds--date-picker-container · border-bottom 1px solid #8d8d8d → none (inherited from DatePicker) _(2 stories)_
- **Visual** Fluid Components · .cds--search-input · border-bottom 1px solid #8d8d8d → 1px solid transparent (inherited from Search) _(2 stories)_
- **Visual** Fluid Components · .cds--password-input.cds--text-input · border-bottom 1px solid #8d8d8d → 1px solid transparent (inherited from PasswordInput) _(2 stories)_
- **Visual** Fluid Components · .cds--date-picker__input.cds--date-picker__input--md · border-left 1px solid #8d8d8d → 1px solid #e0e0e0 _(2 stories)_
- **Visual** Fluid Components · .cds--list-box__wrapper.cds--list-box__wrapper--fluid · border-radius 0px → 4px (inherited from Dropdown) _(2 stories)_
- **Visual** Fluid Components · .cds--date-picker__input.cds--date-picker__input--md · border-radius 0px → 4px 0px 0px 4px (inherited from DatePicker) _(2 stories)_
- **Visual** Fluid Components · .cds--date-picker__input.cds--date-picker__input--md · border-radius 0px → 0px 4px 4px 0px (inherited from DatePicker) _(2 stories)_
- **Visual** Fluid Components · .cds--dropdown__wrapper.cds--list-box__wrapper.cds--list-box__wrapper--fluid · border-radius 0px → 4px (inherited from Dropdown) _(2 stories)_
- **Visual** Fluid Components · .cds--search-input · border-radius 0px → 4px (inherited from Search) _(2 stories)_
- **Visual** Fluid Components · .cds--list-box__wrapper.cds--list-box__wrapper--fluid.cds--multi-select__wrapper · border-radius 0px → 4px (inherited from Dropdown, MultiSelect) _(2 stories)_
- **Visual** Fluid Components · .cds--number__control-btn · border-radius 0px → 999999px (pill) (inherited from NumberInput) _(2 stories)_
- **Visual** Fluid Components · .cds--password-input.cds--text-input · border-radius 0px → 4px (inherited from PasswordInput) _(2 stories)_
- **Visual** Fluid Components · .cds--btn.cds--tooltip__trigger · border-radius 0px → 999999px (pill) (inherited from Button, Tooltip) _(2 stories)_
- **Visual** Fluid Components · .cds--tag__close-icon · border-radius 50% → 4px (inherited from Tag) _(2 stories)_
- **Visual** Fluid Components · .cds--tag · border-radius 16px → 4px (inherited from Tag) _(2 stories)_
- **Visual** Fluid Components · .cds--date-picker__input.cds--date-picker__input--md · border-top/left none → 1px solid transparent (inherited from DatePicker) _(2 stories)_
- **Visual** Fluid Components · .cds--date-picker__input.cds--date-picker__input--md · border-top/right none → 1px solid transparent (inherited from DatePicker) _(2 stories)_
- **Visual** Fluid Components · .cds--search-input · border-top/right/left none → 1px solid transparent (inherited from Search) _(2 stories)_
- **Visual** Fluid Components · .cds--password-input.cds--text-input · border-top/right/left none → 1px solid transparent (inherited from PasswordInput) _(2 stories)_
- **Visual** Fluid Components · .cds--number__controls · gap normal normal undefined undefined → 4px 4px undefined undefined (inherited from NumberInput) _(2 stories)_
- **Visual** Fluid Components · .cds--number__controls · margin 0px → 0px 8px 0px 0px (inherited from NumberInput) _(2 stories)_
- **Visual** Fluid Components · .cds--combo-box.cds--list-box.cds--multi-select · background-color #ffffff → transparent (inherited from MultiSelect)
- **Visual** Fluid Components · .cds--autoalign.cds--combo-box.cds--list-box · background-image linear-gradient(0deg, #4589ff / 16% 0%, 15%, transparent 50%, transparent 100%) → linear-gradient(0deg, #4589ff / 16% 0%, 15%, transparent 50%, transparent 100%), linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#a6c8ff / 64% calc(100% - 4px), #4589ff 100%) (inherited from ComboBox)
- **Visual** Fluid Components · .cds--autoalign.cds--dropdown.cds--list-box · background-image linear-gradient(0deg, #4589ff / 16% 0%, 15%, transparent 50%, transparent 100%) → linear-gradient(0deg, #4589ff / 16% 0%, 15%, transparent 50%, transparent 100%), linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#a6c8ff / 64% calc(100% - 4px), #4589ff 100%) (inherited from Dropdown)
- **Visual** Fluid Components · .cds--combo-box.cds--list-box.cds--multi-select · background-image none → linear-gradient(#ffffff, #ffffff), linear-gradient(#c6c6c6 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from MultiSelect)
- **Visual** Fluid Components · .cds--autoalign.cds--list-box.cds--multi-select · background-image linear-gradient(0deg, #4589ff / 16% 0%, 15%, transparent 50%, transparent 100%) → linear-gradient(0deg, #4589ff / 16% 0%, 15%, transparent 50%, transparent 100%), linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#a6c8ff / 64% calc(100% - 4px), #4589ff 100%) (inherited from MultiSelect)
- **Visual** Fluid Components · .cds--select-input · background-image linear-gradient(0deg, #4589ff / 16% 0%, 15%, transparent 50%, transparent 100%) → linear-gradient(0deg, #4589ff / 16% 0%, 15%, transparent 50%, transparent 100%), linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#a6c8ff / 64% calc(100% - 4px), #4589ff 100%) (inherited from Select)
- **Visual** Fluid Components · .cds--text-input · border-bottom 1px solid transparent → none
- **Visual** Fluid Components · .cds--select-input · border-bottom 1px solid #4589ff → 1px solid transparent (inherited from Select)
- **Visual** Fluid Components · .cds--list-box__wrapper.cds--list-box__wrapper--fluid.cds--list-box__wrapper--fluid--condensed · border-radius 0px → 4px (inherited from Dropdown)
- **Visual** Fluid Components · .cds--list-box__wrapper.cds--list-box__wrapper--decorator.cds--list-box__wrapper--fluid · border-radius 0px → 4px (inherited from Dropdown)
- **Visual** Fluid Components · .cds--dropdown__wrapper.cds--list-box__wrapper.cds--list-box__wrapper--fluid.cds--list-box__wrapper--fluid--condensed · border-radius 0px → 4px (inherited from Dropdown)
- **Visual** Fluid Components · .cds--dropdown__wrapper.cds--list-box__wrapper.cds--list-box__wrapper--decorator.cds--list-box__wrapper--fluid · border-radius 0px → 4px (inherited from Dropdown)
- **Visual** Fluid Components · .cds--btn.cds--file-uploader-button · border-radius 0px → 999999px (pill) (inherited from FileUploader)
- **Visual** Fluid Components · .cds--btn · border-radius 0px → 999999px (pill) (inherited from Button)
- **Visual** Fluid Components · .cds--list-box__wrapper.cds--list-box__wrapper--fluid.cds--list-box__wrapper--fluid--condensed.cds--multi-select__wrapper · border-radius 0px → 4px (inherited from Dropdown, MultiSelect)
- **Visual** Fluid Components · .cds--list-box__wrapper.cds--list-box__wrapper--decorator.cds--list-box__wrapper--fluid.cds--multi-select__wrapper · border-radius 0px → 4px (inherited from Dropdown, MultiSelect)
- **Visual** Fluid Components · .cds--select-input · border-top/left none → 1px solid transparent (inherited from Select)
- **Visual** Fluid Components · .cds--btn.cds--file-uploader-button · padding 9.99996px 63px 9.99996px 15px → 9.99996px 19px (inherited from FileUploader)
- **Visual** Fluid Components · .cds--btn · padding 14px 63px 14px 15px → 14px 23px (inherited from Button)
- **Layout** Fluid Components · .cds--text-input · height 64px → 62px (-2px) (inherited from TextInput) _(4 stories)_
- **Layout** Fluid Components · .cds--list-box__field · width 200px → 199px (-1px) (inherited from Dropdown) _(4 stories)_
- **Layout** Fluid Components · .cds--list-box__field::before · width 200px → 199px (-1px) (inherited from Dropdown) _(4 stories)_
- **Layout** Fluid Components · .cds--text-input · height 63px → 62px (-1px) (inherited from TextInput) _(3 stories)_
- **Layout** Fluid Components · .cds--text-input · width 400px → 398px (-2px) (inherited from TextInput) _(3 stories)_
- **Layout** Fluid Components · .cds--label.cds--skeleton · width 200px → 199px (-1px) (inherited from FormLabel) _(3 stories)_
- **Layout** Fluid Components · .cds--label.cds--skeleton::before · width 200px → 199px (-1px) (inherited from FormLabel) _(3 stories)_
- **Layout** Fluid Components · .cds--date-picker-container · height 64px → 63px (-1px) (inherited from DatePicker) _(2 stories)_
- **Layout** Fluid Components · .cds--number__control-btn · height 40px → 24px (-16px) (inherited from NumberInput) _(2 stories)_
- **Layout** Fluid Components · .cds--number__control-btn · width 40px → 24px (-16px) (inherited from NumberInput) _(2 stories)_
- **Layout** Fluid Components · .cds--date-picker-container · width 205.5px → 206.5px (+1px) (inherited from DatePicker)
- **Layout** Fluid Components · .cds--date-picker__input.cds--date-picker__input--md · width 205.5px → 206.5px (+1px) (inherited from DatePicker)
- **Layout** Fluid Components · .cds--btn.cds--file-uploader-button · width 137.45px → 97.45px (-40px) (inherited from Button, FileUploader)
- **Layout** Fluid Components · .cds--btn · width 172.25px → 140.25px (-32px) (inherited from Button)
- **Layout** Fluid Components · .cds--text-input · width 600px → 598px (-2px) (inherited from TextInput)
- **Layout** Fluid Components · .cds--text-input · width 292px → 290px (-2px) (inherited from TextInput)
- **Layout** Fluid Components · .cds--text-input · width 334.67px → 332.67px (-2px) (inherited from TextInput)
- **Layout** Fluid Components · .cds--text-input · width 382px → 380px (-2px) (inherited from TextInput)
- **Layout** Fluid Components · .cds--text-input · width 416px → 414px (-2px) (inherited from TextInput)
- **Layout** Fluid Components · .cds--text-input · width 450px → 448px (-2px) (inherited from TextInput)
- **Layout** Fluid Components · .cds--label.cds--skeleton · width 37.5px → 36.5px (-1px) (inherited from FormLabel)
- **Layout** Fluid Components · .cds--label.cds--skeleton::before · width 37.5px → 36.5px (-1px) (inherited from FormLabel)
- **Layout** Fluid Components · .cds--list-box__field · width 37.5px → 36.5px (-1px) (inherited from Dropdown)
- **Layout** Fluid Components · .cds--list-box__field::before · width 37.5px → 36.5px (-1px) (inherited from Dropdown)
- **Layout** Fluid Components · .cds--list-box__field · width 75px → 74px (-1px) (inherited from Dropdown)
- **Layout** Fluid Components · .cds--list-box__field::before · width 75px → 74px (-1px) (inherited from Dropdown)
- **Layout** Fluid Components · .cds--label.cds--skeleton · width 75px → 74px (-1px) (inherited from FormLabel)
- **Layout** Fluid Components · .cds--label.cds--skeleton::before · width 75px → 74px (-1px) (inherited from FormLabel)
- **Structure** Fluid Components · .cds--number__rule-divider element removed (inherited from NumberInput) _(2 stories)_

### Form

_Components · max 1.4% pixels, 2/2 stories differ_

- **Visual** Form · .cds--search-input · background-color #f4f4f4 → transparent (inherited from Search) _(2 stories)_
- **Visual** Form · .cds--text-input · background-color #f4f4f4 → transparent (inherited from TextInput) _(2 stories)_
- **Visual** Form · .cds--date-picker__input.cds--date-picker__input--md · background-color #f4f4f4 → transparent (inherited from DatePicker) _(2 stories)_
- **Visual** Form · .cds--select-input · background-color #f4f4f4 → transparent (inherited from Select) _(2 stories)_
- **Visual** Form · .cds--password-input.cds--text-input · background-color #f4f4f4 → transparent (inherited from PasswordInput) _(2 stories)_
- **Visual** Form · .cds--combo-box.cds--list-box.cds--multi-select · background-color #f4f4f4 → transparent (inherited from MultiSelect) _(2 stories)_
- **Visual** Form · .cds--autoalign.cds--dropdown.cds--list-box · background-color #f4f4f4 → transparent (inherited from Dropdown) _(2 stories)_
- **Visual** Form · .cds--autoalign.cds--combo-box.cds--list-box · background-color #f4f4f4 → transparent (inherited from ComboBox) _(2 stories)_
- **Visual** Form · .cds--autoalign.cds--list-box.cds--multi-select · background-color #f4f4f4 → transparent (inherited from MultiSelect) _(2 stories)_
- **Visual** Form · .cds--search-input · background-image none → linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#e0e0e0 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from Search) _(2 stories)_
- **Visual** Form · .cds--password-input.cds--text-input · background-image none → linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#e0e0e0 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from PasswordInput) _(2 stories)_
- **Visual** Form · .cds--number__control-btn · border none → 1px solid transparent (inherited from NumberInput) _(2 stories)_
- **Visual** Form · .cds--search-input · border-bottom 1px solid #8d8d8d → 1px solid transparent (inherited from Search) _(2 stories)_
- **Visual** Form · .cds--password-input.cds--text-input · border-bottom 1px solid #8d8d8d → 1px solid transparent (inherited from PasswordInput) _(2 stories)_
- **Visual** Form · .cds--search-input · border-radius 0px → 4px (inherited from Search) _(2 stories)_
- **Visual** Form · .cds--text-input · border-radius 0px → 4px (inherited from TextInput) _(2 stories)_
- **Visual** Form · .cds--date-picker__input.cds--date-picker__input--md · border-radius 0px → 4px 0px 0px 4px (inherited from DatePicker) _(2 stories)_
- **Visual** Form · .cds--date-picker__input.cds--date-picker__input--md · border-radius 0px → 0px 4px 4px 0px (inherited from DatePicker) _(2 stories)_
- **Visual** Form · .cds--date-picker__input.cds--date-picker__input--md · border-radius 0px → 4px (inherited from DatePicker) _(2 stories)_
- **Visual** Form · .cds--number__control-btn · border-radius 0px → 999999px (pill) (inherited from NumberInput) _(2 stories)_
- **Visual** Form · .cds--select-input · border-radius 0px → 4px (inherited from Select) _(2 stories)_
- **Visual** Form · .cds--password-input.cds--text-input · border-radius 0px → 4px (inherited from PasswordInput) _(2 stories)_
- **Visual** Form · .cds--btn.cds--file-uploader-button · border-radius 0px → 999999px (pill) (inherited from FileUploader) _(2 stories)_
- **Visual** Form · .cds--btn · border-radius 0px → 999999px (pill) (inherited from Button) _(2 stories)_
- **Visual** Form · .cds--combo-box.cds--list-box.cds--multi-select · border-radius 0px → 4px (inherited from MultiSelect) _(2 stories)_
- **Visual** Form · .cds--btn.cds--tooltip__trigger · border-radius 0px → 999999px (pill) (inherited from Button, Tooltip) _(2 stories)_
- **Visual** Form · .cds--autoalign.cds--dropdown.cds--list-box · border-radius 0px → 4px (inherited from Dropdown) _(2 stories)_
- **Visual** Form · .cds--autoalign.cds--combo-box.cds--list-box · border-radius 0px → 4px (inherited from ComboBox) _(2 stories)_
- **Visual** Form · .cds--autoalign.cds--list-box.cds--multi-select · border-radius 0px → 4px (inherited from MultiSelect) _(2 stories)_
- **Visual** Form · .cds--date-picker__input.cds--date-picker__input--md · border-top/left none → 1px solid transparent (inherited from DatePicker) _(2 stories)_
- **Visual** Form · .cds--date-picker__input.cds--date-picker__input--md · border-top/right none → 1px solid transparent (inherited from DatePicker) _(2 stories)_
- **Visual** Form · .cds--search-input · border-top/right/left none → 1px solid transparent (inherited from Search) _(2 stories)_
- **Visual** Form · .cds--text-input · border-top/right/left none → 1px solid transparent (inherited from TextInput) _(2 stories)_
- **Visual** Form · .cds--date-picker__input.cds--date-picker__input--md · border-top/right/left none → 1px solid transparent (inherited from DatePicker) _(2 stories)_
- **Visual** Form · .cds--select-input · border-top/right/left none → 1px solid transparent (inherited from Select) _(2 stories)_
- **Visual** Form · .cds--password-input.cds--text-input · border-top/right/left none → 1px solid transparent (inherited from PasswordInput) _(2 stories)_
- **Visual** Form · .cds--combo-box.cds--list-box.cds--multi-select · border-top/right/left none → 1px solid transparent (inherited from MultiSelect) _(2 stories)_
- **Visual** Form · .cds--autoalign.cds--dropdown.cds--list-box · border-top/right/left none → 1px solid transparent (inherited from Dropdown) _(2 stories)_
- **Visual** Form · .cds--autoalign.cds--combo-box.cds--list-box · border-top/right/left none → 1px solid transparent (inherited from ComboBox) _(2 stories)_
- **Visual** Form · .cds--autoalign.cds--list-box.cds--multi-select · border-top/right/left none → 1px solid transparent (inherited from MultiSelect) _(2 stories)_
- **Visual** Form · .cds--number__controls · gap normal normal undefined undefined → 4px 4px undefined undefined (inherited from NumberInput) _(2 stories)_
- **Visual** Form · .cds--number__controls · margin 0px → 0px 8px 0px 0px (inherited from NumberInput) _(2 stories)_
- **Visual** Form · .cds--search-input · padding 0px 40px → 0px 8px 0px 40px (inherited from Search) _(2 stories)_
- **Visual** Form · .cds--btn.cds--file-uploader-button · padding 9.99996px 63px 9.99996px 15px → 9.99996px 19px (inherited from FileUploader) _(2 stories)_
- **Visual** Form · .cds--btn · padding 14px 63px 14px 15px → 14px 23px (inherited from Button) _(2 stories)_
- **Visual** Form · .cds--text-input · background-image none → linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#e0e0e0 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from TextInput)
- **Visual** Form · .cds--date-picker__input.cds--date-picker__input--md · background-image none → linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#e0e0e0 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from DatePicker)
- **Visual** Form · .cds--select-input · background-image none → linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#e0e0e0 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from Select)
- **Visual** Form · .cds--combo-box.cds--list-box.cds--multi-select · background-image none → linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#e0e0e0 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from MultiSelect)
- **Visual** Form · .cds--autoalign.cds--dropdown.cds--list-box · background-image none → linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#e0e0e0 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from Dropdown)
- **Visual** Form · .cds--autoalign.cds--combo-box.cds--list-box · background-image none → linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#e0e0e0 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from ComboBox)
- **Visual** Form · .cds--autoalign.cds--list-box.cds--multi-select · background-image none → linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#e0e0e0 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from MultiSelect)
- **Visual** Form · .cds--text-input · background-image linear-gradient(0deg, #4589ff / 16% 0%, 15%, transparent 50%, transparent 100%) → linear-gradient(0deg, #4589ff / 16% 0%, 15%, transparent 50%, transparent 100%), linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#a6c8ff / 64% calc(100% - 4px), #4589ff 100%) (inherited from TextInput)
- **Visual** Form · .cds--date-picker__input.cds--date-picker__input--md · background-image linear-gradient(0deg, #4589ff / 16% 0%, 15%, transparent 50%, transparent 100%) → linear-gradient(0deg, #4589ff / 16% 0%, 15%, transparent 50%, transparent 100%), linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#a6c8ff / 64% calc(100% - 4px), #4589ff 100%) (inherited from DatePicker)
- **Visual** Form · .cds--select-input · background-image linear-gradient(0deg, #4589ff / 16% 0%, 15%, transparent 50%, transparent 100%) → linear-gradient(0deg, #4589ff / 16% 0%, 15%, transparent 50%, transparent 100%), linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#a6c8ff / 64% calc(100% - 4px), #4589ff 100%) (inherited from Select)
- **Visual** Form · .cds--combo-box.cds--list-box.cds--multi-select · background-image linear-gradient(0deg, #4589ff / 16% 0%, 15%, transparent 50%, transparent 100%) → linear-gradient(0deg, #4589ff / 16% 0%, 15%, transparent 50%, transparent 100%), linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#a6c8ff / 64% calc(100% - 4px), #4589ff 100%) (inherited from MultiSelect)
- **Visual** Form · .cds--autoalign.cds--dropdown.cds--list-box · background-image linear-gradient(0deg, #4589ff / 16% 0%, 15%, transparent 50%, transparent 100%) → linear-gradient(0deg, #4589ff / 16% 0%, 15%, transparent 50%, transparent 100%), linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#a6c8ff / 64% calc(100% - 4px), #4589ff 100%) (inherited from Dropdown)
- **Visual** Form · .cds--autoalign.cds--combo-box.cds--list-box · background-image linear-gradient(0deg, #4589ff / 16% 0%, 15%, transparent 50%, transparent 100%) → linear-gradient(0deg, #4589ff / 16% 0%, 15%, transparent 50%, transparent 100%), linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#a6c8ff / 64% calc(100% - 4px), #4589ff 100%) (inherited from ComboBox)
- **Visual** Form · .cds--autoalign.cds--list-box.cds--multi-select · background-image linear-gradient(0deg, #4589ff / 16% 0%, 15%, transparent 50%, transparent 100%) → linear-gradient(0deg, #4589ff / 16% 0%, 15%, transparent 50%, transparent 100%), linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#a6c8ff / 64% calc(100% - 4px), #4589ff 100%) (inherited from MultiSelect)
- **Visual** Form · .cds--text-input · border-bottom 1px solid #8d8d8d → 1px solid transparent (inherited from TextInput)
- **Visual** Form · .cds--date-picker__input.cds--date-picker__input--md · border-bottom 1px solid #8d8d8d → 1px solid transparent (inherited from DatePicker)
- **Visual** Form · .cds--select-input · border-bottom 1px solid #8d8d8d → 1px solid transparent (inherited from Select)
- **Visual** Form · .cds--text-input · border-bottom 1px solid #8d8d8d → none
- **Visual** Form · .cds--combo-box.cds--list-box.cds--multi-select · border-bottom 1px solid #8d8d8d → 1px solid transparent (inherited from MultiSelect)
- **Visual** Form · .cds--autoalign.cds--dropdown.cds--list-box · border-bottom 1px solid #8d8d8d → 1px solid transparent (inherited from Dropdown)
- **Visual** Form · .cds--autoalign.cds--combo-box.cds--list-box · border-bottom 1px solid #8d8d8d → 1px solid transparent (inherited from ComboBox)
- **Visual** Form · .cds--autoalign.cds--list-box.cds--multi-select · border-bottom 1px solid #8d8d8d → 1px solid transparent (inherited from MultiSelect)
- **Visual** Form · .cds--text-input · border-bottom 1px solid #4589ff → 1px solid transparent (inherited from TextInput)
- **Visual** Form · .cds--date-picker__input.cds--date-picker__input--md · border-bottom 1px solid #4589ff → 1px solid transparent (inherited from DatePicker)
- **Visual** Form · .cds--select-input · border-bottom 1px solid #4589ff → 1px solid transparent (inherited from Select)
- **Visual** Form · .cds--text-input · border-bottom 1px solid transparent → none
- **Visual** Form · .cds--ai-label · margin 0px → 0px 8px 0px 0px
- **Layout** Form · .cds--number__control-btn · height 40px → 24px (-16px) (inherited from NumberInput) _(2 stories)_
- **Layout** Form · .cds--text-input · height 40px → 38px (-2px) (inherited from TextInput) _(2 stories)_
- **Layout** Form · .cds--text-input · height 39px → 38px (-1px) (inherited from TextInput) _(2 stories)_
- **Layout** Form · .cds--number__control-btn · width 40px → 24px (-16px) (inherited from NumberInput) _(2 stories)_
- **Layout** Form · .cds--btn.cds--file-uploader-button · width 137.45px → 97.45px (-40px) (inherited from Button, FileUploader) _(2 stories)_
- **Layout** Form · .cds--btn · width 172.25px → 140.25px (-32px) (inherited from Button) _(2 stories)_
- **Layout** Form · .cds--text-input · width 292px → 290px (-2px) (inherited from TextInput) _(2 stories)_
- **Layout** Form · .cds--text-input · width 600px → 598px (-2px) (inherited from TextInput) _(2 stories)_
- **Structure** Form · .cds--number__rule-divider element removed (inherited from NumberInput)
- **Structure** Form · .cds--number__control-btn element removed (inherited from NumberInput)

### Menu

_Components · max 0.3% pixels, 1/1 stories differ_

- **Visual** Menu · .cds--menu-item · border-radius 0px → 4px
- **Visual** Menu · .cds--menu · border-radius 0px → 8px
- **Visual** Menu · .cds--menu-item-divider · margin 4px 0px → 4px -4px
- **Visual** Menu · .cds--menu · outline none → 1px solid #e0e0e0
- **Visual** Menu · .cds--menu-item · padding 0px 16px → 0px 12px
- **Visual** Menu · .cds--menu · padding 4px 0px → 4px
- **Flag** Menu · feature flag enable-v12-overflowmenu: off in V11 → on by default in V12

### MenuButton

_Components · max 3.7% pixels, 8/8 stories differ_

- **Visual** MenuButton · .cds--btn.cds--menu-button__trigger · border-radius 0px → 999999px (pill) _(8 stories)_
- **Visual** MenuButton · .cds--btn__icon · margin 1px 0px 0px → 1.00004px 0px 1.00004px 16px (inherited from Button) _(8 stories)_
- **Visual** MenuButton · .cds--btn.cds--menu-button__trigger · padding 14px 63px 14px 15px → 14px 23px _(8 stories)_
- **Flag** MenuButton · feature flag enable-v12-dynamic-floating-styles: off in V11 → on by default in V12

### Modal

_Components · max 14.2% pixels, 10/10 stories differ_

- **Visual** Modal · .cds--btn · border-radius 0px → 999999px (pill) (inherited from Button) _(10 stories)_
- **Visual** Modal · .cds--btn · padding 14px 63px 14px 15px → 14px 23px (inherited from Button) _(10 stories)_
- **Visual** Modal · .cds--modal-container · border-radius 0px → 8px _(7 stories)_
- **Visual** Modal · .cds--btn.cds--modal-close · border-radius 0px → 999999px (pill) (inherited from Button) _(7 stories)_
- **Visual** Modal · .cds--modal-header · margin 0px 0px 8px → 0px 0px 16px _(7 stories)_
- **Visual** Modal · .cds--modal-header · padding 16px 48px 0px 16px → 16px 64px 0px 16px _(7 stories)_
- **Visual** Modal · .cds--modal-header__heading · padding 0px 92.3906px 0px 0px → 0px 73.1875px 0px 0px _(7 stories)_
- **Visual** Modal · .cds--btn.cds--modal-close · padding 12px → 0px (inherited from Button) _(7 stories)_
- **Visual** Modal · .cds--btn · border-radius 0px → 0px 0px 0px 7px _(6 stories)_
- **Visual** Modal · .cds--btn · border-radius 0px → 0px 0px 7px (inherited from Button) _(6 stories)_
- **Visual** Modal · .cds--btn · padding 14px 63px 32px 15px → 14px 15px 32px _(6 stories)_
- **Visual** Modal · .cds--text-input · background-color #ffffff → transparent (inherited from TextInput) _(3 stories)_
- **Visual** Modal · .cds--select-input · background-color #ffffff → transparent (inherited from Select) _(3 stories)_
- **Visual** Modal · .cds--text-input · background-image none → linear-gradient(#ffffff, #ffffff), linear-gradient(#c6c6c6 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from TextInput) _(3 stories)_
- **Visual** Modal · .cds--select-input · background-image none → linear-gradient(#ffffff, #ffffff), linear-gradient(#c6c6c6 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from Select) _(3 stories)_
- **Visual** Modal · .cds--text-input · border-bottom 1px solid #8d8d8d → 1px solid transparent (inherited from TextInput) _(3 stories)_
- **Visual** Modal · .cds--select-input · border-bottom 1px solid #8d8d8d → 1px solid transparent (inherited from Select) _(3 stories)_
- **Visual** Modal · .cds--text-input · border-radius 0px → 4px (inherited from TextInput) _(3 stories)_
- **Visual** Modal · .cds--select-input · border-radius 0px → 4px (inherited from Select) _(3 stories)_
- **Visual** Modal · .cds--text-input · border-top/right/left none → 1px solid transparent (inherited from TextInput) _(3 stories)_
- **Visual** Modal · .cds--select-input · border-top/right/left none → 1px solid transparent (inherited from Select) _(3 stories)_
- **Visual** Modal · .cds--autoalign.cds--combo-box.cds--list-box · background-color #ffffff → transparent (inherited from ComboBox) _(2 stories)_
- **Visual** Modal · .cds--autoalign.cds--list-box.cds--multi-select · background-color #ffffff → transparent (inherited from MultiSelect) _(2 stories)_
- **Visual** Modal · .cds--autoalign.cds--combo-box.cds--list-box · background-image none → linear-gradient(#ffffff, #ffffff), linear-gradient(#c6c6c6 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from ComboBox) _(2 stories)_
- **Visual** Modal · .cds--autoalign.cds--list-box.cds--multi-select · background-image none → linear-gradient(#ffffff, #ffffff), linear-gradient(#c6c6c6 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from MultiSelect) _(2 stories)_
- **Visual** Modal · .cds--autoalign.cds--combo-box.cds--list-box · border-bottom 1px solid #8d8d8d → 1px solid transparent (inherited from ComboBox) _(2 stories)_
- **Visual** Modal · .cds--text-input · border-bottom 1px solid #8d8d8d → none _(2 stories)_
- **Visual** Modal · .cds--autoalign.cds--list-box.cds--multi-select · border-bottom 1px solid #8d8d8d → 1px solid transparent (inherited from MultiSelect) _(2 stories)_
- **Visual** Modal · .cds--autoalign.cds--combo-box.cds--list-box · border-radius 0px → 4px (inherited from ComboBox) _(2 stories)_
- **Visual** Modal · .cds--autoalign.cds--list-box.cds--multi-select · border-radius 0px → 4px (inherited from MultiSelect) _(2 stories)_
- **Visual** Modal · .cds--autoalign.cds--combo-box.cds--list-box · border-top/right/left none → 1px solid transparent (inherited from ComboBox) _(2 stories)_
- **Visual** Modal · .cds--autoalign.cds--list-box.cds--multi-select · border-top/right/left none → 1px solid transparent (inherited from MultiSelect) _(2 stories)_
- **Visual** Modal · .cds--autoalign.cds--dropdown.cds--list-box · background-color #ffffff → transparent (inherited from Dropdown)
- **Visual** Modal · .cds--autoalign.cds--dropdown.cds--list-box · background-image none → linear-gradient(#ffffff, #ffffff), linear-gradient(#c6c6c6 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from Dropdown)
- **Visual** Modal · .cds--autoalign.cds--dropdown.cds--list-box · border-bottom 1px solid #8d8d8d → 1px solid transparent (inherited from Dropdown)
- **Visual** Modal · .cds--autoalign.cds--dropdown.cds--list-box · border-radius 0px → 4px (inherited from Dropdown)
- **Visual** Modal · .cds--popover-content.cds--tooltip-content · border-radius 2px → 4px (inherited from Popover, Tooltip)
- **Visual** Modal · .cds--autoalign.cds--dropdown.cds--list-box · border-top/right/left none → 1px solid transparent (inherited from Dropdown)
- **Layout** Modal · .cds--btn · width 168.92px → 136.92px (-32px) (inherited from Button) _(10 stories)_
- **Layout** Modal · .cds--btn.cds--modal-close · height 48px → 40px (-8px) (inherited from Button) _(7 stories)_
- **Layout** Modal · .cds--btn.cds--modal-close · width 48px → 40px (-8px) (inherited from Button) _(7 stories)_
- **Layout** Modal · .cds--text-input · height 40px → 38px (-2px) (inherited from TextInput) _(2 stories)_
- **Layout** Modal · .cds--text-input · width 734px → 732px (-2px) (inherited from TextInput) _(2 stories)_
- **Layout** Modal · .cds--modal-container · height 253.94px → 261.94px (+8px)
- **Layout** Modal · .cds--layer-two.cds--modal-content.cds--modal-scroll-content · height 554px → 546px (-8px)
- **Layout** Modal · .cds--modal-container · height 411.94px → 419.94px (+8px)
- **Layout** Modal · .cds--modal-container · height 110px → 118px (+8px)
- **Layout** Modal · .cds--modal-container · height 565.94px → 573.94px (+8px)
- **Layout** Modal · .cds--modal-container · height 193.98px → 201.98px (+8px)
- **Layout** Modal · .cds--layer-two.cds--modal-content.cds--modal-scroll-content · height 534.02px → 526.02px (-8px)
- **Structure** Modal · .cds--popover-caret element removed (inherited from Popover)
- **Story** Modal · story removed: enable-focus-wrap-without-sentinels

### MultiSelect

_Components · max 5.2% pixels, 10/14 stories differ_

- **Visual** MultiSelect · .cds--autoalign.cds--list-box.cds--multi-select · background-color #f4f4f4 → transparent _(9 stories)_
- **Visual** MultiSelect · .cds--autoalign.cds--list-box.cds--multi-select · border-radius 0px → 4px _(9 stories)_
- **Visual** MultiSelect · .cds--autoalign.cds--list-box.cds--multi-select · border-top/right/left none → 1px solid transparent _(9 stories)_
- **Visual** MultiSelect · .cds--autoalign.cds--list-box.cds--multi-select · background-image none → linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#e0e0e0 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) _(8 stories)_
- **Visual** MultiSelect · .cds--autoalign.cds--list-box.cds--multi-select · border-bottom 1px solid #8d8d8d → 1px solid transparent _(8 stories)_
- **Visual** MultiSelect · .cds--combo-box.cds--list-box.cds--multi-select · background-color #f4f4f4 → transparent _(5 stories)_
- **Visual** MultiSelect · .cds--text-input · border-radius 0px → 4px (inherited from TextInput) _(5 stories)_
- **Visual** MultiSelect · .cds--combo-box.cds--list-box.cds--multi-select · border-radius 0px → 4px _(5 stories)_
- **Visual** MultiSelect · .cds--combo-box.cds--list-box.cds--multi-select · border-top/right/left none → 1px solid transparent _(5 stories)_
- **Visual** MultiSelect · .cds--combo-box.cds--list-box.cds--multi-select · background-image none → linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#e0e0e0 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) _(4 stories)_
- **Visual** MultiSelect · .cds--combo-box.cds--list-box.cds--multi-select · border-bottom 1px solid #8d8d8d → 1px solid transparent _(4 stories)_
- **Visual** MultiSelect · .cds--tag__close-icon · border-radius 50% → 4px (inherited from Tag) _(2 stories)_
- **Visual** MultiSelect · .cds--tag · border-radius 16px → 4px (inherited from Tag) _(2 stories)_
- **Visual** MultiSelect · .cds--combo-box.cds--list-box.cds--multi-select · background-color #ffffff → transparent
- **Visual** MultiSelect · .cds--autoalign.cds--list-box.cds--multi-select · background-color #ffffff → transparent
- **Visual** MultiSelect · .cds--combo-box.cds--list-box.cds--multi-select · background-image linear-gradient(0deg, #4589ff / 16% 0%, 15%, transparent 50%, transparent 100%) → linear-gradient(0deg, #4589ff / 16% 0%, 15%, transparent 50%, transparent 100%), linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#a6c8ff / 64% calc(100% - 4px), #4589ff 100%)
- **Visual** MultiSelect · .cds--combo-box.cds--list-box.cds--multi-select · background-image none → linear-gradient(#ffffff, #ffffff), linear-gradient(#c6c6c6 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients)
- **Visual** MultiSelect · .cds--autoalign.cds--list-box.cds--multi-select · background-image linear-gradient(0deg, #4589ff / 16% 0%, 15%, transparent 50%, transparent 100%) → linear-gradient(0deg, #4589ff / 16% 0%, 15%, transparent 50%, transparent 100%), linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#a6c8ff / 64% calc(100% - 4px), #4589ff 100%)
- **Visual** MultiSelect · .cds--autoalign.cds--list-box.cds--multi-select · background-image none → linear-gradient(#ffffff, #ffffff), linear-gradient(#c6c6c6 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients)
- **Visual** MultiSelect · .cds--btn · border-radius 0px → 999999px (pill) (inherited from Button)
- **Visual** MultiSelect · .cds--btn · padding 14px 63px 14px 15px → 14px 15px (inherited from Button)
- **Visual** MultiSelect · .cds--btn · padding 14px 63px 14px 15px → 14px 23px (inherited from Button)
- **Layout** MultiSelect · .cds--text-input · height 39px → 38px (-1px) (inherited from TextInput) _(5 stories)_
- **Layout** MultiSelect · .cds--text-input · width 300px → 298px (-2px) (inherited from TextInput) _(4 stories)_
- **Layout** MultiSelect · .cds--text-input · width 400px → 398px (-2px) (inherited from TextInput)
- **Layout** MultiSelect · .cds--btn · width 221.69px → 189.69px (-32px) (inherited from Button)
- **Flag** MultiSelect · feature flag enable-v12-dynamic-floating-styles: off in V11 → on by default in V12

### Notifications

_Components · max 0.9% pixels, 2/6 stories differ_

- **Visual** Notifications · .cds--actionable-notification · border-radius 0px → 8px _(2 stories)_
- **Visual** Notifications · .cds--actionable-notification__close-button · border-radius 0px → 999999px (pill) _(2 stories)_
- **Visual** Notifications · .cds--actionable-notification · border-radius 0px → 4px _(2 stories)_
- **Visual** Notifications · .cds--actionable-notification__action-button.cds--btn · border-radius 0px → 999999px (pill)
- **Visual** Notifications · .cds--actionable-notification::before · border-radius 0px → 0px 4px 4px 0px
- **Visual** Notifications · .cds--inline-notification · border-radius 0px → 4px
- **Visual** Notifications · .cds--inline-notification__close-button · border-radius 0px → 999999px (pill)
- **Visual** Notifications · .cds--toast-notification · border-radius 0px → 8px
- **Visual** Notifications · .cds--toast-notification__close-button · border-radius 0px → 999999px (pill)
- **Visual** Notifications · .cds--inline-notification__close-button · margin 0px → 8px
- **Visual** Notifications · .cds--toast-notification__close-button · margin 0px 0px 0px 25.3125px → 8px 8px 0px 33.3125px
- **Story** Notifications · story removed: Focus Wrap Without Sentinels

### NumberInput

_Components · max 1.0% pixels, 1/6 stories differ_

> August 31, 2026: New border-radius tokens have been introduced for various border-radius values. These tokens are accompanied by new visual updates made to input components such as TextInput, NumberInput, Search and more. Updates include rounded corners, a new gradient border, and some added margins and insets for surrounding buttons and menus.

- **Visual** NumberInput · .cds--number__control-btn · border none → 1px solid transparent _(5 stories)_
- **Visual** NumberInput · .cds--number__control-btn · border-radius 0px → 999999px (pill) _(5 stories)_
- **Visual** NumberInput · .cds--number__controls · gap normal normal undefined undefined → 4px 4px undefined undefined _(5 stories)_
- **Visual** NumberInput · .cds--number__controls · margin 0px → 0px 8px 0px 0px _(5 stories)_
- **Visual** NumberInput · .cds--label.cds--skeleton · border-radius 0px → 4px (inherited from FormLabel)
- **Visual** NumberInput · .cds--number.cds--skeleton · border-radius 0px → 4px
- **Visual** NumberInput · .cds--ai-label · margin 0px → 0px 8px 0px 0px
- **Layout** NumberInput · .cds--number__control-btn · height 40px → 24px (-16px) _(5 stories)_
- **Layout** NumberInput · .cds--number__control-btn · width 40px → 24px (-16px) _(5 stories)_
- **Structure** NumberInput · .cds--number__rule-divider element removed _(4 stories)_
- **Structure** NumberInput · .cds--number__control-btn element removed

### Onboarding

_Components · max 60.1% pixels, 4/4 stories differ_

- **API** Onboarding · class prefix c4p-- → cds--
- **API** Onboarding · package @carbon/ibm-products → @carbon/react
- **Visual** Onboarding · .cds--btn · border-radius 0px → 999999px (pill) (inherited from Button) _(3 stories)_
- **Visual** Onboarding · .cds--guidebanner.cds--guidebanner__collapsible · background-image linear-gradient(90deg, #001d6c, #6929c4) → linear-gradient(90deg, #001d6c 0%, #6929c4 100%) _(2 stories)_
- **Visual** Onboarding · .cds--popover-content · border-radius 2px → 8px (inherited from Popover) _(2 stories)_
- **Visual** Onboarding · .cds--popover-content.cds--tooltip-content · border-radius 2px → 4px (inherited from Popover, Tooltip) _(2 stories)_
- **Visual** Onboarding · .cds--btn.cds--guidebanner__toggle-button · border-radius 0px → 999999px (pill) _(2 stories)_
- **Visual** Onboarding · .cds--btn.cds--guidebanner__element-button · border-radius 0px → 999999px (pill) _(2 stories)_
- **Visual** Onboarding · .cds--btn · padding 5.99996px 63px 5.99996px 15px → 5.99996px 15px _(2 stories)_
- **Visual** Onboarding · .cds--btn.cds--guidebanner__toggle-button · padding 9.99996px 15px → 9.99996px 19px _(2 stories)_
- **Visual** Onboarding · .cds--btn.cds--guidebanner__element-button · padding 9.99996px 63px 9.99996px 15px → 9.99996px 19px _(2 stories)_
- **Visual** Onboarding · .cds--guidebanner__navigation · border-top none → 1px solid #8a3ffc
- **Visual** Onboarding · .cds--guidebanner__back-button.cds--guidebanner__back-button--disabled · display none → block
- **Visual** Onboarding · .cds--guidebanner__next-button · display none → block
- **Visual** Onboarding · .cds--btn__icon · margin 0px → 1.00004px 0px 1.00004px 12px (inherited from Button)
- **Visual** Onboarding · .cds--autoalign.cds--icon-tooltip.cds--popover-container.cds--tooltip · margin 0px → 0px 226px 0px 0px (inherited from Popover, Tooltip)
- **Visual** Onboarding · .cds--guidebanner__back-button.cds--guidebanner__back-button--disabled · margin 0px 0px 0px auto → 0px 0px 0px 1063.55px
- **Visual** Onboarding · .cds--guidebanner__element · margin 0px → 16px 0px 0px
- **Visual** Onboarding · .cds--btn · padding 9.99996px 63px 9.99996px 15px → 9.99996px 19px
- **Visual** Onboarding · .cds--guidebanner__element · padding 0px 0px 0px 52px → 0px 52px
- **Visual** Onboarding · .cds--btn.cds--guidebanner__element-button · padding 9.99996px 15px → 9.99996px 19px
- **Layout** Onboarding · .cds--btn · width 113.64px → 65.64px (-48px) (inherited from Button) _(2 stories)_
- **Layout** Onboarding · .cds--btn.cds--guidebanner__element-button · width 138.13px → 98.13px (-40px) _(2 stories)_
- **Layout** Onboarding · .cds--guidebanner.cds--guidebanner__collapsible · height 320.91px → 280.94px (-39.97px)
- **Layout** Onboarding · .cds--btn · height 0px → 40px (+40px) (inherited from Button)
- **Layout** Onboarding · .cds--guidebanner__navigation · height 40px → 41px (+1px)
- **Layout** Onboarding · .cds--guidebanner.cds--guidebanner__collapsible · height 102px → 320.91px (+218.91px)
- **Layout** Onboarding · .cds--btn · width 194.56px → 182.56px (-12px) (inherited from Button)
- **Layout** Onboarding · .cds--btn.cds--guidebanner__toggle-button · width 94.45px → 102.45px (+8px)
- **Layout** Onboarding · .cds--btn · width 0px → 40px (+40px) (inherited from Button)
- **Layout** Onboarding · .cds--btn.cds--guidebanner__toggle-button · width 101.45px → 102.45px (+1px)
- **Layout** Onboarding · .cds--btn.cds--guidebanner__element-button · width 87.28px → 95.28px (+8px)
- **Structure** Onboarding · .cds--layout element added _(2 stories)_
- **Structure** Onboarding · .cds--guidebanner__carousel-elements-container element added _(2 stories)_
- **Structure** Onboarding · .cds--guidebanner__carousel-elements element added _(2 stories)_
- **Structure** Onboarding · .cds--guidebanner__item element added _(2 stories)_
- **Structure** Onboarding · .cds--guidebanner__carousel-elements-container--scrolled element added _(2 stories)_
- **Structure** Onboarding · .cds--guidebanner__carousel-elements-container--scroll-max element added _(2 stories)_
- **Structure** Onboarding · .cds--popover-caret element removed (inherited from Popover) _(2 stories)_
- **Structure** Onboarding · .cds--carousel__elements-container element removed (inherited from Carousel) _(2 stories)_
- **Structure** Onboarding · .cds--carousel__elements element removed (inherited from Carousel) _(2 stories)_
- **Structure** Onboarding · .cds--carousel__item element removed (inherited from Carousel) _(2 stories)_
- **Structure** Onboarding · .cds--carousel__elements-container--scrolled element removed (inherited from Carousel) _(2 stories)_
- **Structure** Onboarding · .cds--carousel__elements-container--scroll-max element removed (inherited from Carousel) _(2 stories)_
- **Structure** Onboarding · .cds--autoalign.cds--icon-tooltip.cds--popover--auto-align.cds--popover--high-contrast.cds--popover--top-start.cds--popover-container.cds--tooltip element added (inherited from IconButton, Popover, Tooltip)
- **Structure** Onboarding · .cds--icon-tooltip.cds--popover--caret.cds--popover--high-contrast.cds--popover--top.cds--popover-container.cds--tooltip element removed (inherited from IconButton, Popover, Tooltip)
- **Structure** Onboarding · .cds--btn.cds--btn--ghost.cds--btn--md.cds--guidebanner__element-button.cds--layout--size-md element removed
- **Structure** Onboarding · .cds--guidebanner__element element removed
- **Structure** Onboarding · .cds--guidebanner__element-title element removed
- **Structure** Onboarding · .cds--guidebanner__element-content element removed
- **Structure** Onboarding · .cds--guidebanner__element-buttons element removed
- **Structure** Onboarding · .cds--guidebanner__element-link.cds--link.cds--link--md element removed
- **Structure** Onboarding · .cds--guidebanner__back-button.cds--guidebanner__back-button--disabled element removed
- **Structure** Onboarding · .cds--icon-tooltip.cds--icon-tooltip--disabled.cds--popover--caret.cds--popover--high-contrast.cds--popover--top.cds--popover-container.cds--tooltip element removed (inherited from IconButton, Popover, Tooltip)
- **Structure** Onboarding · .cds--tooltip-trigger__wrapper element removed (inherited from Tooltip)
- **Structure** Onboarding · .cds--btn.cds--btn--disabled.cds--btn--ghost.cds--btn--icon-only.cds--btn--md.cds--layout--size-md element removed (inherited from Button)
- **Structure** Onboarding · .cds--popover element removed (inherited from Popover)
- **Structure** Onboarding · .cds--guidebanner__next-button element removed
- **Structure** Onboarding · .cds--icon-tooltip.cds--popover--caret.cds--popover--high-contrast.cds--popover--top-end.cds--popover-container.cds--tooltip element removed (inherited from IconButton, Popover, Tooltip)
- **Structure** Onboarding · .cds--btn.cds--btn--ghost.cds--btn--icon-only.cds--btn--md.cds--layout--size-md element removed (inherited from Button)
- **Story** Onboarding · story added: Default (no IBM Products equivalent)
- **Flag** Onboarding · feature flag enable-v12-dynamic-floating-styles: off in V11 → on by default in V12

### OverflowMenu

_Components · max 7.4% pixels, 1/6 stories differ_

- **Visual** OverflowMenu · .cds--btn.cds--overflow-menu · border-radius 0px → 999999px (pill) _(5 stories)_
- **Visual** OverflowMenu · .cds--tooltip-trigger__wrapper · line-height 0px → 16px (inherited from Tooltip)
- **Visual** OverflowMenu · .cds--popover · line-height 0px → 16px (inherited from Popover)
- **Visual** OverflowMenu · .cds--autoalign.cds--icon-tooltip.cds--popover-container.cds--tooltip · line-height 0px → 16px (inherited from IconButton)
- **Structure** OverflowMenu · .cds--autoalign.cds--overflow-menu__container element added _(2 stories)_
- **Structure** OverflowMenu · .cds--overflow-menu__wrapper element removed _(2 stories)_
- **Structure** OverflowMenu · .cds--autoalign.cds--icon-tooltip.cds--popover--auto-align.cds--popover--high-contrast.cds--popover--top.cds--popover-container.cds--tooltip element added (inherited from IconButton, Popover, Tooltip)
- **Structure** OverflowMenu · .cds--tooltip-trigger__wrapper element added (inherited from Tooltip)
- **Structure** OverflowMenu · .cds--btn.cds--btn--ghost.cds--btn--icon-only.cds--overflow-menu element added
- **Structure** OverflowMenu · .cds--btn__icon.cds--overflow-menu__icon element added
- **Structure** OverflowMenu · .cds--popover element added (inherited from Popover)
- **Structure** OverflowMenu · .cds--icon-tooltip.cds--popover--caret.cds--popover--high-contrast.cds--popover--top.cds--popover-container.cds--tooltip element removed (inherited from IconButton, Popover, Tooltip)
- **Structure** OverflowMenu · .cds--tooltip-trigger__wrapper element removed (inherited from Tooltip)
- **Structure** OverflowMenu · .cds--btn.cds--btn--ghost.cds--btn--icon-only.cds--btn--md.cds--layout--size-md.cds--overflow-menu.cds--overflow-menu--md element removed
- **Structure** OverflowMenu · .cds--btn__icon.cds--overflow-menu__icon element removed
- **Structure** OverflowMenu · .cds--popover element removed (inherited from Popover)
- **Story** OverflowMenu · story graduated from Feature Flag: components-overflowmenu--auto-align
- **Story** OverflowMenu · story graduated from Feature Flag: components-overflowmenu--floating-styles
- **Story** OverflowMenu · story graduated from Feature Flag: components-overflowmenu--nested
- **Story** OverflowMenu · story graduated from Feature Flag: components-overflowmenu--with-menu-alignment
- **Story** OverflowMenu · story removed: Default
- **Flag** OverflowMenu · feature flag enable-v12-dynamic-floating-styles: off in V11 → on by default in V12
- **Flag** OverflowMenu · feature flag enable-v12-overflowmenu: off in V11 → on by default in V12

### PageHeader

_Components · max 0.4% pixels, 5/9 stories differ_

- **Visual** PageHeader · .cds--btn · border-radius 0px → 999999px (pill) (inherited from Button) _(8 stories)_
- **Visual** PageHeader · .cds--btn__icon · margin 0px → 1.00004px 0px 1.00004px 12px (inherited from Button) _(5 stories)_
- **Visual** PageHeader · .cds--btn · padding 9.99996px 63px 9.99996px 15px → 9.99996px 19px _(5 stories)_
- **Visual** PageHeader · .cds--tag · border-radius 16px → 4px (inherited from Tag) _(4 stories)_
- **Visual** PageHeader · .cds--tooltip-trigger__wrapper · line-height 0px → 18.0001px _(2 stories)_
- **Visual** PageHeader · .cds--popover · line-height 0px → 18.0001px _(2 stories)_
- **Layout** PageHeader · .cds--btn · width 172.25px → 160.25px (-12px) (inherited from Button) _(5 stories)_
- **Structure** PageHeader · .cds--autoalign.cds--icon-tooltip.cds--popover--auto-align.cds--popover--high-contrast.cds--popover--left.cds--popover-container.cds--tooltip element added (inherited from IconButton, Popover, Tooltip) _(7 stories)_
- **Structure** PageHeader · .cds--icon-tooltip.cds--popover--caret.cds--popover--high-contrast.cds--popover--top.cds--popover-container.cds--tooltip element removed (inherited from IconButton, Popover, Tooltip) _(7 stories)_
- **Structure** PageHeader · .cds--autoalign.cds--overflow-menu__container element added (inherited from OverflowMenu) _(2 stories)_
- **Structure** PageHeader · .cds--autoalign.cds--icon-tooltip.cds--popover--auto-align.cds--popover--high-contrast.cds--popover--right.cds--popover-container.cds--tooltip element added (inherited from IconButton, Popover, Tooltip) _(2 stories)_
- **Structure** PageHeader · .cds--overflow-menu__wrapper element removed (inherited from OverflowMenu) _(2 stories)_
- **Structure** PageHeader · .cds--icon-tooltip.cds--popover--bottom.cds--popover--caret.cds--popover--high-contrast.cds--popover-container.cds--tooltip element removed (inherited from IconButton, Popover, Tooltip) _(2 stories)_

### PasswordInput

_Components · max 0.9% pixels, 1/1 stories differ_

- **Visual** PasswordInput · .cds--password-input.cds--text-input · background-color #f4f4f4 → transparent
- **Visual** PasswordInput · .cds--password-input.cds--text-input · background-image none → linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#e0e0e0 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients)
- **Visual** PasswordInput · .cds--password-input.cds--text-input · border-bottom 1px solid #8d8d8d → 1px solid transparent
- **Visual** PasswordInput · .cds--password-input.cds--text-input · border-radius 0px → 4px
- **Visual** PasswordInput · .cds--btn.cds--tooltip__trigger · border-radius 0px → 999999px (pill) (inherited from Button, Tooltip)
- **Visual** PasswordInput · .cds--password-input.cds--text-input · border-top/right/left none → 1px solid transparent

### Popover

_Components · max 9.6% pixels, 5/6 stories differ_

- **Visual** Popover · .cds--popover-content · border-radius 2px → 8px _(4 stories)_
- **Visual** Popover · .cds--popover-content · border-radius 0px → 8px _(2 stories)_
- **Visual** Popover · .cds--popover-caret · display block → none _(2 stories)_
- **Structure** Popover · .cds--popover-caret element removed
- **Story** Popover · story graduated from Feature Flag: components-popover--floating-styles
- **Flag** Popover · feature flag enable-v12-dynamic-floating-styles: off in V11 → on by default in V12

### ProgressBar

_Components · max 0.0% pixels, 0/4 stories differ_

- **Visual** ProgressBar · .cds--progress-bar__track · border-radius 0px → 999999px (pill) _(4 stories)_
- **Visual** ProgressBar · .cds--progress-bar__track::after · background-color transparent → #0f62fe _(2 stories)_
- **Visual** ProgressBar · .cds--progress-bar__track::after · background-image linear-gradient(90deg, #0f62fe 12.5%, transparent 12.5%) → none _(2 stories)_
- **Visual** ProgressBar · .cds--progress-bar__bar · border-radius 0px → 999999px (pill) _(2 stories)_
- **Visual** ProgressBar · .cds--progress-bar__track::after · border-radius 0px → 999999px (pill) _(2 stories)_
- **Layout** ProgressBar · .cds--progress-bar__track::after · width 1196px → 299px (-897px) _(2 stories)_

### Search

_Components · max 0.5% pixels, 2/5 stories differ_

> August 31, 2026: New border-radius tokens have been introduced for various border-radius values. These tokens are accompanied by new visual updates made to input components such as TextInput, NumberInput, Search and more. Updates include rounded corners, a new gradient border, and some added margins and insets for surrounding buttons and menus.

- **Visual** Search · .cds--search-input · border-radius 0px → 4px _(3 stories)_
- **Visual** Search · .cds--search-input · background-color #f4f4f4 → transparent _(2 stories)_
- **Visual** Search · .cds--search-input · background-image none → linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#e0e0e0 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) _(2 stories)_
- **Visual** Search · .cds--search-input · border-bottom 1px solid #8d8d8d → 1px solid transparent _(2 stories)_
- **Visual** Search · .cds--search-magnifier · border-radius 0px → 4px (inherited from Tooltip) _(2 stories)_
- **Visual** Search · .cds--search-input · border-top/right/left none → 1px solid transparent _(2 stories)_
- **Visual** Search · .cds--search-input · padding 0px 40px → 0px 8px 0px 40px _(2 stories)_
- **Visual** Search · .cds--search-input · background-color #ffffff → transparent
- **Visual** Search · .cds--search-input · background-image none → linear-gradient(#ffffff, #ffffff), linear-gradient(#c6c6c6 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients)

### Select

_Components · max 2.9% pixels, 4/5 stories differ_

- **Visual** Select · .cds--select-input · border-radius 0px → 4px _(4 stories)_
- **Visual** Select · .cds--select-input · background-color #f4f4f4 → transparent _(3 stories)_
- **Visual** Select · .cds--select-input · background-image none → linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#e0e0e0 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) _(3 stories)_
- **Visual** Select · .cds--select-input · border-top/right/left none → 1px solid transparent _(3 stories)_
- **Visual** Select · .cds--select-input · border-bottom 1px solid #8d8d8d → 1px solid transparent _(2 stories)_
- **Visual** Select · .cds--select-input · background-color #ffffff → transparent
- **Visual** Select · .cds--select-input · background-image linear-gradient(0deg, #4589ff / 16% 0%, 15%, transparent 50%, transparent 100%) → linear-gradient(0deg, #4589ff / 16% 0%, 15%, transparent 50%, transparent 100%), linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#a6c8ff / 64% calc(100% - 4px), #4589ff 100%)
- **Visual** Select · .cds--select-input · background-image none → linear-gradient(#ffffff, #ffffff), linear-gradient(#c6c6c6 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients)
- **Visual** Select · .cds--select-input · border none → 1px solid transparent
- **Visual** Select · .cds--select-input · border-bottom 1px solid #4589ff → 1px solid transparent
- **Visual** Select · .cds--label.cds--skeleton · border-radius 0px → 4px (inherited from FormLabel)
- **Visual** Select · .cds--select.cds--skeleton · border-radius 0px → 4px

### StructuredList

_Components · max 7.0% pixels, 3/5 stories differ_

- **Visual** StructuredList · .cds--structured-list-td · padding 16px 16px 24px 0px → 16px 16px 24px
- **Structure** StructuredList · .cds--structured-list.cds--structured-list--selection element added _(2 stories)_
- **Structure** StructuredList · .cds--structured-list-thead element added _(2 stories)_
- **Structure** StructuredList · .cds--structured-list-row.cds--structured-list-row--header-row element added _(2 stories)_
- **Structure** StructuredList · .cds--structured-list-th element added _(2 stories)_
- **Structure** StructuredList · .cds--structured-list-tbody element added _(2 stories)_
- **Structure** StructuredList · .cds--structured-list-row element added _(2 stories)_
- **Structure** StructuredList · .cds--structured-list-td element added _(2 stories)_
- **Structure** StructuredList · .cds--structured-list__icon element added _(2 stories)_
- **Structure** StructuredList · .cds--structured-list.cds--structured-list--selection element removed _(2 stories)_
- **Structure** StructuredList · .cds--structured-list-thead element removed _(2 stories)_
- **Structure** StructuredList · .cds--structured-list-row.cds--structured-list-row--header-row element removed _(2 stories)_
- **Structure** StructuredList · .cds--structured-list-th element removed _(2 stories)_
- **Structure** StructuredList · .cds--structured-list-tbody element removed _(2 stories)_
- **Structure** StructuredList · .cds--structured-list-row element removed _(2 stories)_
- **Structure** StructuredList · .cds--structured-list-td element removed _(2 stories)_
- **Structure** StructuredList · .cds--structured-list-svg element removed _(2 stories)_
- **Structure** StructuredList · .cds--layer-two.cds--layer__with-background element added
- **Structure** StructuredList · .cds--layer-three.cds--layer__with-background element added
- **Structure** StructuredList · .cds--layer-two.cds--layer__with-background element removed
- **Structure** StructuredList · .cds--layer-three.cds--layer__with-background element removed
- **Story** StructuredList · story removed: Selection
- **Story** StructuredList · story removed: With Background Layer
- **Flag** StructuredList · feature flag enable-v12-structured-list-visible-icons: off in V11 → on by default in V12

### Tag

_Components · max 1.4% pixels, 6/6 stories differ_

- **Visual** Tag · .cds--tag · border-radius 16px → 4px _(5 stories)_
- **Visual** Tag · .cds--tag__close-icon · border-radius 50% → 4px _(2 stories)_
- **Visual** Tag · .cds--btn · border-radius 0px → 999999px (pill) (inherited from Button)
- **Visual** Tag · .cds--skeleton.cds--tag · border-radius 16px → 4px
- **Visual** Tag · .cds--btn · padding 14px 63px 14px 15px → 14px 23px (inherited from Button)
- **Layout** Tag · .cds--btn · width 117.81px → 85.81px (-32px) (inherited from Button)

### Tearsheet

_Components · max 4.1% pixels, 10/10 stories differ_

- **Visual** Tearsheet · .cds--btn · border-radius 0px → 999999px (pill) (inherited from Button) _(10 stories)_
- **Visual** Tearsheet · .cds--modal-container.cds--tearsheet__container · border-radius 0px → 8px _(10 stories)_
- **Visual** Tearsheet · .cds--btn.cds--modal-close · border-radius 0px → 999999px (pill) (inherited from Button) _(10 stories)_
- **Visual** Tearsheet · .cds--tearsheet__content__header-actions · margin -14px 0px 0px → 0px _(10 stories)_
- **Visual** Tearsheet · .cds--btn · padding 14px 63px 14px 15px → 14px 23px (inherited from Button) _(10 stories)_
- **Visual** Tearsheet · .cds--btn.cds--modal-close · padding 12px → 0px (inherited from Button) _(10 stories)_
- **Visual** Tearsheet · .cds--text-input · background-color #f4f4f4 → transparent (inherited from TextInput) _(9 stories)_
- **Visual** Tearsheet · .cds--text-input · background-image none → linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#e0e0e0 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from TextInput) _(9 stories)_
- **Visual** Tearsheet · .cds--text-input · border-bottom 1px solid #8d8d8d → 1px solid transparent (inherited from TextInput) _(9 stories)_
- **Visual** Tearsheet · .cds--text-input · border-radius 0px → 4px (inherited from TextInput) _(9 stories)_
- **Visual** Tearsheet · .cds--text-input · border-top/right/left none → 1px solid transparent (inherited from TextInput) _(9 stories)_
- **Visual** Tearsheet · .cds--modal-header.cds--tearsheet__header.cds--tearsheet__header--with-close-icon · padding 24px 32px 0px → 16px 16px 0px _(8 stories)_
- **Visual** Tearsheet · .cds--tearsheet__header-content-wrapper · padding 0px → 0px 0px 0px 16px _(8 stories)_
- **Visual** Tearsheet · .cds--btn · padding 5.99996px 63px 5.99996px 15px → 9.99996px 19px _(8 stories)_
- **Visual** Tearsheet · .cds--number__control-btn · border none → 1px solid transparent (inherited from NumberInput) _(7 stories)_
- **Visual** Tearsheet · .cds--number__control-btn · border-radius 0px → 999999px (pill) (inherited from NumberInput) _(7 stories)_
- **Visual** Tearsheet · .cds--btn.cds--menu-button__trigger · border-radius 0px → 999999px (pill) (inherited from MenuButton) _(7 stories)_
- **Visual** Tearsheet · .cds--popover-content.cds--tooltip-content · border-radius 2px → 4px (inherited from Popover, Tooltip) _(7 stories)_
- **Visual** Tearsheet · .cds--popover-caret · color #161616 → #ffffff (inherited from Popover, Tooltip) _(7 stories)_
- **Visual** Tearsheet · .cds--popover-caret::after · color #161616 → #ffffff (inherited from Popover, Tooltip) _(7 stories)_
- **Visual** Tearsheet · .cds--tearsheet__header-action-item · display none → block _(7 stories)_
- **Visual** Tearsheet · .cds--tearsheet__header-actions-menuButton.cds--tearsheet__header-actions-menuButton--hidden · display block → none _(7 stories)_
- **Visual** Tearsheet · .cds--popover-caret · display block → none (inherited from Popover, Tooltip) _(7 stories)_
- **Visual** Tearsheet · .cds--popover-caret · font-size 16px → 14px (inherited from Popover, Tooltip) _(7 stories)_
- **Visual** Tearsheet · .cds--popover-caret::after · font-size 16px → 14px (inherited from Popover, Tooltip) _(7 stories)_
- **Visual** Tearsheet · .cds--number__controls · gap normal normal undefined undefined → 4px 4px undefined undefined (inherited from NumberInput) _(7 stories)_
- **Visual** Tearsheet · .cds--popover-caret · letter-spacing normal → 0.16px (inherited from Popover, Tooltip) _(7 stories)_
- **Visual** Tearsheet · .cds--popover-caret::after · letter-spacing normal → 0.16px (inherited from Popover, Tooltip) _(7 stories)_
- **Visual** Tearsheet · .cds--popover-caret · line-height 16px → 18.0001px (inherited from Popover, Tooltip) _(7 stories)_
- **Visual** Tearsheet · .cds--popover-caret::after · line-height 16px → 18.0001px (inherited from Popover, Tooltip) _(7 stories)_
- **Visual** Tearsheet · .cds--number__controls · margin 0px → 0px 8px 0px 0px (inherited from NumberInput) _(7 stories)_
- **Visual** Tearsheet · .cds--btn__icon · margin 0px → 1.00004px 0px 1.00004px 12px (inherited from Button) _(7 stories)_
- **Visual** Tearsheet · .cds--btn.cds--menu-button__trigger · padding 5.99996px 63px 5.99996px 15px → 9.99996px 19px (inherited from Button) _(7 stories)_
- **Visual** Tearsheet · .cds--btn · background-color #0050e6 → #0f62fe (inherited from Button) _(3 stories)_
- **Visual** Tearsheet · .cds--tearsheet__header-content-wrapper · gap 16px 16px undefined undefined → 0px 0px undefined undefined _(2 stories)_
- **Visual** Tearsheet · .cds--modal-header.cds--tearsheet__header.cds--tearsheet__header--with-close-icon · padding 24px 32px 0px 16px → 16px 32px 0px 16px _(2 stories)_
- **Visual** Tearsheet · .cds--btn · padding 5.99996px 63px 5.99996px 15px → 5.99996px 15px _(2 stories)_
- **Visual** Tearsheet · .cds--btn.cds--tearsheet__scroller-button · border-radius 0px → 999999px (pill)
- **Visual** Tearsheet · .cds--progress · padding 0px → 0px 0px 0px 16px
- **Visual** Tearsheet · .cds--tearsheet__navigation-bar · padding 0px → 0px 0px 0px 16px
- **Layout** Tearsheet · .cds--btn.cds--modal-close · height 48px → 40px (-8px) (inherited from Button) _(10 stories)_
- **Layout** Tearsheet · .cds--btn.cds--modal-close · width 48px → 40px (-8px) (inherited from Button) _(10 stories)_
- **Layout** Tearsheet · .cds--btn · height 32px → 40px (+8px) (inherited from Button) _(8 stories)_
- **Layout** Tearsheet · .cds--number__control-btn · height 40px → 24px (-16px) (inherited from NumberInput) _(7 stories)_
- **Layout** Tearsheet · .cds--btn.cds--menu-button__trigger · height 32px → 0px (-32px) (inherited from Button, MenuButton) _(7 stories)_
- **Layout** Tearsheet · .cds--btn · width 182.25px → 150.25px (-32px) (inherited from Button) _(7 stories)_
- **Layout** Tearsheet · .cds--number__control-btn · width 40px → 24px (-16px) (inherited from NumberInput) _(7 stories)_
- **Layout** Tearsheet · .cds--btn.cds--menu-button__trigger · width 192px → 0px (-192px) (inherited from Button, MenuButton) _(7 stories)_
- **Layout** Tearsheet · .cds--btn · height 0px → 40px (+40px) (inherited from Button) _(5 stories)_
- **Layout** Tearsheet · .cds--btn · width 133.28px → 93.28px (-40px) (inherited from Button) _(4 stories)_
- **Layout** Tearsheet · .cds--btn · width 0px → 93.28px (+93.28px) (inherited from Button) _(4 stories)_
- **Layout** Tearsheet · .cds--modal-header.cds--tearsheet__header.cds--tearsheet__header--with-close-icon · height 149.98px → 141.98px (-8px) _(3 stories)_
- **Layout** Tearsheet · .cds--tearsheet__main-content · height 479.02px → 487.02px (+8px) _(3 stories)_
- **Layout** Tearsheet · .cds--btn · width 193.56px → 161.56px (-32px) (inherited from Button) _(3 stories)_
- **Layout** Tearsheet · .cds--btn · width 193.56px → 153.56px (-40px) (inherited from Button) _(3 stories)_
- **Layout** Tearsheet · .cds--modal-header.cds--tearsheet__header.cds--tearsheet__header--with-close-icon · height 170.98px → 162.98px (-8px) _(2 stories)_
- **Layout** Tearsheet · .cds--tearsheet__main-content · height 458.02px → 466.02px (+8px) _(2 stories)_
- **Layout** Tearsheet · .cds--modal-header.cds--tearsheet__header.cds--tearsheet__header--with-close-icon · height 215.98px → 213.98px (-2px) _(2 stories)_
- **Layout** Tearsheet · .cds--tearsheet__main-content · height 429.02px → 431.02px (+2px) _(2 stories)_
- **Layout** Tearsheet · .cds--btn · height 0px → 32px (+32px) (inherited from Button) _(2 stories)_
- **Layout** Tearsheet · .cds--btn · width 133.28px → 85.28px (-48px) (inherited from Button) _(2 stories)_
- **Layout** Tearsheet · .cds--btn · width 0px → 85.28px (+85.28px) (inherited from Button) _(2 stories)_
- **Layout** Tearsheet · .cds--modal-header.cds--tearsheet__header.cds--tearsheet__header--with-close-icon · height 167.98px → 159.98px (-8px)
- **Layout** Tearsheet · .cds--tearsheet__influencer · height 543.02px → 551.02px (+8px)
- **Layout** Tearsheet · .cds--tearsheet__main-content · height 462.02px → 470.02px (+8px)
- **Layout** Tearsheet · .cds--tearsheet__influencer · height 560.02px → 568.02px (+8px)
- **Layout** Tearsheet · .cds--modal-header.cds--tearsheet__header.cds--tearsheet__header--with-close-icon · height 202.28px → 194.28px (-8px)
- **Layout** Tearsheet · .cds--tearsheet__main-content · height 426.72px → 434.72px (+8px)
- **Layout** Tearsheet · .cds--modal-header.cds--tearsheet__header.cds--tearsheet__header--with-close-icon · height 207.98px → 199.98px (-8px)
- **Layout** Tearsheet · .cds--tearsheet__main-content · height 421.02px → 429.02px (+8px)
- **Layout** Tearsheet · .cds--btn · width 133.3px → 93.3px (-40px) (inherited from Button)
- **Layout** Tearsheet · .cds--btn · width 0px → 93.3px (+93.3px) (inherited from Button)
- **Structure** Tearsheet · .cds--number__rule-divider element removed (inherited from NumberInput) _(7 stories)_

### TextInput

_Components · max 1.9% pixels, 5/7 stories differ_

> August 31, 2026: New border-radius tokens have been introduced for various border-radius values. These tokens are accompanied by new visual updates made to input components such as TextInput, NumberInput, Search and more. Updates include rounded corners, a new gradient border, and some added margins and insets for surrounding buttons and menus.

- **Visual** TextInput · .cds--text-input · border-top/right/left none → 1px solid transparent _(6 stories)_
- **Visual** TextInput · .cds--text-input · background-color #f4f4f4 → transparent _(5 stories)_
- **Visual** TextInput · .cds--text-input · border-radius 0px → 4px _(5 stories)_
- **Visual** TextInput · .cds--text-input · background-image none → linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#e0e0e0 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) _(4 stories)_
- **Visual** TextInput · .cds--text-input · border-bottom 1px solid #8d8d8d → 1px solid transparent _(4 stories)_
- **Visual** TextInput · .cds--text-input · background-color #ffffff → transparent
- **Visual** TextInput · .cds--text-input · background-image linear-gradient(0deg, #4589ff / 16% 0%, 15%, transparent 50%, transparent 100%) → linear-gradient(0deg, #4589ff / 16% 0%, 15%, transparent 50%, transparent 100%), linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#a6c8ff / 64% calc(100% - 4px), #4589ff 100%)
- **Visual** TextInput · .cds--text-input · background-image none → linear-gradient(#ffffff, #ffffff), linear-gradient(#c6c6c6 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients)
- **Visual** TextInput · .cds--text-input · border-bottom 1px solid #4589ff → 1px solid transparent
- **Visual** TextInput · .cds--label.cds--skeleton · border-radius 0px → 4px (inherited from FormLabel)
- **Visual** TextInput · .cds--skeleton.cds--text-input · border-radius 0px → 4px

### Tile

_Components · max 1.9% pixels, 2/23 stories differ_

- **Visual** Tile · .cds--btn · border-radius 0px → 999999px (pill) (inherited from Button) _(2 stories)_
- **Visual** Tile · .cds--btn · padding 14px 63px 14px 15px → 14px 23px (inherited from Button) _(2 stories)_
- **Layout** Tile · .cds--btn · width 135.13px → 103.13px (-32px) (inherited from Button) _(2 stories)_
- **Structure** Tile · .cds--tile--icon element added _(2 stories)_
- **Flag** Tile · feature flag enable-experimental-tile-contrast: deprecated → opt-in
- **Flag** Tile · feature flag enable-tile-contrast: off in V11 → opt-in
- **Flag** Tile · feature flag enable-v12-tile-default-icons: off in V11 → on by default in V12
- **Flag** Tile · feature flag enable-v12-tile-radio-icons: off in V11 → on by default in V12

### TimePicker

_Components · max 2.0% pixels, 2/2 stories differ_

- **Visual** TimePicker · .cds--text-input.cds--time-picker__input-field · background-color #f4f4f4 → transparent _(2 stories)_
- **Visual** TimePicker · .cds--select-input · background-color #f4f4f4 → transparent _(2 stories)_
- **Visual** TimePicker · .cds--text-input.cds--time-picker__input-field · background-image none → linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#e0e0e0 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) _(2 stories)_
- **Visual** TimePicker · .cds--select-input · background-image none → linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#e0e0e0 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) _(2 stories)_
- **Visual** TimePicker · .cds--text-input.cds--time-picker__input-field · border-bottom 1px solid #8d8d8d → 1px solid transparent _(2 stories)_
- **Visual** TimePicker · .cds--select-input · border-bottom 1px solid #8d8d8d → 1px solid transparent _(2 stories)_
- **Visual** TimePicker · .cds--text-input.cds--time-picker__input-field · border-radius 0px → 4px _(2 stories)_
- **Visual** TimePicker · .cds--select-input · border-radius 0px → 4px _(2 stories)_
- **Visual** TimePicker · .cds--text-input.cds--time-picker__input-field · border-top/right/left none → 1px solid transparent _(2 stories)_
- **Visual** TimePicker · .cds--select-input · border-top/right/left none → 1px solid transparent _(2 stories)_
- **Visual** TimePicker · .cds--text-input.cds--time-picker__input-field · background-color #ffffff → transparent
- **Visual** TimePicker · .cds--select-input · background-color #ffffff → transparent
- **Visual** TimePicker · .cds--text-input.cds--time-picker__input-field · background-image none → linear-gradient(#ffffff, #ffffff), linear-gradient(#c6c6c6 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients)
- **Visual** TimePicker · .cds--select-input · background-image none → linear-gradient(#ffffff, #ffffff), linear-gradient(#c6c6c6 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients)
- **Layout** TimePicker · .cds--select-input · width 85px → 87px (+2px) _(2 stories)_
- **Layout** TimePicker · .cds--select-input · width 143px → 145px (+2px) _(2 stories)_

### Toggle

_Components · max 7.9% pixels, 3/4 stories differ_

- **Visual** Toggle · .cds--toggle__label-text · margin 0px 0px 16px → 0px 0px 8px _(3 stories)_
- **Visual** Toggle · .cds--toggle__label-text.cds--visually-hidden · margin -1px -1px 16px → -1px -1px 8px
- **Story** Toggle · story removed: Toggle

### Toggletip

_Components · max 18.5% pixels, 2/3 stories differ_

- **Visual** Toggletip · .cds--btn · border-radius 0px → 999999px (pill) (inherited from Button) _(2 stories)_
- **Visual** Toggletip · .cds--popover-content · border-radius 2px → 4px _(2 stories)_
- **Visual** Toggletip · .cds--btn · padding 5.99996px 63px 5.99996px 15px → 5.99996px 15px _(2 stories)_
- **Layout** Toggletip · .cds--btn · width 123.97px → 75.97px (-48px) (inherited from Button) _(2 stories)_
- **Story** Toggletip · story graduated from Feature Flag: components-toggletip--floating-styles
- **Flag** Toggletip · feature flag enable-v12-dynamic-floating-styles: off in V11 → on by default in V12

### Tooltip

_Components · max 12.5% pixels, 4/5 stories differ_

- **Visual** Tooltip · .cds--btn · border-radius 0px → 999999px (pill) (inherited from Button) _(3 stories)_
- **Visual** Tooltip · .cds--btn · padding 14px 63px 14px 15px → 14px 23px (inherited from Button) _(3 stories)_
- **Layout** Tooltip · .cds--btn · width 236px → 204px (-32px) (inherited from Button) _(3 stories)_
- **Structure** Tooltip · .cds--autoalign.cds--popover--auto-align.cds--popover--bottom.cds--popover--high-contrast.cds--popover-container.cds--tooltip element added
- **Structure** Tooltip · .cds--tooltip-trigger__wrapper element added
- **Structure** Tooltip · .cds--popover element added (inherited from Popover)
- **Structure** Tooltip · .cds--autoalign.cds--popover--auto-align.cds--popover--bottom.cds--popover--high-contrast.cds--popover-container.cds--tooltip element removed
- **Structure** Tooltip · .cds--tooltip-trigger__wrapper element removed
- **Structure** Tooltip · .cds--popover element removed (inherited from Popover)
- **Story** Tooltip · story graduated from Feature Flag: components-tooltip--floating-styles
- **Flag** Tooltip · feature flag enable-v12-dynamic-floating-styles: off in V11 → on by default in V12

### TreeView

_Components · max 2.0% pixels, 1/6 stories differ_

- **Visual** TreeView · .cds--btn · border-radius 0px → 999999px (pill) (inherited from Button) _(2 stories)_
- **Visual** TreeView · .cds--btn.cds--tree-node__label__text-button · border-radius 0px → 999999px (pill) (inherited from Button)
- **Visual** TreeView · .cds--btn · padding 14px 63px 14px 15px → 14px 23px (inherited from Button)
- **Visual** TreeView · .cds--btn · padding 5.99996px 63px 5.99996px 15px → 5.99996px 15px
- **Layout** TreeView · .cds--btn · width 145.61px → 113.61px (-32px) (inherited from Button)
- **Layout** TreeView · .cds--btn · width 154.92px → 122.92px (-32px) (inherited from Button)
- **Layout** TreeView · .cds--btn · width 202.89px → 154.89px (-48px) (inherited from Button)
- **Layout** TreeView · .cds--btn · width 215.2px → 167.2px (-48px) (inherited from Button)
- **Flag** TreeView · feature flag enable-treeview-controllable: off in V11 → opt-in

### EmptyState

_Examples · max 0.2% pixels, 3/10 stories differ_

- **Visual** EmptyState · .cds--btn.cds--empty-state__action · border-radius 0px → 999999px (pill) _(3 stories)_
- **Visual** EmptyState · .cds--btn.cds--empty-state__action · padding 5.99996px 63px 5.99996px 15px → 5.99996px 15px _(3 stories)_
- **Visual** EmptyState · .cds--search-input · background-color #f4f4f4 → transparent (inherited from Search)
- **Visual** EmptyState · .cds--search-input · background-image none → linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#e0e0e0 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from Search)
- **Visual** EmptyState · .cds--search-input · border-radius 0px → 4px (inherited from Search)
- **Visual** EmptyState · .cds--autoalign.cds--icon-tooltip.cds--popover-container.cds--tooltip · display inline-block → block (inherited from Popover, Tooltip)
- **Visual** EmptyState · .cds--tooltip-trigger__wrapper · line-height 0px → 16px (inherited from Tooltip)
- **Visual** EmptyState · .cds--popover · line-height 0px → 16px (inherited from Popover)
- **Visual** EmptyState · .cds--autoalign.cds--icon-tooltip.cds--popover-container.cds--tooltip · line-height 0px → 16px (inherited from IconButton)
- **Visual** EmptyState · .cds--search-input · padding 0px 48px → 0px 8px 0px 48px
- **Visual** EmptyState · .cds--btn · padding 14px 63px 14px 15px → 14px 23px (inherited from Button)
- **Visual** EmptyState · .cds--btn.cds--overflow-menu · padding 8px 0px → 0px (inherited from OverflowMenu)
- **Layout** EmptyState · .cds--btn.cds--empty-state__action · width 143.45px → 95.45px (-48px) _(2 stories)_
- **Layout** EmptyState · .cds--search-input · width 664.55px → 696.55px (+32px) (inherited from Search)
- **Layout** EmptyState · .cds--btn · width 143.45px → 111.45px (-32px) (inherited from Button)
- **Layout** EmptyState · .cds--btn.cds--empty-state__action · width 181.25px → 133.25px (-48px)
- **Structure** EmptyState · .cds--autoalign.cds--overflow-menu.cds--overflow-menu__container.cds--toolbar-action element added (inherited from OverflowMenu)
- **Structure** EmptyState · .cds--overflow-menu__wrapper element removed (inherited from OverflowMenu)

### preview__Card

_Preview · max 1.6% pixels, 10/17 stories differ_

- **Visual** preview__Card · .cds--card · border-radius 0px → 8px (inherited from GetStartedCard) _(17 stories)_
- **Visual** preview__Card · .cds--btn · border-radius 0px → 999999px (pill) (inherited from Button) _(7 stories)_
- **Visual** preview__Card · .cds--btn · border-radius 0px → 0px 0px 8px _(6 stories)_
- **Visual** preview__Card · .cds--btn · padding 9.99996px 15px → 9.99996px 19px _(6 stories)_
- **Visual** preview__Card · .cds--btn · border-radius 0px → 0px 0px 0px 8px _(5 stories)_
- **Visual** preview__Card · .cds--aspect-ratio.cds--card__media · border-radius 0px → 8px 8px 0px 0px (inherited from AspectRatio, GetStartedCard) _(3 stories)_
- **Visual** preview__Card · .cds--btn · padding 9.99996px 63px 9.99996px 15px → 9.99996px 19px _(3 stories)_
- **Visual** preview__Card · .cds--btn.cds--overflow-menu · border-radius 0px → 999999px (pill) (inherited from OverflowMenu) _(2 stories)_
- **Visual** preview__Card · .cds--tag · border-radius 16px → 4px (inherited from Tag) _(2 stories)_
- **Visual** preview__Card · .cds--btn__icon · margin 0px → 1.00004px 0px 1.00004px 12px (inherited from Button) _(2 stories)_
- **Visual** preview__Card · .cds--btn · padding 5.99996px 63px 5.99996px 15px → 5.99996px 15px _(2 stories)_
- **Visual** preview__Card · .cds--aspect-ratio.cds--card__media · border-radius 0px → 7px 7px 0px 0px (inherited from AspectRatio, GetStartedCard)
- **Visual** preview__Card · .cds--btn · border-radius 0px → 0px 0px 8px 8px
- **Visual** preview__Card · .cds--card__media.cds--card__media--horizontal · border-radius 0px → 8px 0px 0px 8px (inherited from GetStartedCard)
- **Visual** preview__Card · .cds--card__media.cds--card__media--horizontal · border-radius 0px → 0px 8px 8px 0px (inherited from GetStartedCard)
- **Visual** preview__Card · .cds--aspect-ratio.cds--card__media · border-radius 0px → 8px (inherited from AspectRatio, GetStartedCard)
- **Visual** preview__Card · .cds--card__actions-slot · margin 0px -8px 0px 21px → 0px -8px 0px 69px (inherited from GetStartedCard)
- **Visual** preview__Card · .cds--btn__icon · margin 0px 0px 0px 8px → 1.00004px 0px 1.00004px 8px (inherited from Button)
- **Layout** preview__Card · .cds--card · height 348.36px → 346.36px (-2px) (inherited from GetStartedCard)
- **Layout** preview__Card · .cds--card · height 354.36px → 352.36px (-2px) (inherited from GetStartedCard)
- **Layout** preview__Card · .cds--card · height 281.48px → 279.48px (-2px) (inherited from GetStartedCard)
- **Layout** preview__Card · .cds--btn · height 0px → 32px (+32px) (inherited from Button)
- **Layout** preview__Card · .cds--card · height 340.47px → 338.47px (-2px) (inherited from GetStartedCard)
- **Layout** preview__Card · .cds--card · height 462.98px → 460.98px (-2px) (inherited from GetStartedCard)
- **Layout** preview__Card · .cds--btn · width 160.92px → 112.92px (-48px) (inherited from Button)
- **Layout** preview__Card · .cds--btn · width 121.97px → 73.97px (-48px) (inherited from Button)
- **Layout** preview__Card · .cds--btn · width 0px → 73.97px (+73.97px) (inherited from Button)
- **Layout** preview__Card · .cds--btn · width 110.81px → 98.81px (-12px) (inherited from Button)
- **Layout** preview__Card · .cds--btn · width 152.61px → 112.61px (-40px) (inherited from Button)
- **Structure** preview__Card · .cds--autoalign.cds--icon-tooltip.cds--popover--auto-align.cds--popover--high-contrast.cds--popover--right.cds--popover-container.cds--tooltip element added (inherited from IconButton, Popover, Tooltip) _(2 stories)_
- **Structure** preview__Card · .cds--icon-tooltip.cds--popover--caret.cds--popover--high-contrast.cds--popover--top.cds--popover-container.cds--tooltip element removed (inherited from IconButton, Popover, Tooltip) _(2 stories)_

### preview__ChatButton

_Preview · max 2.0% pixels, 1/2 stories differ_

- **Visual** preview__ChatButton · .cds--btn__icon · margin 1px 0px 0px → 1.00004px 0px 1.00004px 16px (inherited from Button)
- **Visual** preview__ChatButton · .cds--btn.cds--chat-btn · padding 14px 63px 14px 15px → 14px 23px

### preview__Layout

_Preview · max 1.9% pixels, 1/1 stories differ_

- **Visual** preview__Layout · .cds--text-input · background-color #f4f4f4 → transparent (inherited from TextInput)
- **Visual** preview__Layout · .cds--text-input · background-image none → linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#e0e0e0 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from TextInput)
- **Visual** preview__Layout · .cds--text-input · border-bottom 1px solid #8d8d8d → 1px solid transparent (inherited from TextInput)
- **Visual** preview__Layout · .cds--text-input · border-radius 0px → 4px (inherited from TextInput)
- **Visual** preview__Layout · .cds--btn · border-radius 0px → 999999px (pill) (inherited from Button)
- **Visual** preview__Layout · .cds--tag · border-radius 16px → 4px (inherited from Tag)
- **Visual** preview__Layout · .cds--tag · border-radius 16px → 2px
- **Visual** preview__Layout · .cds--text-input · border-top/right/left none → 1px solid transparent (inherited from TextInput)
- **Visual** preview__Layout · .cds--btn · padding 14px 63px 14px 15px → 14px 23px (inherited from Button)
- **Visual** preview__Layout · .cds--btn · padding 5.99996px 63px 5.99996px 15px → 5.99996px 15px
- **Visual** preview__Layout · .cds--btn · padding 9.99996px 63px 9.99996px 15px → 9.99996px 19px
- **Layout** preview__Layout · .cds--text-input · width 230.47px → 245.13px (+14.66px) (inherited from TextInput)
- **Layout** preview__Layout · .cds--btn · width 148.61px → 116.61px (-32px) (inherited from Button)
- **Layout** preview__Layout · .cds--text-input · width 230.47px → 245.14px (+14.67px) (inherited from TextInput)
- **Layout** preview__Layout · .cds--btn · width 218.2px → 170.2px (-48px) (inherited from Button)
- **Layout** preview__Layout · .cds--text-input · width 230.47px → 246.47px (+16px) (inherited from TextInput)
- **Layout** preview__Layout · .cds--btn · width 148.61px → 108.61px (-40px) (inherited from Button)

### preview__SidePanel

_Preview · max 0.6% pixels, 12/12 stories differ_

- **Visual** preview__SidePanel · .cds--btn · border-radius 0px → 999999px (pill) (inherited from Button) _(12 stories)_
- **Visual** preview__SidePanel · .cds--btn.cds--side-panel__next__close-button · border-radius 0px → 999999px (pill) (inherited from Button, SidePanel) _(12 stories)_
- **Visual** preview__SidePanel · .cds--btn · padding 14px 63px 14px 15px → 14px 23px (inherited from Button) _(12 stories)_
- **Visual** preview__SidePanel · .cds--text-input · background-color #f4f4f4 → transparent (inherited from TextInput) _(11 stories)_
- **Visual** preview__SidePanel · .cds--autoalign.cds--list-box.cds--multi-select · background-color #f4f4f4 → transparent (inherited from MultiSelect) _(11 stories)_
- **Visual** preview__SidePanel · .cds--text-input · background-image none → linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#e0e0e0 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from TextInput) _(11 stories)_
- **Visual** preview__SidePanel · .cds--autoalign.cds--list-box.cds--multi-select · background-image none → linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#e0e0e0 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from MultiSelect) _(11 stories)_
- **Visual** preview__SidePanel · .cds--text-input · border-bottom 1px solid #8d8d8d → 1px solid transparent (inherited from TextInput) _(11 stories)_
- **Visual** preview__SidePanel · .cds--autoalign.cds--list-box.cds--multi-select · border-bottom 1px solid #8d8d8d → 1px solid transparent (inherited from MultiSelect) _(11 stories)_
- **Visual** preview__SidePanel · .cds--text-input · border-radius 0px → 4px (inherited from TextInput) _(11 stories)_
- **Visual** preview__SidePanel · .cds--autoalign.cds--list-box.cds--multi-select · border-radius 0px → 4px (inherited from MultiSelect) _(11 stories)_
- **Visual** preview__SidePanel · .cds--text-input · border-top/right/left none → 1px solid transparent (inherited from TextInput) _(11 stories)_
- **Visual** preview__SidePanel · .cds--autoalign.cds--list-box.cds--multi-select · border-top/right/left none → 1px solid transparent (inherited from MultiSelect) _(11 stories)_
- **Visual** preview__SidePanel · .cds--popover-content.cds--tooltip-content · border-radius 2px → 4px (inherited from Popover, Tooltip) _(9 stories)_
- **Visual** preview__SidePanel · .cds--btn · padding 14px 63px 14px 15px → 14px 15px (inherited from Button) _(7 stories)_
- **Visual** preview__SidePanel · .cds--btn.cds--overflow-menu · border-radius 0px → 999999px (pill) (inherited from OverflowMenu) _(2 stories)_
- **Visual** preview__SidePanel · .cds--progress-bar__track · border-radius 0px → 999999px (pill) (inherited from ProgressBar)
- **Visual** preview__SidePanel · .cds--progress-bar__bar · border-radius 0px → 999999px (pill) (inherited from ProgressBar)
- **Visual** preview__SidePanel · .cds--btn__icon · margin 0px → 1.00004px 0px 1.00004px 8px (inherited from Button)
- **Visual** preview__SidePanel · .cds--btn · padding 5.99996px 63px 5.99996px 15px → 5.99996px 15px
- **Visual** preview__SidePanel · .cds--btn · padding 9.99996px 15px → 9.99996px 19px
- **Layout** preview__SidePanel · .cds--btn · width 184.41px → 152.41px (-32px) (inherited from Button) _(12 stories)_
- **Layout** preview__SidePanel · .cds--btn · width 131.28px → 99.28px (-32px) (inherited from Button)
- **Layout** preview__SidePanel · .cds--btn · width 112.64px → 88.64px (-24px) (inherited from Button)
- **Layout** preview__SidePanel · .cds--btn · width 143.45px → 119.45px (-24px) (inherited from Button)
- **Layout** preview__SidePanel · .cds--btn · width 66.97px → 74.97px (+8px) (inherited from Button)
- **Layout** preview__SidePanel · .cds--btn · width 58.64px → 66.64px (+8px) (inherited from Button)
- **Structure** preview__SidePanel · .cds--popover-caret element removed (inherited from Popover) _(9 stories)_
- **Structure** preview__SidePanel · .cds--autoalign.cds--icon-tooltip.cds--popover--auto-align.cds--popover--high-contrast.cds--popover--right.cds--popover-container.cds--tooltip element added (inherited from IconButton, Popover, Tooltip) _(2 stories)_
- **Structure** preview__SidePanel · .cds--icon-tooltip.cds--popover--caret.cds--popover--high-contrast.cds--popover--top.cds--popover-container.cds--tooltip element removed (inherited from IconButton, Popover, Tooltip) _(2 stories)_

## Inherited (15)

### Accordion

_Components · max 0.0% pixels, 0/4 stories differ_

- **Visual** Accordion · .cds--btn · padding 14px 63px 14px 15px → 14px 15px (inherited from Button)

### CopyButton

_Components · max 0.0% pixels, 0/1 stories differ_

- **Visual** CopyButton · .cds--btn.cds--copy.cds--copy-btn · border-radius 0px → 999999px (pill) (inherited from Button)

### ErrorBoundary

_Components · max 10.6% pixels, 2/2 stories differ_

- **Visual** ErrorBoundary · .cds--btn · border-radius 0px → 999999px (pill) (inherited from Button) _(2 stories)_
- **Visual** ErrorBoundary · .cds--btn · padding 14px 63px 14px 15px → 14px 23px (inherited from Button) _(2 stories)_
- **Layout** ErrorBoundary · .cds--btn · width 217.38px → 185.38px (-32px) (inherited from Button) _(2 stories)_

### FormLabel

_Components · max 0.0% pixels, 0/2 stories differ_

- **Visual** FormLabel · .cds--actionable-notification · border-radius 0px → 8px (inherited from Notifications)
- **Visual** FormLabel · .cds--actionable-notification::before · border-radius 0px → 0px 4px 4px 0px (inherited from Notifications)

### IconButton

_Components · max 10.6% pixels, 1/2 stories differ_

- **Visual** IconButton · .cds--btn · border-radius 0px → 999999px (pill) (inherited from Button) _(2 stories)_
- **Visual** IconButton · .cds--popover-content.cds--tooltip-content · border-radius 2px → 4px (inherited from Popover, Tooltip)
- **Structure** IconButton · .cds--popover-caret element removed (inherited from Popover)

### InlineLoading

_Components · max 0.0% pixels, 0/2 stories differ_

- **Visual** InlineLoading · .cds--btn · padding 14px 63px 14px 15px → 14px 15px (inherited from Button)

### Loading

_Components · max 18.2% pixels, 2/3 stories differ_

- **Visual** Loading · .cds--btn · border-radius 0px → 999999px (pill) (inherited from Button) _(2 stories)_
- **Visual** Loading · .cds--btn · padding 14px 63px 14px 15px → 14px 23px (inherited from Button) _(2 stories)_
- **Layout** Loading · .cds--btn · width 110.81px → 78.81px (-32px) (inherited from Button)
- **Layout** Loading · .cds--btn · width 157.61px → 125.61px (-32px) (inherited from Button)

### Pagination

_Components · max 1.3% pixels, 1/7 stories differ_

- **Visual** Pagination · .cds--popover-content.cds--tooltip-content · border-radius 2px → 4px (inherited from Popover, Tooltip)
- **Structure** Pagination · .cds--popover-caret element removed (inherited from Popover)

### Slider

_Components · max 0.3% pixels, 2/10 stories differ_

- **Visual** Slider · .cds--slider-text-input.cds--text-input · background-color #f4f4f4 → transparent (inherited from TextInput) _(5 stories)_
- **Visual** Slider · .cds--slider-text-input.cds--text-input · background-image none → linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#e0e0e0 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from TextInput) _(5 stories)_
- **Visual** Slider · .cds--slider-text-input.cds--text-input · border-bottom 1px solid #8d8d8d → 1px solid transparent (inherited from TextInput) _(5 stories)_
- **Visual** Slider · .cds--slider-text-input.cds--text-input · border-radius 0px → 4px (inherited from TextInput) _(5 stories)_
- **Visual** Slider · .cds--slider-text-input.cds--text-input · border-top/right/left none → 1px solid transparent (inherited from TextInput) _(5 stories)_
- **Visual** Slider · .cds--slider-text-input.cds--text-input · background-color #ffffff → transparent (inherited from TextInput) _(2 stories)_
- **Visual** Slider · .cds--slider-text-input.cds--text-input · background-image none → linear-gradient(#ffffff, #ffffff), linear-gradient(#c6c6c6 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from TextInput) _(2 stories)_

### Tabs

_Components · max 3.5% pixels, 5/17 stories differ_

- **Visual** Tabs · .cds--btn · border-radius 0px → 999999px (pill) (inherited from Button) _(3 stories)_
- **Visual** Tabs · .cds--btn · padding 14px 63px 14px 15px → 14px 23px (inherited from Button) _(3 stories)_
- **Visual** Tabs · .cds--popover-content.cds--tooltip-content · border-radius 2px → 4px (inherited from Popover, Tooltip) _(2 stories)_
- **Layout** Tabs · .cds--btn · width 117.81px → 85.81px (-32px) (inherited from Button) _(3 stories)_
- **Structure** Tabs · .cds--popover-caret element removed (inherited from Popover) _(2 stories)_

### UI Shell

_Components · max 0.2% pixels, 12/12 stories differ_

- **Visual** UI Shell · .cds--btn · border-radius 0px → 999999px (pill) (inherited from Button) _(12 stories)_
- **Visual** UI Shell · .cds--btn · padding 14px 63px 14px 15px → 14px 23px (inherited from Button) _(12 stories)_
- **Layout** UI Shell · .cds--btn · width 168.92px → 136.92px (-32px) (inherited from Button) _(12 stories)_

### preview__DatePicker

_Preview · max 1.7% pixels, 8/9 stories differ_

> August 5, 2026: A new preview DatePicker has been added to @carbon/react as preview__DatePicker. It is built on the Temporal API and a framework-agnostic state machine shared with @carbon/web-components, replacing the Flatpickr-based implementation. Stories and documentation can be found in the Components/Preview/preview__DatePicker section of Storybook.

- **Visual** preview__DatePicker · .cds--date-picker__input · background-color #f4f4f4 → transparent (inherited from DatePicker) _(8 stories)_
- **Visual** preview__DatePicker · .cds--date-picker__input · background-image none → linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#e0e0e0 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from DatePicker) _(7 stories)_
- **Visual** preview__DatePicker · .cds--date-picker__input · border-bottom 1px solid #8d8d8d → 1px solid transparent (inherited from DatePicker) _(7 stories)_
- **Visual** preview__DatePicker · .cds--date-picker__input · border-radius 0px → 4px (inherited from DatePicker) _(6 stories)_
- **Visual** preview__DatePicker · .cds--date-picker__input · border-top/right/left none → 1px solid transparent (inherited from DatePicker) _(6 stories)_
- **Visual** preview__DatePicker · .cds--date-picker__input · background-color #ffffff → transparent (inherited from DatePicker) _(3 stories)_
- **Visual** preview__DatePicker · .cds--date-picker__input · background-image none → linear-gradient(#ffffff, #ffffff), linear-gradient(#c6c6c6 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from DatePicker) _(3 stories)_
- **Visual** preview__DatePicker · .cds--date-picker__input · border-radius 0px → 4px 0px 0px 4px (inherited from DatePicker) _(2 stories)_
- **Visual** preview__DatePicker · .cds--date-picker__input · border-radius 0px → 0px 4px 4px 0px (inherited from DatePicker) _(2 stories)_
- **Visual** preview__DatePicker · .cds--date-picker__input · border-top/left none → 1px solid transparent (inherited from DatePicker) _(2 stories)_
- **Visual** preview__DatePicker · .cds--date-picker__input · border-top/right none → 1px solid transparent (inherited from DatePicker) _(2 stories)_
- **Visual** preview__DatePicker · .cds--date-picker__input · background-image linear-gradient(0deg, #4589ff / 16% 0%, 15%, transparent 50%, transparent 100%) → linear-gradient(0deg, #4589ff / 16% 0%, 15%, transparent 50%, transparent 100%), linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#a6c8ff / 64% calc(100% - 4px), #4589ff 100%) (inherited from DatePicker)
- **Visual** preview__DatePicker · .cds--date-picker__input · border-bottom 1px solid #4589ff → 1px solid transparent (inherited from DatePicker)
- **Visual** preview__DatePicker · .cds--label.cds--skeleton · border-radius 0px → 4px (inherited from FormLabel)
- **Visual** preview__DatePicker · .cds--date-picker__input.cds--skeleton · border-radius 0px → 4px 0px 0px 4px (inherited from DatePicker)
- **Visual** preview__DatePicker · .cds--date-picker__input.cds--skeleton · border-radius 0px → 0px 4px 4px 0px (inherited from DatePicker)

### preview__Dialog

_Preview · max 15.4% pixels, 5/5 stories differ_

- **Visual** preview__Dialog · .cds--btn · border-radius 0px → 999999px (pill) (inherited from Button) _(5 stories)_
- **Visual** preview__Dialog · .cds--btn · padding 14px 63px 14px 15px → 14px 23px (inherited from Button) _(5 stories)_
- **Visual** preview__Dialog · .cds--text-input · background-color #ffffff → transparent (inherited from TextInput) _(3 stories)_
- **Visual** preview__Dialog · .cds--select-input · background-color #ffffff → transparent (inherited from Select) _(3 stories)_
- **Visual** preview__Dialog · .cds--text-input · background-image none → linear-gradient(#ffffff, #ffffff), linear-gradient(#c6c6c6 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from TextInput) _(3 stories)_
- **Visual** preview__Dialog · .cds--select-input · background-image none → linear-gradient(#ffffff, #ffffff), linear-gradient(#c6c6c6 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from Select) _(3 stories)_
- **Visual** preview__Dialog · .cds--text-input · border-bottom 1px solid #8d8d8d → 1px solid transparent (inherited from TextInput) _(3 stories)_
- **Visual** preview__Dialog · .cds--select-input · border-bottom 1px solid #8d8d8d → 1px solid transparent (inherited from Select) _(3 stories)_
- **Visual** preview__Dialog · .cds--text-input · border-radius 0px → 4px (inherited from TextInput) _(3 stories)_
- **Visual** preview__Dialog · .cds--select-input · border-radius 0px → 4px (inherited from Select) _(3 stories)_
- **Visual** preview__Dialog · .cds--popover-content.cds--tooltip-content · border-radius 2px → 4px (inherited from Popover, Tooltip) _(3 stories)_
- **Visual** preview__Dialog · .cds--text-input · border-top/right/left none → 1px solid transparent (inherited from TextInput) _(3 stories)_
- **Visual** preview__Dialog · .cds--select-input · border-top/right/left none → 1px solid transparent (inherited from Select) _(3 stories)_
- **Visual** preview__Dialog · .cds--btn · padding 14px 63px 14px 15px → 14px 15px (inherited from Button) _(3 stories)_
- **Layout** preview__Dialog · .cds--btn · width 157.77px → 125.77px (-32px) (inherited from Button) _(5 stories)_
- **Structure** preview__Dialog · .cds--popover-caret element removed (inherited from Popover) _(3 stories)_

### preview__OverflowMenuV2

_Preview · max 0.0% pixels, 0/1 stories differ_

- **Visual** preview__OverflowMenuV2 · .cds--btn.cds--overflow-menu · border-radius 0px → 999999px (pill) (inherited from OverflowMenu)

### preview_Text

_Preview · max 0.2% pixels, 1/4 stories differ_

- **Visual** preview_Text · .cds--autoalign.cds--dropdown.cds--list-box · background-color #f4f4f4 → transparent (inherited from Dropdown)
- **Visual** preview_Text · .cds--autoalign.cds--dropdown.cds--list-box · background-image none → linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#e0e0e0 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from Dropdown)
- **Visual** preview_Text · .cds--autoalign.cds--dropdown.cds--list-box · border-bottom 1px solid #8d8d8d → 1px solid transparent (inherited from Dropdown)
- **Visual** preview_Text · .cds--btn · border-radius 0px → 999999px (pill) (inherited from Button)
- **Visual** preview_Text · .cds--autoalign.cds--dropdown.cds--list-box · border-radius 0px → 4px (inherited from Dropdown)
- **Visual** preview_Text · .cds--autoalign.cds--dropdown.cds--list-box · border-top/right/left none → 1px solid transparent (inherited from Dropdown)
- **Visual** preview_Text · .cds--btn · padding 14px 15px → 14px 23px (inherited from Button)
- **Layout** preview_Text · .cds--btn · width 71.95px → 87.95px (+16px) (inherited from Button)

## Migrated (26)

### ConditionBuilder

_Components · max 0.0% pixels, 0/4 stories differ_

- **API** ConditionBuilder · class prefix c4p-- → cds--
- **API** ConditionBuilder · package @carbon/ibm-products → @carbon/react
- **Visual** ConditionBuilder · .cds--btn.cds--condition-builder__addConditionText-button · border-radius 0px → 999999px (pill) _(3 stories)_
- **Visual** ConditionBuilder · .cds--btn__icon · margin 0px 0px 0px 8px → 1.00004px 0px 1.00004px 8px (inherited from Button) _(3 stories)_
- **Visual** ConditionBuilder · .cds--condition-builder__button.cds--condition-builder__close-condition · background-color #ffffff → #f4f4f4
- **Visual** ConditionBuilder · .cds--condition-builder__add-button.cds--condition-builder__button · background-color #ffffff → #f4f4f4
- **Visual** ConditionBuilder · .cds--condition-builder__button · background-color #ffffff → #f4f4f4
- **Visual** ConditionBuilder · .cds--condition-builder__button.cds--condition-builder__property-field · background-color #ffffff → #f4f4f4
- **Visual** ConditionBuilder · .cds--condition-builder__button.cds--condition-builder__statement-button · background-color #ffffff → #f4f4f4
- **Visual** ConditionBuilder · .cds--condition-builder__button.cds--condition-builder__connector-button · background-color #ffffff → #f4f4f4
- **Visual** ConditionBuilder · .cds--condition-builder__button.cds--condition-builder__text-ellipsis · background-color #ffffff → #f4f4f4
- **Visual** ConditionBuilder · .cds--condition-builder__button.cds--condition-builder__text-ellipsis · display block → inline-flex
- **Structure** ConditionBuilder · .cds--layout element added _(4 stories)_
- **Story** ConditionBuilder · story added: Default (no IBM Products equivalent)
- **Story** ConditionBuilder · story added: Controlled Hierarchical (no IBM Products equivalent)
- **Story** ConditionBuilder · story added: Hierarchical (no IBM Products equivalent)
- **Story** ConditionBuilder · story added: Hierarchical With Actions (no IBM Products equivalent)
- **Story** ConditionBuilder · story added: Hierarchical With Initial State (no IBM Products equivalent)
- **Story** ConditionBuilder · story added: With Custom Operators (no IBM Products equivalent)
- **Story** ConditionBuilder · story added: With Custom Statements (no IBM Products equivalent)

### EditInPlace

_Components · max 7.2% pixels, 4/4 stories differ_

- **API** EditInPlace · class prefix c4p-- → cds--
- **API** EditInPlace · package @carbon/ibm-products → @carbon/react
- **Visual** EditInPlace · .cds--edit-in-place__text-input.cds--text-input · border-radius 0px → 4px _(4 stories)_
- **Structure** EditInPlace · .cds--layout element added _(4 stories)_

### FullPageError

_Components · max 0.0% pixels, 0/1 stories differ_

- **API** FullPageError · class prefix c4p-- → cds--
- **API** FullPageError · package @carbon/ibm-products → @carbon/react
- **Visual** FullPageError · .cds--full-page-error__label · font-size 47.25px → 47.2501px
- **Visual** FullPageError · .cds--full-page-error__title · font-size 47.25px → 47.2501px
- **Visual** FullPageError · .cds--full-page-error__label · line-height 56.2275px → 56.2276px
- **Visual** FullPageError · .cds--full-page-error__title · line-height 56.2275px → 56.2276px
- **Structure** FullPageError · .cds--layout element added
- **Structure** FullPageError · .cds--breadcrumb element added (inherited from Breadcrumb)
- **Structure** FullPageError · .cds--breadcrumb-item element added (inherited from Breadcrumb)
- **Structure** FullPageError · .cds--link element added (inherited from Link)
- **Structure** FullPageError · .cds--breadcrumb-with-overflow.cds--breadcrumb-with-overflow__with-items element removed
- **Structure** FullPageError · .cds--breadcrumb-with-overflow__space element removed
- **Structure** FullPageError · .cds--breadcrumb-with-overflow__breadcrumb-container.cds--breadcrumb-with-overflow__breadcrumb-container-with-items element removed
- **Structure** FullPageError · .cds--breadcrumb element removed (inherited from Breadcrumb)
- **Structure** FullPageError · .cds--breadcrumb-item.cds--breadcrumb-with-overflow__displayed-breadcrumb element removed (inherited from Breadcrumb)
- **Structure** FullPageError · .cds--link element removed (inherited from Link)
- **Story** FullPageError · story added: Error 403 (no IBM Products equivalent)
- **Story** FullPageError · story added: Error 404 (no IBM Products equivalent)

### InterstitialScreen

_Components · max 0.8% pixels, 4/6 stories differ_

- **API** InterstitialScreen · class prefix c4p-- → cds--
- **API** InterstitialScreen · package @carbon/ibm-products → @carbon/react
- **Visual** InterstitialScreen · .cds--interstitial-screen--body · background-color #f4f4f4 → #ffffff _(6 stories)_
- **Visual** InterstitialScreen · .cds--btn · border-radius 0px → 999999px (pill) (inherited from Button) _(6 stories)_
- **Visual** InterstitialScreen · .cds--btn · padding 14px 63px 32px 15px → 14px 15px 32px _(6 stories)_
- **Visual** InterstitialScreen · .cds--btn · padding 14px 63px 14px 15px → 14px 23px (inherited from Button) _(6 stories)_
- **Visual** InterstitialScreen · .cds--progress-line · background-color #c6c6c6 → #e0e0e0 (inherited from ProgressIndicator) _(4 stories)_
- **Visual** InterstitialScreen · .cds--modal-header · background-color #ffffff → #f4f4f4 _(4 stories)_
- **Visual** InterstitialScreen · .cds--btn-set.cds--modal-footer · background-color #f4f4f4 → #ffffff (inherited from Button) _(4 stories)_
- **Visual** InterstitialScreen · .cds--modal-container · background-color #ffffff → #f4f4f4 (inherited from Modal) _(4 stories)_
- **Visual** InterstitialScreen · .cds--modal-container · border 1px solid #e0e0e0 → 1px solid #c6c6c6 (inherited from Modal) _(4 stories)_
- **Visual** InterstitialScreen · .cds--modal-header · border-bottom 1px solid #e0e0e0 → 1px solid #c6c6c6 _(4 stories)_
- **Visual** InterstitialScreen · .cds--btn · border-radius 0px → 0px 0px 0px 7px _(4 stories)_
- **Visual** InterstitialScreen · .cds--btn · border-radius 0px → 0px 0px 7px (inherited from Button) _(4 stories)_
- **Visual** InterstitialScreen · .cds--popover-content.cds--tooltip-content · border-radius 2px → 4px (inherited from Popover, Tooltip) _(4 stories)_
- **Visual** InterstitialScreen · .cds--modal-container · border-radius 0px → 8px (inherited from Modal) _(4 stories)_
- **Visual** InterstitialScreen · .cds--btn.cds--modal-close · border-radius 0px → 999999px (pill) (inherited from Button) _(4 stories)_
- **Visual** InterstitialScreen · .cds--btn-set.cds--modal-footer · border-top 1px solid #e0e0e0 → 1px solid #c6c6c6 (inherited from Button) _(4 stories)_
- **Visual** InterstitialScreen · .cds--btn.cds--modal-close · box-shadow #0f62fe 0px 0px 0px 1px inset, #f4f4f4 0px 0px 0px 2px inset → #0f62fe 0px 0px 0px 1px inset, #ffffff 0px 0px 0px 2px inset (inherited from Button) _(4 stories)_
- **Visual** InterstitialScreen · .cds--btn__icon · margin 1px 0px 0px → 1.00004px 0px 1.00004px 16px (inherited from Button) _(4 stories)_
- **Visual** InterstitialScreen · .cds--modal-header · padding 24px 48px 0px 32px → 24px 64px 0px 32px _(4 stories)_
- **Visual** InterstitialScreen · .cds--btn.cds--modal-close · padding 12px → 0px (inherited from Button) _(4 stories)_
- **Visual** InterstitialScreen · .cds--interstitial-screen--internal-header.cds--interstitial-screen--internal-header--has-title · background-color #ffffff → #f4f4f4 _(2 stories)_
- **Visual** InterstitialScreen · .cds--modal-footer · background-color #f4f4f4 → #ffffff _(2 stories)_
- **Visual** InterstitialScreen · .cds--interstitial-screen--internal-header.cds--interstitial-screen--internal-header--has-title · border-bottom 1px solid #e0e0e0 → 1px solid #c6c6c6 _(2 stories)_
- **Visual** InterstitialScreen · .cds--tag · border-radius 16px → 4px (inherited from Tag) _(2 stories)_
- **Visual** InterstitialScreen · .cds--btn · border-radius 0px → 0px 0px 7px 7px _(2 stories)_
- **Visual** InterstitialScreen · .cds--modal-footer · border-top 1px solid #e0e0e0 → 1px solid #c6c6c6 _(2 stories)_
- **Visual** InterstitialScreen · .cds--tag · background-color #ffffff → #f4f4f4 (inherited from Tag)
- **Visual** InterstitialScreen · .cds--tag · background-color #f4f4f4 → #ffffff (inherited from Tag)
- **Layout** InterstitialScreen · .cds--btn.cds--modal-close · height 48px → 40px (-8px) (inherited from Button) _(4 stories)_
- **Layout** InterstitialScreen · .cds--btn · width 231.69px → 199.69px (-32px) (inherited from Button) _(4 stories)_
- **Layout** InterstitialScreen · .cds--btn.cds--modal-close · width 48px → 40px (-8px) (inherited from Button) _(4 stories)_
- **Layout** InterstitialScreen · .cds--btn · width 260.64px → 228.64px (-32px) (inherited from Button) _(2 stories)_
- **Structure** InterstitialScreen · .cds--layout element added _(6 stories)_
- **Structure** InterstitialScreen · .cds--popover-caret element removed (inherited from Popover) _(4 stories)_

### NotificationsPanel

_Components · max 0.3% pixels, 1/1 stories differ_

- **API** NotificationsPanel · class prefix c4p-- → cds--
- **API** NotificationsPanel · package @carbon/ibm-products → @carbon/react
- **Visual** NotificationsPanel · .cds--notifications-panel__time-section-label · background-color #ffffff → #f4f4f4
- **Visual** NotificationsPanel · .cds--notifications-panel__notification.cds--notifications-panel__notification-today · background-color #ffffff → #f4f4f4
- **Visual** NotificationsPanel · .cds--notifications-panel__notification.cds--notifications-panel__notification-previous · background-color #ffffff → #f4f4f4
- **Visual** NotificationsPanel · .cds--notifications-panel__notification.cds--notifications-panel__notification-previous::before · background-color #e0e0e0 → #c6c6c6
- **Visual** NotificationsPanel · .cds--notifications-panel__header-container · background-color #ffffff → #f4f4f4
- **Visual** NotificationsPanel · .cds--notifications-panel__bottom-actions · background-color #ffffff → #f4f4f4
- **Visual** NotificationsPanel · .cds--btn.cds--header__action.cds--header__action--active · background-color #ffffff → #f4f4f4 (inherited from Button, UI Shell)
- **Visual** NotificationsPanel · .cds--notifications-panel.cds--notifications-panel__container.cds--notifications-panel__entrance · background-color #ffffff → #f4f4f4
- **Visual** NotificationsPanel · .cds--header · background-color #f4f4f4 → #ffffff (inherited from UI Shell)
- **Visual** NotificationsPanel · .cds--notifications-panel__header-container · border-bottom 1px solid #e0e0e0 → 1px solid #c6c6c6
- **Visual** NotificationsPanel · .cds--header · border-bottom 1px solid #c6c6c6 → 1px solid #e0e0e0 (inherited from UI Shell)
- **Visual** NotificationsPanel · .cds--notifications-panel.cds--notifications-panel__container.cds--notifications-panel__entrance · border-bottom/left 1px solid #c6c6c6 → 1px solid #e0e0e0
- **Visual** NotificationsPanel · .cds--btn.cds--notifications-panel__view-all-button · border-right 1px solid #e0e0e0 → 1px solid #c6c6c6
- **Visual** NotificationsPanel · .cds--btn.cds--header__action.cds--header__action--active · border-right/left 1px solid #c6c6c6 → 1px solid #e0e0e0 (inherited from Button, UI Shell)
- **Visual** NotificationsPanel · .cds--notifications-panel__bottom-actions · border-top 1px solid #e0e0e0 → 1px solid #c6c6c6
- **Visual** NotificationsPanel · .cds--btn.cds--notifications-panel__dismiss-button · box-shadow #0f62fe 0px 0px 0px 1px inset, #f4f4f4 0px 0px 0px 2px inset → #0f62fe 0px 0px 0px 1px inset, #ffffff 0px 0px 0px 2px inset
- **Visual** NotificationsPanel · .cds--btn__icon · margin 0px 0px 0px 8px → -0.28568px 0px -0.28568px 8px (inherited from Button)
- **Visual** NotificationsPanel · .cds--btn.cds--notifications-panel__view-all-button · padding 14px 15px → 14px 23px
- **Structure** NotificationsPanel · .cds--layout element added
- **Structure** NotificationsPanel · .cds--notifications-panel__story__add element added
- **Structure** NotificationsPanel · .cds--btn.cds--btn--primary element added (inherited from Button)
- **Structure** NotificationsPanel · .cds--notifications-panel__notification.cds--notifications-panel__notification-previous element removed
- **Structure** NotificationsPanel · .cds--notifications-panel__notification-status-icon.cds--notifications-panel__notification-status-icon-error element removed
- **Structure** NotificationsPanel · .cds--notifications-panel__notification-content element removed
- **Structure** NotificationsPanel · .cds--notifications-panel__notification-time-label element removed
- **Structure** NotificationsPanel · .cds--notifications-panel__notification-title element removed
- **Structure** NotificationsPanel · .cds--notifications-panel__notification-description.cds--notifications-panel__notification-short-description element removed
- **Structure** NotificationsPanel · .cds--btn.cds--btn--ghost.cds--btn--sm.cds--layout--size-sm.cds--notifications-panel__notification-read-more-button element removed
- **Structure** NotificationsPanel · .cds--btn__icon element removed (inherited from Button)
- **Structure** NotificationsPanel · .cds--btn.cds--btn--ghost.cds--btn--icon-only.cds--btn--sm.cds--layout--size-sm.cds--notifications-panel__dismiss-single-button element removed
- **Structure** NotificationsPanel · .cds--popover element removed (inherited from Popover)
- **Structure** NotificationsPanel · .cds--notifications-panel__story__add element removed
- **Structure** NotificationsPanel · .cds--btn.cds--btn--primary element removed (inherited from Button)

### OptionsTile

_Components_

- **API** OptionsTile · package @carbon/ibm-products → @carbon/react
- **Story** OptionsTile · story added: Default (no IBM Products equivalent)
- **Story** OptionsTile · story added: Static (no IBM Products equivalent)

### SidePanel

_Components · max 12.5% pixels, 8/8 stories differ_

- **API** SidePanel · class prefix c4p-- → cds--
- **API** SidePanel · package @carbon/ibm-products → @carbon/react
- **Visual** SidePanel · .cds--header · background-color #161616 → #ffffff (inherited from UI Shell) _(8 stories)_
- **Visual** SidePanel · .cds--action-set.cds--btn-set.cds--side-panel__actions-container · background-color #ffffff → #f4f4f4 _(8 stories)_
- **Visual** SidePanel · .cds--side-panel · background-color #ffffff → #f4f4f4 _(8 stories)_
- **Visual** SidePanel · .cds--header · border-bottom 1px solid #393939 → 1px solid #e0e0e0 (inherited from UI Shell) _(8 stories)_
- **Visual** SidePanel · .cds--btn · border-radius 0px → 999999px (pill) (inherited from Button) _(8 stories)_
- **Visual** SidePanel · .cds--btn.cds--side-panel__close-button · border-radius 0px → 999999px (pill) _(8 stories)_
- **Visual** SidePanel · .cds--action-set.cds--btn-set.cds--side-panel__actions-container · border-radius 0px → 0px 0px 7px 7px _(8 stories)_
- **Visual** SidePanel · .cds--side-panel · border-radius 0px → 8px _(8 stories)_
- **Visual** SidePanel · .cds--action-set.cds--btn-set.cds--side-panel__actions-container · border-top 1px solid #e0e0e0 → 1px solid #c6c6c6 _(8 stories)_
- **Visual** SidePanel · .cds--header__name--prefix · color #f4f4f4 → #161616 (inherited from UI Shell) _(8 stories)_
- **Visual** SidePanel · .cds--header__name · color #f4f4f4 → #161616 (inherited from UI Shell) _(8 stories)_
- **Visual** SidePanel · .cds--side-panel__decorator-and-close · gap normal normal undefined undefined → 4px 4px undefined undefined _(8 stories)_
- **Visual** SidePanel · .cds--action-set.cds--btn-set.cds--side-panel__actions-container · gap normal normal undefined undefined → 16px 16px undefined undefined _(8 stories)_
- **Visual** SidePanel · .cds--btn · padding 14px 63px 14px 15px → 14px 23px (inherited from Button) _(8 stories)_
- **Visual** SidePanel · .cds--action-set.cds--btn-set.cds--side-panel__actions-container · padding 0px → 16px _(8 stories)_
- **Visual** SidePanel · .cds--text-input · background-color #f4f4f4 → #ffffff _(7 stories)_
- **Visual** SidePanel · .cds--text-area · background-color #f4f4f4 → #ffffff (inherited from TextArea) _(7 stories)_
- **Visual** SidePanel · .cds--autoalign.cds--list-box.cds--multi-select · background-color #f4f4f4 → #ffffff (inherited from Dropdown) _(7 stories)_
- **Visual** SidePanel · .cds--text-input · background-image none → linear-gradient(#ffffff, #ffffff), linear-gradient(#c6c6c6 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from TextInput) _(7 stories)_
- **Visual** SidePanel · .cds--autoalign.cds--list-box.cds--multi-select · background-image none → linear-gradient(#ffffff, #ffffff), linear-gradient(#c6c6c6 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from MultiSelect) _(7 stories)_
- **Visual** SidePanel · .cds--text-input · border-bottom 1px solid #8d8d8d → 1px solid transparent (inherited from TextInput) _(7 stories)_
- **Visual** SidePanel · .cds--autoalign.cds--list-box.cds--multi-select · border-bottom 1px solid #8d8d8d → 1px solid transparent (inherited from MultiSelect) _(7 stories)_
- **Visual** SidePanel · .cds--side-panel · border-left 1px solid #e0e0e0 → 1px solid #c6c6c6 _(7 stories)_
- **Visual** SidePanel · .cds--action-set__action-button.cds--action-set__action-button--expressive.cds--btn · border-radius 0px → 999999px (pill) (inherited from Button) _(7 stories)_
- **Visual** SidePanel · .cds--text-input · border-radius 0px → 4px (inherited from TextInput) _(7 stories)_
- **Visual** SidePanel · .cds--autoalign.cds--list-box.cds--multi-select · border-radius 0px → 4px (inherited from MultiSelect) _(7 stories)_
- **Visual** SidePanel · .cds--side-panel · border-top/right/bottom none → 1px solid #c6c6c6 _(7 stories)_
- **Visual** SidePanel · .cds--text-input · border-top/right/left none → 1px solid transparent (inherited from TextInput) _(7 stories)_
- **Visual** SidePanel · .cds--autoalign.cds--list-box.cds--multi-select · border-top/right/left none → 1px solid transparent (inherited from MultiSelect) _(7 stories)_
- **Visual** SidePanel · .cds--btn · display flex → inline-flex (inherited from Button) _(7 stories)_
- **Visual** SidePanel · .cds--btn · margin 320px 514.719px → 0px (inherited from Button) _(7 stories)_
- **Visual** SidePanel · .cds--text-input · margin 0px 16px 0px 0px → 0px (inherited from TextInput) _(7 stories)_
- **Visual** SidePanel · .cds--action-set__action-button.cds--action-set__action-button--expressive.cds--btn · padding 16px 63px 32px 15px → 0px 15px (inherited from Button) _(7 stories)_
- **Visual** SidePanel · .cds--side-panel__title.cds--side-panel__title--no-label · background-color #ffffff → #f4f4f4 _(6 stories)_
- **Visual** SidePanel · .cds--side-panel__header.cds--side-panel__header--has-title.cds--side-panel__header--reduced-motion · background-color #ffffff → #f4f4f4 _(6 stories)_
- **Visual** SidePanel · .cds--side-panel__header.cds--side-panel__header--has-title.cds--side-panel__header--reduced-motion::before · background-color #e0e0e0 → #c6c6c6 _(6 stories)_
- **Visual** SidePanel · .cds--side-panel__title.cds--side-panel__title--no-label · border-bottom 8px solid transparent → 4px solid transparent _(6 stories)_
- **Visual** SidePanel · .cds--side-panel__header.cds--side-panel__header--has-title.cds--side-panel__header--reduced-motion · border-bottom 1px solid #e0e0e0 → 1px solid #c6c6c6 _(6 stories)_
- **Visual** SidePanel · .cds--side-panel__header.cds--side-panel__header--has-title.cds--side-panel__header--reduced-motion · border-radius 0px → 7px 7px 0px 0px _(6 stories)_
- **Visual** SidePanel · .cds--side-panel__header.cds--side-panel__header--has-title.cds--side-panel__header--reduced-motion · padding 16px 16px 0px → 24px 16px 0px _(6 stories)_
- **Visual** SidePanel · .cds--popover-content.cds--tooltip-content · border-radius 2px → 4px (inherited from Popover, Tooltip) _(5 stories)_
- **Visual** SidePanel · .cds--btn.cds--side-panel__close-button · box-shadow #0f62fe 0px 0px 0px 1px inset, #f4f4f4 0px 0px 0px 2px inset → #0f62fe 0px 0px 0px 1px inset, #ffffff 0px 0px 0px 2px inset _(5 stories)_
- **Visual** SidePanel · .cds--side-panel__title-text · padding 0px 32px 0px 0px → 0px 56px 0px 0px _(5 stories)_
- **Visual** SidePanel · .cds--side-panel__subtitle-text · padding 0px 32px 16px 0px → 0px 56px 16px 0px _(4 stories)_
- **Visual** SidePanel · .cds--side-panel__title-text · padding 0px 64px 0px 0px → 0px 84px 0px 0px _(2 stories)_
- **Visual** SidePanel · .cds--side-panel__subtitle-text · padding 0px 64px 16px 0px → 0px 84px 16px 0px _(2 stories)_
- **Visual** SidePanel · .cds--side-panel__title · background-color #ffffff → #f4f4f4
- **Visual** SidePanel · .cds--side-panel__action-toolbar · background-color #ffffff → #f4f4f4
- **Visual** SidePanel · .cds--side-panel__subtitle-text.cds--side-panel__subtitle-text-no-animation-no-action-toolbar · background-color #ffffff → #f4f4f4
- **Visual** SidePanel · .cds--side-panel__header.cds--side-panel__header--has-title.cds--side-panel__header--no-title-animation.cds--side-panel__header--reduced-motion · background-color #ffffff → #f4f4f4
- **Visual** SidePanel · .cds--side-panel__header.cds--side-panel__header--has-title.cds--side-panel__header--no-title-animation.cds--side-panel__header--reduced-motion::before · background-color #e0e0e0 → #c6c6c6
- **Visual** SidePanel · .cds--side-panel__header.cds--side-panel__header--reduced-motion · background-color #ffffff → #f4f4f4
- **Visual** SidePanel · .cds--side-panel__inner-content · background-image linear-gradient(to top, #ffffff 0%, #4589ff / 10% 0%, 15%, transparent 50%), linear-gradient(to top, #ffffff, #ffffff), linear-gradient(#a6c8ff / 64%, #78a9ff), linear-gradient(to top, #ffffff, #ffffff) → linear-gradient(to top, #f4f4f4 0%, #4589ff / 10% 0%, 15%, transparent 50%), linear-gradient(to top, #f4f4f4, #f4f4f4), linear-gradient(#a6c8ff / 64%, #78a9ff), linear-gradient(to top, #f4f4f4, #f4f4f4)
- **Visual** SidePanel · .cds--side-panel__title · border-bottom 8px solid transparent → 4px solid transparent
- **Visual** SidePanel · .cds--side-panel__header.cds--side-panel__header--reduced-motion · border-bottom 1px solid #e0e0e0 → 1px solid #c6c6c6
- **Visual** SidePanel · .cds--btn.cds--side-panel__action-toolbar-button · border-radius 0px → 999999px (pill)
- **Visual** SidePanel · .cds--btn.cds--side-panel__action-toolbar-button.cds--side-panel__action-toolbar-leading-button · border-radius 0px → 999999px (pill)
- **Visual** SidePanel · .cds--side-panel__header.cds--side-panel__header--has-title.cds--side-panel__header--no-title-animation.cds--side-panel__header--reduced-motion · border-radius 0px → 7px 7px 0px 0px
- **Visual** SidePanel · .cds--side-panel__header.cds--side-panel__header--reduced-motion · border-radius 0px → 7px 7px 0px 0px
- **Visual** SidePanel · .cds--side-panel · border-top/right/bottom none → 1px solid transparent
- **Visual** SidePanel · .cds--side-panel__action-toolbar · gap normal normal undefined undefined → 4px 4px undefined undefined
- **Visual** SidePanel · .cds--btn__icon · margin 0px → 1.00004px 0px 1.00004px 12px (inherited from Button)
- **Visual** SidePanel · .cds--btn.cds--side-panel__action-toolbar-button.cds--side-panel__action-toolbar-leading-button · margin 0px 8px 0px 0px → 0px 4px 0px 0px
- **Visual** SidePanel · .cds--ai-label__button.cds--ai-label__button--default.cds--ai-label__button--xs.cds--toggletip-button · margin 4px → 0px (inherited from AILabel)
- **Visual** SidePanel · .cds--side-panel__label-text · padding 0px 32px 0px 0px → 0px 56px 4px 0px
- **Visual** SidePanel · .cds--side-panel__action-toolbar · padding 0px → 16px 0px 0px
- **Visual** SidePanel · .cds--btn.cds--side-panel__action-toolbar-button.cds--side-panel__action-toolbar-leading-button · padding 5.99996px 63px 5.99996px 15px → 9.99996px 19px
- **Visual** SidePanel · .cds--side-panel__subtitle-text.cds--side-panel__subtitle-text-no-animation-no-action-toolbar · padding 0px 32px 16px 0px → 0px 56px 16px 0px
- **Visual** SidePanel · .cds--side-panel__header.cds--side-panel__header--has-title.cds--side-panel__header--no-title-animation.cds--side-panel__header--reduced-motion · padding 16px 16px 0px → 24px 16px 0px
- **Visual** SidePanel · .cds--side-panel__header.cds--side-panel__header--reduced-motion · padding 16px 16px 0px → 24px 16px 0px
- **Layout** SidePanel · .cds--btn.cds--side-panel__close-button · height 32px → 40px (+8px) _(8 stories)_
- **Layout** SidePanel · .cds--btn.cds--side-panel__close-button · width 32px → 40px (+8px) _(8 stories)_
- **Layout** SidePanel · .cds--action-set.cds--btn-set.cds--side-panel__actions-container · width 479px → 478px (-1px) _(8 stories)_
- **Layout** SidePanel · .cds--btn · width 186.56px → 123.77px (-62.79px) (inherited from Button) _(8 stories)_
- **Layout** SidePanel · .cds--action-set__action-button.cds--action-set__action-button--expressive.cds--btn · height 64px → 48px (-16px) (inherited from Button) _(7 stories)_
- **Layout** SidePanel · .cds--action-set.cds--btn-set.cds--side-panel__actions-container · height 65px → 81px (+16px) _(7 stories)_
- **Layout** SidePanel · .cds--action-set__action-button.cds--action-set__action-button--expressive.cds--btn · width 479px → 144px (-335px) (inherited from Button) _(7 stories)_
- **Layout** SidePanel · .cds--text-input · width 215.5px → 446px (+230.5px) (inherited from TextInput) _(7 stories)_
- **Layout** SidePanel · .cds--text-area · width 447px → 446px (-1px) (inherited from TextArea) _(7 stories)_
- **Layout** SidePanel · .cds--autoalign.cds--list-box.cds--multi-select · width 447px → 446px (-1px) (inherited from Dropdown, MultiSelect) _(7 stories)_
- **Layout** SidePanel · .cds--side-panel__title.cds--side-panel__title--no-label · height 92px → 88px (-4px) _(6 stories)_
- **Layout** SidePanel · .cds--side-panel__title.cds--side-panel__title--no-label · width 447px → 446px (-1px) _(6 stories)_
- **Layout** SidePanel · .cds--side-panel__header.cds--side-panel__header--has-title.cds--side-panel__header--reduced-motion · width 479px → 478px (-1px) _(6 stories)_
- **Layout** SidePanel · .cds--side-panel__header.cds--side-panel__header--has-title.cds--side-panel__header--reduced-motion::before · width 479px → 478px (-1px) _(6 stories)_
- **Layout** SidePanel · .cds--side-panel__header.cds--side-panel__header--has-title.cds--side-panel__header--reduced-motion · height 161px → 165px (+4px) _(3 stories)_
- **Layout** SidePanel · .cds--side-panel__title · height 92px → 88px (-4px)
- **Layout** SidePanel · .cds--side-panel__header.cds--side-panel__header--has-title.cds--side-panel__header--reduced-motion · height 176.98px → 184.98px (+8px)
- **Layout** SidePanel · .cds--side-panel__action-toolbar · height 32px → 56px (+24px)
- **Layout** SidePanel · .cds--side-panel__header.cds--side-panel__header--has-title.cds--side-panel__header--reduced-motion · height 193px → 239px (+46px)
- **Layout** SidePanel · .cds--action-set.cds--btn-set.cds--side-panel__actions-container · height 1px → 81px (+80px)
- **Layout** SidePanel · .cds--btn.cds--side-panel__action-toolbar-button · height 32px → 40px (+8px)
- **Layout** SidePanel · .cds--btn.cds--side-panel__action-toolbar-button.cds--side-panel__action-toolbar-leading-button · height 32px → 40px (+8px)
- **Layout** SidePanel · .cds--side-panel__header.cds--side-panel__header--has-title.cds--side-panel__header--reduced-motion · height 161px → 183px (+22px)
- **Layout** SidePanel · .cds--side-panel__inner-content · height 510px → 470px (-40px)
- **Layout** SidePanel · .cds--side-panel__header.cds--side-panel__header--has-title.cds--side-panel__header--no-title-animation.cds--side-panel__header--reduced-motion · height 160px → 164px (+4px)
- **Layout** SidePanel · .cds--btn · width 131.28px → 99.28px (-32px) (inherited from Button)
- **Layout** SidePanel · .cds--side-panel__title · width 447px → 446px (-1px)
- **Layout** SidePanel · .cds--side-panel__action-toolbar · width 447px → 446px (-1px)
- **Layout** SidePanel · .cds--btn.cds--side-panel__action-toolbar-button · width 32px → 40px (+8px)
- **Layout** SidePanel · .cds--btn.cds--side-panel__action-toolbar-button.cds--side-panel__action-toolbar-leading-button · width 112.64px → 100.64px (-12px)
- **Layout** SidePanel · .cds--side-panel__inner-content · width 479px → 478px (-1px)
- **Layout** SidePanel · .cds--side-panel__subtitle-text.cds--side-panel__subtitle-text-no-animation-no-action-toolbar · width 447px → 446px (-1px)
- **Layout** SidePanel · .cds--side-panel__header.cds--side-panel__header--has-title.cds--side-panel__header--no-title-animation.cds--side-panel__header--reduced-motion · width 479px → 478px (-1px)
- **Layout** SidePanel · .cds--side-panel__header.cds--side-panel__header--has-title.cds--side-panel__header--no-title-animation.cds--side-panel__header--reduced-motion::before · width 479px → 478px (-1px)
- **Layout** SidePanel · .cds--side-panel__header.cds--side-panel__header--reduced-motion · width 479px → 478px (-1px)
- **Structure** SidePanel · .cds--layout element added _(8 stories)_
- **Structure** SidePanel · .cds--content element removed _(8 stories)_
- **Structure** SidePanel · .cds--popover-caret element removed (inherited from Popover) _(5 stories)_
- **Structure** SidePanel · .cds--action-set__action-button.cds--action-set__action-button--expressive.cds--btn.cds--btn--expressive.cds--btn--primary element added (inherited from Button)

### TagOverflow

_Components · max 0.4% pixels, 2/8 stories differ_

- **API** TagOverflow · class prefix c4p-- → cds--
- **API** TagOverflow · package @carbon/ibm-products → @carbon/react
- **Visual** TagOverflow · .cds--popover-caret · display block → none (inherited from DefinitionTooltip, Popover, Tooltip) _(2 stories)_
- **Visual** TagOverflow · .cds--popover-caret · font-size 12px → 14px (inherited from DefinitionTooltip, Popover, Tooltip) _(2 stories)_
- **Visual** TagOverflow · .cds--popover-caret::after · font-size 12px → 14px (inherited from DefinitionTooltip, Popover, Tooltip) _(2 stories)_
- **Visual** TagOverflow · .cds--popover-caret · letter-spacing 0.32px → 0.16px (inherited from DefinitionTooltip, Popover, Tooltip) _(2 stories)_
- **Visual** TagOverflow · .cds--popover-caret::after · letter-spacing 0.32px → 0.16px (inherited from DefinitionTooltip, Popover, Tooltip) _(2 stories)_
- **Visual** TagOverflow · .cds--popover-caret · color #161616 → #ffffff (inherited from Popover, Tooltip)
- **Visual** TagOverflow · .cds--popover-caret::after · color #161616 → #ffffff (inherited from Popover, Tooltip)
- **Visual** TagOverflow · .cds--tag__label · color #9f1853 → #161616 (inherited from Tag)
- **Visual** TagOverflow · .cds--popover-caret · color #9f1853 → #ffffff (inherited from DefinitionTooltip, Popover)
- **Visual** TagOverflow · .cds--popover-caret::after · color #9f1853 → #ffffff (inherited from DefinitionTooltip, Popover)
- **Visual** TagOverflow · .cds--tag__label · display inline-block → block (inherited from Tag)
- **Visual** TagOverflow · .cds--tag__label · letter-spacing normal → 0.32px (inherited from Tag)
- **Visual** TagOverflow · .cds--popover-caret · line-height 16px → 18.0001px (inherited from Popover, Tooltip)
- **Visual** TagOverflow · .cds--popover-caret::after · line-height 16px → 18.0001px (inherited from Popover, Tooltip)
- **Visual** TagOverflow · .cds--tag__label · line-height normal → 16px (inherited from Tag)
- **Visual** TagOverflow · .cds--popover-caret · line-height 16px → 20px (inherited from DefinitionTooltip, Popover)
- **Visual** TagOverflow · .cds--popover-caret::after · line-height 16px → 20px (inherited from DefinitionTooltip, Popover)
- **Structure** TagOverflow · .cds--layout element added _(8 stories)_
- **Structure** TagOverflow · .cds--tag-overflow element added _(8 stories)_
- **Structure** TagOverflow · .cds--tag-overflow--align-start.cds--tag-overflow__visible-tags element added _(8 stories)_
- **Structure** TagOverflow · .cds--tag-overflow__tag-container element added _(8 stories)_
- **Structure** TagOverflow · .cds--tag-overflow__indicator element added _(8 stories)_
- **Structure** TagOverflow · .cds--tag-overflow-popover element added _(8 stories)_
- **Structure** TagOverflow · .cds--autoalign.cds--popover--auto-align.cds--popover--bottom.cds--popover--drop-shadow.cds--popover--high-contrast.cds--popover-container.cds--tag-overflow-popover__el element added (inherited from Popover) _(8 stories)_
- **Structure** TagOverflow · .cds--tag.cds--tag--gray.cds--tag--operational.cds--tag-overflow-popover__trigger element added (inherited from Tag) _(8 stories)_
- **Structure** TagOverflow · .cds--tag__label element added (inherited from Tag) _(8 stories)_
- **Structure** TagOverflow · .cds--popover element added (inherited from Popover) _(8 stories)_
- **Structure** TagOverflow · .cds--g10.cds--layer-one element removed _(8 stories)_
- **Structure** TagOverflow · .cds--tag-overflow element removed _(8 stories)_
- **Structure** TagOverflow · .cds--tag-overflow--align-start.cds--tag-overflow__visible-tags element removed _(8 stories)_
- **Structure** TagOverflow · .cds--tag-overflow__tag-container element removed _(8 stories)_
- **Structure** TagOverflow · .cds--tag-overflow__indicator element removed _(8 stories)_
- **Structure** TagOverflow · .cds--tag-overflow-popover element removed _(8 stories)_
- **Structure** TagOverflow · .cds--popover--bottom.cds--popover--caret.cds--popover--drop-shadow.cds--popover--high-contrast.cds--popover-container.cds--tag-overflow-popover__el element removed (inherited from Popover) _(8 stories)_
- **Structure** TagOverflow · .cds--tag.cds--tag--gray.cds--tag--operational.cds--tag-overflow-popover__trigger element removed (inherited from Tag) _(8 stories)_
- **Structure** TagOverflow · .cds--tag__label element removed (inherited from Tag) _(8 stories)_
- **Structure** TagOverflow · .cds--popover element removed (inherited from Popover) _(8 stories)_
- **Structure** TagOverflow · .cds--tooltip-trigger__wrapper element added (inherited from Tooltip) _(3 stories)_
- **Structure** TagOverflow · .cds--tag.cds--tag-overflow__item--tag element added _(3 stories)_
- **Structure** TagOverflow · .cds--tooltip-trigger__wrapper element removed (inherited from Tooltip) _(3 stories)_
- **Structure** TagOverflow · .cds--tag.cds--tag-overflow__item--tag element removed _(3 stories)_
- **Structure** TagOverflow · .cds--autoalign.cds--icon-tooltip.cds--popover--auto-align.cds--popover--bottom.cds--popover--high-contrast.cds--popover-container.cds--tooltip.cds--user-avatar__tooltip element added (inherited from IconButton, Popover, Tooltip, UserAvatar) _(2 stories)_
- **Structure** TagOverflow · .cds--user-avatar__tooltip-trigger element added (inherited from UserAvatar) _(2 stories)_
- **Structure** TagOverflow · .cds--tag-overflow__item.cds--user-avatar.cds--user-avatar--md.cds--user-avatar--order-1-cyan element added _(2 stories)_
- **Structure** TagOverflow · .cds--tag-overflow__item.cds--user-avatar.cds--user-avatar--md.cds--user-avatar--order-2-gray element added _(2 stories)_
- **Structure** TagOverflow · .cds--tag-overflow__item.cds--user-avatar.cds--user-avatar--md.cds--user-avatar--order-3-green element added _(2 stories)_
- **Structure** TagOverflow · .cds--tag-overflow__item.cds--user-avatar.cds--user-avatar--md.cds--user-avatar--order-4-magenta element added _(2 stories)_
- **Structure** TagOverflow · .cds--tag-overflow__item.cds--user-avatar.cds--user-avatar--md.cds--user-avatar--order-5-purple element added _(2 stories)_
- **Structure** TagOverflow · .cds--tag-overflow__item.cds--user-avatar.cds--user-avatar--md.cds--user-avatar--order-6-teal element added _(2 stories)_
- **Structure** TagOverflow · .cds--icon-tooltip.cds--popover--bottom.cds--popover--caret.cds--popover--high-contrast.cds--popover-container.cds--tooltip.cds--user-avatar__tooltip element removed (inherited from IconButton, Popover, Tooltip, UserAvatar) _(2 stories)_
- **Structure** TagOverflow · .cds--tooltip-trigger element removed (inherited from Tooltip) _(2 stories)_
- **Structure** TagOverflow · .cds--tag-overflow__item.cds--user-avatar.cds--user-avatar--md.cds--user-avatar--order-1-cyan element removed _(2 stories)_
- **Structure** TagOverflow · .cds--tag-overflow__item.cds--user-avatar.cds--user-avatar--md.cds--user-avatar--order-2-gray element removed _(2 stories)_
- **Structure** TagOverflow · .cds--tag-overflow__item.cds--user-avatar.cds--user-avatar--md.cds--user-avatar--order-3-green element removed _(2 stories)_
- **Structure** TagOverflow · .cds--tag-overflow__item.cds--user-avatar.cds--user-avatar--md.cds--user-avatar--order-4-magenta element removed _(2 stories)_
- **Structure** TagOverflow · .cds--tag-overflow__item.cds--user-avatar.cds--user-avatar--md.cds--user-avatar--order-5-purple element removed _(2 stories)_
- **Structure** TagOverflow · .cds--tag-overflow__item.cds--user-avatar.cds--user-avatar--md.cds--user-avatar--order-6-teal element removed _(2 stories)_
- **Structure** TagOverflow · .cds--tag-overflow__item element added
- **Structure** TagOverflow · .cds--tag.cds--tag--filter.cds--tag-overflow__item--tag element added
- **Structure** TagOverflow · .cds--interactive--tag-children element added
- **Structure** TagOverflow · .cds--autoalign.cds--icon-tooltip.cds--popover--auto-align.cds--popover--bottom.cds--popover--high-contrast.cds--popover-container.cds--tag-label-tooltip.cds--tooltip element added (inherited from IconButton, Popover, Tag, Tooltip)
- **Structure** TagOverflow · .cds--tag__close-icon element added (inherited from Tag)
- **Structure** TagOverflow · .cds--tag.cds--tag--red.cds--tag-overflow__item--tag element added
- **Structure** TagOverflow · .cds--tag.cds--tag--magenta.cds--tag-overflow__item--tag element added
- **Structure** TagOverflow · .cds--autoalign.cds--definition--tooltip--tag.cds--popover--auto-align.cds--popover--bottom.cds--popover--high-contrast.cds--popover-container element added (inherited from Popover)
- **Structure** TagOverflow · .cds--definition-term element added (inherited from Popover)
- **Structure** TagOverflow · .cds--tag.cds--tag--purple.cds--tag-overflow__item--tag element added
- **Structure** TagOverflow · .cds--tag-overflow__item.cds--user-avatar.cds--user-avatar--md.cds--user-avatar--order-7-cyan element added
- **Structure** TagOverflow · .cds--tag-overflow__item.cds--user-avatar.cds--user-avatar--md.cds--user-avatar--order-8-gray element added
- **Structure** TagOverflow · .cds--tag-overflow__item element removed
- **Structure** TagOverflow · .cds--tag.cds--tag--filter.cds--tag-overflow__item--tag element removed
- **Structure** TagOverflow · .cds--interactive--tag-children element removed
- **Structure** TagOverflow · .cds--icon-tooltip.cds--popover--bottom.cds--popover--caret.cds--popover--high-contrast.cds--popover-container.cds--tag-label-tooltip.cds--tooltip element removed (inherited from IconButton, Popover, Tag, Tooltip)
- **Structure** TagOverflow · .cds--tag__close-icon element removed (inherited from Tag)
- **Structure** TagOverflow · .cds--popover-content.cds--tooltip-content element removed (inherited from Popover, Tooltip)
- **Structure** TagOverflow · .cds--tag.cds--tag--red.cds--tag-overflow__item--tag element removed
- **Structure** TagOverflow · .cds--tag.cds--tag--magenta.cds--tag-overflow__item--tag element removed
- **Structure** TagOverflow · .cds--definition--tooltip--tag.cds--popover--bottom.cds--popover--caret.cds--popover--high-contrast.cds--popover-container element removed (inherited from Popover)
- **Structure** TagOverflow · .cds--definition-term element removed (inherited from Popover)
- **Structure** TagOverflow · .cds--definition-tooltip.cds--popover-content element removed (inherited from DefinitionTooltip, Popover)
- **Structure** TagOverflow · .cds--tag.cds--tag--purple.cds--tag-overflow__item--tag element removed
- **Structure** TagOverflow · .cds--tag-overflow__item.cds--user-avatar.cds--user-avatar--md.cds--user-avatar--order-7-cyan element removed
- **Structure** TagOverflow · .cds--tag-overflow__item.cds--user-avatar.cds--user-avatar--md.cds--user-avatar--order-8-gray element removed

### UserAvatar

_Components · max 0.0% pixels, 0/2 stories differ_

- **API** UserAvatar · class prefix c4p-- → cds--
- **API** UserAvatar · package @carbon/ibm-products → @carbon/react
- **Structure** UserAvatar · .cds--layout element added _(2 stories)_
- **Structure** UserAvatar · .cds--user-avatar__tooltip-trigger element added _(2 stories)_
- **Structure** UserAvatar · .cds--tooltip-trigger element removed (inherited from Tooltip) _(2 stories)_

### About Modal

_Examples · max 64.9% pixels, 2/2 stories differ_

- **API** About Modal · class prefix c4p-- → cds--
- **API** About Modal · package @carbon/ibm-products → @carbon/react
- **Visual** About Modal · .cds--btn · border-radius 0px → 999999px (pill) (inherited from Button)
- **Visual** About Modal · .cds--btn · padding 14px 63px 14px 15px → 14px 23px (inherited from Button)
- **Layout** About Modal · .cds--btn · width 168.92px → 136.92px (-32px) (inherited from Button)
- **Structure** About Modal · .cds--layout element added _(2 stories)_
- **Structure** About Modal · .cds--btn.cds--btn--primary element added (inherited from Button)
- **Structure** About Modal · .cds--body--with-modal-open element removed
- **Structure** About Modal · .cds--btn.cds--btn--primary element removed (inherited from Button)
- **Structure** About Modal · .cds--about-modal.cds--layer-one.cds--modal element removed
- **Structure** About Modal · .cds--modal-container element removed (inherited from Modal)
- **Structure** About Modal · .cds--about-modal__logo element removed
- **Structure** About Modal · .cds--about-modal__header.cds--modal-header element removed
- **Structure** About Modal · .cds--about-modal__title.cds--modal-header__label.cds--type-delta element removed
- **Structure** About Modal · .cds--modal-close-button element removed
- **Structure** About Modal · .cds--icon-tooltip.cds--popover--caret.cds--popover--high-contrast.cds--popover--left.cds--popover--open.cds--popover-container.cds--tooltip element removed (inherited from IconButton, Popover, Tooltip)
- **Structure** About Modal · .cds--tooltip-trigger__wrapper element removed (inherited from Tooltip)
- **Structure** About Modal · .cds--btn.cds--btn--icon-only.cds--btn--primary.cds--modal-close element removed (inherited from Button)
- **Structure** About Modal · .cds--modal-close__icon element removed (inherited from Button)
- **Structure** About Modal · .cds--popover element removed (inherited from Popover)
- **Structure** About Modal · .cds--popover-content.cds--tooltip-content element removed (inherited from Popover, Tooltip)
- **Structure** About Modal · .cds--popover-caret element removed (inherited from Popover)
- **Structure** About Modal · .cds--about-modal__body.cds--layer-two.cds--modal-content.cds--modal-scroll-content--no-fade element removed
- **Structure** About Modal · .cds--about-modal__body-content element removed
- **Structure** About Modal · .cds--about-modal__version element removed
- **Structure** About Modal · .cds--about-modal__links-container element removed
- **Structure** About Modal · .cds--link element removed (inherited from Link)
- **Structure** About Modal · .cds--about-modal__content element removed
- **Structure** About Modal · .cds--about-modal__copyright-text element removed
- **Structure** About Modal · .cds--about-modal__footer.cds--btn-set.cds--modal-footer element removed
- **Structure** About Modal · .cds--about-modal__footer-label element removed
- **Structure** About Modal · .cds--about-modal__stories--tech-logo element removed

### Add and select

_Examples · max 4.4% pixels, 13/13 stories differ_

- **API** Add and select · class prefix c4p-- → cds--
- **API** Add and select · package @carbon/ibm-products → @carbon/react
- **Visual** Add and select · .cds--search-input · background-color #ffffff → transparent (inherited from Search) _(13 stories)_
- **Visual** Add and select · .cds--modal-container.cds--tearsheet__container · background-color #ffffff → #f4f4f4 (inherited from Tearsheet) _(13 stories)_
- **Visual** Add and select · .cds--search-input · background-image none → linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#e0e0e0 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from Search) _(13 stories)_
- **Visual** Add and select · .cds--modal-container.cds--tearsheet__container · border 1px solid #e0e0e0 → 1px solid #c6c6c6 (inherited from Tearsheet) _(13 stories)_
- **Visual** Add and select · .cds--search-input · border-bottom 1px solid #8d8d8d → 1px solid transparent (inherited from Search) _(13 stories)_
- **Visual** Add and select · .cds--btn · border-radius 0px → 999999px (pill) (inherited from Button) _(13 stories)_
- **Visual** Add and select · .cds--search-input · border-radius 0px → 4px (inherited from Search) _(13 stories)_
- **Visual** Add and select · .cds--tag · border-radius 16px → 2px _(13 stories)_
- **Visual** Add and select · .cds--modal-container.cds--tearsheet__container · border-radius 0px → 8px (inherited from Tearsheet) _(13 stories)_
- **Visual** Add and select · .cds--search-input · border-top/right/left none → 1px solid transparent (inherited from Search) _(13 stories)_
- **Visual** Add and select · .cds--body--with-modal-open · display flex → block _(13 stories)_
- **Visual** Add and select · .cds--btn · margin 8px 0px 32px → 16px 0px 32px _(13 stories)_
- **Visual** Add and select · .cds--body--with-modal-open · padding 42px → 0px _(13 stories)_
- **Visual** Add and select · .cds--btn · padding 14px 63px 14px 15px → 14px 23px (inherited from Button) _(13 stories)_
- **Visual** Add and select · .cds--search-input · padding 0px 48px → 0px 8px 0px 48px _(13 stories)_
- **Visual** Add and select · .cds--checkbox-label-text.cds--visually-hidden · padding 0px 0px 0px 10px → 0px (inherited from Checkbox) _(9 stories)_
- **Visual** Add and select · .cds--search-input · padding 0px 40px → 0px 8px 0px 40px (inherited from Search) _(5 stories)_
- **Visual** Add and select · .cds--tag__label · background-color #f4f4f4 → #ffffff _(2 stories)_
- **Visual** Add and select · .cds--tag · background-color #f4f4f4 → #ffffff (inherited from Tag) _(2 stories)_
- **Visual** Add and select · .cds--autoalign.cds--dropdown.cds--list-box · border-radius 0px → 4px (inherited from Dropdown) _(2 stories)_
- **Visual** Add and select · .cds--tag__close-icon · border-radius 50% → 4px (inherited from Tag) _(2 stories)_
- **Visual** Add and select · .cds--tag · border-radius 16px → 4px (inherited from Tag) _(2 stories)_
- **Visual** Add and select · .cds--autoalign.cds--list-box.cds--multi-select · border-radius 0px → 4px (inherited from MultiSelect) _(2 stories)_
- **Visual** Add and select · .cds--autoalign.cds--dropdown.cds--list-box · border-top/right/left none → 1px solid transparent (inherited from Dropdown) _(2 stories)_
- **Visual** Add and select · .cds--autoalign.cds--dropdown.cds--list-box · background-color #ffffff → transparent (inherited from Dropdown)
- **Visual** Add and select · .cds--autoalign.cds--dropdown.cds--list-box · background-image none → linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#e0e0e0 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from Dropdown)
- **Visual** Add and select · .cds--table-column-checkbox · border-bottom 1px solid #e0e0e0 → 1px solid #c6c6c6 (inherited from DataTable)
- **Visual** Add and select · .cds--autoalign.cds--dropdown.cds--list-box · border-bottom 1px solid #8d8d8d → 1px solid transparent (inherited from Dropdown)
- **Visual** Add and select · .cds--add-select-row__view-item-panel.cds--btn · border-radius 0px → 999999px (pill) (inherited from Button)
- **Visual** Add and select · .cds--table-column-checkbox · border-top 1px solid #ffffff → 1px solid #f4f4f4 (inherited from DataTable)
- **Layout** Add and select · .cds--btn · width 137.45px → 105.45px (-32px) (inherited from Button) _(4 stories)_
- **Layout** Add and select · .cds--btn · width 213.2px → 181.2px (-32px) (inherited from Button) _(2 stories)_
- **Layout** Add and select · .cds--btn · width 189.73px → 157.73px (-32px) (inherited from Button) _(2 stories)_
- **Layout** Add and select · .cds--btn · width 207.89px → 175.89px (-32px) (inherited from Button)
- **Layout** Add and select · .cds--btn · width 305.45px → 273.45px (-32px) (inherited from Button)
- **Layout** Add and select · .cds--autoalign.cds--dropdown.cds--list-box · width 102.97px → 104.97px (+2px) (inherited from Dropdown)
- **Layout** Add and select · .cds--autoalign.cds--dropdown.cds--list-box · width 109.97px → 111.97px (+2px) (inherited from Dropdown)
- **Layout** Add and select · .cds--autoalign.cds--dropdown.cds--list-box · width 105.81px → 107.81px (+2px) (inherited from Dropdown)
- **Layout** Add and select · .cds--btn · width 173.09px → 141.09px (-32px) (inherited from Button)
- **Layout** Add and select · .cds--search-input · width 637.55px → 635.55px (-2px) (inherited from Search)
- **Layout** Add and select · .cds--autoalign.cds--dropdown.cds--list-box · width 120.45px → 122.45px (+2px) (inherited from Dropdown)
- **Layout** Add and select · .cds--btn · width 250.17px → 218.17px (-32px) (inherited from Button)
- **Layout** Add and select · .cds--btn · width 143.45px → 111.45px (-32px) (inherited from Button)
- **Structure** Add and select · .cds--layout element added _(13 stories)_
- **Structure** Add and select · .cds--modal-header.cds--tearsheet__header element added (inherited from Tearsheet) _(13 stories)_
- **Structure** Add and select · .cds--tearsheet__header-content-wrapper element added (inherited from Tearsheet) _(13 stories)_
- **Structure** Add and select · .cds--tearsheet__header-content element added (inherited from Tearsheet) _(13 stories)_
- **Structure** Add and select · .cds--tearsheet__content__title-wrapper element added (inherited from Tearsheet) _(13 stories)_
- **Structure** Add and select · .cds--tearsheet__header-title element added (inherited from Tearsheet) _(13 stories)_
- **Structure** Add and select · .cds--tearsheet__content__title.cds--truncated-text element added (inherited from Tearsheet, TruncatedText) _(13 stories)_
- **Structure** Add and select · .cds--tearsheet__header-content--extra element added (inherited from Tearsheet) _(13 stories)_
- **Structure** Add and select · .cds--tearsheet__body element added (inherited from Tearsheet) _(13 stories)_
- **Structure** Add and select · .cds--tearsheet__flush.cds--tearsheet__main-content element added (inherited from Tearsheet) _(13 stories)_
- **Structure** Add and select · .cds--add-select__body element added _(13 stories)_
- **Structure** Add and select · .cds--add-select__header element added _(13 stories)_
- **Structure** Add and select · .cds--add-select__content element added _(13 stories)_
- **Structure** Add and select · .cds--tearsheet__footer element added (inherited from Tearsheet) _(13 stories)_
- **Structure** Add and select · .cds--btn-set.cds--btn-set--fluid.cds--tearsheet__footer-button-set element added (inherited from Button, Tearsheet) _(13 stories)_
- **Structure** Add and select · .cds--btn-set__fluid-inner.cds--btn-set__fluid-inner--auto-stack element added (inherited from Button) _(13 stories)_
- **Structure** Add and select · .cds--modal-header.cds--tearsheet__next__header element removed (inherited from Tearsheet) _(13 stories)_
- **Structure** Add and select · .cds--tearsheet__next__header-content-wrapper element removed (inherited from Tearsheet) _(13 stories)_
- **Structure** Add and select · .cds--tearsheet__next__header-content element removed (inherited from Tearsheet) _(13 stories)_
- **Structure** Add and select · .cds--tearsheet__next__content__title-wrapper element removed (inherited from Tearsheet) _(13 stories)_
- **Structure** Add and select · .cds--tearsheet__next__header-title element removed (inherited from Tearsheet) _(13 stories)_
- **Structure** Add and select · .cds--tearsheet__next__content__title.cds--truncated-text element removed (inherited from Tearsheet, TruncatedText) _(13 stories)_
- **Structure** Add and select · .cds--tearsheet__next__header-content--extra element removed (inherited from Tearsheet) _(13 stories)_
- **Structure** Add and select · .cds--tearsheet__next__body element removed (inherited from Tearsheet) _(13 stories)_
- **Structure** Add and select · .cds--tearsheet__next__flush.cds--tearsheet__next__main-content element removed (inherited from Tearsheet) _(13 stories)_
- **Structure** Add and select · .cds--add-select__next__body element removed _(13 stories)_
- **Structure** Add and select · .cds--add-select__next__header element removed _(13 stories)_
- **Structure** Add and select · .cds--add-select__next__content element removed _(13 stories)_
- **Structure** Add and select · .cds--tearsheet__next__footer element removed (inherited from Tearsheet) _(13 stories)_
- **Structure** Add and select · .cds--add-select__search element added _(12 stories)_
- **Structure** Add and select · .cds--add-select__sub-header element added _(12 stories)_
- **Structure** Add and select · .cds--add-select__tags element added _(12 stories)_
- **Structure** Add and select · .cds--add-select-row element added _(12 stories)_
- **Structure** Add and select · .cds--add-select-row__cell element added _(12 stories)_
- **Structure** Add and select · .cds--add-select-row__cell-wrapper element added _(12 stories)_
- **Structure** Add and select · .cds--add-select-row__content element added _(12 stories)_
- **Structure** Add and select · .cds--add-select-row__text element added _(12 stories)_
- **Structure** Add and select · .cds--add-select-row__title element added _(12 stories)_
- **Structure** Add and select · .cds--add-select__next__search element removed _(12 stories)_
- **Structure** Add and select · .cds--add-select__next__sub-header element removed _(12 stories)_
- **Structure** Add and select · .cds--add-select__next__tags element removed _(12 stories)_
- **Structure** Add and select · .cds--add-select__next-row element removed _(12 stories)_
- **Structure** Add and select · .cds--add-select__next-row__cell element removed _(12 stories)_
- **Structure** Add and select · .cds--add-select__next-row__cell-wrapper element removed _(12 stories)_
- **Structure** Add and select · .cds--add-select__next-row__content element removed _(12 stories)_
- **Structure** Add and select · .cds--add-select__next-row__text element removed _(12 stories)_
- **Structure** Add and select · .cds--add-select__next-row__title element removed _(12 stories)_
- **Structure** Add and select · .cds--layer-one.cds--modal.cds--tearsheet.cds--tearsheet--wide element added (inherited from Modal, Tearsheet) _(11 stories)_
- **Structure** Add and select · .cds--add-select-column element added _(11 stories)_
- **Structure** Add and select · .cds--add-select-column__rows element added _(11 stories)_
- **Structure** Add and select · .cds--tearsheet__flush.cds--tearsheet__summary-content element added (inherited from Tearsheet) _(11 stories)_
- **Structure** Add and select · .cds--add-select__selection-summary element added _(11 stories)_
- **Structure** Add and select · .cds--add-select__selection-summary-header element added _(11 stories)_
- **Structure** Add and select · .cds--add-select__selection-summary-title element added _(11 stories)_
- **Structure** Add and select · .cds--add-select__selection-summary-body element added _(11 stories)_
- **Structure** Add and select · .cds--btn.cds--btn--2xl.cds--btn--secondary.cds--layout--size-2xl element added (inherited from Button) _(11 stories)_
- **Structure** Add and select · .cds--layer-one.cds--modal.cds--tearsheet__next.cds--tearsheet__next--wide element removed (inherited from Modal, Tearsheet) _(11 stories)_
- **Structure** Add and select · .cds--add-select__next-column element removed _(11 stories)_
- **Structure** Add and select · .cds--add-select__next-column__rows element removed _(11 stories)_
- **Structure** Add and select · .cds--tearsheet__next__flush.cds--tearsheet__next__summary-content element removed (inherited from Tearsheet) _(11 stories)_
- **Structure** Add and select · .cds--add-select__next__selection-summary element removed _(11 stories)_
- **Structure** Add and select · .cds--add-select__next__selection-summary-header element removed _(11 stories)_
- **Structure** Add and select · .cds--add-select__next__selection-summary-title element removed _(11 stories)_
- **Structure** Add and select · .cds--add-select__next__selection-summary-body element removed _(11 stories)_
- **Structure** Add and select · .cds--action-set.cds--action-set--2xl.cds--action-set--row-double.cds--btn-set element removed (inherited from Button) _(11 stories)_
- **Structure** Add and select · .cds--action-set__action-button.cds--action-set__action-button--expressive.cds--btn.cds--btn--2xl.cds--btn--expressive.cds--btn--secondary.cds--layout--size-2xl element removed (inherited from Button) _(11 stories)_
- **Structure** Add and select · .cds--btn.cds--btn--2xl.cds--btn--disabled.cds--btn--primary.cds--layout--size-2xl element added (inherited from Button) _(10 stories)_
- **Structure** Add and select · .cds--action-set__action-button.cds--action-set__action-button--expressive.cds--btn.cds--btn--2xl.cds--btn--disabled.cds--btn--expressive.cds--btn--primary.cds--layout--size-2xl element removed (inherited from Button) _(10 stories)_
- **Structure** Add and select · .cds--empty-state__illustration--sm element added (inherited from EmptyState) _(9 stories)_
- **Structure** Add and select · .cds--empty-state__content element added (inherited from EmptyState) _(9 stories)_
- **Structure** Add and select · .cds--empty-state__heading.cds--empty-state__heading--sm element added (inherited from EmptyState) _(9 stories)_
- **Structure** Add and select · .cds--empty-state__subtitle.cds--empty-state__subtitle--sm element added (inherited from EmptyState) _(9 stories)_
- **Structure** Add and select · .cds--empty-state__illustration.cds--empty-state__illustration--sm.cds--empty-state__illustration-noData element removed (inherited from EmptyState) _(9 stories)_
- **Structure** Add and select · .cds--empty-state__content element removed (inherited from EmptyState) _(9 stories)_
- **Structure** Add and select · .cds--empty-state__header.cds--empty-state__header--small element removed (inherited from EmptyState) _(9 stories)_
- **Structure** Add and select · .cds--empty-state__subtitle.cds--empty-state__subtitle--small element removed (inherited from EmptyState) _(9 stories)_
- **Structure** Add and select · .cds--add-select-list-body element added _(7 stories)_
- **Structure** Add and select · .cds--add-select-row__nav-indicator element added _(7 stories)_
- **Structure** Add and select · .cds--add-select__next-list-body element removed _(7 stories)_
- **Structure** Add and select · .cds--add-select__next-row__nav-indicator element removed _(7 stories)_
- **Structure** Add and select · .cds--add-select__tags-label element added _(6 stories)_
- **Structure** Add and select · .cds--add-select-row__subtitle element added _(6 stories)_
- **Structure** Add and select · .cds--add-select-list-body.cds--add-select-list-body--horizontal element added _(6 stories)_
- **Structure** Add and select · .cds--add-select-column__header element added _(6 stories)_
- **Structure** Add and select · .cds--add-select-column__title element added _(6 stories)_
- **Structure** Add and select · .cds--add-select__breadcrumbs element added _(6 stories)_
- **Structure** Add and select · .cds--add-select__next__tags-label element removed _(6 stories)_
- **Structure** Add and select · .cds--add-select__next-row__subtitle element removed _(6 stories)_
- **Structure** Add and select · .cds--add-select__next-list-body.cds--add-select__next-list-body--horizontal element removed _(6 stories)_
- **Structure** Add and select · .cds--add-select__next-column__header element removed _(6 stories)_
- **Structure** Add and select · .cds--add-select__next-column__title element removed _(6 stories)_
- **Structure** Add and select · .cds--add-select__next__breadcrumbs element removed _(6 stories)_
- **Structure** Add and select · .cds--add-select-column__title-wrapper element added _(5 stories)_
- **Structure** Add and select · .cds--add-select-row__icon element added _(5 stories)_
- **Structure** Add and select · .cds--add-select-column__search element added _(5 stories)_
- **Structure** Add and select · .cds--add-select__next-column__title-wrapper element removed _(5 stories)_
- **Structure** Add and select · .cds--add-select__next-row__icon element removed _(5 stories)_
- **Structure** Add and select · .cds--add-select__next-column__search element removed _(5 stories)_
- **Structure** Add and select · .cds--add-select-row__radio.cds--radio-button-wrapper element added (inherited from RadioButton) _(3 stories)_
- **Structure** Add and select · .cds--add-select__next-row__radio.cds--radio-button-wrapper element removed _(3 stories)_
- **Structure** Add and select · .cds--layer-one.cds--modal.cds--tearsheet.cds--tearsheet--narrow element added (inherited from Modal, Tearsheet) _(2 stories)_
- **Structure** Add and select · .cds--btn.cds--btn--secondary.cds--btn--xl.cds--layout--size-xl element added (inherited from Button) _(2 stories)_
- **Structure** Add and select · .cds--btn.cds--btn--disabled.cds--btn--primary.cds--btn--xl.cds--layout--size-xl element added (inherited from Button) _(2 stories)_
- **Structure** Add and select · .cds--layer-one.cds--modal.cds--tearsheet__next.cds--tearsheet__next--narrow element removed (inherited from Modal, Tearsheet) _(2 stories)_
- **Structure** Add and select · .cds--action-set.cds--action-set--lg.cds--action-set--row-double.cds--btn-set element removed (inherited from Button) _(2 stories)_
- **Structure** Add and select · .cds--action-set__action-button.cds--action-set__action-button--expressive.cds--btn.cds--btn--expressive.cds--btn--secondary element removed (inherited from Button) _(2 stories)_
- **Structure** Add and select · .cds--action-set__action-button.cds--action-set__action-button--expressive.cds--btn.cds--btn--disabled.cds--btn--expressive.cds--btn--primary element removed (inherited from Button) _(2 stories)_
- **Structure** Add and select · .cds--add-select__search.cds--add-select__search--with-actions element added
- **Structure** Add and select · .cds--add-select__search-input element added
- **Structure** Add and select · .cds--add-select__global-actions element added
- **Structure** Add and select · .cds--add-select__selection-summary-item.cds--add-select__selection-summary-item--accordion element added
- **Structure** Add and select · .cds--add-select__selection-summary-item-selected-item element added
- **Structure** Add and select · .cds--add-select__selection-summary-item-title element added
- **Structure** Add and select · .cds--btn.cds--btn--2xl.cds--btn--primary.cds--layout--size-2xl element added (inherited from Button)
- **Structure** Add and select · .cds--add-select__next__search.cds--add-select__next__search--with-actions element removed
- **Structure** Add and select · .cds--add-select__next__search-input element removed
- **Structure** Add and select · .cds--add-select__next__global-actions element removed
- **Structure** Add and select · .cds--add-select__next__selection-summary-item.cds--add-select__next__selection-summary-item--accordion element removed
- **Structure** Add and select · .cds--add-select__next__selection-summary-item-selected-item element removed
- **Structure** Add and select · .cds--add-select__next__selection-summary-item-title element removed
- **Structure** Add and select · .cds--action-set__action-button.cds--action-set__action-button--expressive.cds--btn.cds--btn--2xl.cds--btn--expressive.cds--btn--primary.cds--layout--size-2xl element removed (inherited from Button)

### Carousel

_Examples · max 0.3% pixels, 1/2 stories differ_

- **API** Carousel · package @carbon/ibm-products → @carbon/react
- **Visual** Carousel · .cds--btn · border-radius 0px → 999999px (pill) (inherited from Button) _(2 stories)_
- **Structure** Carousel · .cds--layout element added _(2 stories)_

### Coachmark

_Examples · max 43.9% pixels, 3/3 stories differ_

- **API** Coachmark · class prefix c4p-- → cds--
- **API** Coachmark · package @carbon/ibm-products → @carbon/react
- **Visual** Coachmark · .cds--autoalign.cds--icon-tooltip.cds--popover-container.cds--tooltip · display block → inline-block (inherited from IconButton) _(2 stories)_
- **Visual** Coachmark · .cds--btn · outline none → 1px solid transparent _(2 stories)_
- **Visual** Coachmark · .cds--btn · background-color transparent → #0f62fe (inherited from Button)
- **Visual** Coachmark · .cds--btn · color #0f62fe → #ffffff (inherited from Button)
- **Visual** Coachmark · .cds--btn · display inline-flex → flex (inherited from Button)
- **Visual** Coachmark · .cds--btn · margin 0px → 16px 0px 0px
- **Visual** Coachmark · .cds--btn · padding 0px → 5.99996px 15px
- **Layout** Coachmark · .cds--btn · width 32px → 68.81px (+36.81px) (inherited from Button)
- **Structure** Coachmark · .cds--coachmark--coachmark-content.cds--popover-content element added (inherited from Popover) _(3 stories)_
- **Structure** Coachmark · .cds--coachmark--content-header element added (inherited from Popover) _(3 stories)_
- **Structure** Coachmark · .cds--tooltip-trigger__wrapper element added (inherited from Tooltip) _(3 stories)_
- **Structure** Coachmark · .cds--btn.cds--btn--ghost.cds--btn--icon-only.cds--btn--sm.cds--coachmark--content-header--close-button.cds--layout--size-sm element added (inherited from Button) _(3 stories)_
- **Structure** Coachmark · .cds--popover element added (inherited from Popover) _(3 stories)_
- **Structure** Coachmark · .cds--coachmark--content-body element added (inherited from Popover) _(3 stories)_
- **Structure** Coachmark · .cds--icon-tooltip.cds--popover--caret.cds--popover--high-contrast.cds--popover--top.cds--popover-container.cds--tooltip element removed (inherited from IconButton, Popover, Tooltip) _(3 stories)_
- **Structure** Coachmark · .cds--tooltip-trigger__wrapper element removed (inherited from Tooltip) _(3 stories)_
- **Structure** Coachmark · .cds--popover element removed (inherited from Popover) _(3 stories)_
- **Structure** Coachmark · .cds--coachmark__next--coachmark-content.cds--popover-content element removed _(3 stories)_
- **Structure** Coachmark · .cds--coachmark__next--content-header element removed _(3 stories)_
- **Structure** Coachmark · .cds--coachmark__next--content-body element removed _(3 stories)_
- **Structure** Coachmark · .cds--btn.cds--btn--primary.cds--btn--sm.cds--layout--size-sm element removed (inherited from Button) _(3 stories)_
- **Structure** Coachmark · .cds--coachmark-tagline.cds--coachmark-tagline--is-open element added (inherited from Popover) _(2 stories)_
- **Structure** Coachmark · .cds--coachmark-tagline__cta element added (inherited from Popover) _(2 stories)_
- **Structure** Coachmark · .cds--coachmark-tagline__idea element added (inherited from Popover) _(2 stories)_
- **Structure** Coachmark · .cds--coachmark-tagline--close-btn-container element added (inherited from Popover) _(2 stories)_
- **Structure** Coachmark · .cds--autoalign.cds--icon-tooltip.cds--popover--auto-align.cds--popover--high-contrast.cds--popover--top-start.cds--popover-container.cds--tooltip element added (inherited from IconButton, Popover, Tooltip) _(2 stories)_
- **Structure** Coachmark · .cds--btn.cds--btn--primary.cds--btn--sm.cds--layout--size-sm element added (inherited from Button) _(2 stories)_
- **Structure** Coachmark · .cds--coachmark-tagline.cds--coachmark-tagline--is-open element removed (inherited from Popover) _(2 stories)_
- **Structure** Coachmark · .cds--coachmark-tagline__cta element removed (inherited from Popover) _(2 stories)_
- **Structure** Coachmark · .cds--coachmark-tagline__idea element removed (inherited from Popover) _(2 stories)_
- **Structure** Coachmark · .cds--coachmark-tagline--close-btn-container element removed (inherited from Popover) _(2 stories)_
- **Structure** Coachmark · .cds--link element added (inherited from Link)
- **Structure** Coachmark · .cds--layout element added
- **Structure** Coachmark · .cds--layer-one.cds--white element added
- **Structure** Coachmark · .cds--coachmark element added
- **Structure** Coachmark · .cds--autoalign.cds--popover--auto-align.cds--popover--drop-shadow.cds--popover--high-contrast.cds--popover--open.cds--popover--top.cds--popover-container element added (inherited from Popover)
- **Structure** Coachmark · .cds--coachmark-beacon.cds--coachmark-beacon-default element added (inherited from Popover)
- **Structure** Coachmark · .cds--coachmark-beacon__target element added (inherited from Popover)
- **Structure** Coachmark · .cds--coachmark-beacon__center element added (inherited from Popover)
- **Structure** Coachmark · .cds--autoalign.cds--icon-tooltip.cds--popover--auto-align.cds--popover--high-contrast.cds--popover--top.cds--popover-container.cds--tooltip element added (inherited from IconButton, Popover, Tooltip)
- **Structure** Coachmark · .cds--btn.cds--btn--ghost.cds--btn--sm.cds--layout--size-sm element added (inherited from Button)
- **Structure** Coachmark · .cds--btn.cds--btn--ghost.cds--btn--icon-only.cds--btn--sm.cds--coachmark-tagline--close-btn.cds--layout--size-sm element removed (inherited from Button)
- **Structure** Coachmark · .cds--link element removed (inherited from Link)
- **Structure** Coachmark · .cds--g10.cds--layer-one element removed
- **Structure** Coachmark · .cds--coachmark__next element removed
- **Structure** Coachmark · .cds--popover--caret.cds--popover--drop-shadow.cds--popover--high-contrast.cds--popover--open.cds--popover--top.cds--popover-container element removed (inherited from Popover)
- **Structure** Coachmark · .cds--coachmark-beacon.cds--coachmark-beacon-default element removed (inherited from Popover)
- **Structure** Coachmark · .cds--coachmark-beacon__target element removed (inherited from Popover)
- **Structure** Coachmark · .cds--coachmark-beacon__center element removed (inherited from Popover)
- **Structure** Coachmark · .cds--btn.cds--btn--ghost.cds--btn--icon-only.cds--btn--sm.cds--coachmark__next--content-header--close-button.cds--layout--size-sm element removed
- **Structure** Coachmark · .cds--popover-caret element removed (inherited from Popover)
- **Structure** Coachmark · .cds--btn.cds--btn--ghost.cds--btn--sm.cds--layout--size-sm element removed (inherited from Button)

### Create flows

_Examples · max 22.6% pixels, 13/14 stories differ_

- **API** Create flows · class prefix c4p-- → cds--
- **API** Create flows · package @carbon/ibm-products → @carbon/react
- **Visual** Create flows · .cds--btn · border-radius 0px → 999999px (pill) (inherited from Button) _(9 stories)_
- **Visual** Create flows · .cds--btn · padding 14px 63px 14px 15px → 14px 23px (inherited from Button) _(9 stories)_
- **Visual** Create flows · .cds--progress-line · background-color #c6c6c6 → #e0e0e0 (inherited from ProgressIndicator) _(5 stories)_
- **Visual** Create flows · .cds--text-input · background-color #ffffff → transparent (inherited from TextInput) _(5 stories)_
- **Visual** Create flows · .cds--btn-set · background-color #ffffff → transparent (inherited from Button) _(5 stories)_
- **Visual** Create flows · .cds--text-input · background-image none → linear-gradient(#f4f4f4, #f4f4f4), linear-gradient(#e0e0e0 calc(100% - 4px), #8d8d8d 100%) (now drawn with gradients) (inherited from TextInput) _(5 stories)_
- **Visual** Create flows · .cds--text-input · border-bottom 1px solid #8d8d8d → 1px solid transparent (inherited from TextInput) _(5 stories)_
- **Visual** Create flows · .cds--text-input · border-radius 0px → 4px (inherited from TextInput) _(5 stories)_
- **Visual** Create flows · .cds--text-input · border-top/right/left none → 1px solid transparent (inherited from TextInput) _(5 stories)_
- **Visual** Create flows · .cds--toggle__label-text.cds--visually-hidden · margin -1px -1px 16px → -1px _(4 stories)_
- **Visual** Create flows · .cds--header · background-color #f4f4f4 → #ffffff (inherited from UI Shell) _(3 stories)_
- **Visual** Create flows · .cds--header · border-bottom 1px solid #c6c6c6 → 1px solid #e0e0e0 (inherited from UI Shell) _(3 stories)_
- **Visual** Create flows · .cds--page-header__breadcrumb-bar.cds--page-header__breadcrumb-bar-border · background-color #ffffff → #f4f4f4 (inherited from PageHeader) _(2 stories)_
- **Visual** Create flows · .cds--page-header__content · background-color #ffffff → #f4f4f4 (inherited from PageHeader) _(2 stories)_
- **Visual** Create flows · .cds--page-header.cds--page-header__next · background-color #ffffff → #f4f4f4 (inherited from PageHeader) _(2 stories)_
- **Visual** Create flows · .cds--page-header__breadcrumb-bar.cds--page-header__breadcrumb-bar-border · border-bottom 1px solid #e0e0e0 → 1px solid #c6c6c6 (inherited from PageHeader) _(2 stories)_
- **Visual** Create flows · .cds--page-header.cds--page-header__next · border-bottom 1px solid #e0e0e0 → 1px solid #c6c6c6 (inherited from PageHeader) _(2 stories)_
- **Visual** Create flows · .cds--side-nav.cds--side-nav__navigation · background-color #f4f4f4 → #ffffff (inherited from UI Shell)
- **Visual** Create flows · .cds--number__control-btn · border none → 1px solid transparent (inherited from NumberInput)
- **Visual** Create flows · .cds--number__control-btn · border-radius 0px → 999999px (pill) (inherited from NumberInput)
- **Visual** Create flows · .cds--number__controls · gap normal normal undefined undefined → 4px 4px undefined undefined (inherited from NumberInput)
- **Visual** Create flows · .cds--number__controls · margin 0px → 0px 8px 0px 0px (inherited from NumberInput)
- **Layout** Create flows · .cds--btn · width 224.2px → 192.2px (-32px) (inherited from Button) _(3 stories)_
- **Layout** Create flows · .cds--btn · width 182.25px → 150.25px (-32px) (inherited from Button) _(2 stories)_
- **Layout** Create flows · .cds--btn · width 271.17px → 239.17px (-32px) (inherited from Button) _(2 stories)_
- **Layout** Create flows · .cds--number__control-btn · height 40px → 24px (-16px) (inherited from NumberInput)
- **Layout** Create flows · .cds--btn · height 65.97px → 48px (-17.97px) (inherited from Button)
- **Layout** Create flows · .cds--number__control-btn · width 40px → 24px (-16px) (inherited from NumberInput)
- **Layout** Create flows · .cds--btn · width 168.92px → 136.92px (-32px) (inherited from Button)
- **Layout** Create flows · .cds--btn · width 320px → 311.25px (-8.75px) (inherited from Button)
- **Structure** Create flows · .cds--layout element added _(9 stories)_
- **Structure** Create flows · .cds--btn-set__fluid-inner.cds--btn-set__fluid-inner--auto-stack element added (inherited from Button) _(5 stories)_
- **Structure** Create flows · .cds--btn.cds--btn--2xl.cds--btn--ghost.cds--layout--size-2xl element added (inherited from Button) _(5 stories)_
- **Structure** Create flows · .cds--btn.cds--btn--2xl.cds--btn--disabled.cds--btn--secondary.cds--layout--size-2xl element added (inherited from Button) _(5 stories)_
- **Structure** Create flows · .cds--btn.cds--btn--2xl.cds--btn--disabled.cds--btn--primary.cds--layout--size-2xl element added (inherited from Button) _(5 stories)_
- **Structure** Create flows · .cds--btn.cds--btn--2xl.cds--btn--expressive.cds--btn--ghost.cds--layout--size-2xl element removed (inherited from Button) _(5 stories)_
- **Structure** Create flows · .cds--btn.cds--btn--2xl.cds--btn--disabled.cds--btn--expressive.cds--btn--secondary.cds--layout--size-2xl element removed (inherited from Button) _(5 stories)_
- **Structure** Create flows · .cds--btn.cds--btn--2xl.cds--btn--disabled.cds--btn--expressive.cds--btn--primary.cds--layout--size-2xl element removed (inherited from Button) _(5 stories)_
- **Structure** Create flows · .cds--page-header.cds--page-header__next element removed (inherited from PageHeader) _(2 stories)_
- **Structure** Create flows · .cds--number__rule-divider element removed (inherited from NumberInput)

### Date Time Format

_Examples · max 0.2% pixels, 1/1 stories differ_

- **API** Date Time Format · package @carbon/ibm-products → @carbon/react
- **Visual** Date Time Format · .cds--date-picker__input.cds--date-picker__input--md · background-color #f4f4f4 → #ffffff
- **Visual** Date Time Format · .cds--date-picker-input__wrapper · background-color #f4f4f4 → #ffffff
- **Visual** Date Time Format · .cds--text-input · background-color #f4f4f4 → #ffffff
- **Visual** Date Time Format · .cds--list-box__field · background-color #f4f4f4 → #ffffff
- **Visual** Date Time Format · .cds--autoalign.cds--dropdown.cds--list-box · background-color #f4f4f4 → #ffffff
- **Visual** Date Time Format · .cds--date-picker__input.cds--date-picker__input--md · border-bottom 1px solid #8d8d8d → 1px solid transparent (inherited from DatePicker)
- **Visual** Date Time Format · .cds--text-input · border-bottom 1px solid #8d8d8d → 1px solid transparent (inherited from TextInput)
- **Visual** Date Time Format · .cds--autoalign.cds--dropdown.cds--list-box · border-bottom 1px solid #8d8d8d → 1px solid transparent (inherited from Dropdown)
- **Visual** Date Time Format · .cds--date-picker__input.cds--date-picker__input--md · border-radius 0px → 4px (inherited from DatePicker)
- **Visual** Date Time Format · .cds--text-input · border-radius 0px → 4px (inherited from TextInput)
- **Visual** Date Time Format · .cds--autoalign.cds--dropdown.cds--list-box · border-radius 0px → 4px (inherited from Dropdown)
- **Visual** Date Time Format · .cds--date-picker__input.cds--date-picker__input--md · border-top/right/left none → 1px solid transparent (inherited from DatePicker)
- **Visual** Date Time Format · .cds--text-input · border-top/right/left none → 1px solid transparent (inherited from TextInput)
- **Visual** Date Time Format · .cds--autoalign.cds--dropdown.cds--list-box · border-top/right/left none → 1px solid transparent (inherited from Dropdown)
- **Layout** Date Time Format · .cds--list-box__field · height 40px → 38px (-2px) (inherited from Dropdown)
- **Layout** Date Time Format · .cds--list-box__field · width 288px → 286px (-2px) (inherited from Dropdown)
- **Structure** Date Time Format · .cds--layout element added

### Delete and remove

_Examples · max 18.6% pixels, 5/5 stories differ_

- **API** Delete and remove · package @carbon/ibm-products → @carbon/react
- **Visual** Delete and remove · .cds--btn · border-radius 0px → 999999px (pill) (inherited from Button) _(5 stories)_
- **Visual** Delete and remove · .cds--btn · padding 9.99996px 63px 9.99996px 15px → 9.99996px 19px _(5 stories)_
- **Visual** Delete and remove · .cds--btn__icon · margin 0px → 1.00004px 0px 1.00004px 12px (inherited from Button)
- **Layout** Delete and remove · .cds--btn · width 122.97px → 82.97px (-40px) (inherited from Button) _(3 stories)_
- **Layout** Delete and remove · .cds--btn · width 141.61px → 101.61px (-40px) (inherited from Button)
- **Layout** Delete and remove · .cds--btn · width 122.97px → 110.97px (-12px) (inherited from Button)
- **Structure** Delete and remove · .cds--layout element added _(5 stories)_

### ExportModal

_Examples · max 14.2% pixels, 3/3 stories differ_

- **API** ExportModal · package @carbon/ibm-products → @carbon/react
- **Visual** ExportModal · .cds--btn · border-radius 0px → 999999px (pill) (inherited from Button) _(3 stories)_
- **Visual** ExportModal · .cds--btn · padding 14px 63px 14px 15px → 14px 23px (inherited from Button) _(3 stories)_
- **Layout** ExportModal · .cds--btn · width 168.92px → 136.92px (-32px) (inherited from Button) _(3 stories)_
- **Structure** ExportModal · .cds--layout element added _(3 stories)_

### Generate an API Key

_Examples · max 15.8% pixels, 7/7 stories differ_

- **API** Generate an API Key · package @carbon/ibm-products → @carbon/react
- **Visual** Generate an API Key · .cds--btn · border-radius 0px → 999999px (pill) (inherited from Button) _(7 stories)_
- **Visual** Generate an API Key · .cds--btn · padding 14px 63px 14px 15px → 14px 23px (inherited from Button) _(7 stories)_
- **Layout** Generate an API Key · .cds--btn · width 157.92px → 125.92px (-32px) (inherited from Button) _(3 stories)_
- **Layout** Generate an API Key · .cds--btn · width 194.56px → 162.56px (-32px) (inherited from Button) _(2 stories)_
- **Layout** Generate an API Key · .cds--btn · width 192.56px → 160.56px (-32px) (inherited from Button)
- **Layout** Generate an API Key · .cds--btn · width 140.28px → 108.28px (-32px) (inherited from Button)
- **Structure** Generate an API Key · .cds--layout element added _(7 stories)_

### GetStartedCard

_Examples · max 13.6% pixels, 5/5 stories differ_

- **API** GetStartedCard · class prefix c4p-- → cds--
- **API** GetStartedCard · package @carbon/ibm-products → @carbon/react
- **Structure** GetStartedCard · .cds--layout element added _(5 stories)_
- **Structure** GetStartedCard · .cds--card__header element added _(5 stories)_
- **Structure** GetStartedCard · .cds--card__header-top-row element added _(5 stories)_
- **Structure** GetStartedCard · .cds--card__header-media element added _(5 stories)_
- **Structure** GetStartedCard · .cds--card__title element added _(5 stories)_
- **Structure** GetStartedCard · .cds--card__title-text element added _(5 stories)_
- **Structure** GetStartedCard · .cds--card__label element added _(5 stories)_
- **Structure** GetStartedCard · .cds--card__title-text-row element added _(5 stories)_
- **Structure** GetStartedCard · .cds--card__body element added _(5 stories)_
- **Structure** GetStartedCard · .cds--get-started-card__meta element added _(5 stories)_
- **Structure** GetStartedCard · .cds--get-started-card__meta-item element added _(5 stories)_
- **Structure** GetStartedCard · .cds--card__clickable-footer element added _(5 stories)_
- **Structure** GetStartedCard · .cds--grid element removed _(5 stories)_
- **Structure** GetStartedCard · .cds--card__content-container element removed _(5 stories)_
- **Structure** GetStartedCard · .cds--card__header-body-container element removed _(5 stories)_
- **Structure** GetStartedCard · .cds--card__header-wrapper element removed _(5 stories)_
- **Structure** GetStartedCard · .cds--card__header.cds--card__header-has-label element removed _(5 stories)_
- **Structure** GetStartedCard · .cds--card__header-container.cds--card__header-container--large-tile-or-label element removed _(5 stories)_
- **Structure** GetStartedCard · .cds--card__title-container element removed _(5 stories)_
- **Structure** GetStartedCard · .cds--card__label element removed _(5 stories)_
- **Structure** GetStartedCard · .cds--card__title element removed _(5 stories)_
- **Structure** GetStartedCard · .cds--card__body element removed _(5 stories)_
- **Structure** GetStartedCard · .cds--card__footer.cds--card__footer-no-button element removed _(5 stories)_
- **Structure** GetStartedCard · .cds--card__actions element removed _(5 stories)_
- **Structure** GetStartedCard · .cds--card__icon element removed _(5 stories)_
- **Structure** GetStartedCard · .cds--card__action-icon element removed _(5 stories)_
- **Structure** GetStartedCard · .cds--card.cds--card__clickable.cds--card__get-started element removed _(4 stories)_
- **Structure** GetStartedCard · .cds--card__sequence element removed _(3 stories)_
- **Structure** GetStartedCard · .cds--card.cds--card--clickable.cds--card--productive.cds--get-started-card element added _(2 stories)_
- **Structure** GetStartedCard · .cds--card.cds--card--clickable.cds--card--productive.cds--get-started-card.cds--get-started-card--with-media element added _(2 stories)_
- **Structure** GetStartedCard · .cds--get-started-card__sequence element added _(2 stories)_
- **Structure** GetStartedCard · .cds--card__pictogram element removed _(2 stories)_
- **Structure** GetStartedCard · .cds--card__media element removed _(2 stories)_
- **Structure** GetStartedCard · .cds--card.cds--card--disabled.cds--card--productive.cds--get-started-card element added
- **Structure** GetStartedCard · .cds--card.cds--card__clickable.cds--card__disabled.cds--card__get-started element removed
- **Story** GetStartedCard · story added: With AI label and actions (no IBM Products equivalent)
- **Story** GetStartedCard · story added: With horizontal media (no IBM Products equivalent)

### Import and upload

_Examples_

- **API** Import and upload · package @carbon/ibm-products → @carbon/react
- **Story** Import and upload · story added: Import and Upload (no IBM Products equivalent)

### Saving

_Examples · max 18.0% pixels, 1/2 stories differ_

- **API** Saving · package @carbon/ibm-products → @carbon/react
- **Visual** Saving · .cds--text-area · background-color #ffffff → #f4f4f4 (inherited from TextArea)
- **Visual** Saving · .cds--btn · border-radius 0px → 999999px (pill) (inherited from Button)
- **Visual** Saving · .cds--btn__icon · margin 1px 0px 0px → 1.00004px 0px 1.00004px 16px (inherited from Button)
- **Visual** Saving · .cds--btn · padding 14px 63px 14px 15px → 14px 23px (inherited from Button)
- **Layout** Saving · .cds--btn · width 123.97px → 91.97px (-32px) (inherited from Button)
- **Structure** Saving · .cds--layout element added _(2 stories)_

### Web Terminal

_Examples · max 0.0% pixels, 0/3 stories differ_

- **API** Web Terminal · package @carbon/ibm-products → @carbon/react
- **Visual** Web Terminal · .cds--btn · border-radius 0px → 999999px (pill) (inherited from Button) _(3 stories)_

### preview__BigNumber

_Preview_

- **API** preview__BigNumber · package @carbon/ibm-products → @carbon/react
- **Story** preview__BigNumber · story added: Default (no IBM Products equivalent)

### makeDraggable

_Utilities · max 7.1% pixels, 2/2 stories differ_

- **API** makeDraggable · package @carbon/ibm-products → @carbon/react
- **Visual** makeDraggable · .cds--btn · border-radius 0px → 999999px (pill) (inherited from Button) _(2 stories)_
- **Visual** makeDraggable · .cds--btn · padding 14px 15px → 14px 23px (inherited from Button) _(2 stories)_
- **Visual** makeDraggable · .cds--popover-content · background-color #ffffff → #f4f4f4 (inherited from Popover)
- **Visual** makeDraggable · .cds--btn · border 1px solid transparent → none
- **Visual** makeDraggable · .cds--popover-content · border-radius 2px → 8px (inherited from Popover)
- **Visual** makeDraggable · .cds--btn · padding 14px 63px 14px 15px → 14px 23px (inherited from Button)
- **Layout** makeDraggable · .cds--btn · width 48px → 64px (+16px) (inherited from Button) _(2 stories)_
- **Layout** makeDraggable · .cds--popover-content · height 140px → 136px (-4px) (inherited from Popover)
- **Layout** makeDraggable · .cds--btn · width 48px → 62px (+14px) (inherited from Button)
- **Layout** makeDraggable · .cds--btn · width 121.97px → 89.97px (-32px) (inherited from Button)
- **Structure** makeDraggable · .cds--layout element added _(2 stories)_

### ScrollGradient

_Utilities_

- **API** ScrollGradient · package @carbon/ibm-products → @carbon/react
- **Story** ScrollGradient · story added: Default (vertical) (no IBM Products equivalent)
- **Story** ScrollGradient · story added: With x and y axis (no IBM Products equivalent)

### TruncatedText

_Utilities · max 2.6% pixels, 2/2 stories differ_

- **API** TruncatedText · class prefix c4p-- → cds--
- **API** TruncatedText · package @carbon/ibm-products → @carbon/react
- **Visual** TruncatedText · .cds--truncated-text__text-content · font-size 14px → 16px _(2 stories)_
- **Visual** TruncatedText · .cds--truncated-text · font-size 14px → 16px _(2 stories)_
- **Visual** TruncatedText · .cds--truncated-text · letter-spacing 0.16px → normal _(2 stories)_
- **Visual** TruncatedText · .cds--truncated-text · line-height 20px → 16px _(2 stories)_
- **Visual** TruncatedText · .cds--truncated-text__expand-toggle · font-size 14px → 16px
- **Visual** TruncatedText · .cds--truncated-text__tooltip-trigger · font-size 14px → 16px
- **Visual** TruncatedText · .cds--tooltip-trigger__wrapper · font-size 14px → 16px (inherited from Tooltip)
- **Visual** TruncatedText · .cds--popover · font-size 14px → 16px (inherited from Popover)
- **Visual** TruncatedText · .cds--autoalign.cds--popover-container.cds--tooltip · font-size 14px → 16px (inherited from Tooltip)
- **Visual** TruncatedText · .cds--truncated-text__text-content · letter-spacing 0.16px → normal
- **Visual** TruncatedText · .cds--truncated-text__expand-toggle · letter-spacing 0.16px → normal
- **Visual** TruncatedText · .cds--tooltip-trigger__wrapper · letter-spacing 0.16px → normal (inherited from Tooltip)
- **Visual** TruncatedText · .cds--popover · letter-spacing 0.16px → normal (inherited from Popover)
- **Visual** TruncatedText · .cds--autoalign.cds--popover-container.cds--tooltip · letter-spacing 0.16px → normal (inherited from Tooltip)
- **Visual** TruncatedText · .cds--truncated-text__expand-toggle · line-height 20px → 16px
- **Visual** TruncatedText · .cds--truncated-text__tooltip-trigger · line-height 20px → 16px
- **Visual** TruncatedText · .cds--tooltip-trigger__wrapper · line-height 20px → 16px (inherited from Tooltip)
- **Visual** TruncatedText · .cds--popover · line-height 20px → 16px (inherited from Popover)
- **Visual** TruncatedText · .cds--autoalign.cds--popover-container.cds--tooltip · line-height 20px → 16px (inherited from Tooltip)
- **Structure** TruncatedText · .cds--layout element added _(2 stories)_

## New (4)

### AddSelect

_Components_

- **Story** AddSelect · story added: AddSelect.Body
- **Story** AddSelect · story added: AddSelect.Column
- **Story** AddSelect · story added: AddSelect.ItemPanel
- **Story** AddSelect · story added: AddSelect.Row
- **Story** AddSelect · story added: AddSelect.SelectionSummary
- **Story** AddSelect · story added: AddSelect.SelectionSummaryItem

### Theming

_Components_

- **Story** Theming · story added: 🚀 Generated Themes

### Motion

_Elements_

> July 22, 2026: Initial motion API has been added to @carbon/motion and @carbon/react packages. Stories along with documentation in the Overview page can be viewed in the Elements/Motion section of Storybook. The initial work covers definition of "surfaces" which are different motion animations we want to standardize (currently examples!) and new React wrapper components that implement the Motion library under the hood. There is an option to also utilize native CSS for the "reveal" surfaces.

- **Story** Motion · story added: 🚀 Custom Surface With Motion
- **Story** Motion · story added: 🚀 Custom Surface With Native CSS
- **Story** Motion · story added: 🚀 Expand
- **Story** Motion · story added: 🚀 Button To Dialog
- **Story** Motion · story added: 🚀 Tile To Dialog

### Resizer

_Utilities_

- **Story** Resizer · story added: Four panels
- **Story** Resizer · story added: Single panel (bounded)
- **Story** Resizer · story added: Single panel (no boundaries)
- **Story** Resizer · story added: Single panel (overlay)
- **Story** Resizer · story added: Two panels (horizontal)
- **Story** Resizer · story added: Two panels (vertical)
- **Story** Resizer · story added: Two panels vertical (grid)
- **Story** Resizer · story added: With custom handles

## Removed (4)

### ModalWrapper

_Deprecated_

- **Story** ModalWrapper · story removed: Default

### preview__PageHeader

_Deprecated_

- **Story** preview__PageHeader · story removed: Default

### preview__StaticNotification

_Deprecated_

- **Story** preview__StaticNotification · story removed: Default

### preview_Pagination

_Deprecated_

- **Story** preview_Pagination · story removed: with a page selector
- **Story** preview_Pagination · story removed: with no sizer, child input, or child selector
- **Story** preview_Pagination · story removed: Playground

## Unchanged (29)

### AILabel

_Components · max 0.0% pixels, 0/3 stories differ_


### AspectRatio

_Components · max 0.0% pixels, 0/1 stories differ_


### Checkbox

_Components · max 0.0% pixels, 0/5 stories differ_


### ClassPrefix

_Components · max 0.0% pixels, 0/1 stories differ_


### CodeSnippet

_Components · max 0.0% pixels, 0/7 stories differ_


### ContentSwitcher

_Components · max 0.0% pixels, 0/6 stories differ_


### DefinitionTooltip

_Components · max 0.0% pixels, 0/2 stories differ_


### FormGroup

_Components · max 0.0% pixels, 0/1 stories differ_


### Heading

_Components · max 0.0% pixels, 0/2 stories differ_


### IdPrefix

_Components · max 0.0% pixels, 0/1 stories differ_


### Layer

_Components · max 0.0% pixels, 0/4 stories differ_


### Link

_Components · max 0.0% pixels, 0/3 stories differ_


### OrderedList

_Components · max 0.0% pixels, 0/3 stories differ_


### PaginationNav

_Components · max 0.0% pixels, 0/1 stories differ_


### ProgressIndicator

_Components · max 0.0% pixels, 0/3 stories differ_


### RadioButton

_Components · max 0.0% pixels, 0/4 stories differ_


### Skeleton

_Components · max 0.0% pixels, 0/6 stories differ_


### TextArea

_Components · max 0.0% pixels, 0/4 stories differ_


### Theme

_Components · max 0.0% pixels, 0/4 stories differ_


### UnorderedList

_Components · max 0.0% pixels, 0/2 stories differ_


### FlexGrid

_Elements · max 0.0% pixels, 0/11 stories differ_


### Grid

_Elements · max 0.0% pixels, 0/12 stories differ_


### IBM Plex

_Elements · max 0.0% pixels, 0/8 stories differ_


### Icons

_Elements · max 0.0% pixels, 0/2 stories differ_

- **Flag** Icons · feature flag enable-v12-structured-list-visible-icons: off in V11 → on by default in V12
- **Flag** Icons · feature flag enable-v12-tile-default-icons: off in V11 → on by default in V12
- **Flag** Icons · feature flag enable-v12-tile-radio-icons: off in V11 → on by default in V12

### HideAtBreakpoint

_Helpers · max 0.0% pixels, 0/1 stories differ_


### useContextMenu

_Hooks · max 0.0% pixels, 0/2 stories differ_


### Stack

_Layout · max 0.0% pixels, 0/2 stories differ_


### StatusIndicators

_Preview · max 0.0% pixels, 0/4 stories differ_


### OverflowHandler

_Utilities · max 0.0% pixels, 0/1 stories differ_

