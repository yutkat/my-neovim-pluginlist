[![RSS](https://img.shields.io/badge/RSS-Subscribe-FFA500?logo=rss&logoColor=white)](https://yutkat.github.io/new-neovim-plugin-with-category-rss/feed) ![Plugin Count](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/yutkat/my-neovim-pluginlist/main/.github/badges/plugin-count.json) [![Author Count](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/yutkat/my-neovim-pluginlist/main/.github/badges/author-count.json)](./AUTHORS.md) ![New Plugins](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/yutkat/my-neovim-pluginlist/main/.github/badges/plugin-count-monthly.json) ![Commit Activity](https://img.shields.io/github/commit-activity/m/yutkat/my-neovim-pluginlist)

# Table of Contents

<!-- toc -->

- [Plugin Manager](#plugin-manager)
- [Completion](#completion)
- [LSP](#lsp)
- [Treesitter](#treesitter)
- [Fuzzy Finder](#fuzzy-finder)
- [Filer](#filer)
- [View](#view)
  - [Syntax / Highlight](#syntax--highlight)
  - [Statusline](#statusline)
  - [Bufferline](#bufferline)
  - [Tabline](#tabline)
  - [winbar](#winbar)
  - [statuscolumn](#statuscolumn)
  - [Cursor](#cursor)
  - [Cursorline / Columnline](#cursorline--columnline)
  - [Window Separators](#window-separators)
  - [Screen position](#screen-position)
  - [Wrap line](#wrap-line)
  - [modeline](#modeline)
  - [Mode](#mode)
  - [Scrollbar](#scrollbar)
  - [Appearance](#appearance)
  - [Highlight current function](#highlight-current-function)
  - [listchars](#listchars)
  - [Background](#background)
- [Buffer](#buffer)
- [Window](#window)
- [Tab](#tab)
- [Terminal](#terminal)
- [Motion](#motion)
- [Jump](#jump)
- [Set Option](#set-option)
- [Editing support](#editing-support)
  - [Select Edit](#select-edit)
  - [Insert](#insert)
    - [Smart Tab](#smart-tab)
  - [Auto Insert](#auto-insert)
  - [matchparen](#matchparen)
  - [matchadd](#matchadd)
  - [Eval](#eval)
  - [Convert](#convert)
  - [Indent](#indent)
  - [Align](#align)
  - [TextObject, Operator](#textobject-operator)
  - [Parenthetical edit](#parenthetical-edit)
  - [Edit Prediction](#edit-prediction)
  - [Large file](#large-file)
  - [Misc](#misc)
- [Other Standard Feature Enhancement](#other-standard-feature-enhancement)
  - [Search, Replace, Select](#search-replace-select)
  - [Mapping](#mapping)
  - [Yank, Paste](#yank-paste)
  - [Split / Join](#split--join)
  - [Number](#number)
  - [Mark](#mark)
  - [Undo](#undo)
  - [Diff](#diff)
  - [Tags](#tags)
  - [Fold / Conceal](#fold--conceal)
  - [:changes](#changes)
  - [Calculation](#calculation)
  - [Command](#command)
  - [Command Line](#command-line)
  - [Spell check](#spell-check)
  - [Dictionary](#dictionary)
  - [digraph](#digraph)
  - [Abbreviation](#abbreviation)
  - [Quickfix / Location](#quickfix--location)
  - [Directory](#directory)
  - [filetype](#filetype)
  - [Macro](#macro)
  - [Environment Variable](#environment-variable)
  - [Errorformat](#errorformat)
  - [Message / Notification](#message--notification)
  - [Help](#help)
  - [Save&Backup](#savebackup)
  - [Startup](#startup)
  - [Session](#session)
  - [Shada](#shada)
  - [Mouse](#mouse)
  - [Argument List](#argument-list)
- [Coding](#coding)
  - [Readable Assistant](#readable-assistant)
  - [Function Arguments](#function-arguments)
  - [Comment Out](#comment-out)
    - [Context Header](#context-header)
  - [Linter / Formatter](#linter--formatter)
  - [Import](#import)
  - [Regex](#regex)
  - [Generate documentation](#generate-documentation)
  - [Code outline](#code-outline)
  - [Snippet/Template](#snippettemplate)
  - [Task Runner](#task-runner)
  - [Test](#test)
  - [Debug/REPL](#debugrepl)
  - [Git/GitHub](#gitgithub)
  - [Project](#project)
- [New features](#new-features)
  - [Note Taking](#note-taking)
  - [Diagram](#diagram)
  - [Translate](#translate)
  - [Popup Info](#popup-info)
  - [Uptime](#uptime)
  - [File Handling](#file-handling)
  - [Reload Configuration](#reload-configuration)
  - [Package Manager](#package-manager)
  - [VS Code features](#vs-code-features)
  - [Image](#image)
  - [Video](#video)
  - [Schedule](#schedule)
  - [Key stroke](#key-stroke)
  - [Concentration(Pomodoro/Zenn)](#concentrationpomodorozenn)
  - [Security](#security)
  - [Hex](#hex)
  - [Office Tools](#office-tools)
  - [EDITOR](#editor)
  - [Analytics](#analytics)
  - [RSS](#rss)
    - [Code::Stats](#codestats)
  - [Checker](#checker)
  - [Font / Emoji](#font--emoji)
  - [TTS (text-to-speech)](#tts-text-to-speech)
  - [Bioinformatics](#bioinformatics)
- [Util pack](#util-pack)
- [Integration with other apps](#integration-with-other-apps)
  - [Web Browser](#web-browser)
  - [Web Service](#web-service)
  - [CLI](#cli)
  - [AI](#ai)
  - [OS](#os)
  - [Hardware](#hardware)
- [Language specific](#language-specific)
  - [Lua](#lua)
  - [Javascript/Typescript](#javascripttypescript)
  - [Python](#python)
  - [Ruby](#ruby)
  - [C/C++](#cc)
  - [Java](#java)
  - [Go](#go)
  - [Rust](#rust)
  - [PHP](#php)
  - [Game Engine](#game-engine)
- [Configuration File](#configuration-file)
- [Database](#database)
- [Protocol](#protocol)
- [Documentation](#documentation)
- [Neovim Lua Library](#neovim-lua-library)
- [Neovim Lua Development](#neovim-lua-development)
- [Colorscheme](#colorscheme)
- [Neovim Distribution](#neovim-distribution)
- [GUI](#gui)
- [External Tools](#external-tools)
- [Service](#service)
- [Music](#music)
- [Animation](#animation)
- [Natural Language](#natural-language)
- [Toy](#toy)
  - [Game](#game)

<!-- tocstop -->

## [Plugin Manager](./plugin-manager.md)

## [Completion](./completion.md)

## [LSP](./lsp.md)

## [Treesitter](./treesitter.md)

## [Fuzzy Finder](./fuzzy-finder.md)

## [Filer](./filer.md)

## View

- [OXY2DEV/bars.nvim](https://github.com/OXY2DEV/bars.nvim) ![](https://img.shields.io/github/stars/OXY2DEV/bars.nvim) ![](https://img.shields.io/github/last-commit/OXY2DEV/bars.nvim) ![](https://img.shields.io/github/commit-activity/y/OXY2DEV/bars.nvim)

### [Syntax / Highlight](./syntax_highlight.md)

### [Statusline](./statusline.md)

### [Bufferline](./bufferline.md)

### [Tabline](./tabline.md)

### [winbar](./winbar.md)

### statuscolumn

- [luukvbaal/statuscol.nvim](https://github.com/luukvbaal/statuscol.nvim) ![](https://img.shields.io/github/stars/luukvbaal/statuscol.nvim) ![](https://img.shields.io/github/last-commit/luukvbaal/statuscol.nvim) ![](https://img.shields.io/github/commit-activity/y/luukvbaal/statuscol.nvim)
- [ElPiloto/significant.nvim](https://github.com/ElPiloto/significant.nvim) ![](https://img.shields.io/github/stars/ElPiloto/significant.nvim) ![](https://img.shields.io/github/last-commit/ElPiloto/significant.nvim) ![](https://img.shields.io/github/commit-activity/y/ElPiloto/significant.nvim)
- [tombell/hem.nvim](https://github.com/tombell/hem.nvim) ![](https://img.shields.io/github/stars/tombell/hem.nvim) ![](https://img.shields.io/github/last-commit/tombell/hem.nvim) ![](https://img.shields.io/github/commit-activity/y/tombell/hem.nvim)
- [wsdjeg/statuscolumn.nvim](https://github.com/wsdjeg/statuscolumn.nvim) ![](https://img.shields.io/github/stars/wsdjeg/statuscolumn.nvim) ![](https://img.shields.io/github/last-commit/wsdjeg/statuscolumn.nvim) ![](https://img.shields.io/github/commit-activity/y/wsdjeg/statuscolumn.nvim)
- [coreyb-git/statuscolumn.nvim](https://github.com/coreyb-git/statuscolumn.nvim) ![](https://img.shields.io/github/stars/coreyb-git/statuscolumn.nvim) ![](https://img.shields.io/github/last-commit/coreyb-git/statuscolumn.nvim) ![](https://img.shields.io/github/commit-activity/y/coreyb-git/statuscolumn.nvim)

### [Cursor](./cursor.md)

### [Cursorline / Columnline](./cursorline_columnline.md)

### Window Separators

- [nvim-zh/colorful-winsep.nvim](https://github.com/nvim-zh/colorful-winsep.nvim) ![](https://img.shields.io/github/stars/nvim-zh/colorful-winsep.nvim) ![](https://img.shields.io/github/last-commit/nvim-zh/colorful-winsep.nvim) ![](https://img.shields.io/github/commit-activity/y/nvim-zh/colorful-winsep.nvim)
- [A-Lamia/spotlight.nvim](https://github.com/A-Lamia/spotlight.nvim) ![](https://img.shields.io/github/stars/A-Lamia/spotlight.nvim) ![](https://img.shields.io/github/last-commit/A-Lamia/spotlight.nvim) ![](https://img.shields.io/github/commit-activity/y/A-Lamia/spotlight.nvim)
- [tox2ik/genja-splitpad.nvim](https://github.com/tox2ik/genja-splitpad.nvim) ![](https://img.shields.io/github/stars/tox2ik/genja-splitpad.nvim) ![](https://img.shields.io/github/last-commit/tox2ik/genja-splitpad.nvim) ![](https://img.shields.io/github/commit-activity/y/tox2ik/genja-splitpad.nvim)

### Screen position

- [vvvvv/yfix.nvim](https://github.com/vvvvv/yfix.nvim) ![](https://img.shields.io/github/stars/vvvvv/yfix.nvim) ![](https://img.shields.io/github/last-commit/vvvvv/yfix.nvim) ![](https://img.shields.io/github/commit-activity/y/vvvvv/yfix.nvim)
- [Aasim-A/scrollEOF.nvim](https://github.com/Aasim-A/scrollEOF.nvim) ![](https://img.shields.io/github/stars/Aasim-A/scrollEOF.nvim) ![](https://img.shields.io/github/last-commit/Aasim-A/scrollEOF.nvim) ![](https://img.shields.io/github/commit-activity/y/Aasim-A/scrollEOF.nvim)
- [MagnetizedFreckles/centerscroll.nvim](https://github.com/MagnetizedFreckles/centerscroll.nvim) ![](https://img.shields.io/github/stars/MagnetizedFreckles/centerscroll.nvim) ![](https://img.shields.io/github/last-commit/MagnetizedFreckles/centerscroll.nvim) ![](https://img.shields.io/github/commit-activity/y/MagnetizedFreckles/centerscroll.nvim)
- [LZDQ/nvim-autocenter](https://github.com/LZDQ/nvim-autocenter) ![](https://img.shields.io/github/stars/LZDQ/nvim-autocenter) ![](https://img.shields.io/github/last-commit/LZDQ/nvim-autocenter) ![](https://img.shields.io/github/commit-activity/y/LZDQ/nvim-autocenter)

### Wrap line

- [andrewferrier/wrapping.nvim](https://github.com/andrewferrier/wrapping.nvim) ![](https://img.shields.io/github/stars/andrewferrier/wrapping.nvim) ![](https://img.shields.io/github/last-commit/andrewferrier/wrapping.nvim) ![](https://img.shields.io/github/commit-activity/y/andrewferrier/wrapping.nvim)
- [benlubas/wrapping-paper.nvim](https://github.com/benlubas/wrapping-paper.nvim) ![](https://img.shields.io/github/stars/benlubas/wrapping-paper.nvim) ![](https://img.shields.io/github/last-commit/benlubas/wrapping-paper.nvim) ![](https://img.shields.io/github/commit-activity/y/benlubas/wrapping-paper.nvim)
- [rlychrisg/truncateline.nvim](https://github.com/rlychrisg/truncateline.nvim) ![](https://img.shields.io/github/stars/rlychrisg/truncateline.nvim) ![](https://img.shields.io/github/last-commit/rlychrisg/truncateline.nvim) ![](https://img.shields.io/github/commit-activity/y/rlychrisg/truncateline.nvim)

### modeline

- [RoBaertschi/modeline2.nvim](https://github.com/RoBaertschi/modeline2.nvim) ![](https://img.shields.io/github/stars/RoBaertschi/modeline2.nvim) ![](https://img.shields.io/github/last-commit/RoBaertschi/modeline2.nvim) ![](https://img.shields.io/github/commit-activity/y/RoBaertschi/modeline2.nvim)
- [CheesyChocolate/modeline.nvim](https://github.com/CheesyChocolate/modeline.nvim) ![](https://img.shields.io/github/stars/CheesyChocolate/modeline.nvim) ![](https://img.shields.io/github/last-commit/CheesyChocolate/modeline.nvim) ![](https://img.shields.io/github/commit-activity/y/CheesyChocolate/modeline.nvim)
- [Coding4Glory/tiny-modeline.nvim](https://github.com/Coding4Glory/tiny-modeline.nvim) ![](https://img.shields.io/github/stars/Coding4Glory/tiny-modeline.nvim) ![](https://img.shields.io/github/last-commit/Coding4Glory/tiny-modeline.nvim) ![](https://img.shields.io/github/commit-activity/y/Coding4Glory/tiny-modeline.nvim)

### [Mode](./mode.md)

### [Scrollbar](./scrollbar.md)

### [Appearance](./appearance.md)

### Highlight current function

- [folke/twilight.nvim](https://github.com/folke/twilight.nvim) ![](https://img.shields.io/github/stars/folke/twilight.nvim) ![](https://img.shields.io/github/last-commit/folke/twilight.nvim) ![](https://img.shields.io/github/commit-activity/y/folke/twilight.nvim)
- [koenverburg/peepsight.nvim](https://github.com/koenverburg/peepsight.nvim) ![](https://img.shields.io/github/stars/koenverburg/peepsight.nvim) ![](https://img.shields.io/github/last-commit/koenverburg/peepsight.nvim) ![](https://img.shields.io/github/commit-activity/y/koenverburg/peepsight.nvim)

### listchars

- [fraso-dev/nvim-listchars](https://github.com/fraso-dev/nvim-listchars) ![](https://img.shields.io/github/stars/fraso-dev/nvim-listchars) ![](https://img.shields.io/github/last-commit/fraso-dev/nvim-listchars) ![](https://img.shields.io/github/commit-activity/y/fraso-dev/nvim-listchars)
- [mcauley-penney/visual-whitespace.nvim](https://github.com/mcauley-penney/visual-whitespace.nvim) ![](https://img.shields.io/github/stars/mcauley-penney/visual-whitespace.nvim) ![](https://img.shields.io/github/last-commit/mcauley-penney/visual-whitespace.nvim) ![](https://img.shields.io/github/commit-activity/y/mcauley-penney/visual-whitespace.nvim)
- [rseichter/ellipsis.nvim](https://github.com/rseichter/ellipsis.nvim) ![](https://img.shields.io/github/stars/rseichter/ellipsis.nvim) ![](https://img.shields.io/github/last-commit/rseichter/ellipsis.nvim) ![](https://img.shields.io/github/commit-activity/y/rseichter/ellipsis.nvim)
- [Corey-Keller/ToggleListChars.nvim](https://github.com/Corey-Keller/ToggleListChars.nvim) ![](https://img.shields.io/github/stars/Corey-Keller/ToggleListChars.nvim) ![](https://img.shields.io/github/last-commit/Corey-Keller/ToggleListChars.nvim) ![](https://img.shields.io/github/commit-activity/y/Corey-Keller/ToggleListChars.nvim)

### [Background](./background.md)

## [Buffer](./buffer.md)

## [Window](./window.md)

## [Tab](./tab.md)

## [Terminal](./terminal.md)

## [Motion](./motion.md)

## [Jump](./jump.md)

## Set Option

- [Kibadda/starter.nvim](https://github.com/Kibadda/starter.nvim) ![](https://img.shields.io/github/stars/Kibadda/starter.nvim) ![](https://img.shields.io/github/last-commit/Kibadda/starter.nvim) ![](https://img.shields.io/github/commit-activity/y/Kibadda/starter.nvim)
- [walkingshamrock/optiongroup.nvim](https://github.com/walkingshamrock/optiongroup.nvim) ![](https://img.shields.io/github/stars/walkingshamrock/optiongroup.nvim) ![](https://img.shields.io/github/last-commit/walkingshamrock/optiongroup.nvim) ![](https://img.shields.io/github/commit-activity/y/walkingshamrock/optiongroup.nvim)
- [ras0q/optplus.nvim](https://github.com/ras0q/optplus.nvim) ![](https://img.shields.io/github/stars/ras0q/optplus.nvim) ![](https://img.shields.io/github/last-commit/ras0q/optplus.nvim) ![](https://img.shields.io/github/commit-activity/y/ras0q/optplus.nvim)
- [6ereke7/quicksettings.nvim](https://github.com/6ereke7/quicksettings.nvim) ![](https://img.shields.io/github/stars/6ereke7/quicksettings.nvim) ![](https://img.shields.io/github/last-commit/6ereke7/quicksettings.nvim) ![](https://img.shields.io/github/commit-activity/y/6ereke7/quicksettings.nvim)

## Editing support

### Select Edit

### Insert

- [njaczko/nvim-dummy-text](https://github.com/njaczko/nvim-dummy-text) ![](https://img.shields.io/github/stars/njaczko/nvim-dummy-text) ![](https://img.shields.io/github/last-commit/njaczko/nvim-dummy-text) ![](https://img.shields.io/github/commit-activity/y/njaczko/nvim-dummy-text)
- [bwintertkb/enclose_nav.nvim](https://github.com/bwintertkb/enclose_nav.nvim) ![](https://img.shields.io/github/stars/bwintertkb/enclose_nav.nvim) ![](https://img.shields.io/github/last-commit/bwintertkb/enclose_nav.nvim) ![](https://img.shields.io/github/commit-activity/y/bwintertkb/enclose_nav.nvim)
- [AntonVanAssche/date-time-inserter.nvim](https://github.com/AntonVanAssche/date-time-inserter.nvim) ![](https://img.shields.io/github/stars/AntonVanAssche/date-time-inserter.nvim) ![](https://img.shields.io/github/last-commit/AntonVanAssche/date-time-inserter.nvim) ![](https://img.shields.io/github/commit-activity/y/AntonVanAssche/date-time-inserter.nvim)
- [resonyze/erase_node.nvim](https://github.com/resonyze/erase_node.nvim) ![](https://img.shields.io/github/stars/resonyze/erase_node.nvim) ![](https://img.shields.io/github/last-commit/resonyze/erase_node.nvim) ![](https://img.shields.io/github/commit-activity/y/resonyze/erase_node.nvim)
- [adammccartney/nvim-rinse](https://github.com/adammccartney/nvim-rinse) ![](https://img.shields.io/github/stars/adammccartney/nvim-rinse) ![](https://img.shields.io/github/last-commit/adammccartney/nvim-rinse) ![](https://img.shields.io/github/commit-activity/y/adammccartney/nvim-rinse)
- [AgusDOLARD/backout.nvim](https://github.com/AgusDOLARD/backout.nvim) ![](https://img.shields.io/github/stars/AgusDOLARD/backout.nvim) ![](https://img.shields.io/github/last-commit/AgusDOLARD/backout.nvim) ![](https://img.shields.io/github/commit-activity/y/AgusDOLARD/backout.nvim)
- [Someone-s-out-there/stutter.nvim](https://github.com/Someone-s-out-there/stutter.nvim) ![](https://img.shields.io/github/stars/Someone-s-out-there/stutter.nvim) ![](https://img.shields.io/github/last-commit/Someone-s-out-there/stutter.nvim) ![](https://img.shields.io/github/commit-activity/y/Someone-s-out-there/stutter.nvim)
- [nobody-famous/lima.nvim](https://github.com/nobody-famous/lima.nvim) ![](https://img.shields.io/github/stars/nobody-famous/lima.nvim) ![](https://img.shields.io/github/last-commit/nobody-famous/lima.nvim) ![](https://img.shields.io/github/commit-activity/y/nobody-famous/lima.nvim)
- [enoatu/nvim-smartchr](https://github.com/enoatu/nvim-smartchr) ![](https://img.shields.io/github/stars/enoatu/nvim-smartchr) ![](https://img.shields.io/github/last-commit/enoatu/nvim-smartchr) ![](https://img.shields.io/github/commit-activity/y/enoatu/nvim-smartchr)
- [ins0mniaque/sacrilege.nvim](https://github.com/ins0mniaque/sacrilege.nvim) ![](https://img.shields.io/github/stars/ins0mniaque/sacrilege.nvim) ![](https://img.shields.io/github/last-commit/ins0mniaque/sacrilege.nvim) ![](https://img.shields.io/github/commit-activity/y/ins0mniaque/sacrilege.nvim)
- [csessh/stopinsert.nvim](https://github.com/csessh/stopinsert.nvim) ![](https://img.shields.io/github/stars/csessh/stopinsert.nvim) ![](https://img.shields.io/github/last-commit/csessh/stopinsert.nvim) ![](https://img.shields.io/github/commit-activity/y/csessh/stopinsert.nvim)
- [Akirisu-kirisu/nvim-insert-mode](https://github.com/Akirisu-kirisu/nvim-insert-mode) ![](https://img.shields.io/github/stars/Akirisu-kirisu/nvim-insert-mode) ![](https://img.shields.io/github/last-commit/Akirisu-kirisu/nvim-insert-mode) ![](https://img.shields.io/github/commit-activity/y/Akirisu-kirisu/nvim-insert-mode)
- [aidancz/lfsp.nvim](https://github.com/aidancz/lfsp.nvim) ![](https://img.shields.io/github/stars/aidancz/lfsp.nvim) ![](https://img.shields.io/github/last-commit/aidancz/lfsp.nvim) ![](https://img.shields.io/github/commit-activity/y/aidancz/lfsp.nvim)
- [tehdb/nvim-faker](https://github.com/tehdb/nvim-faker) ![](https://img.shields.io/github/stars/tehdb/nvim-faker) ![](https://img.shields.io/github/last-commit/tehdb/nvim-faker) ![](https://img.shields.io/github/commit-activity/y/tehdb/nvim-faker)
- [yuki-yano/smart-i.nvim](https://github.com/yuki-yano/smart-i.nvim) ![](https://img.shields.io/github/stars/yuki-yano/smart-i.nvim) ![](https://img.shields.io/github/last-commit/yuki-yano/smart-i.nvim) ![](https://img.shields.io/github/commit-activity/y/yuki-yano/smart-i.nvim)
- [cwmaguire/datebox.nvim](https://github.com/cwmaguire/datebox.nvim) ![](https://img.shields.io/github/stars/cwmaguire/datebox.nvim) ![](https://img.shields.io/github/last-commit/cwmaguire/datebox.nvim) ![](https://img.shields.io/github/commit-activity/y/cwmaguire/datebox.nvim)
- [sontungexpt/bim.nvim](https://github.com/sontungexpt/bim.nvim) ![](https://img.shields.io/github/stars/sontungexpt/bim.nvim) ![](https://img.shields.io/github/last-commit/sontungexpt/bim.nvim) ![](https://img.shields.io/github/commit-activity/y/sontungexpt/bim.nvim)
- [duqcyxwd/stringbreaker.nvim](https://github.com/duqcyxwd/stringbreaker.nvim) ![](https://img.shields.io/github/stars/duqcyxwd/stringbreaker.nvim) ![](https://img.shields.io/github/last-commit/duqcyxwd/stringbreaker.nvim) ![](https://img.shields.io/github/commit-activity/y/duqcyxwd/stringbreaker.nvim)

#### Smart Tab

- [boltlessengineer/smart-tab.nvim](https://github.com/boltlessengineer/smart-tab.nvim) ![](https://img.shields.io/github/stars/boltlessengineer/smart-tab.nvim) ![](https://img.shields.io/github/last-commit/boltlessengineer/smart-tab.nvim) ![](https://img.shields.io/github/commit-activity/y/boltlessengineer/smart-tab.nvim)
- [nvim-jo/smarttab.nvim](https://github.com/nvim-jo/smarttab.nvim) ![](https://img.shields.io/github/stars/nvim-jo/smarttab.nvim) ![](https://img.shields.io/github/last-commit/nvim-jo/smarttab.nvim) ![](https://img.shields.io/github/commit-activity/y/nvim-jo/smarttab.nvim)
- [lsvmello/elastictabstops.nvim](https://github.com/lsvmello/elastictabstops.nvim) ![](https://img.shields.io/github/stars/lsvmello/elastictabstops.nvim) ![](https://img.shields.io/github/last-commit/lsvmello/elastictabstops.nvim) ![](https://img.shields.io/github/commit-activity/y/lsvmello/elastictabstops.nvim)

### [Auto Insert](./auto-insert.md)

### matchparen

- [monkoose/matchparen.nvim](https://github.com/monkoose/matchparen.nvim) ![](https://img.shields.io/github/stars/monkoose/matchparen.nvim) ![](https://img.shields.io/github/last-commit/monkoose/matchparen.nvim) ![](https://img.shields.io/github/commit-activity/y/monkoose/matchparen.nvim)
- [rareitems/hl_match_area.nvim](https://github.com/rareitems/hl_match_area.nvim) ![](https://img.shields.io/github/stars/rareitems/hl_match_area.nvim) ![](https://img.shields.io/github/last-commit/rareitems/hl_match_area.nvim) ![](https://img.shields.io/github/commit-activity/y/rareitems/hl_match_area.nvim)
- [tar80/matchwith.nvim](https://github.com/tar80/matchwith.nvim) ![](https://img.shields.io/github/stars/tar80/matchwith.nvim) ![](https://img.shields.io/github/last-commit/tar80/matchwith.nvim) ![](https://img.shields.io/github/commit-activity/y/tar80/matchwith.nvim)
- [jugarpeupv/visual-match-paren.nvim](https://github.com/jugarpeupv/visual-match-paren.nvim) ![](https://img.shields.io/github/stars/jugarpeupv/visual-match-paren.nvim) ![](https://img.shields.io/github/last-commit/jugarpeupv/visual-match-paren.nvim) ![](https://img.shields.io/github/commit-activity/y/jugarpeupv/visual-match-paren.nvim)
- [litao91/nvim-matchup-rs](https://github.com/litao91/nvim-matchup-rs) ![](https://img.shields.io/github/stars/litao91/nvim-matchup-rs) ![](https://img.shields.io/github/last-commit/litao91/nvim-matchup-rs) ![](https://img.shields.io/github/commit-activity/y/litao91/nvim-matchup-rs)
- [pedrohgmacedo/matchup.nvim](https://github.com/pedrohgmacedo/matchup.nvim) ![](https://img.shields.io/github/stars/pedrohgmacedo/matchup.nvim) ![](https://img.shields.io/github/last-commit/pedrohgmacedo/matchup.nvim) ![](https://img.shields.io/github/commit-activity/y/pedrohgmacedo/matchup.nvim)

### matchadd

### Eval

- [fvictorio/eval-replace.nvim](https://github.com/fvictorio/eval-replace.nvim) ![](https://img.shields.io/github/stars/fvictorio/eval-replace.nvim) ![](https://img.shields.io/github/last-commit/fvictorio/eval-replace.nvim) ![](https://img.shields.io/github/commit-activity/y/fvictorio/eval-replace.nvim)
- [lost22git/run-visual.nvim](https://github.com/lost22git/run-visual.nvim) ![](https://img.shields.io/github/stars/lost22git/run-visual.nvim) ![](https://img.shields.io/github/last-commit/lost22git/run-visual.nvim) ![](https://img.shields.io/github/commit-activity/y/lost22git/run-visual.nvim)

### [Convert](./convert.md)

### [Indent](./indent.md)

### Align

- [Vonr/align.nvim](https://github.com/Vonr/align.nvim) ![](https://img.shields.io/github/stars/Vonr/align.nvim) ![](https://img.shields.io/github/last-commit/Vonr/align.nvim) ![](https://img.shields.io/github/commit-activity/y/Vonr/align.nvim)
- [RRethy/nvim-align](https://github.com/RRethy/nvim-align) ![](https://img.shields.io/github/stars/RRethy/nvim-align) ![](https://img.shields.io/github/last-commit/RRethy/nvim-align) ![](https://img.shields.io/github/commit-activity/y/RRethy/nvim-align)
- [echasnovski/mini.align](https://github.com/echasnovski/mini.align) ![](https://img.shields.io/github/stars/echasnovski/mini.align) ![](https://img.shields.io/github/last-commit/echasnovski/mini.align) ![](https://img.shields.io/github/commit-activity/y/echasnovski/mini.align)
- [vzze/aligner.nvim](https://github.com/vzze/aligner.nvim) ![](https://img.shields.io/github/stars/vzze/aligner.nvim) ![](https://img.shields.io/github/last-commit/vzze/aligner.nvim) ![](https://img.shields.io/github/commit-activity/y/vzze/aligner.nvim)
- [jakeru/columnize.nvim](https://github.com/jakeru/columnize.nvim) ![](https://img.shields.io/github/stars/jakeru/columnize.nvim) ![](https://img.shields.io/github/last-commit/jakeru/columnize.nvim) ![](https://img.shields.io/github/commit-activity/y/jakeru/columnize.nvim)
- [chuck-flowers/align-selection.nvim](https://github.com/chuck-flowers/align-selection.nvim) ![](https://img.shields.io/github/stars/chuck-flowers/align-selection.nvim) ![](https://img.shields.io/github/last-commit/chuck-flowers/align-selection.nvim) ![](https://img.shields.io/github/commit-activity/y/chuck-flowers/align-selection.nvim)
- [CoffeeCoder1/virtual-align.nvim](https://github.com/CoffeeCoder1/virtual-align.nvim) ![](https://img.shields.io/github/stars/CoffeeCoder1/virtual-align.nvim) ![](https://img.shields.io/github/last-commit/CoffeeCoder1/virtual-align.nvim) ![](https://img.shields.io/github/commit-activity/y/CoffeeCoder1/virtual-align.nvim)
- [AGomezCuervo/align.nvim](https://github.com/AGomezCuervo/align.nvim) ![](https://img.shields.io/github/stars/AGomezCuervo/align.nvim) ![](https://img.shields.io/github/last-commit/AGomezCuervo/align.nvim) ![](https://img.shields.io/github/commit-activity/y/AGomezCuervo/align.nvim)
- [NoSpawnn/align.nvim](https://github.com/NoSpawnn/align.nvim) ![](https://img.shields.io/github/stars/NoSpawnn/align.nvim) ![](https://img.shields.io/github/last-commit/NoSpawnn/align.nvim) ![](https://img.shields.io/github/commit-activity/y/NoSpawnn/align.nvim)
- [tunachip/lazy-align.nvim](https://github.com/tunachip/lazy-align.nvim) ![](https://img.shields.io/github/stars/tunachip/lazy-align.nvim) ![](https://img.shields.io/github/last-commit/tunachip/lazy-align.nvim) ![](https://img.shields.io/github/commit-activity/y/tunachip/lazy-align.nvim)

### [TextObject, Operator](./textobject_operator.md)

### Parenthetical edit

- [julienvincent/nvim-paredit](https://github.com/julienvincent/nvim-paredit) ![](https://img.shields.io/github/stars/julienvincent/nvim-paredit) ![](https://img.shields.io/github/last-commit/julienvincent/nvim-paredit) ![](https://img.shields.io/github/commit-activity/y/julienvincent/nvim-paredit)
  - [dnebauer/dn-markdown.nvim](https://github.com/dnebauer/dn-markdown.nvim) ![](https://img.shields.io/github/stars/dnebauer/dn-markdown.nvim) ![](https://img.shields.io/github/last-commit/dnebauer/dn-markdown.nvim) ![](https://img.shields.io/github/commit-activity/y/dnebauer/dn-markdown.nvim)

### Edit Prediction

- [boltlessengineer/zeta.nvim](https://github.com/boltlessengineer/zeta.nvim) ![](https://img.shields.io/github/stars/boltlessengineer/zeta.nvim) ![](https://img.shields.io/github/last-commit/boltlessengineer/zeta.nvim) ![](https://img.shields.io/github/commit-activity/y/boltlessengineer/zeta.nvim)
- [Southporter/zeta.nvim](https://github.com/Southporter/zeta.nvim) ![](https://img.shields.io/github/stars/Southporter/zeta.nvim) ![](https://img.shields.io/github/last-commit/Southporter/zeta.nvim) ![](https://img.shields.io/github/commit-activity/y/Southporter/zeta.nvim)
- [zenodea/nextedit.nvim](https://github.com/zenodea/nextedit.nvim) ![](https://img.shields.io/github/stars/zenodea/nextedit.nvim) ![](https://img.shields.io/github/last-commit/zenodea/nextedit.nvim) ![](https://img.shields.io/github/commit-activity/y/zenodea/nextedit.nvim)

### Large file

- [LunarVim/bigfile.nvim](https://github.com/LunarVim/bigfile.nvim) ![](https://img.shields.io/github/stars/LunarVim/bigfile.nvim) ![](https://img.shields.io/github/last-commit/LunarVim/bigfile.nvim) ![](https://img.shields.io/github/commit-activity/y/LunarVim/bigfile.nvim)
- [pteroctopus/faster.nvim](https://github.com/pteroctopus/faster.nvim) ![](https://img.shields.io/github/stars/pteroctopus/faster.nvim) ![](https://img.shields.io/github/last-commit/pteroctopus/faster.nvim) ![](https://img.shields.io/github/commit-activity/y/pteroctopus/faster.nvim)
- [mei28/BigSheetGardna.nvim](https://github.com/mei28/BigSheetGardna.nvim) ![](https://img.shields.io/github/stars/mei28/BigSheetGardna.nvim) ![](https://img.shields.io/github/last-commit/mei28/BigSheetGardna.nvim) ![](https://img.shields.io/github/commit-activity/y/mei28/BigSheetGardna.nvim)
- [ouuan/nvim-bigfile](https://github.com/ouuan/nvim-bigfile) ![](https://img.shields.io/github/stars/ouuan/nvim-bigfile) ![](https://img.shields.io/github/last-commit/ouuan/nvim-bigfile) ![](https://img.shields.io/github/commit-activity/y/ouuan/nvim-bigfile)
- [Jacky-Lzx/bigfile-tools.nvim](https://github.com/Jacky-Lzx/bigfile-tools.nvim) ![](https://img.shields.io/github/stars/Jacky-Lzx/bigfile-tools.nvim) ![](https://img.shields.io/github/last-commit/Jacky-Lzx/bigfile-tools.nvim) ![](https://img.shields.io/github/commit-activity/y/Jacky-Lzx/bigfile-tools.nvim)

### Misc

- [abecodes/tabout.nvim](https://github.com/abecodes/tabout.nvim) ![](https://img.shields.io/github/stars/abecodes/tabout.nvim) ![](https://img.shields.io/github/last-commit/abecodes/tabout.nvim) ![](https://img.shields.io/github/commit-activity/y/abecodes/tabout.nvim)
- [Allendang/nvim-expand-expr](https://github.com/AllenDang/nvim-expand-expr) ![](https://img.shields.io/github/stars/Allendang/nvim-expand-expr) ![](https://img.shields.io/github/last-commit/Allendang/nvim-expand-expr) ![](https://img.shields.io/github/commit-activity/y/Allendang/nvim-expand-expr)
- [saifulapm/chartoggle.nvim](https://github.com/saifulapm/chartoggle.nvim) ![](https://img.shields.io/github/stars/saifulapm/chartoggle.nvim) ![](https://img.shields.io/github/last-commit/saifulapm/chartoggle.nvim) ![](https://img.shields.io/github/commit-activity/y/saifulapm/chartoggle.nvim)
- [svban/Reverse.nvim](https://github.com/svban/Reverse.nvim) ![](https://img.shields.io/github/stars/svban/Reverse.nvim) ![](https://img.shields.io/github/last-commit/svban/Reverse.nvim) ![](https://img.shields.io/github/commit-activity/y/svban/Reverse.nvim)
- [Parsifa1/smartab.nvim](https://github.com/Parsifa1/smartab.nvim) ![](https://img.shields.io/github/stars/Parsifa1/smartab.nvim) ![](https://img.shields.io/github/last-commit/Parsifa1/smartab.nvim) ![](https://img.shields.io/github/commit-activity/y/Parsifa1/smartab.nvim)
- [0xZakk/blanks.nvim](https://github.com/0xZakk/blanks.nvim) ![](https://img.shields.io/github/stars/0xZakk/blanks.nvim) ![](https://img.shields.io/github/last-commit/0xZakk/blanks.nvim) ![](https://img.shields.io/github/commit-activity/y/0xZakk/blanks.nvim)

## Other Standard Feature Enhancement

### [Search, Replace, Select](./search_replace_grep_select.md)

### [Mapping](./mapping.md)

### [Yank, Paste](./yank_paste.md)

### [Split / Join](./split_join.md)

### Number

- [nkakouros-original/numbers.nvim](https://github.com/nkakouros-original/numbers.nvim) ![](https://img.shields.io/github/stars/nkakouros-original/numbers.nvim) ![](https://img.shields.io/github/last-commit/nkakouros-original/numbers.nvim) ![](https://img.shields.io/github/commit-activity/y/nkakouros-original/numbers.nvim)
- [sitiom/nvim-numbertoggle](https://github.com/sitiom/nvim-numbertoggle) ![](https://img.shields.io/github/stars/sitiom/nvim-numbertoggle) ![](https://img.shields.io/github/last-commit/sitiom/nvim-numbertoggle) ![](https://img.shields.io/github/commit-activity/y/sitiom/nvim-numbertoggle)
- [joshdirkx/toggle-relativenumber.nvim](https://github.com/joshdirkx/toggle-relativenumber.nvim) ![](https://img.shields.io/github/stars/joshdirkx/toggle-relativenumber.nvim) ![](https://img.shields.io/github/last-commit/joshdirkx/toggle-relativenumber.nvim) ![](https://img.shields.io/github/commit-activity/y/joshdirkx/toggle-relativenumber.nvim)
- [cpea2506/relative-toggle.nvim](https://github.com/cpea2506/relative-toggle.nvim) ![](https://img.shields.io/github/stars/cpea2506/relative-toggle.nvim) ![](https://img.shields.io/github/last-commit/cpea2506/relative-toggle.nvim) ![](https://img.shields.io/github/commit-activity/y/cpea2506/relative-toggle.nvim)
- [gvlatko/inline-relative-numbers.nvim](https://github.com/gvlatko/inline-relative-numbers.nvim) ![](https://img.shields.io/github/stars/gvlatko/inline-relative-numbers.nvim) ![](https://img.shields.io/github/last-commit/gvlatko/inline-relative-numbers.nvim) ![](https://img.shields.io/github/commit-activity/y/gvlatko/inline-relative-numbers.nvim)
- [togawalk/relative-toggle.nvim](https://github.com/togawalk/relative-toggle.nvim) ![](https://img.shields.io/github/stars/togawalk/relative-toggle.nvim) ![](https://img.shields.io/github/last-commit/togawalk/relative-toggle.nvim) ![](https://img.shields.io/github/commit-activity/y/togawalk/relative-toggle.nvim)
- [prichrd/flagmode.nvim](https://github.com/prichrd/flagmode.nvim) ![](https://img.shields.io/github/stars/prichrd/flagmode.nvim) ![](https://img.shields.io/github/last-commit/prichrd/flagmode.nvim) ![](https://img.shields.io/github/commit-activity/y/prichrd/flagmode.nvim)
- [redxtech/sharing.nvim](https://github.com/redxtech/sharing.nvim) ![](https://img.shields.io/github/stars/redxtech/sharing.nvim) ![](https://img.shields.io/github/last-commit/redxtech/sharing.nvim) ![](https://img.shields.io/github/commit-activity/y/redxtech/sharing.nvim)
- [Sayyidalijufri/termlinehide.nvim](https://github.com/Sayyidalijufri/termlinehide.nvim) ![](https://img.shields.io/github/stars/Sayyidalijufri/termlinehide.nvim) ![](https://img.shields.io/github/last-commit/Sayyidalijufri/termlinehide.nvim) ![](https://img.shields.io/github/commit-activity/y/Sayyidalijufri/termlinehide.nvim)
- [DarrellBrogdon/trnu.nvim](https://github.com/DarrellBrogdon/trnu.nvim) ![](https://img.shields.io/github/stars/DarrellBrogdon/trnu.nvim) ![](https://img.shields.io/github/last-commit/DarrellBrogdon/trnu.nvim) ![](https://img.shields.io/github/commit-activity/y/DarrellBrogdon/trnu.nvim)
- [fluxdiv/relative-rainbow.nvim](https://github.com/fluxdiv/relative-rainbow.nvim) ![](https://img.shields.io/github/stars/fluxdiv/relative-rainbow.nvim) ![](https://img.shields.io/github/last-commit/fluxdiv/relative-rainbow.nvim) ![](https://img.shields.io/github/commit-activity/y/fluxdiv/relative-rainbow.nvim)
- [Long104/hidecolumn.nvim](https://github.com/Long104/hidecolumn.nvim) ![](https://img.shields.io/github/stars/Long104/hidecolumn.nvim) ![](https://img.shields.io/github/last-commit/Long104/hidecolumn.nvim) ![](https://img.shields.io/github/commit-activity/y/Long104/hidecolumn.nvim)
- [walkingshamrock/rnum.nvim](https://github.com/walkingshamrock/rnum.nvim) ![](https://img.shields.io/github/stars/walkingshamrock/rnum.nvim) ![](https://img.shields.io/github/last-commit/walkingshamrock/rnum.nvim) ![](https://img.shields.io/github/commit-activity/y/walkingshamrock/rnum.nvim)
- [dk949/file_line.nvim](https://github.com/dk949/file_line.nvim) ![](https://img.shields.io/github/stars/dk949/file_line.nvim) ![](https://img.shields.io/github/last-commit/dk949/file_line.nvim) ![](https://img.shields.io/github/commit-activity/y/dk949/file_line.nvim)
- [shrynx/line-numbers.nvim](https://github.com/shrynx/line-numbers.nvim) ![](https://img.shields.io/github/stars/shrynx/line-numbers.nvim) ![](https://img.shields.io/github/last-commit/shrynx/line-numbers.nvim) ![](https://img.shields.io/github/commit-activity/y/shrynx/line-numbers.nvim)
- [teial/relvirt.nvim](https://github.com/teial/relvirt.nvim) ![](https://img.shields.io/github/stars/teial/relvirt.nvim) ![](https://img.shields.io/github/last-commit/teial/relvirt.nvim) ![](https://img.shields.io/github/commit-activity/y/teial/relvirt.nvim)
- [am2b/smartnumber.nvim](https://github.com/am2b/smartnumber.nvim) ![](https://img.shields.io/github/stars/am2b/smartnumber.nvim) ![](https://img.shields.io/github/last-commit/am2b/smartnumber.nvim) ![](https://img.shields.io/github/commit-activity/y/am2b/smartnumber.nvim)
- [segfaulted67/rln.nvim](https://github.com/segfaulted67/rln.nvim) ![](https://img.shields.io/github/stars/segfaulted67/rln.nvim) ![](https://img.shields.io/github/last-commit/segfaulted67/rln.nvim) ![](https://img.shields.io/github/commit-activity/y/segfaulted67/rln.nvim)
- [stikypiston/unobtrusive-relnums.nvim](https://github.com/stikypiston/unobtrusive-relnums.nvim) ![](https://img.shields.io/github/stars/stikypiston/unobtrusive-relnums.nvim) ![](https://img.shields.io/github/last-commit/stikypiston/unobtrusive-relnums.nvim) ![](https://img.shields.io/github/commit-activity/y/stikypiston/unobtrusive-relnums.nvim)
- [lum1nar/peep.nvim](https://github.com/lum1nar/peep.nvim) ![](https://img.shields.io/github/stars/lum1nar/peep.nvim) ![](https://img.shields.io/github/last-commit/lum1nar/peep.nvim) ![](https://img.shields.io/github/commit-activity/y/lum1nar/peep.nvim)
- [secobaka/peepingnum.nvim](https://github.com/secobaka/peepingnum.nvim) ![](https://img.shields.io/github/stars/secobaka/peepingnum.nvim) ![](https://img.shields.io/github/last-commit/secobaka/peepingnum.nvim) ![](https://img.shields.io/github/commit-activity/y/secobaka/peepingnum.nvim)
- [markosnarinian/ln.nvim](https://github.com/markosnarinian/ln.nvim) ![](https://img.shields.io/github/stars/markosnarinian/ln.nvim) ![](https://img.shields.io/github/last-commit/markosnarinian/ln.nvim) ![](https://img.shields.io/github/commit-activity/y/markosnarinian/ln.nvim)

### [Mark](./mark.md)

### Undo

- [debugloop/telescope-undo.nvim](https://github.com/debugloop/telescope-undo.nvim) ![](https://img.shields.io/github/stars/debugloop/telescope-undo.nvim) ![](https://img.shields.io/github/last-commit/debugloop/telescope-undo.nvim) ![](https://img.shields.io/github/commit-activity/y/debugloop/telescope-undo.nvim)
- [tzachar/highlight-undo.nvim](https://github.com/tzachar/highlight-undo.nvim) ![](https://img.shields.io/github/stars/tzachar/highlight-undo.nvim) ![](https://img.shields.io/github/last-commit/tzachar/highlight-undo.nvim) ![](https://img.shields.io/github/commit-activity/y/tzachar/highlight-undo.nvim)
- [aileot/emission.nvim](https://github.com/aileot/emission.nvim) ![](https://img.shields.io/github/stars/aileot/emission.nvim) ![](https://img.shields.io/github/last-commit/aileot/emission.nvim) ![](https://img.shields.io/github/commit-activity/y/aileot/emission.nvim)
- [SunnyTamang/select-undo.nvim](https://github.com/SunnyTamang/select-undo.nvim) ![](https://img.shields.io/github/stars/SunnyTamang/select-undo.nvim) ![](https://img.shields.io/github/last-commit/SunnyTamang/select-undo.nvim) ![](https://img.shields.io/github/commit-activity/y/SunnyTamang/select-undo.nvim)
- [mvllow/session-undo.nvim](https://github.com/mvllow/session-undo.nvim) ![](https://img.shields.io/github/stars/mvllow/session-undo.nvim) ![](https://img.shields.io/github/last-commit/mvllow/session-undo.nvim) ![](https://img.shields.io/github/commit-activity/y/mvllow/session-undo.nvim)
- [y3owk1n/undo-glow.nvim](https://github.com/y3owk1n/undo-glow.nvim) ![](https://img.shields.io/github/stars/y3owk1n/undo-glow.nvim) ![](https://img.shields.io/github/last-commit/y3owk1n/undo-glow.nvim) ![](https://img.shields.io/github/commit-activity/y/y3owk1n/undo-glow.nvim)
- [y3owk1n/time-machine.nvim](https://github.com/y3owk1n/time-machine.nvim) ![](https://img.shields.io/github/stars/y3owk1n/time-machine.nvim) ![](https://img.shields.io/github/last-commit/y3owk1n/time-machine.nvim) ![](https://img.shields.io/github/commit-activity/y/y3owk1n/time-machine.nvim)
- [walkingshamrock/undoplay.nvim](https://github.com/walkingshamrock/undoplay.nvim) ![](https://img.shields.io/github/stars/walkingshamrock/undoplay.nvim) ![](https://img.shields.io/github/last-commit/walkingshamrock/undoplay.nvim) ![](https://img.shields.io/github/commit-activity/y/walkingshamrock/undoplay.nvim)
- [jiaoshijie/undotree](https://github.com/jiaoshijie/undotree) ![](https://img.shields.io/github/stars/jiaoshijie/undotree) ![](https://img.shields.io/github/last-commit/jiaoshijie/undotree) ![](https://img.shields.io/github/commit-activity/y/jiaoshijie/undotree)
- [XXiaoA/atone.nvim](https://github.com/XXiaoA/atone.nvim) ![](https://img.shields.io/github/stars/XXiaoA/atone.nvim) ![](https://img.shields.io/github/last-commit/XXiaoA/atone.nvim) ![](https://img.shields.io/github/commit-activity/y/XXiaoA/atone.nvim)
- [DE-ZIX/undohistory.nvim](https://github.com/DE-ZIX/undohistory.nvim) ![](https://img.shields.io/github/stars/DE-ZIX/undohistory.nvim) ![](https://img.shields.io/github/last-commit/DE-ZIX/undohistory.nvim) ![](https://img.shields.io/github/commit-activity/y/DE-ZIX/undohistory.nvim)
- [dsummersl/diffundo.nvim](https://github.com/dsummersl/diffundo.nvim) ![](https://img.shields.io/github/stars/dsummersl/diffundo.nvim) ![](https://img.shields.io/github/last-commit/dsummersl/diffundo.nvim) ![](https://img.shields.io/github/commit-activity/y/dsummersl/diffundo.nvim)
- [stuckinsnow/chronicle.nvim](https://github.com/stuckinsnow/chronicle.nvim) ![](https://img.shields.io/github/stars/stuckinsnow/chronicle.nvim) ![](https://img.shields.io/github/last-commit/stuckinsnow/chronicle.nvim) ![](https://img.shields.io/github/commit-activity/y/stuckinsnow/chronicle.nvim)

### [Diff](./diff.md)

### Tags

- [weilbith/nvim-floating-tag-preview](https://github.com/weilbith/nvim-floating-tag-preview) ![](https://img.shields.io/github/stars/weilbith/nvim-floating-tag-preview) ![](https://img.shields.io/github/last-commit/weilbith/nvim-floating-tag-preview) ![](https://img.shields.io/github/commit-activity/y/weilbith/nvim-floating-tag-preview)
- [quangnguyen30192/cmp-nvim-tags](https://github.com/quangnguyen30192/cmp-nvim-tags) ![](https://img.shields.io/github/stars/quangnguyen30192/cmp-nvim-tags) ![](https://img.shields.io/github/last-commit/quangnguyen30192/cmp-nvim-tags) ![](https://img.shields.io/github/commit-activity/y/quangnguyen30192/cmp-nvim-tags)
- [linrongbin16/gentags.nvim](https://github.com/linrongbin16/gentags.nvim) ![](https://img.shields.io/github/stars/linrongbin16/gentags.nvim) ![](https://img.shields.io/github/last-commit/linrongbin16/gentags.nvim) ![](https://img.shields.io/github/commit-activity/y/linrongbin16/gentags.nvim)
- [francescoApophis/tags.nvim](https://github.com/francescoApophis/tags.nvim) ![](https://img.shields.io/github/stars/francescoApophis/tags.nvim) ![](https://img.shields.io/github/last-commit/francescoApophis/tags.nvim) ![](https://img.shields.io/github/commit-activity/y/francescoApophis/tags.nvim)

### [Fold / Conceal](./fold.md)

### :changes

- [axlebedev/nvim-footprints](https://github.com/axlebedev/nvim-footprints) ![](https://img.shields.io/github/stars/axlebedev/nvim-footprints) ![](https://img.shields.io/github/last-commit/axlebedev/nvim-footprints) ![](https://img.shields.io/github/commit-activity/y/axlebedev/nvim-footprints)

### [Calculation](./calculation.md)

### [Command](./command.md)

### [Command Line](./commandline.md)

### [Spell check](./spellcheck.md)

### [Dictionary](./dictionary.md)

### digraph

- [jonathanforhan/nvim-glyph](https://github.com/jonathanforhan/nvim-glyph) ![](https://img.shields.io/github/stars/jonathanforhan/nvim-glyph) ![](https://img.shields.io/github/last-commit/jonathanforhan/nvim-glyph) ![](https://img.shields.io/github/commit-activity/y/jonathanforhan/nvim-glyph)
- [adorostkar/NGG.nvim](https://github.com/adorostkar/NGG.nvim) ![](https://img.shields.io/github/stars/adorostkar/NGG.nvim) ![](https://img.shields.io/github/last-commit/adorostkar/NGG.nvim) ![](https://img.shields.io/github/commit-activity/y/adorostkar/NGG.nvim)
- [srackham/digraph-picker.nvim](https://github.com/srackham/digraph-picker.nvim) ![](https://img.shields.io/github/stars/srackham/digraph-picker.nvim) ![](https://img.shields.io/github/last-commit/srackham/digraph-picker.nvim) ![](https://img.shields.io/github/commit-activity/y/srackham/digraph-picker.nvim)

### Abbreviation

- [0styx0/abbreinder.nvim](https://github.com/0styx0/abbreinder.nvim) ![](https://img.shields.io/github/stars/0styx0/abbreinder.nvim) ![](https://img.shields.io/github/last-commit/0styx0/abbreinder.nvim) ![](https://img.shields.io/github/commit-activity/y/0styx0/abbreinder.nvim)
- [shadyalfred/electric-quotes.nvim](https://github.com/shadyalfred/electric-quotes.nvim) ![](https://img.shields.io/github/stars/shadyalfred/electric-quotes.nvim) ![](https://img.shields.io/github/last-commit/shadyalfred/electric-quotes.nvim) ![](https://img.shields.io/github/commit-activity/y/shadyalfred/electric-quotes.nvim)
- [ck-zhang/mistake.nvim](https://github.com/ck-zhang/mistake.nvim) ![](https://img.shields.io/github/stars/ck-zhang/mistake.nvim) ![](https://img.shields.io/github/last-commit/ck-zhang/mistake.nvim) ![](https://img.shields.io/github/commit-activity/y/ck-zhang/mistake.nvim)
- [Russoul/abbrev-expand.nvim](https://github.com/Russoul/abbrev-expand.nvim) ![](https://img.shields.io/github/stars/Russoul/abbrev-expand.nvim) ![](https://img.shields.io/github/last-commit/Russoul/abbrev-expand.nvim) ![](https://img.shields.io/github/commit-activity/y/Russoul/abbrev-expand.nvim)
- [reyalka/shell-abbr.nvim](https://github.com/reyalka/shell-abbr.nvim) ![](https://img.shields.io/github/stars/reyalka/shell-abbr.nvim) ![](https://img.shields.io/github/last-commit/reyalka/shell-abbr.nvim) ![](https://img.shields.io/github/commit-activity/y/reyalka/shell-abbr.nvim)
- [dgtipon/abbrev-gen.nvim](https://github.com/dgtipon/abbrev-gen.nvim) ![](https://img.shields.io/github/stars/dgtipon/abbrev-gen.nvim) ![](https://img.shields.io/github/last-commit/dgtipon/abbrev-gen.nvim) ![](https://img.shields.io/github/commit-activity/y/dgtipon/abbrev-gen.nvim)

### [Quickfix / Location](./quickfix_location.md)

### [Directory](./directory.md)

### [filetype](./filetype.md)

### [Macro](./macro.md)

### Environment Variable

- [yohendry/envs.nvim](https://github.com/yohendry/envs.nvim) ![](https://img.shields.io/github/stars/yohendry/envs.nvim) ![](https://img.shields.io/github/last-commit/yohendry/envs.nvim) ![](https://img.shields.io/github/commit-activity/y/yohendry/envs.nvim)
- [Alexandersfg4/environment.nvim](https://github.com/Alexandersfg4/environment.nvim) ![](https://img.shields.io/github/stars/Alexandersfg4/environment.nvim) ![](https://img.shields.io/github/last-commit/Alexandersfg4/environment.nvim) ![](https://img.shields.io/github/commit-activity/y/Alexandersfg4/environment.nvim)
- [Leonardo-Luz/hidenv.nvim](https://github.com/Leonardo-Luz/hidenv.nvim) ![](https://img.shields.io/github/stars/Leonardo-Luz/hidenv.nvim) ![](https://img.shields.io/github/last-commit/Leonardo-Luz/hidenv.nvim) ![](https://img.shields.io/github/commit-activity/y/Leonardo-Luz/hidenv.nvim)
- [sociale11/envim.nvim](https://github.com/sociale11/envim.nvim) ![](https://img.shields.io/github/stars/sociale11/envim.nvim) ![](https://img.shields.io/github/last-commit/sociale11/envim.nvim) ![](https://img.shields.io/github/commit-activity/y/sociale11/envim.nvim)
- [ph1losof/ecolog2.nvim](https://github.com/ph1losof/ecolog2.nvim) ![](https://img.shields.io/github/stars/ph1losof/ecolog2.nvim) ![](https://img.shields.io/github/last-commit/ph1losof/ecolog2.nvim) ![](https://img.shields.io/github/commit-activity/y/ph1losof/ecolog2.nvim)
- [Gyandeep09/env-drift.nvim](https://github.com/Gyandeep09/env-drift.nvim) ![](https://img.shields.io/github/stars/Gyandeep09/env-drift.nvim) ![](https://img.shields.io/github/last-commit/Gyandeep09/env-drift.nvim) ![](https://img.shields.io/github/commit-activity/y/Gyandeep09/env-drift.nvim)

### Errorformat

### [Message / Notification](./message_notification.md)

### [Help](./help.md)

### [Save&Backup](./save_backup.md)

### [Startup](./startup.md)

### [Session](./session.md)

### Shada

- [mart-mihkel/pshada.nvim](https://github.com/mart-mihkel/pshada.nvim) ![](https://img.shields.io/github/stars/mart-mihkel/pshada.nvim) ![](https://img.shields.io/github/last-commit/mart-mihkel/pshada.nvim) ![](https://img.shields.io/github/commit-activity/y/mart-mihkel/pshada.nvim)

### Mouse

- [notomo/gesture.nvim](https://github.com/notomo/gesture.nvim) ![](https://img.shields.io/github/stars/notomo/gesture.nvim) ![](https://img.shields.io/github/last-commit/notomo/gesture.nvim) ![](https://img.shields.io/github/commit-activity/y/notomo/gesture.nvim)
- [ryardley/mouser.nvim](https://github.com/ryardley/mouser.nvim) ![](https://img.shields.io/github/stars/ryardley/mouser.nvim) ![](https://img.shields.io/github/last-commit/ryardley/mouser.nvim) ![](https://img.shields.io/github/commit-activity/y/ryardley/mouser.nvim)

### Argument List

- [muellan/nvim-telescope-arglist](https://github.com/muellan/nvim-telescope-arglist) ![](https://img.shields.io/github/stars/muellan/nvim-telescope-arglist) ![](https://img.shields.io/github/last-commit/muellan/nvim-telescope-arglist) ![](https://img.shields.io/github/commit-activity/y/muellan/nvim-telescope-arglist)

## Coding

### [Readable Assistant](./readable-assistant.md)

### Function Arguments

- [SleepySwords/change-function.nvim](https://github.com/SleepySwords/change-function.nvim) ![](https://img.shields.io/github/stars/SleepySwords/change-function.nvim) ![](https://img.shields.io/github/last-commit/SleepySwords/change-function.nvim) ![](https://img.shields.io/github/commit-activity/y/SleepySwords/change-function.nvim)

### [Comment Out](./comment.md)

#### Context Header

- [polarmutex/contextprint.nvim](https://github.com/polarmutex/contextprint.nvim) ![](https://img.shields.io/github/stars/polarmutex/contextprint.nvim) ![](https://img.shields.io/github/last-commit/polarmutex/contextprint.nvim) ![](https://img.shields.io/github/commit-activity/y/polarmutex/contextprint.nvim)
- [romgrk/nvim-treesitter-context](https://github.com/romgrk/nvim-treesitter-context) ![](https://img.shields.io/github/stars/romgrk/nvim-treesitter-context) ![](https://img.shields.io/github/last-commit/romgrk/nvim-treesitter-context) ![](https://img.shields.io/github/commit-activity/y/romgrk/nvim-treesitter-context)

### [Linter / Formatter](./linter_formatter.md)

### Import

- [piersolenski/telescope-import.nvim](https://github.com/piersolenski/telescope-import.nvim) ![](https://img.shields.io/github/stars/piersolenski/telescope-import.nvim) ![](https://img.shields.io/github/last-commit/piersolenski/telescope-import.nvim) ![](https://img.shields.io/github/commit-activity/y/piersolenski/telescope-import.nvim)
- [Noj1x/ate-import.nvim](https://github.com/Noj1x/ate-import.nvim) ![](https://img.shields.io/github/stars/Noj1x/ate-import.nvim) ![](https://img.shields.io/github/last-commit/Noj1x/ate-import.nvim) ![](https://img.shields.io/github/commit-activity/y/Noj1x/ate-import.nvim)

### Regex

- [Djancyp/regex.nvim](https://github.com/Djancyp/regex.nvim) ![](https://img.shields.io/github/stars/Djancyp/regex.nvim) ![](https://img.shields.io/github/last-commit/Djancyp/regex.nvim) ![](https://img.shields.io/github/commit-activity/y/Djancyp/regex.nvim)
- [bennypowers/nvim-regexplainer](https://github.com/bennypowers/nvim-regexplainer) ![](https://img.shields.io/github/stars/bennypowers/nvim-regexplainer) ![](https://img.shields.io/github/last-commit/bennypowers/nvim-regexplainer) ![](https://img.shields.io/github/commit-activity/y/bennypowers/nvim-regexplainer)
- [tomiis4/Hypersonic.nvim](https://github.com/tomiis4/Hypersonic.nvim) ![](https://img.shields.io/github/stars/tomiis4/Hypersonic.nvim) ![](https://img.shields.io/github/last-commit/tomiis4/Hypersonic.nvim) ![](https://img.shields.io/github/commit-activity/y/tomiis4/Hypersonic.nvim)
- [jake-stewart/regex-vars.nvim](https://github.com/jake-stewart/regex-vars.nvim) ![](https://img.shields.io/github/stars/jake-stewart/regex-vars.nvim) ![](https://img.shields.io/github/last-commit/jake-stewart/regex-vars.nvim) ![](https://img.shields.io/github/commit-activity/y/jake-stewart/regex-vars.nvim)
- [rclawlor/regex-railroad.nvim](https://github.com/rclawlor/regex-railroad.nvim) ![](https://img.shields.io/github/stars/rclawlor/regex-railroad.nvim) ![](https://img.shields.io/github/last-commit/rclawlor/regex-railroad.nvim) ![](https://img.shields.io/github/commit-activity/y/rclawlor/regex-railroad.nvim)
- [huayue5201/regex-explainer.nvim](https://github.com/huayue5201/regex-explainer.nvim) ![](https://img.shields.io/github/stars/huayue5201/regex-explainer.nvim) ![](https://img.shields.io/github/last-commit/huayue5201/regex-explainer.nvim) ![](https://img.shields.io/github/commit-activity/y/huayue5201/regex-explainer.nvim)

### Generate documentation

- [Zeioth/dooku.nvim](https://github.com/Zeioth/dooku.nvim) ![](https://img.shields.io/github/stars/Zeioth/dooku.nvim) ![](https://img.shields.io/github/last-commit/Zeioth/dooku.nvim) ![](https://img.shields.io/github/commit-activity/y/Zeioth/dooku.nvim)
- [jeangiraldoo/codedocs.nvim](https://github.com/jeangiraldoo/codedocs.nvim) ![](https://img.shields.io/github/stars/jeangiraldoo/codedocs.nvim) ![](https://img.shields.io/github/last-commit/jeangiraldoo/codedocs.nvim) ![](https://img.shields.io/github/commit-activity/y/jeangiraldoo/codedocs.nvim)

### [Code outline](./code-outline.md)

### [Snippet/Template](./snippet_template.md)

### [Task Runner](./task-runner.md)

### [Test](./test.md)

### [Debug/REPL](./debugger_repl.md)

### [Git/GitHub](./git-github.md)

### [Project](./project.md)

## New features

### [Note Taking](./note-taking.md)

### Diagram

- [jbyuki/venn.nvim](https://github.com/jbyuki/venn.nvim) ![](https://img.shields.io/github/stars/jbyuki/venn.nvim) ![](https://img.shields.io/github/last-commit/jbyuki/venn.nvim) ![](https://img.shields.io/github/commit-activity/y/jbyuki/venn.nvim)
- [McKean/diagon.nvim](https://github.com/McKean/diagon.nvim) ![](https://img.shields.io/github/stars/McKean/diagon.nvim) ![](https://img.shields.io/github/last-commit/McKean/diagon.nvim) ![](https://img.shields.io/github/commit-activity/y/McKean/diagon.nvim)
- [3rd/diagram.nvim](https://github.com/3rd/diagram.nvim) ![](https://img.shields.io/github/stars/3rd/diagram.nvim) ![](https://img.shields.io/github/last-commit/3rd/diagram.nvim) ![](https://img.shields.io/github/commit-activity/y/3rd/diagram.nvim)
- [IanMacwan/whiteboard.nvim](https://github.com/IanMacwan/whiteboard.nvim) ![](https://img.shields.io/github/stars/IanMacwan/whiteboard.nvim) ![](https://img.shields.io/github/last-commit/IanMacwan/whiteboard.nvim) ![](https://img.shields.io/github/commit-activity/y/IanMacwan/whiteboard.nvim)
- [T-H-0-M/diagram-notes.nvim](https://github.com/T-H-0-M/diagram-notes.nvim) ![](https://img.shields.io/github/stars/T-H-0-M/diagram-notes.nvim) ![](https://img.shields.io/github/last-commit/T-H-0-M/diagram-notes.nvim) ![](https://img.shields.io/github/commit-activity/y/T-H-0-M/diagram-notes.nvim)
- [cayap/invpad.nvim](https://github.com/cayap/invpad.nvim) ![](https://img.shields.io/github/stars/cayap/invpad.nvim) ![](https://img.shields.io/github/last-commit/cayap/invpad.nvim) ![](https://img.shields.io/github/commit-activity/y/cayap/invpad.nvim)

### [Translate](./translate.md)

### Popup Info

- [lewis6991/hover.nvim](https://github.com/lewis6991/hover.nvim) ![](https://img.shields.io/github/stars/lewis6991/hover.nvim) ![](https://img.shields.io/github/last-commit/lewis6991/hover.nvim) ![](https://img.shields.io/github/commit-activity/y/lewis6991/hover.nvim)
- [ellisonleao/weather.nvim](https://github.com/ellisonleao/weather.nvim) ![](https://img.shields.io/github/stars/ellisonleao/weather.nvim) ![](https://img.shields.io/github/last-commit/ellisonleao/weather.nvim) ![](https://img.shields.io/github/commit-activity/y/ellisonleao/weather.nvim)
- [dgyurov/termify.nvim](https://github.com/dgyurov/termify.nvim) ![](https://img.shields.io/github/stars/dgyurov/termify.nvim) ![](https://img.shields.io/github/last-commit/dgyurov/termify.nvim) ![](https://img.shields.io/github/commit-activity/y/dgyurov/termify.nvim)
- [StonyBoy/nvim-update-time](https://github.com/StonyBoy/nvim-update-time) ![](https://img.shields.io/github/stars/StonyBoy/nvim-update-time) ![](https://img.shields.io/github/last-commit/StonyBoy/nvim-update-time) ![](https://img.shields.io/github/commit-activity/y/StonyBoy/nvim-update-time)
- [Fildo7525/pretty_hover](https://github.com/Fildo7525/pretty_hover) ![](https://img.shields.io/github/stars/Fildo7525/pretty_hover) ![](https://img.shields.io/github/last-commit/Fildo7525/pretty_hover) ![](https://img.shields.io/github/commit-activity/y/Fildo7525/pretty_hover)
- [sxlar333/file-preview.nvim](https://github.com/sxlar333/file-preview.nvim) ![](https://img.shields.io/github/stars/sxlar333/file-preview.nvim) ![](https://img.shields.io/github/last-commit/sxlar333/file-preview.nvim) ![](https://img.shields.io/github/commit-activity/y/sxlar333/file-preview.nvim)
- [StefanBartl/hover.nvim](https://github.com/StefanBartl/hover.nvim) ![](https://img.shields.io/github/stars/StefanBartl/hover.nvim) ![](https://img.shields.io/github/last-commit/StefanBartl/hover.nvim) ![](https://img.shields.io/github/commit-activity/y/StefanBartl/hover.nvim)

### Uptime

### File Handling

- [chrisgrieser/nvim-ghengis](https://github.com/chrisgrieser/nvim-ghengis) ![](https://img.shields.io/github/stars/chrisgrieser/nvim-ghengis) ![](https://img.shields.io/github/last-commit/chrisgrieser/nvim-ghengis) ![](https://img.shields.io/github/commit-activity/y/chrisgrieser/nvim-ghengis)
- [StefanBartl/fileops.nvim](https://github.com/StefanBartl/fileops.nvim) ![](https://img.shields.io/github/stars/StefanBartl/fileops.nvim) ![](https://img.shields.io/github/last-commit/StefanBartl/fileops.nvim) ![](https://img.shields.io/github/commit-activity/y/StefanBartl/fileops.nvim)

### Reload Configuration

- [milkias17/reloader.nvim](https://github.com/milkias17/reloader.nvim) ![](https://img.shields.io/github/stars/milkias17/reloader.nvim) ![](https://img.shields.io/github/last-commit/milkias17/reloader.nvim) ![](https://img.shields.io/github/commit-activity/y/milkias17/reloader.nvim)
- [mskelton/live-reload.nvim](https://github.com/mskelton/live-reload.nvim) ![](https://img.shields.io/github/stars/mskelton/live-reload.nvim) ![](https://img.shields.io/github/last-commit/mskelton/live-reload.nvim) ![](https://img.shields.io/github/commit-activity/y/mskelton/live-reload.nvim)
- [Little-Captain/reloader.nvim](https://github.com/Little-Captain/reloader.nvim) ![](https://img.shields.io/github/stars/Little-Captain/reloader.nvim) ![](https://img.shields.io/github/last-commit/Little-Captain/reloader.nvim) ![](https://img.shields.io/github/commit-activity/y/Little-Captain/reloader.nvim)
- [Zeioth/hot-reload.nvim](https://github.com/Zeioth/hot-reload.nvim) ![](https://img.shields.io/github/stars/Zeioth/hot-reload.nvim) ![](https://img.shields.io/github/last-commit/Zeioth/hot-reload.nvim) ![](https://img.shields.io/github/commit-activity/y/Zeioth/hot-reload.nvim)

### [Package Manager](./package-manager.md)

### [VS Code features](./vscode-features.md)

### [Image](./image.md)

### [Video](./video.md)

### Schedule

- [Cassin01/sche.nvim](https://github.com/Cassin01/sche.nvim) ![](https://img.shields.io/github/stars/Cassin01/sche.nvim) ![](https://img.shields.io/github/last-commit/Cassin01/sche.nvim) ![](https://img.shields.io/github/commit-activity/y/Cassin01/sche.nvim)

### Key stroke

- [jerrywang1981/keystroke.nvim](https://github.com/jerrywang1981/keystroke.nvim) ![](https://img.shields.io/github/stars/jerrywang1981/keystroke.nvim) ![](https://img.shields.io/github/last-commit/jerrywang1981/keystroke.nvim) ![](https://img.shields.io/github/commit-activity/y/jerrywang1981/keystroke.nvim)

### [Concentration(Pomodoro/Zenn)](./concentration.md)

### [Security](./security.md)

### [Hex](./hex.md)

### [Office Tools](./office-tools.md)

### EDITOR

- [notomo/waitevent.nvim](https://github.com/notomo/waitevent.nvim) ![](https://img.shields.io/github/stars/notomo/waitevent.nvim) ![](https://img.shields.io/github/last-commit/notomo/waitevent.nvim) ![](https://img.shields.io/github/commit-activity/y/notomo/waitevent.nvim)

### [Analytics](./analytics.md)

### RSS

- [pawemix/decscribe.nvim](https://github.com/pawemix/decscribe.nvim) ![](https://img.shields.io/github/stars/pawemix/decscribe.nvim) ![](https://img.shields.io/github/last-commit/pawemix/decscribe.nvim) ![](https://img.shields.io/github/commit-activity/y/pawemix/decscribe.nvim)
- [neo451/feed.nvim](https://github.com/neo451/feed.nvim) ![](https://img.shields.io/github/stars/neo451/feed.nvim) ![](https://img.shields.io/github/last-commit/neo451/feed.nvim) ![](https://img.shields.io/github/commit-activity/y/neo451/feed.nvim)
- [4DRIAN0RTIZ/rssfeed.nvim](https://github.com/4DRIAN0RTIZ/rssfeed.nvim) ![](https://img.shields.io/github/stars/4DRIAN0RTIZ/rssfeed.nvim) ![](https://img.shields.io/github/last-commit/4DRIAN0RTIZ/rssfeed.nvim) ![](https://img.shields.io/github/commit-activity/y/4DRIAN0RTIZ/rssfeed.nvim)
- [r7sqtr/wyw.nvim](https://github.com/r7sqtr/wyw.nvim) ![](https://img.shields.io/github/stars/r7sqtr/wyw.nvim) ![](https://img.shields.io/github/last-commit/r7sqtr/wyw.nvim) ![](https://img.shields.io/github/commit-activity/y/r7sqtr/wyw.nvim)
- [jwayston/quicknews.nvim](https://github.com/jwayston/quicknews.nvim) ![](https://img.shields.io/github/stars/jwayston/quicknews.nvim) ![](https://img.shields.io/github/last-commit/jwayston/quicknews.nvim) ![](https://img.shields.io/github/commit-activity/y/jwayston/quicknews.nvim)

#### Code::Stats

- [maorun/code-stats.nvim](https://github.com/maorun/code-stats.nvim) ![](https://img.shields.io/github/stars/maorun/code-stats.nvim) ![](https://img.shields.io/github/last-commit/maorun/code-stats.nvim) ![](https://img.shields.io/github/commit-activity/y/maorun/code-stats.nvim)
- [liljaylj/codestats.nvim](https://github.com/liljaylj/codestats.nvim) ![](https://img.shields.io/github/stars/liljaylj/codestats.nvim) ![](https://img.shields.io/github/last-commit/liljaylj/codestats.nvim) ![](https://img.shields.io/github/commit-activity/y/liljaylj/codestats.nvim)
- [Freed-Wu/code-stats.nvim](https://github.com/Freed-Wu/code-stats.nvim) ![](https://img.shields.io/github/stars/Freed-Wu/code-stats.nvim) ![](https://img.shields.io/github/last-commit/Freed-Wu/code-stats.nvim) ![](https://img.shields.io/github/commit-activity/y/Freed-Wu/code-stats.nvim)

### [Checker](./checker.md)

### [Font / Emoji](./font_emoji.md)

### TTS (text-to-speech)

- [johannww/tts.nvim](https://github.com/johannww/tts.nvim) ![](https://img.shields.io/github/stars/johannww/tts.nvim) ![](https://img.shields.io/github/last-commit/johannww/tts.nvim) ![](https://img.shields.io/github/commit-activity/y/johannww/tts.nvim)
- [cskeeters/kokoro.nvim](https://github.com/cskeeters/kokoro.nvim) ![](https://img.shields.io/github/stars/cskeeters/kokoro.nvim) ![](https://img.shields.io/github/last-commit/cskeeters/kokoro.nvim) ![](https://img.shields.io/github/commit-activity/y/cskeeters/kokoro.nvim)
- [derekriemer/nvim-speaks](https://github.com/derekriemer/nvim-speaks) ![](https://img.shields.io/github/stars/derekriemer/nvim-speaks) ![](https://img.shields.io/github/last-commit/derekriemer/nvim-speaks) ![](https://img.shields.io/github/commit-activity/y/derekriemer/nvim-speaks)
- [themakunga/tennant.nvim](https://github.com/themakunga/tennant.nvim) ![](https://img.shields.io/github/stars/themakunga/tennant.nvim) ![](https://img.shields.io/github/last-commit/themakunga/tennant.nvim) ![](https://img.shields.io/github/commit-activity/y/themakunga/tennant.nvim)
- [aulme/readaloud.nvim](https://github.com/aulme/readaloud.nvim) ![](https://img.shields.io/github/stars/aulme/readaloud.nvim) ![](https://img.shields.io/github/last-commit/aulme/readaloud.nvim) ![](https://img.shields.io/github/commit-activity/y/aulme/readaloud.nvim)
- [rohitsrao/readalong.nvim](https://github.com/rohitsrao/readalong.nvim) ![](https://img.shields.io/github/stars/rohitsrao/readalong.nvim) ![](https://img.shields.io/github/last-commit/rohitsrao/readalong.nvim) ![](https://img.shields.io/github/commit-activity/y/rohitsrao/readalong.nvim)

### Bioinformatics

- [amandarinduck/plasmid.nvim](https://github.com/amandarinduck/plasmid.nvim) ![](https://img.shields.io/github/stars/amandarinduck/plasmid.nvim) ![](https://img.shields.io/github/last-commit/amandarinduck/plasmid.nvim) ![](https://img.shields.io/github/commit-activity/y/amandarinduck/plasmid.nvim)

## [Util pack](./util-pack.md)

## [Integration with other apps](./integration-apps.md)

### [Web Browser](./web-browser.md)

### [Web Service](./web-service.md)

### [CLI](./cli.md)

### [AI](./ai.md)

### [OS](./os.md)

### [Hardware](./hardware.md)

## [Language specific](./language-specific.md)

### [Lua](./lua.md)

### [Javascript/Typescript](./js_ts.md)

### [Python](./python.md)

### [Ruby](./ruby.md)

### [C/C++](./c_cpp.md)

### [Java](./java.md)

### [Go](./go.md)

### [Rust](./rust.md)

### [PHP](./php.md)

### [Game Engine](./game-engine.md)

## [Configuration File](./configration-file.md)

## [Database](./db.md)

## [Protocol](./protocol.md)

## [Documentation](./documentation.md)

## [Neovim Lua Library](./neovim-lua-library.md)

## [Neovim Lua Development](./neovim-lua-development.md)

## [Colorscheme](./colorscheme.md)

## [Neovim Distribution](./neovim-distribution.md)

## [GUI](./gui.md)

## [External Tools](./external-tools.md)

## [Service](./service.md)

## [Music](./music.md)

## [Animation](./animation.md)

## [Natural Language](/natural-languages.md)

## [Toy](./toy.md)

### [Game](./game.md)
