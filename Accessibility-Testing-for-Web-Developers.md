Accessibility Testing for Web Developers
===

A basic understanding of Accessibility Testing is essential for Web Developers to integrate into their daily web development practices.

The Google Chrome Developer team put together a fantastic intro series for accessibility testing.

[![StackShare](https://img.shields.io/badge/Watch_Series-Intro_to_Accessibility_Testing-0690fa.svg?style=for-the-badge&logo=YouTube&logoColor=ffffff&logoWidth=16)](https://www.youtube.com/watch?v=HtTyRajRuyY&list=PLNYkxOF6rcICWx0C9LVWWVqvHlYJyqw7g&index=1)

### :warning: &nbsp; ATTENTION:
> Browser plugins like Lighthouse only test for **ONE** of the three tests listed below ( Visual Impairment ).  If Lighthouse is all you are using, you are missing 2/3 of your accessibility issues.

Test #1: Visual Impairment
---

Some users have visual impairments where color contrast or combinations of colors could make a website impossible to use.  We also want to be sure that visual elements have descriptive text for those that cannot see the content you embed into the page.  Lastly, we want to make sure the page's overall structure makes sense for those accessing text-only versions of the website.

This type of accessibility test is the most common developers perform.

Here are the most common accessibility audit tools you can use for your preferred browser ( you only need one ):

### Chrome

* [Chrome DevTools - Accessibility](https://developer.chrome.com/docs/devtools/accessibility/reference/)
	* [Intro Video](https://www.youtube.com/watch?v=b0Q5Zp_yKaU&list=PLNYkxOF6rcICWx0C9LVWWVqvHlYJyqw7g&index=23) _( NOTE: Tool now lives under "Lighthouse" tab )_
* [Extension - WAVE Evaluation Tool](https://chrome.google.com/webstore/detail/wave-evaluation-tool/jbbplnpkjmmeebjpijfedlgcdilocofh)
	* [Website](https://wave.webaim.org/)
	* [Intro Video](https://www.youtube.com/watch?v=ITUDiTgAZY0)
* [Extension - axe DevTools - Web Accessibility Testing](https://chrome.google.com/webstore/detail/axe-devtools-web-accessib/lhdoppojpmngadmnindnejefpokejbdd)
	* [Website](https://www.deque.com/axe/)
	* [Intro Video](https://www.youtube.com/watch?v=dyU9yrRJ5Eg)

### Safari

* [Audits in Web Inspector](https://webkit.org/web-inspector/audit-tab/#running-audits)
* [Extension - a11yTools - Web Accessibility](https://apps.apple.com/us/app/a11ytools-web-accessibility/id1364813335) _( Recommended by Apple, but not free )_

### Firefox

* [Accessibility Inspector](https://developer.mozilla.org/en-US/docs/Tools/Accessibility_inspector) _( This is actually crazy powerful )_
	* [Intro Video](https://www.youtube.com/watch?v=7mqqgIxX_NU&list=PLgjjGlfBflIRVUoHWywHeUtfblwMXK8oX&index=1)
	* [Keyboard Testing](https://www.youtube.com/watch?v=0FiQZnkKglk&list=PLgjjGlfBflIRVUoHWywHeUtfblwMXK8oX&index=2)
	* [Simulating Color Blindness](https://www.youtube.com/watch?v=eBefjaWud-M&list=PLgjjGlfBflIRVUoHWywHeUtfblwMXK8oX&index=3)
	* [Text Label Testing](https://www.youtube.com/watch?v=YhlAVlfH0rQ&list=PLgjjGlfBflIRVUoHWywHeUtfblwMXK8oX&index=4)
	* [ARIA Role Testing](https://www.youtube.com/watch?v=mwF-PpJOjMs&list=PLgjjGlfBflIRVUoHWywHeUtfblwMXK8oX&index=5)
* [Extension - WAVE Accessibility Extension](https://addons.mozilla.org/en-US/firefox/addon/wave-accessibility-tool/)
	* [Website](https://wave.webaim.org/)
	* [Intro Video](https://www.youtube.com/watch?v=ITUDiTgAZY0)
* [Extension - axe DevTools - Web Accessibility Testing](https://addons.mozilla.org/en-US/firefox/addon/axe-devtools/)
	* [Website](https://www.deque.com/axe/)
	* [Intro Video](https://www.youtube.com/watch?v=dyU9yrRJ5Eg) _( Chrome overview, but same for Firefox )_

### Edge

* [Chromium DevTools - Accessibility](https://docs.microsoft.com/en-us/microsoft-edge/devtools-guide-chromium/accessibility/reference)
	* [Intro Video](https://www.youtube.com/watch?v=b0Q5Zp_yKaU&list=PLNYkxOF6rcICWx0C9LVWWVqvHlYJyqw7g&index=23) _( NOTE: Same as Chrome Browser )_
* [Extension - axe DevTools - Web Accessibility Testing](https://microsoftedge.microsoft.com/addons/detail/axe-devtools-web-access/kcenlimkmjjkdfcaleembgmldmnnlfkn)
	* [Website](https://www.deque.com/axe/)
	* [Intro Video](https://www.youtube.com/watch?v=dyU9yrRJ5Eg) _( Chrome overview, but same for Edge )_


Test #2: Keyboard Navigation
---

Some users cannot use a mouse to navigate a website and rely 100% on keyboard navigation.  HTML elements have different keyboard navigation requirements.

This type of accessibility test is often overlooked by developers, and is not detected by plugins like Lighthouse. You do not need any special tools to test keyboard navigation — simply use your keyboard to make sure things work as expected.

Here is a breakdown of the different ARIA Roles of HTML elements and how keyboard navigation should work for each ( see "Keyboard Support" documentation for each example ):

> **NOTE:** Each ARIA Role below also provides HTML Examples, CSS & JavaScript code needed to support Accessibility Requirements

 ARIA Role | Example
---------|--------
 `accordion ` | [Accordion](https://www.w3.org/TR/wai-aria-practices-1.1/examples/accordion/accordion.html)
 `alertdialog` | [Alert Dialog](https://www.w3.org/TR/wai-aria-practices/examples/dialog-modal/alertdialog.html)
`article` | [Feed](https://www.w3.org/TR/wai-aria-practices/examples/feed/feed.html)
`button` | [Button](https://www.w3.org/TR/wai-aria-practices/examples/button/button.html)
`checkbox` | [Two State](https://www.w3.org/TR/wai-aria-practices/examples/checkbox/checkbox-1/checkbox-1.html)<br>[Mixed State](https://www.w3.org/TR/wai-aria-practices/examples/checkbox/checkbox-2/checkbox-2.html)
`combobox` | [Grid Popup](https://www.w3.org/TR/wai-aria-practices/examples/combobox/aria1.1pattern/grid-combo.html)<br>[Listbox Popup](https://www.w3.org/TR/wai-aria-practices/examples/combobox/aria1.1pattern/listbox-combo.html)
`dialog` | [Date Picker](https://www.w3.org/TR/wai-aria-practices/examples/dialog-modal/datepicker-dialog.html)<br>[Modal](https://www.w3.org/TR/wai-aria-practices/examples/dialog-modal/dialog.html)
`feed` | [Feed](https://www.w3.org/TR/wai-aria-practices/examples/feed/feed.html)
`grid` | [Data Grid](https://www.w3.org/TR/wai-aria-practices/examples/grid/dataGrids.html)<br>[Layout Grid](https://www.w3.org/TR/wai-aria-practices/examples/grid/LayoutGrids.html)
`gridcell` | [Layout Grid](https://www.w3.org/TR/wai-aria-practices/examples/grid/LayoutGrids.html)
`group` | [Image Carousel](https://www.w3.org/TR/wai-aria-practices/examples/carousel/carousel-1.html)<br>[Editor Menubar](https://www.w3.org/TR/wai-aria-practices/examples/menubar/menubar-2/menubar-2.html)<br>[Date Picker Spin Button](https://www.w3.org/TR/wai-aria-practices/examples/spinbutton/datepicker-spinbuttons.html)<br>[Navigation Treeview Using Computed Properties](https://www.w3.org/TR/wai-aria-practices/examples/treeview/treeview-2/treeview-2a.html)<br>[Navigation Treeview Using Declared Properties](https://www.w3.org/TR/wai-aria-practices/examples/treeview/treeview-2/treeview-2b.html)
`link` | [Link](https://www.w3.org/TR/wai-aria-practices/examples/link/link.html)
`listbox` | [ARIA 1.1 Combobox with Listbox Popup](https://www.w3.org/TR/wai-aria-practices/examples/combobox/aria1.1pattern/listbox-combo.html)<br>[Collapsible Dropdown Listbox](https://www.w3.org/TR/wai-aria-practices/examples/listbox/listbox-collapsible.html)<br>[Listboxes with Rearrangeable Options](https://www.w3.org/TR/wai-aria-practices/examples/listbox/listbox-rearrangeable.html)<br>[Scrollable Listbox](https://www.w3.org/TR/wai-aria-practices/examples/listbox/listbox-scrollable.html)
`menu` | [Actions Menu Button Using `aria-activedescendant`](https://www.w3.org/TR/wai-aria-practices/examples/menu-button/menu-button-actions-active-descendant.html)<br>[Actions Menu Button Using `element.focus()`](https://www.w3.org/TR/wai-aria-practices/examples/menu-button/menu-button-actions.html)<br>[Navigation Menu Button](https://www.w3.org/TR/wai-aria-practices/examples/menu-button/menu-button-links.html)<br>[Navigation Menubar](https://www.w3.org/TR/wai-aria-practices/examples/menubar/menubar-1/menubar-1.html)<br>[Editor Menubar](https://www.w3.org/TR/wai-aria-practices/examples/menubar/menubar-2/menubar-2.html)<br>[Toolbar](https://www.w3.org/TR/wai-aria-practices/examples/toolbar/toolbar.html)
`menubar` | [Navigation Menubar](https://www.w3.org/TR/wai-aria-practices/examples/menubar/menubar-1/menubar-1.html)<br>[Editor Menubar](https://www.w3.org/TR/wai-aria-practices/examples/menubar/menubar-2/menubar-2.html)
`menuitem` | [Actions Menu Button Using `element.focus()`](https://www.w3.org/TR/wai-aria-practices/examples/menu-button/menu-button-actions.html)<br>[Navigation Menu Button](https://www.w3.org/TR/wai-aria-practices/examples/menu-button/menu-button-links.html)<br>[Navigation Menubar](https://www.w3.org/TR/wai-aria-practices/examples/menubar/menubar-1/menubar-1.html)<br>[Editor Menubar](https://www.w3.org/TR/wai-aria-practices/examples/menubar/menubar-2/menubar-2.html)
`menuitemcheckbox` | [Editor Menubar](https://www.w3.org/TR/wai-aria-practices/examples/menubar/menubar-2/menubar-2.html)
`menuitemradio` | [Editor Menubar](https://www.w3.org/TR/wai-aria-practices/examples/menubar/menubar-2/menubar-2.html)<br>[Toolbar](https://www.w3.org/TR/wai-aria-practices/examples/toolbar/toolbar.html)
`navigation` | [Navigation Menu Button](https://www.w3.org/TR/wai-aria-practices/examples/menu-button/menu-button-links.html)<br>[Navigation Menubar](https://www.w3.org/TR/wai-aria-practices/examples/menubar/menubar-1/menubar-1.html)
`option` | [Combobox with Listbox Popup](https://www.w3.org/TR/wai-aria-practices/examples/combobox/aria1.1pattern/listbox-combo.html)
`radio` | [Radio Group Using Roving tabindex](https://www.w3.org/TR/wai-aria-practices/examples/radio/radio-1/radio-1.html)<br>[Radio Group Using `aria-activedescendant`](https://www.w3.org/TR/wai-aria-practices/examples/radio/radio-2/radio-2.html)<br>[Toolbar](https://www.w3.org/TR/wai-aria-practices/examples/toolbar/toolbar.html)
`radiogroup` | [Radio Group Using Roving tabindex](https://www.w3.org/TR/wai-aria-practices/examples/radio/radio-1/radio-1.html)<br>[Radio Group Using `aria-activedescendant`](https://www.w3.org/TR/wai-aria-practices/examples/radio/radio-2/radio-2.html)<br>[Toolbar](https://www.w3.org/TR/wai-aria-practices/examples/toolbar/toolbar.html)
`row` | [Combobox with Grid Popup](https://www.w3.org/TR/wai-aria-practices/examples/combobox/aria1.1pattern/grid-combo.html)<br>[Layout Grid](https://www.w3.org/TR/wai-aria-practices/examples/grid/LayoutGrids.html)<br>[Treegrid Email Inbox](https://www.w3.org/TR/wai-aria-practices/examples/treegrid/treegrid-1.html)
`separator` | [Editor Menubar](https://www.w3.org/TR/wai-aria-practices/examples/menubar/menubar-2/menubar-2.html)
`slider` | [Horizontal Multi-Thumb Slider](https://www.w3.org/TR/wai-aria-practices/examples/slider/multithumb-slider.html)<br>[Horizontal Slider](https://www.w3.org/TR/wai-aria-practices/examples/slider/slider-1.html)<br>[Slider with `aria-orientation` and `aria-valuetext`](https://www.w3.org/TR/wai-aria-practices/examples/slider/slider-2.html)
`spinbutton` | [Date Picker Spin Button](https://www.w3.org/TR/wai-aria-practices/examples/spinbutton/datepicker-spinbuttons.html)<br>[Toolbar](https://www.w3.org/TR/wai-aria-practices/examples/toolbar/toolbar.html)
`tab` | [Tabs with Automatic Activation](https://www.w3.org/TR/wai-aria-practices/examples/tabs/tabs-1/tabs.html)<br>[Tabs with Manual Activation](https://www.w3.org/TR/wai-aria-practices/examples/tabs/tabs-2/tabs.html)
`tablist` | [Tabs with Automatic Activation](https://www.w3.org/TR/wai-aria-practices/examples/tabs/tabs-1/tabs.html)<br>[Tabs with Manual Activation](https://www.w3.org/TR/wai-aria-practices/examples/tabs/tabs-2/tabs.html)
`tabpanel` | [Tabs with Automatic Activation](https://www.w3.org/TR/wai-aria-practices/examples/tabs/tabs-1/tabs.html)<br>[Tabs with Manual Activation](https://www.w3.org/TR/wai-aria-practices/examples/tabs/tabs-2/tabs.html)
`toolbar` | [Toolbar](https://www.w3.org/TR/wai-aria-practices/examples/toolbar/toolbar.html)
`tree` | [File Directory Treeview Using Computed Properties](https://www.w3.org/TR/wai-aria-practices/examples/treeview/treeview-1/treeview-1a.html)<br>[File Directory Treeview Using Declared Properties](https://www.w3.org/TR/wai-aria-practices/examples/treeview/treeview-1/treeview-1b.html)<br>[Navigation Treeview Using Computed Properties](https://www.w3.org/TR/wai-aria-practices/examples/treeview/treeview-2/treeview-2a.html)<br>[Navigation Treeview Using Declared Properties](https://www.w3.org/TR/wai-aria-practices/examples/treeview/treeview-2/treeview-2b.html)
`treegrid` | [Treegrid Email Inbox](https://www.w3.org/TR/wai-aria-practices/examples/treegrid/treegrid-1.html)
`treeitem` | [File Directory Treeview Using Computed Properties](https://www.w3.org/TR/wai-aria-practices/examples/treeview/treeview-1/treeview-1a.html)<br>[File Directory Treeview Using Declared Properties](https://www.w3.org/TR/wai-aria-practices/examples/treeview/treeview-1/treeview-1b.html)<br>[Navigation Treeview Using Computed Properties](https://www.w3.org/TR/wai-aria-practices/examples/treeview/treeview-2/treeview-2a.html)<br>[Navigation Treeview Using Declared Properties](https://www.w3.org/TR/wai-aria-practices/examples/treeview/treeview-2/treeview-2b.html)

Test #3: Screen Reader
---

Screen Readers rely heavily on Keyboard Navigation but require that the content also contain audible descriptions for those with visual impairments.

This accessibility test is often skipped entirely by developers as plugins like Lighthouse do not detect screen reader issues and are falsely perceived as difficult to test. There is a bit of a learning curve to get the hang of Screen Readers if you've never used one. Spending an initial 5-10 minutes getting used to the controls is usually all you need to learn the basics.

### macOS / iOS
> macOS / iOS comes with a native Screen Reader you can use called VoiceOver. Use the links below to learn more about this tool.

* [VoiceOver](http://www.apple.com/accessibility/voiceover/)
	* [Getting Started](https://support.apple.com/guide/voiceover-guide/welcome/web)
	* [Commands](https://www.apple.com/voiceover/info/guide/_1131.html)
* [WebAIM - Using VoiceOver Article](https://webaim.org/articles/voiceover/)
* [Google Chrome Developers - VoiceOver macOS Tutorial Video](https://www.youtube.com/watch?v=5R-6WvAihms&list=PLNYkxOF6rcICWx0C9LVWWVqvHlYJyqw7g&index=7)
* [Google Chrome Developers - VoiceOver iOS Tutorial Video](https://www.youtube.com/watch?v=bCHpdjvxBws&list=PLNYkxOF6rcICWx0C9LVWWVqvHlYJyqw7g&index=28)

### Windows
> Windows users can install a free screen reader called NVDA. Use the links below to learn more about this tool.

* [NVDA](https://www.nvaccess.org/about-nvda/)
	* [Getting Started](https://www.nvaccess.org/files/nvda/documentation/userGuide.html)
	* [Commands](https://webaim.org/resources/shortcuts/nvda)
* [WebAIM - Using NVDA Article](https://webaim.org/articles/nvda/)
* [Google Chrome Developers - NVDA Tutorial Video](https://www.youtube.com/watch?v=Jao3s_CwdRU&list=PLNYkxOF6rcICWx0C9LVWWVqvHlYJyqw7g&index=9)