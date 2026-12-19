# Table of Contents

<!-- toc -->

- [Table](#table)
- [Key-Value Storage](#key-value-storage)
- [Class](#class)
- [Log](#log)
- [async](#async)
- [Thread](#thread)
- [Coroutine](#coroutine)
- [lazy-loading](#lazy-loading)
- [Reactive](#reactive)
- [String](#string)
- [List](#list)
- [Type](#type)
- [global](#global)
- [Save lua variable](#save-lua-variable)
- [File](#file)
  - [Path](#path)
- [Exec](#exec)
- [Config](#config)
- [Control another neovim](#control-another-neovim)
- [UI](#ui)
  - [Window](#window)
  - [HTML](#html)
  - [Notification](#notification)
  - [vim.ui.select/vim.ui.input](#vimuiselectvimuiinput)
  - [Popup](#popup)
  - [Animation](#animation)
  - [FuzzyFinder](#fuzzyfinder)
  - [Spinner](#spinner)
- [Error handling](#error-handling)
- [Assert](#assert)
- [Range](#range)
- [Time](#time)
- [UUID](#uuid)
- [Net](#net)
  - [HTTP](#http)
  - [Curl](#curl)
  - [Hurl](#hurl)
  - [REST](#rest)
  - [GRPC](#grpc)
  - [WebSocket](#websocket)
  - [Message broker](#message-broker)
- [Unix domain socket](#unix-domain-socket)
- [CLI](#cli)
- [SQLite](#sqlite)
- [JSON](#json)
- [YAML](#yaml)
- [TOML](#toml)
- [Require](#require)
- [Hook](#hook)
- [Mode](#mode)
- [Buffer](#buffer)
- [Keymap](#keymap)
- [Command](#command)
- [autocmd](#autocmd)
- [Color](#color)
- [Date](#date)
- [Unicode](#unicode)
- [random variable names](#random-variable-names)
- [Mathematics](#mathematics)
- [Treesitter](#treesitter)
- [Neovim Server](#neovim-server)
- [Integration with CLI](#integration-with-cli)
- [Tokenizer](#tokenizer)
- [Enhanced Standard Features](#enhanced-standard-features)
- [Completion](#completion)
- [Progress bar](#progress-bar)
- [Markdown](#markdown)
- [Language](#language)
  - [Japanese](#japanese)
- [Util wrapper](#util-wrapper)
- [Audio](#audio)

<!-- tocstop -->

## Table

- [darksinge/neodash.nvim](https://github.com/darksinge/neodash.nvim) ![](https://img.shields.io/github/stars/darksinge/neodash.nvim) ![](https://img.shields.io/github/last-commit/darksinge/neodash.nvim) ![](https://img.shields.io/github/commit-activity/y/darksinge/neodash.nvim)

## Key-Value Storage

- [willothy/durable.nvim](https://github.com/willothy/durable.nvim) ![](https://img.shields.io/github/stars/willothy/durable.nvim) ![](https://img.shields.io/github/last-commit/willothy/durable.nvim) ![](https://img.shields.io/github/commit-activity/y/willothy/durable.nvim)
- [areiass36/kvstore.nvim](https://github.com/areiass36/kvstore.nvim) ![](https://img.shields.io/github/stars/areiass36/kvstore.nvim) ![](https://img.shields.io/github/last-commit/areiass36/kvstore.nvim) ![](https://img.shields.io/github/commit-activity/y/areiass36/kvstore.nvim)

## Class

- [anuvyklack/middleclass](https://github.com/anuvyklack/middleclass) ![](https://img.shields.io/github/stars/anuvyklack/middleclass) ![](https://img.shields.io/github/last-commit/anuvyklack/middleclass) ![](https://img.shields.io/github/commit-activity/y/anuvyklack/middleclass)

## Log

- [tjdevries/vlog.nvim](https://github.com/tjdevries/vlog.nvim) ![](https://img.shields.io/github/stars/tjdevries/vlog.nvim) ![](https://img.shields.io/github/last-commit/tjdevries/vlog.nvim) ![](https://img.shields.io/github/commit-activity/y/tjdevries/vlog.nvim)
- [Tastyep/structlog.nvim](https://github.com/Tastyep/structlog.nvim) ![](https://img.shields.io/github/stars/Tastyep/structlog.nvim) ![](https://img.shields.io/github/last-commit/Tastyep/structlog.nvim) ![](https://img.shields.io/github/commit-activity/y/Tastyep/structlog.nvim)
- [rmagatti/logger.nvim](https://github.com/rmagatti/logger.nvim) ![](https://img.shields.io/github/stars/rmagatti/logger.nvim) ![](https://img.shields.io/github/last-commit/rmagatti/logger.nvim) ![](https://img.shields.io/github/commit-activity/y/rmagatti/logger.nvim)
- [novicedev7291/consolelog.nvim](https://github.com/novicedev7291/consolelog.nvim) ![](https://img.shields.io/github/stars/novicedev7291/consolelog.nvim) ![](https://img.shields.io/github/last-commit/novicedev7291/consolelog.nvim) ![](https://img.shields.io/github/commit-activity/y/novicedev7291/consolelog.nvim)
- [NTBBloodbath/logging.nvim](https://github.com/NTBBloodbath/logging.nvim) ![](https://img.shields.io/github/stars/NTBBloodbath/logging.nvim) ![](https://img.shields.io/github/last-commit/NTBBloodbath/logging.nvim) ![](https://img.shields.io/github/commit-activity/y/NTBBloodbath/logging.nvim)
- [ursuscamp/slf.nvim](https://github.com/ursuscamp/slf.nvim) ![](https://img.shields.io/github/stars/ursuscamp/slf.nvim) ![](https://img.shields.io/github/last-commit/ursuscamp/slf.nvim) ![](https://img.shields.io/github/commit-activity/y/ursuscamp/slf.nvim)
- [enrodpre/logging.nvim](https://github.com/enrodpre/logging.nvim) ![](https://img.shields.io/github/stars/enrodpre/logging.nvim) ![](https://img.shields.io/github/last-commit/enrodpre/logging.nvim) ![](https://img.shields.io/github/commit-activity/y/enrodpre/logging.nvim)
- [wsdjeg/logger.nvim](https://github.com/wsdjeg/logger.nvim) ![](https://img.shields.io/github/stars/wsdjeg/logger.nvim) ![](https://img.shields.io/github/last-commit/wsdjeg/logger.nvim) ![](https://img.shields.io/github/commit-activity/y/wsdjeg/logger.nvim)
- [jedi-knights/yoda-logging.nvim](https://github.com/jedi-knights/yoda-logging.nvim) ![](https://img.shields.io/github/stars/jedi-knights/yoda-logging.nvim) ![](https://img.shields.io/github/last-commit/jedi-knights/yoda-logging.nvim) ![](https://img.shields.io/github/commit-activity/y/jedi-knights/yoda-logging.nvim)
- [brancisco/timber.nvim](https://github.com/brancisco/timber.nvim) ![](https://img.shields.io/github/stars/brancisco/timber.nvim) ![](https://img.shields.io/github/last-commit/brancisco/timber.nvim) ![](https://img.shields.io/github/commit-activity/y/brancisco/timber.nvim)
- [kibi2/logger.nvim](https://github.com/kibi2/logger.nvim) ![](https://img.shields.io/github/stars/kibi2/logger.nvim) ![](https://img.shields.io/github/last-commit/kibi2/logger.nvim) ![](https://img.shields.io/github/commit-activity/y/kibi2/logger.nvim)

## async

- [nvim-lua/plenary.nvim(async)](https://github.com/nvim-lua/plenary.nvim) ![](https://img.shields.io/github/stars/nvim-lua/plenary.nvim) ![](https://img.shields.io/github/last-commit/nvim-lua/plenary.nvim) ![](https://img.shields.io/github/commit-activity/y/nvim-lua/plenary.nvim)
- [ms-jpq/lua-async-await](https://github.com/ms-jpq/lua-async-await) ![](https://img.shields.io/github/stars/ms-jpq/lua-async-await) ![](https://img.shields.io/github/last-commit/ms-jpq/lua-async-await) ![](https://img.shields.io/github/commit-activity/y/ms-jpq/lua-async-await)
- [iamcco/async-await.lua](https://github.com/iamcco/async-await.lua) ![](https://img.shields.io/github/stars/iamcco/async-await.lua) ![](https://img.shields.io/github/last-commit/iamcco/async-await.lua) ![](https://img.shields.io/github/commit-activity/y/iamcco/async-await.lua)
- [kevinhwang91/promise-async](https://github.com/kevinhwang91/promise-async) ![](https://img.shields.io/github/stars/kevinhwang91/promise-async) ![](https://img.shields.io/github/last-commit/kevinhwang91/promise-async) ![](https://img.shields.io/github/commit-activity/y/kevinhwang91/promise-async)
- [lewis6991/async.nvim](https://github.com/lewis6991/async.nvim) ![](https://img.shields.io/github/stars/lewis6991/async.nvim) ![](https://img.shields.io/github/last-commit/lewis6991/async.nvim) ![](https://img.shields.io/github/commit-activity/y/lewis6991/async.nvim)
- [enochchau/async-uv.nvim](https://github.com/enochchau/async-uv.nvim) ![](https://img.shields.io/github/stars/enochchau/async-uv.nvim) ![](https://img.shields.io/github/last-commit/enochchau/async-uv.nvim) ![](https://img.shields.io/github/commit-activity/y/enochchau/async-uv.nvim)
- [willothy/micro-async.nvim](https://github.com/willothy/micro-async.nvim) ![](https://img.shields.io/github/stars/willothy/micro-async.nvim) ![](https://img.shields.io/github/last-commit/willothy/micro-async.nvim) ![](https://img.shields.io/github/commit-activity/y/willothy/micro-async.nvim)
- [svermeulen/nvim-lusc](https://github.com/svermeulen/nvim-lusc) ![](https://img.shields.io/github/stars/svermeulen/nvim-lusc) ![](https://img.shields.io/github/last-commit/svermeulen/nvim-lusc) ![](https://img.shields.io/github/commit-activity/y/svermeulen/nvim-lusc)
- [nvim-neotest/nvim-nio](https://github.com/nvim-neotest/nvim-nio) ![](https://img.shields.io/github/stars/nvim-neotest/nvim-nio) ![](https://img.shields.io/github/last-commit/nvim-neotest/nvim-nio) ![](https://img.shields.io/github/commit-activity/y/nvim-neotest/nvim-nio)
- [izelnakri/async.nvim](https://github.com/izelnakri/async.nvim) ![](https://img.shields.io/github/stars/izelnakri/async.nvim) ![](https://img.shields.io/github/last-commit/izelnakri/async.nvim) ![](https://img.shields.io/github/commit-activity/y/izelnakri/async.nvim)
- [MisanthropicBit/task.nvim](https://github.com/MisanthropicBit/task.nvim) ![](https://img.shields.io/github/stars/MisanthropicBit/task.nvim) ![](https://img.shields.io/github/last-commit/MisanthropicBit/task.nvim) ![](https://img.shields.io/github/commit-activity/y/MisanthropicBit/task.nvim)
- [saffr3n/meanwhile.nvim](https://github.com/saffr3n/meanwhile.nvim) ![](https://img.shields.io/github/stars/saffr3n/meanwhile.nvim) ![](https://img.shields.io/github/last-commit/saffr3n/meanwhile.nvim) ![](https://img.shields.io/github/commit-activity/y/saffr3n/meanwhile.nvim)
- [elanmed/async-iterators.nvim](https://github.com/elanmed/async-iterators.nvim) ![](https://img.shields.io/github/stars/elanmed/async-iterators.nvim) ![](https://img.shields.io/github/last-commit/elanmed/async-iterators.nvim) ![](https://img.shields.io/github/commit-activity/y/elanmed/async-iterators.nvim)

## Thread

- [aaron-p1/threading.nvim](https://github.com/aaron-p1/threading.nvim) ![](https://img.shields.io/github/stars/aaron-p1/threading.nvim) ![](https://img.shields.io/github/last-commit/aaron-p1/threading.nvim) ![](https://img.shields.io/github/commit-activity/y/aaron-p1/threading.nvim)
- [gregorias/coop.nvim](https://github.com/gregorias/coop.nvim) ![](https://img.shields.io/github/stars/gregorias/coop.nvim) ![](https://img.shields.io/github/last-commit/gregorias/coop.nvim) ![](https://img.shields.io/github/commit-activity/y/gregorias/coop.nvim)

## Coroutine

- [idanarye/nvim-channelot](https://github.com/idanarye/nvim-channelot) ![](https://img.shields.io/github/stars/idanarye/nvim-channelot) ![](https://img.shields.io/github/last-commit/idanarye/nvim-channelot) ![](https://img.shields.io/github/commit-activity/y/idanarye/nvim-channelot)
- [kssuraaj28/chill.nvim](https://github.com/kssuraaj28/chill.nvim) ![](https://img.shields.io/github/stars/kssuraaj28/chill.nvim) ![](https://img.shields.io/github/last-commit/kssuraaj28/chill.nvim) ![](https://img.shields.io/github/commit-activity/y/kssuraaj28/chill.nvim)

## lazy-loading

- [lumen-oss/lz.n](https://github.com/lumen-oss/lz.n) ![](https://img.shields.io/github/stars/lumen-oss/lz.n) ![](https://img.shields.io/github/last-commit/lumen-oss/lz.n) ![](https://img.shields.io/github/commit-activity/y/lumen-oss/lz.n)
- [BirdeeHub/lze](https://github.com/BirdeeHub/lze) ![](https://img.shields.io/github/stars/BirdeeHub/lze) ![](https://img.shields.io/github/last-commit/BirdeeHub/lze) ![](https://img.shields.io/github/commit-activity/y/BirdeeHub/lze)

## Reactive

- [pvsfair/reactivex.nvim](https://github.com/pvsfair/reactivex.nvim) ![](https://img.shields.io/github/stars/pvsfair/reactivex.nvim) ![](https://img.shields.io/github/last-commit/pvsfair/reactivex.nvim) ![](https://img.shields.io/github/commit-activity/y/pvsfair/reactivex.nvim)

## String

- [jsMRSoL/txtin.nvim](https://github.com/jsMRSoL/txtin.nvim) ![](https://img.shields.io/github/stars/jsMRSoL/txtin.nvim) ![](https://img.shields.io/github/last-commit/jsMRSoL/txtin.nvim) ![](https://img.shields.io/github/commit-activity/y/jsMRSoL/txtin.nvim)

## List

## Type

- [elanmed/schema-validator.nvim](https://github.com/elanmed/schema-validator.nvim) ![](https://img.shields.io/github/stars/elanmed/schema-validator.nvim) ![](https://img.shields.io/github/last-commit/elanmed/schema-validator.nvim) ![](https://img.shields.io/github/commit-activity/y/elanmed/schema-validator.nvim)

## global

- [naughie/glocal-states.nvim](https://github.com/naughie/glocal-states.nvim) ![](https://img.shields.io/github/stars/naughie/glocal-states.nvim) ![](https://img.shields.io/github/last-commit/naughie/glocal-states.nvim) ![](https://img.shields.io/github/commit-activity/y/naughie/glocal-states.nvim)

## Save lua variable

- [lbzfran/lasts.nvim](https://github.com/lbzfran/lasts.nvim) ![](https://img.shields.io/github/stars/lbzfran/lasts.nvim) ![](https://img.shields.io/github/last-commit/lbzfran/lasts.nvim) ![](https://img.shields.io/github/commit-activity/y/lbzfran/lasts.nvim)

## File

- [nvim-lua/plenary.nvim(file)](https://github.com/nvim-lua/plenary.nvim) ![](https://img.shields.io/github/stars/nvim-lua/plenary.nvim) ![](https://img.shields.io/github/last-commit/nvim-lua/plenary.nvim) ![](https://img.shields.io/github/commit-activity/y/nvim-lua/plenary.nvim)
- [starbaser/physfs.nvim](https://github.com/starbaser/physfs.nvim) ![](https://img.shields.io/github/stars/starbaser/physfs.nvim) ![](https://img.shields.io/github/last-commit/starbaser/physfs.nvim) ![](https://img.shields.io/github/commit-activity/y/starbaser/physfs.nvim)
- [LibereCode/nuv.nvim](https://github.com/LibereCode/nuv.nvim) ![](https://img.shields.io/github/stars/LibereCode/nuv.nvim) ![](https://img.shields.io/github/last-commit/LibereCode/nuv.nvim) ![](https://img.shields.io/github/commit-activity/y/LibereCode/nuv.nvim)

### Path

- [pysan3/pathlib.nvim](https://github.com/pysan3/pathlib.nvim) ![](https://img.shields.io/github/stars/pysan3/pathlib.nvim) ![](https://img.shields.io/github/last-commit/pysan3/pathlib.nvim) ![](https://img.shields.io/github/commit-activity/y/pysan3/pathlib.nvim)
- [tfpickard/pathcheck.nvim](https://github.com/tfpickard/pathcheck.nvim) ![](https://img.shields.io/github/stars/tfpickard/pathcheck.nvim) ![](https://img.shields.io/github/last-commit/tfpickard/pathcheck.nvim) ![](https://img.shields.io/github/commit-activity/y/tfpickard/pathcheck.nvim)
- [mathematicalninja/pathjoin.nvim](https://github.com/mathematicalninja/pathjoin.nvim) ![](https://img.shields.io/github/stars/mathematicalninja/pathjoin.nvim) ![](https://img.shields.io/github/last-commit/mathematicalninja/pathjoin.nvim) ![](https://img.shields.io/github/commit-activity/y/mathematicalninja/pathjoin.nvim)
- [matu3ba/pathconv.nvim](https://github.com/matu3ba/pathconv.nvim) ![](https://img.shields.io/github/stars/matu3ba/pathconv.nvim) ![](https://img.shields.io/github/last-commit/matu3ba/pathconv.nvim) ![](https://img.shields.io/github/commit-activity/y/matu3ba/pathconv.nvim)

## Exec

- [cyn1x/outhouse.nvim](https://github.com/cyn1x/outhouse.nvim) ![](https://img.shields.io/github/stars/cyn1x/outhouse.nvim) ![](https://img.shields.io/github/last-commit/cyn1x/outhouse.nvim) ![](https://img.shields.io/github/commit-activity/y/cyn1x/outhouse.nvim)

## Config

- [liamrlawrence/cabinet.nvim](https://github.com/liamrlawrence/cabinet.nvim) ![](https://img.shields.io/github/stars/liamrlawrence/cabinet.nvim) ![](https://img.shields.io/github/last-commit/liamrlawrence/cabinet.nvim) ![](https://img.shields.io/github/commit-activity/y/liamrlawrence/cabinet.nvim)
- [SergioRibera/nvim-conf](https://github.com/SergioRibera/nvim-conf) ![](https://img.shields.io/github/stars/SergioRibera/nvim-conf) ![](https://img.shields.io/github/last-commit/SergioRibera/nvim-conf) ![](https://img.shields.io/github/commit-activity/y/SergioRibera/nvim-conf)

## Control another neovim

- [HiPhish/yo-dawg.nvim](https://github.com/HiPhish/yo-dawg.nvim) ![](https://img.shields.io/github/stars/HiPhish/yo-dawg.nvim) ![](https://img.shields.io/github/last-commit/HiPhish/yo-dawg.nvim) ![](https://img.shields.io/github/commit-activity/y/HiPhish/yo-dawg.nvim)

## UI

- [MunifTanjim/nui.nvim](https://github.com/MunifTanjim/nui.nvim) ![](https://img.shields.io/github/stars/MunifTanjim/nui.nvim) ![](https://img.shields.io/github/last-commit/MunifTanjim/nui.nvim) ![](https://img.shields.io/github/commit-activity/y/MunifTanjim/nui.nvim)
  - [grapp-dev/nui-components.nvim](https://github.com/grapp-dev/nui-components.nvim) ![](https://img.shields.io/github/stars/grapp-dev/nui-components.nvim) ![](https://img.shields.io/github/last-commit/grapp-dev/nui-components.nvim) ![](https://img.shields.io/github/commit-activity/y/grapp-dev/nui-components.nvim)
- [comfysage/yosu.nvim](https://github.com/comfysage/yosu.nvim) ![](https://img.shields.io/github/stars/comfysage/yosu.nvim) ![](https://img.shields.io/github/last-commit/comfysage/yosu.nvim) ![](https://img.shields.io/github/commit-activity/y/comfysage/yosu.nvim)
- [Rizwanelansyah/windui.nvim](https://github.com/Rizwanelansyah/windui.nvim) ![](https://img.shields.io/github/stars/Rizwanelansyah/windui.nvim) ![](https://img.shields.io/github/last-commit/Rizwanelansyah/windui.nvim) ![](https://img.shields.io/github/commit-activity/y/Rizwanelansyah/windui.nvim)
- [jrop/morph.nvim](https://github.com/jrop/morph.nvim) ![](https://img.shields.io/github/stars/jrop/morph.nvim) ![](https://img.shields.io/github/last-commit/jrop/morph.nvim) ![](https://img.shields.io/github/commit-activity/y/jrop/morph.nvim)
- [cagatayfidan/yoga.nvim](https://github.com/cagatayfidan/yoga.nvim) ![](https://img.shields.io/github/stars/cagatayfidan/yoga.nvim) ![](https://img.shields.io/github/last-commit/cagatayfidan/yoga.nvim) ![](https://img.shields.io/github/commit-activity/y/cagatayfidan/yoga.nvim)
- [mbrea-c/fibrous.nvim](https://github.com/mbrea-c/fibrous.nvim) ![](https://img.shields.io/github/stars/mbrea-c/fibrous.nvim) ![](https://img.shields.io/github/last-commit/mbrea-c/fibrous.nvim) ![](https://img.shields.io/github/commit-activity/y/mbrea-c/fibrous.nvim)
- [drusmanbashir/yana-ui.nvim](https://github.com/drusmanbashir/yana-ui.nvim) ![](https://img.shields.io/github/stars/drusmanbashir/yana-ui.nvim) ![](https://img.shields.io/github/last-commit/drusmanbashir/yana-ui.nvim) ![](https://img.shields.io/github/commit-activity/y/drusmanbashir/yana-ui.nvim)
- [muryp/muryp-ui.nvim](https://github.com/muryp/muryp-ui.nvim) ![](https://img.shields.io/github/stars/muryp/muryp-ui.nvim) ![](https://img.shields.io/github/last-commit/muryp/muryp-ui.nvim) ![](https://img.shields.io/github/commit-activity/y/muryp/muryp-ui.nvim)
- [CarsonSlovoka/form.nvim](https://github.com/CarsonSlovoka/form.nvim) ![](https://img.shields.io/github/stars/CarsonSlovoka/form.nvim) ![](https://img.shields.io/github/last-commit/CarsonSlovoka/form.nvim) ![](https://img.shields.io/github/commit-activity/y/CarsonSlovoka/form.nvim)
- [Propheci/nvim-ui](https://github.com/Propheci/nvim-ui) ![](https://img.shields.io/github/stars/Propheci/nvim-ui) ![](https://img.shields.io/github/last-commit/Propheci/nvim-ui) ![](https://img.shields.io/github/commit-activity/y/Propheci/nvim-ui)
- [Luiz-Filipe26/property-composer.nvim](https://github.com/Luiz-Filipe26/property-composer.nvim) ![](https://img.shields.io/github/stars/Luiz-Filipe26/property-composer.nvim) ![](https://img.shields.io/github/last-commit/Luiz-Filipe26/property-composer.nvim) ![](https://img.shields.io/github/commit-activity/y/Luiz-Filipe26/property-composer.nvim)

### Window

- [mikew/nvim-drawer](https://github.com/mikew/nvim-drawer) ![](https://img.shields.io/github/stars/mikew/nvim-drawer) ![](https://img.shields.io/github/last-commit/mikew/nvim-drawer) ![](https://img.shields.io/github/commit-activity/y/mikew/nvim-drawer)
- [leonardo-luz/floatwindow.nvim](https://github.com/leonardo-luz/floatwindow.nvim) ![](https://img.shields.io/github/stars/leonardo-luz/floatwindow.nvim) ![](https://img.shields.io/github/last-commit/leonardo-luz/floatwindow.nvim) ![](https://img.shields.io/github/commit-activity/y/leonardo-luz/floatwindow.nvim)
- [yesitsfebreeze/space.nvim](https://github.com/yesitsfebreeze/space.nvim) ![](https://img.shields.io/github/stars/yesitsfebreeze/space.nvim) ![](https://img.shields.io/github/last-commit/yesitsfebreeze/space.nvim) ![](https://img.shields.io/github/commit-activity/y/yesitsfebreeze/space.nvim)
- [drehren/fltwin.nvim](https://github.com/drehren/fltwin.nvim) ![](https://img.shields.io/github/stars/drehren/fltwin.nvim) ![](https://img.shields.io/github/last-commit/drehren/fltwin.nvim) ![](https://img.shields.io/github/commit-activity/y/drehren/fltwin.nvim)
- [aevre/win.nvim](https://github.com/aevre/win.nvim) ![](https://img.shields.io/github/stars/aevre/win.nvim) ![](https://img.shields.io/github/last-commit/aevre/win.nvim) ![](https://img.shields.io/github/commit-activity/y/aevre/win.nvim)
- [maxdlr/legolar.nvim](https://github.com/maxdlr/legolar.nvim) ![](https://img.shields.io/github/stars/maxdlr/legolar.nvim) ![](https://img.shields.io/github/last-commit/maxdlr/legolar.nvim) ![](https://img.shields.io/github/commit-activity/y/maxdlr/legolar.nvim)

### HTML

- [CWood-sdf/banana.nvim](https://github.com/CWood-sdf/banana.nvim) ![](https://img.shields.io/github/stars/CWood-sdf/banana.nvim) ![](https://img.shields.io/github/last-commit/CWood-sdf/banana.nvim) ![](https://img.shields.io/github/commit-activity/y/CWood-sdf/banana.nvim)

### Notification

- [rcarriga/nvim-notify](https://github.com/rcarriga/nvim-notify) ![](https://img.shields.io/github/stars/rcarriga/nvim-notify) ![](https://img.shields.io/github/last-commit/rcarriga/nvim-notify) ![](https://img.shields.io/github/commit-activity/y/rcarriga/nvim-notify)
- [folke/noice.nvim(notify)](https://github.com/folke/noice.nvim) ![](https://img.shields.io/github/stars/folke/noice.nvim) ![](https://img.shields.io/github/last-commit/folke/noice.nvim) ![](https://img.shields.io/github/commit-activity/y/folke/noice.nvim)
- [Ajnasz/notify-send.nvim](https://github.com/Ajnasz/notify-send.nvim) ![](https://img.shields.io/github/stars/Ajnasz/notify-send.nvim) ![](https://img.shields.io/github/last-commit/Ajnasz/notify-send.nvim) ![](https://img.shields.io/github/commit-activity/y/Ajnasz/notify-send.nvim)
- [dssste/stack-box.nvim](https://github.com/dssste/stack-box.nvim) ![](https://img.shields.io/github/stars/dssste/stack-box.nvim) ![](https://img.shields.io/github/last-commit/dssste/stack-box.nvim) ![](https://img.shields.io/github/commit-activity/y/dssste/stack-box.nvim)
- [samsze0/notifier.nvim](https://github.com/samsze0/notifier.nvim) ![](https://img.shields.io/github/stars/samsze0/notifier.nvim) ![](https://img.shields.io/github/last-commit/samsze0/notifier.nvim) ![](https://img.shields.io/github/commit-activity/y/samsze0/notifier.nvim)
- [d1agnoze/noti.nvim](https://github.com/d1agnoze/noti.nvim) ![](https://img.shields.io/github/stars/d1agnoze/noti.nvim) ![](https://img.shields.io/github/last-commit/d1agnoze/noti.nvim) ![](https://img.shields.io/github/commit-activity/y/d1agnoze/noti.nvim)
- [wsdjeg/notify.nvim](https://github.com/wsdjeg/notify.nvim) ![](https://img.shields.io/github/stars/wsdjeg/notify.nvim) ![](https://img.shields.io/github/last-commit/wsdjeg/notify.nvim) ![](https://img.shields.io/github/commit-activity/y/wsdjeg/notify.nvim)
- [cskeeters/libnotify.nvim](https://github.com/cskeeters/libnotify.nvim) ![](https://img.shields.io/github/stars/cskeeters/libnotify.nvim) ![](https://img.shields.io/github/last-commit/cskeeters/libnotify.nvim) ![](https://img.shields.io/github/commit-activity/y/cskeeters/libnotify.nvim)

### vim.ui.select/vim.ui.input

- [doums/suit.nvim](https://github.com/doums/suit.nvim) ![](https://img.shields.io/github/stars/doums/suit.nvim) ![](https://img.shields.io/github/last-commit/doums/suit.nvim) ![](https://img.shields.io/github/commit-activity/y/doums/suit.nvim)
- [hood/popui.nvim](https://github.com/hood/popui.nvim) ![](https://img.shields.io/github/stars/hood/popui.nvim) ![](https://img.shields.io/github/last-commit/hood/popui.nvim) ![](https://img.shields.io/github/commit-activity/y/hood/popui.nvim)
- [mfussenegger/nvim-qwahl](https://github.com/mfussenegger/nvim-qwahl) ![](https://img.shields.io/github/stars/mfussenegger/nvim-qwahl) ![](https://img.shields.io/github/last-commit/mfussenegger/nvim-qwahl) ![](https://img.shields.io/github/commit-activity/y/mfussenegger/nvim-qwahl)
- [liangxianzhe/floating-input.nvim](https://github.com/liangxianzhe/floating-input.nvim) ![](https://img.shields.io/github/stars/liangxianzhe/floating-input.nvim) ![](https://img.shields.io/github/last-commit/liangxianzhe/floating-input.nvim) ![](https://img.shields.io/github/commit-activity/y/liangxianzhe/floating-input.nvim)
- [Axlefublr/selabel.nvim](https://github.com/Axlefublr/selabel.nvim) ![](https://img.shields.io/github/stars/Axlefublr/selabel.nvim) ![](https://img.shields.io/github/last-commit/Axlefublr/selabel.nvim) ![](https://img.shields.io/github/commit-activity/y/Axlefublr/selabel.nvim)
- [Axlefublr/dress.nvim](https://github.com/Axlefublr/dress.nvim) ![](https://img.shields.io/github/stars/Axlefublr/dress.nvim) ![](https://img.shields.io/github/last-commit/Axlefublr/dress.nvim) ![](https://img.shields.io/github/commit-activity/y/Axlefublr/dress.nvim)
- [DanWlker/toolbox.nvim](https://github.com/DanWlker/toolbox.nvim) ![](https://img.shields.io/github/stars/DanWlker/toolbox.nvim) ![](https://img.shields.io/github/last-commit/DanWlker/toolbox.nvim) ![](https://img.shields.io/github/commit-activity/y/DanWlker/toolbox.nvim)
- [chenasraf/input-form.nvim](https://github.com/chenasraf/input-form.nvim) ![](https://img.shields.io/github/stars/chenasraf/input-form.nvim) ![](https://img.shields.io/github/last-commit/chenasraf/input-form.nvim) ![](https://img.shields.io/github/commit-activity/y/chenasraf/input-form.nvim)
- [vi013t/input.nvim](https://github.com/vi013t/input.nvim) ![](https://img.shields.io/github/stars/vi013t/input.nvim) ![](https://img.shields.io/github/last-commit/vi013t/input.nvim) ![](https://img.shields.io/github/commit-activity/y/vi013t/input.nvim)
- [dont-be-evil-company/juu.nvim](https://github.com/dont-be-evil-company/juu.nvim) ![](https://img.shields.io/github/stars/dont-be-evil-company/juu.nvim) ![](https://img.shields.io/github/last-commit/dont-be-evil-company/juu.nvim) ![](https://img.shields.io/github/commit-activity/y/dont-be-evil-company/juu.nvim)
- [erikbloodshed/floating-input.nvim](https://github.com/erikbloodshed/floating-input.nvim) ![](https://img.shields.io/github/stars/erikbloodshed/floating-input.nvim) ![](https://img.shields.io/github/last-commit/erikbloodshed/floating-input.nvim) ![](https://img.shields.io/github/commit-activity/y/erikbloodshed/floating-input.nvim)
- [nikola-vukicevic/util-input-window.nvim](https://github.com/nikola-vukicevic/util-input-window.nvim) ![](https://img.shields.io/github/stars/nikola-vukicevic/util-input-window.nvim) ![](https://img.shields.io/github/last-commit/nikola-vukicevic/util-input-window.nvim) ![](https://img.shields.io/github/commit-activity/y/nikola-vukicevic/util-input-window.nvim)
- [r0nsha/multinput.nvim](https://github.com/r0nsha/multinput.nvim) ![](https://img.shields.io/github/stars/r0nsha/multinput.nvim) ![](https://img.shields.io/github/last-commit/r0nsha/multinput.nvim) ![](https://img.shields.io/github/commit-activity/y/r0nsha/multinput.nvim)
- [cpea2506/input.nvim](https://github.com/cpea2506/input.nvim) ![](https://img.shields.io/github/stars/cpea2506/input.nvim) ![](https://img.shields.io/github/last-commit/cpea2506/input.nvim) ![](https://img.shields.io/github/commit-activity/y/cpea2506/input.nvim)
- [ivomac/toothpick.nvim](https://github.com/ivomac/toothpick.nvim) ![](https://img.shields.io/github/stars/ivomac/toothpick.nvim) ![](https://img.shields.io/github/last-commit/ivomac/toothpick.nvim) ![](https://img.shields.io/github/commit-activity/y/ivomac/toothpick.nvim)
- [arkriny/nvim-simple-select](https://github.com/arkriny/nvim-simple-select) ![](https://img.shields.io/github/stars/arkriny/nvim-simple-select) ![](https://img.shields.io/github/last-commit/arkriny/nvim-simple-select) ![](https://img.shields.io/github/commit-activity/y/arkriny/nvim-simple-select)
- [cpea2506/select.nvim](https://github.com/cpea2506/select.nvim) ![](https://img.shields.io/github/stars/cpea2506/select.nvim) ![](https://img.shields.io/github/last-commit/cpea2506/select.nvim) ![](https://img.shields.io/github/commit-activity/y/cpea2506/select.nvim)
- [ompugao/ctrlp-select.nvim](https://github.com/ompugao/ctrlp-select.nvim) ![](https://img.shields.io/github/stars/ompugao/ctrlp-select.nvim) ![](https://img.shields.io/github/last-commit/ompugao/ctrlp-select.nvim) ![](https://img.shields.io/github/commit-activity/y/ompugao/ctrlp-select.nvim)
- [nvim-mini/mini.input](https://github.com/nvim-mini/mini.input) ![](https://img.shields.io/github/stars/nvim-mini/mini.input) ![](https://img.shields.io/github/last-commit/nvim-mini/mini.input) ![](https://img.shields.io/github/commit-activity/y/nvim-mini/mini.input)
- [drehren/fltui.nvim](https://github.com/drehren/fltui.nvim) ![](https://img.shields.io/github/stars/drehren/fltui.nvim) ![](https://img.shields.io/github/last-commit/drehren/fltui.nvim) ![](https://img.shields.io/github/commit-activity/y/drehren/fltui.nvim)
- [huayue5201/ui-menu.nvim](https://github.com/huayue5201/ui-menu.nvim) ![](https://img.shields.io/github/stars/huayue5201/ui-menu.nvim) ![](https://img.shields.io/github/last-commit/huayue5201/ui-menu.nvim) ![](https://img.shields.io/github/commit-activity/y/huayue5201/ui-menu.nvim)

### Popup

- [nvim-lua/popup.nvim](https://github.com/nvim-lua/popup.nvim) ![](https://img.shields.io/github/stars/nvim-lua/popup.nvim) ![](https://img.shields.io/github/last-commit/nvim-lua/popup.nvim) ![](https://img.shields.io/github/commit-activity/y/nvim-lua/popup.nvim)
- [RishabhRD/popfix](https://github.com/RishabhRD/popfix) ![](https://img.shields.io/github/stars/RishabhRD/popfix) ![](https://img.shields.io/github/last-commit/RishabhRD/popfix) ![](https://img.shields.io/github/commit-activity/y/RishabhRD/popfix)
- [divagueame/lacasitos.nvim](https://github.com/divagueame/lacasitos.nvim) ![](https://img.shields.io/github/stars/divagueame/lacasitos.nvim) ![](https://img.shields.io/github/last-commit/divagueame/lacasitos.nvim) ![](https://img.shields.io/github/commit-activity/y/divagueame/lacasitos.nvim)
- [errael/popup.nvim](https://github.com/errael/popup.nvim) ![](https://img.shields.io/github/stars/errael/popup.nvim) ![](https://img.shields.io/github/last-commit/errael/popup.nvim) ![](https://img.shields.io/github/commit-activity/y/errael/popup.nvim)

- [jgYro/foldfloat.nvim](https://github.com/jgYro/foldfloat.nvim) ![](https://img.shields.io/github/stars/jgYro/foldfloat.nvim) ![](https://img.shields.io/github/last-commit/jgYro/foldfloat.nvim) ![](https://img.shields.io/github/commit-activity/y/jgYro/foldfloat.nvim)
- [hosua/popup.nvim](https://github.com/hosua/popup.nvim) ![](https://img.shields.io/github/stars/hosua/popup.nvim) ![](https://img.shields.io/github/last-commit/hosua/popup.nvim) ![](https://img.shields.io/github/commit-activity/y/hosua/popup.nvim)

### Animation

- [anuvyklack/animation.nvim](https://github.com/anuvyklack/animation.nvim) ![](https://img.shields.io/github/stars/anuvyklack/animation.nvim) ![](https://img.shields.io/github/last-commit/anuvyklack/animation.nvim) ![](https://img.shields.io/github/commit-activity/y/anuvyklack/animation.nvim)
- [drehren/fltanim.nvim](https://github.com/drehren/fltanim.nvim) ![](https://img.shields.io/github/stars/drehren/fltanim.nvim) ![](https://img.shields.io/github/last-commit/drehren/fltanim.nvim) ![](https://img.shields.io/github/commit-activity/y/drehren/fltanim.nvim)

### FuzzyFinder

- [norcalli/ui.nvim](https://github.com/norcalli/ui.nvim) ![](https://img.shields.io/github/stars/norcalli/ui.nvim) ![](https://img.shields.io/github/last-commit/norcalli/ui.nvim) ![](https://img.shields.io/github/commit-activity/y/norcalli/ui.nvim)
- [disrupted/frizbee.nvim](https://github.com/disrupted/frizbee.nvim) ![](https://img.shields.io/github/stars/disrupted/frizbee.nvim) ![](https://img.shields.io/github/last-commit/disrupted/frizbee.nvim) ![](https://img.shields.io/github/commit-activity/y/disrupted/frizbee.nvim)
- [Orbit-Lua/comet.nvim](https://github.com/Orbit-Lua/comet.nvim) ![](https://img.shields.io/github/stars/Orbit-Lua/comet.nvim) ![](https://img.shields.io/github/last-commit/Orbit-Lua/comet.nvim) ![](https://img.shields.io/github/commit-activity/y/Orbit-Lua/comet.nvim)

### Spinner

- [xieyonn/spinner.nvim](https://github.com/xieyonn/spinner.nvim) ![](https://img.shields.io/github/stars/xieyonn/spinner.nvim) ![](https://img.shields.io/github/last-commit/xieyonn/spinner.nvim) ![](https://img.shields.io/github/commit-activity/y/xieyonn/spinner.nvim)

## Error handling

- [uga-rosa/lua-utils.nvim](https://github.com/uga-rosa/lua-utils.nvim) ![](https://img.shields.io/github/stars/uga-rosa/lua-utils.nvim) ![](https://img.shields.io/github/last-commit/uga-rosa/lua-utils.nvim) ![](https://img.shields.io/github/commit-activity/y/uga-rosa/lua-utils.nvim)

## Assert

- [notomo/assertlib.nvim](https://github.com/notomo/assertlib.nvim) ![](https://img.shields.io/github/stars/notomo/assertlib.nvim) ![](https://img.shields.io/github/last-commit/notomo/assertlib.nvim) ![](https://img.shields.io/github/commit-activity/y/notomo/assertlib.nvim)

## Range

- [jrop/u.nvim](https://github.com/jrop/u.nvim) ![](https://img.shields.io/github/stars/jrop/u.nvim) ![](https://img.shields.io/github/last-commit/jrop/u.nvim) ![](https://img.shields.io/github/commit-activity/y/jrop/u.nvim)

## Time

- [bartek/epochconverter.nvim](https://github.com/bartek/epochconverter.nvim) ![](https://img.shields.io/github/stars/bartek/epochconverter.nvim) ![](https://img.shields.io/github/last-commit/bartek/epochconverter.nvim) ![](https://img.shields.io/github/commit-activity/y/bartek/epochconverter.nvim)
- [cowboy8625/epoc.nvim](https://github.com/cowboy8625/epoc.nvim) ![](https://img.shields.io/github/stars/cowboy8625/epoc.nvim) ![](https://img.shields.io/github/last-commit/cowboy8625/epoc.nvim) ![](https://img.shields.io/github/commit-activity/y/cowboy8625/epoc.nvim)
- [kako-jun/chillout.nvim](https://github.com/kako-jun/chillout.nvim) ![](https://img.shields.io/github/stars/kako-jun/chillout.nvim) ![](https://img.shields.io/github/last-commit/kako-jun/chillout.nvim) ![](https://img.shields.io/github/commit-activity/y/kako-jun/chillout.nvim)

## UUID

- [timwmillard/uuid.nvim](https://github.com/timwmillard/uuid.nvim) ![](https://img.shields.io/github/stars/timwmillard/uuid.nvim) ![](https://img.shields.io/github/last-commit/timwmillard/uuid.nvim) ![](https://img.shields.io/github/commit-activity/y/timwmillard/uuid.nvim)
- [14096/nvim-guid-generator](https://github.com/14096/nvim-guid-generator) ![](https://img.shields.io/github/stars/14096/nvim-guid-generator) ![](https://img.shields.io/github/last-commit/14096/nvim-guid-generator) ![](https://img.shields.io/github/commit-activity/y/14096/nvim-guid-generator)
- [TrevorS/uuid-nvim](https://github.com/TrevorS/uuid-nvim) ![](https://img.shields.io/github/stars/TrevorS/uuid-nvim) ![](https://img.shields.io/github/last-commit/TrevorS/uuid-nvim) ![](https://img.shields.io/github/commit-activity/y/TrevorS/uuid-nvim)
- [danporterhonor/uuid-hex.nvim](https://github.com/danporterhonor/uuid-hex.nvim) ![](https://img.shields.io/github/stars/danporterhonor/uuid-hex.nvim) ![](https://img.shields.io/github/last-commit/danporterhonor/uuid-hex.nvim) ![](https://img.shields.io/github/commit-activity/y/danporterhonor/uuid-hex.nvim)
- [chrsolr/quicky-uuid.nvim](https://github.com/chrsolr/quicky-uuid.nvim) ![](https://img.shields.io/github/stars/chrsolr/quicky-uuid.nvim) ![](https://img.shields.io/github/last-commit/chrsolr/quicky-uuid.nvim) ![](https://img.shields.io/github/commit-activity/y/chrsolr/quicky-uuid.nvim)
- [mubisco/idx.nvim](https://github.com/mubisco/idx.nvim) ![](https://img.shields.io/github/stars/mubisco/idx.nvim) ![](https://img.shields.io/github/last-commit/mubisco/idx.nvim) ![](https://img.shields.io/github/commit-activity/y/mubisco/idx.nvim)

## Net

### HTTP

- [ianjkaplan/hermes.nvim](https://github.com/ianjkaplan/hermes.nvim) ![](https://img.shields.io/github/stars/ianjkaplan/hermes.nvim) ![](https://img.shields.io/github/last-commit/ianjkaplan/hermes.nvim) ![](https://img.shields.io/github/commit-activity/y/ianjkaplan/hermes.nvim)
- [heilgar/nvim-http-client](https://github.com/heilgar/nvim-http-client) ![](https://img.shields.io/github/stars/heilgar/nvim-http-client) ![](https://img.shields.io/github/last-commit/heilgar/nvim-http-client) ![](https://img.shields.io/github/commit-activity/y/heilgar/nvim-http-client)
- [sfenzke/http-client.nvim](https://github.com/sfenzke/http-client.nvim) ![](https://img.shields.io/github/stars/sfenzke/http-client.nvim) ![](https://img.shields.io/github/last-commit/sfenzke/http-client.nvim) ![](https://img.shields.io/github/commit-activity/y/sfenzke/http-client.nvim)

### Curl

- [minowak/nvim-curl](https://github.com/minowak/nvim-curl) ![](https://img.shields.io/github/stars/minowak/nvim-curl) ![](https://img.shields.io/github/last-commit/minowak/nvim-curl) ![](https://img.shields.io/github/commit-activity/y/minowak/nvim-curl)
- [bdargan/curl_insert.nvim](https://github.com/bdargan/curl_insert.nvim) ![](https://img.shields.io/github/stars/bdargan/curl_insert.nvim) ![](https://img.shields.io/github/last-commit/bdargan/curl_insert.nvim) ![](https://img.shields.io/github/commit-activity/y/bdargan/curl_insert.nvim)
- [olexsmir/curl.nvim](https://github.com/olexsmir/curl.nvim) ![](https://img.shields.io/github/stars/olexsmir/curl.nvim) ![](https://img.shields.io/github/last-commit/olexsmir/curl.nvim) ![](https://img.shields.io/github/commit-activity/y/olexsmir/curl.nvim)

### Hurl

- [samueljoli/hurl.nvim](https://github.com/samueljoli/hurl.nvim) ![](https://img.shields.io/github/stars/samueljoli/hurl.nvim) ![](https://img.shields.io/github/last-commit/samueljoli/hurl.nvim) ![](https://img.shields.io/github/commit-activity/y/samueljoli/hurl.nvim)
- [Zhuxy/hurl.nvim](https://github.com/Zhuxy/hurl.nvim) ![](https://img.shields.io/github/stars/Zhuxy/hurl.nvim) ![](https://img.shields.io/github/last-commit/Zhuxy/hurl.nvim) ![](https://img.shields.io/github/commit-activity/y/Zhuxy/hurl.nvim)
- [jellydn/hurl.nvim](https://github.com/jellydn/hurl.nvim) ![](https://img.shields.io/github/stars/jellydn/hurl.nvim) ![](https://img.shields.io/github/last-commit/jellydn/hurl.nvim) ![](https://img.shields.io/github/commit-activity/y/jellydn/hurl.nvim)

### REST

- [amirali/rest-ui.nvim](https://github.com/amirali/rest-ui.nvim) ![](https://img.shields.io/github/stars/amirali/rest-ui.nvim) ![](https://img.shields.io/github/last-commit/amirali/rest-ui.nvim) ![](https://img.shields.io/github/commit-activity/y/amirali/rest-ui.nvim)
- [lima1909/resty.nvim](https://github.com/lima1909/resty.nvim) ![](https://img.shields.io/github/stars/lima1909/resty.nvim) ![](https://img.shields.io/github/last-commit/lima1909/resty.nvim) ![](https://img.shields.io/github/commit-activity/y/lima1909/resty.nvim)
- [rest-nvim/rest.nvim](https://github.com/rest-nvim/rest.nvim) ![](https://img.shields.io/github/stars/rest-nvim/rest.nvim) ![](https://img.shields.io/github/last-commit/rest-nvim/rest.nvim) ![](https://img.shields.io/github/commit-activity/y/rest-nvim/rest.nvim)

### GRPC

- [hudclark/grpc-nvim](https://github.com/hudclark/grpc-nvim) ![](https://img.shields.io/github/stars/hudclark/grpc-nvim) ![](https://img.shields.io/github/last-commit/hudclark/grpc-nvim) ![](https://img.shields.io/github/commit-activity/y/hudclark/grpc-nvim)
- [nickkoul/nvim-grpc-explorer](https://github.com/nickkoul/nvim-grpc-explorer) ![](https://img.shields.io/github/stars/nickkoul/nvim-grpc-explorer) ![](https://img.shields.io/github/last-commit/nickkoul/nvim-grpc-explorer) ![](https://img.shields.io/github/commit-activity/y/nickkoul/nvim-grpc-explorer)
- [letieu/grpcui.nvim](https://github.com/letieu/grpcui.nvim) ![](https://img.shields.io/github/stars/letieu/grpcui.nvim) ![](https://img.shields.io/github/last-commit/letieu/grpcui.nvim) ![](https://img.shields.io/github/commit-activity/y/letieu/grpcui.nvim)

### WebSocket

- [rohanorton/ws.nvim](https://github.com/rohanorton/ws.nvim) ![](https://img.shields.io/github/stars/rohanorton/ws.nvim) ![](https://img.shields.io/github/last-commit/rohanorton/ws.nvim) ![](https://img.shields.io/github/commit-activity/y/rohanorton/ws.nvim)
- [iwillreku3206/websocket.nvim](https://github.com/iwillreku3206/websocket.nvim) ![](https://img.shields.io/github/stars/iwillreku3206/websocket.nvim) ![](https://img.shields.io/github/last-commit/iwillreku3206/websocket.nvim) ![](https://img.shields.io/github/commit-activity/y/iwillreku3206/websocket.nvim)
- [livinglogic-nl/ws.nvim](https://github.com/livinglogic-nl/ws.nvim) ![](https://img.shields.io/github/stars/livinglogic-nl/ws.nvim) ![](https://img.shields.io/github/last-commit/livinglogic-nl/ws.nvim) ![](https://img.shields.io/github/commit-activity/y/livinglogic-nl/ws.nvim)

### Message broker

- [vitaly/glue.nvim](https://github.com/vitaly/glue.nvim) ![](https://img.shields.io/github/stars/vitaly/glue.nvim) ![](https://img.shields.io/github/last-commit/vitaly/glue.nvim) ![](https://img.shields.io/github/commit-activity/y/vitaly/glue.nvim)

## Unix domain socket

- [mtkld/nntmwrite.nvim](https://github.com/mtkld/nntmwrite.nvim) ![](https://img.shields.io/github/stars/mtkld/nntmwrite.nvim) ![](https://img.shields.io/github/last-commit/mtkld/nntmwrite.nvim) ![](https://img.shields.io/github/commit-activity/y/mtkld/nntmwrite.nvim)

## CLI

- [dtanphat9388/nvim-columnify](https://github.com/dtanphat9388/nvim-columnify) ![](https://img.shields.io/github/stars/dtanphat9388/nvim-columnify) ![](https://img.shields.io/github/last-commit/dtanphat9388/nvim-columnify) ![](https://img.shields.io/github/commit-activity/y/dtanphat9388/nvim-columnify)

## SQLite

- [3rd/sqlite.nvim](https://github.com/3rd/sqlite.nvim) ![](https://img.shields.io/github/stars/3rd/sqlite.nvim) ![](https://img.shields.io/github/last-commit/3rd/sqlite.nvim) ![](https://img.shields.io/github/commit-activity/y/3rd/sqlite.nvim)

## JSON

- [rxi/json.lua](https://github.com/rxi/json.lua) ![](https://img.shields.io/github/stars/rxi/json.lua) ![](https://img.shields.io/github/last-commit/rxi/json.lua) ![](https://img.shields.io/github/commit-activity/y/rxi/json.lua)
- [cs-t1/json.nvim](https://github.com/cs-t1/json.nvim) ![](https://img.shields.io/github/stars/cs-t1/json.nvim) ![](https://img.shields.io/github/last-commit/cs-t1/json.nvim) ![](https://img.shields.io/github/commit-activity/y/cs-t1/json.nvim)

## YAML

- [jeremy-p-mann/lyaml.nvim](https://github.com/jeremy-p-mann/lyaml.nvim) ![](https://img.shields.io/github/stars/jeremy-p-mann/lyaml.nvim) ![](https://img.shields.io/github/last-commit/jeremy-p-mann/lyaml.nvim) ![](https://img.shields.io/github/commit-activity/y/jeremy-p-mann/lyaml.nvim)
- [jedi-knights/yaml.nvim](https://github.com/jedi-knights/yaml.nvim) ![](https://img.shields.io/github/stars/jedi-knights/yaml.nvim) ![](https://img.shields.io/github/last-commit/jedi-knights/yaml.nvim) ![](https://img.shields.io/github/commit-activity/y/jedi-knights/yaml.nvim)
- [cvigilv/yaml.nvim](https://github.com/cvigilv/yaml.nvim) ![](https://img.shields.io/github/stars/cvigilv/yaml.nvim) ![](https://img.shields.io/github/last-commit/cvigilv/yaml.nvim) ![](https://img.shields.io/github/commit-activity/y/cvigilv/yaml.nvim)

## TOML

- [wsdjeg/toml.nvim](https://github.com/wsdjeg/toml.nvim) ![](https://img.shields.io/github/stars/wsdjeg/toml.nvim) ![](https://img.shields.io/github/last-commit/wsdjeg/toml.nvim) ![](https://img.shields.io/github/commit-activity/y/wsdjeg/toml.nvim)
- [dox4/taohua.nvim](https://github.com/dox4/taohua.nvim) ![](https://img.shields.io/github/stars/dox4/taohua.nvim) ![](https://img.shields.io/github/last-commit/dox4/taohua.nvim) ![](https://img.shields.io/github/commit-activity/y/dox4/taohua.nvim)

## Require

- [miversen33/import.nvim](https://github.com/miversen33/import.nvim) ![](https://img.shields.io/github/stars/miversen33/import.nvim) ![](https://img.shields.io/github/last-commit/miversen33/import.nvim) ![](https://img.shields.io/github/commit-activity/y/miversen33/import.nvim)
- [delphinus/lazy_require.nvim](https://github.com/delphinus/lazy_require.nvim) ![](https://img.shields.io/github/stars/delphinus/lazy_require.nvim) ![](https://img.shields.io/github/last-commit/delphinus/lazy_require.nvim) ![](https://img.shields.io/github/commit-activity/y/delphinus/lazy_require.nvim)

## Hook

- [rktjmp/fwatch.nvim](https://github.com/rktjmp/fwatch.nvim) ![](https://img.shields.io/github/stars/rktjmp/fwatch.nvim) ![](https://img.shields.io/github/last-commit/rktjmp/fwatch.nvim) ![](https://img.shields.io/github/commit-activity/y/rktjmp/fwatch.nvim)

## Mode

- [Iron-E/nvim-libmodal](https://github.com/Iron-E/nvim-libmodal) ![](https://img.shields.io/github/stars/Iron-E/nvim-libmodal) ![](https://img.shields.io/github/last-commit/Iron-E/nvim-libmodal) ![](https://img.shields.io/github/commit-activity/y/Iron-E/nvim-libmodal)

## Buffer

- [zaucy/multibuffer.nvim](https://github.com/zaucy/multibuffer.nvim) ![](https://img.shields.io/github/stars/zaucy/multibuffer.nvim) ![](https://img.shields.io/github/last-commit/zaucy/multibuffer.nvim) ![](https://img.shields.io/github/commit-activity/y/zaucy/multibuffer.nvim)
- [shizukani-cp/vist.nvim](https://github.com/shizukani-cp/vist.nvim) ![](https://img.shields.io/github/stars/shizukani-cp/vist.nvim) ![](https://img.shields.io/github/last-commit/shizukani-cp/vist.nvim) ![](https://img.shields.io/github/commit-activity/y/shizukani-cp/vist.nvim)

## Keymap

- [anuvyklack/keymap-layer.nvim](https://github.com/anuvyklack/keymap-layer.nvim) ![](https://img.shields.io/github/stars/anuvyklack/keymap-layer.nvim) ![](https://img.shields.io/github/last-commit/anuvyklack/keymap-layer.nvim) ![](https://img.shields.io/github/commit-activity/y/anuvyklack/keymap-layer.nvim)
- [I60R/map-dsl.nvim](https://github.com/I60R/map-dsl.nvim) ![](https://img.shields.io/github/stars/I60R/map-dsl.nvim) ![](https://img.shields.io/github/last-commit/I60R/map-dsl.nvim) ![](https://img.shields.io/github/commit-activity/y/I60R/map-dsl.nvim)
- [notomo/listdefined.nvim](https://github.com/notomo/listdefined.nvim) ![](https://img.shields.io/github/stars/notomo/listdefined.nvim) ![](https://img.shields.io/github/last-commit/notomo/listdefined.nvim) ![](https://img.shields.io/github/commit-activity/y/notomo/listdefined.nvim)
- [jake-stewart/normon.nvim](https://github.com/jake-stewart/normon.nvim) ![](https://img.shields.io/github/stars/jake-stewart/normon.nvim) ![](https://img.shields.io/github/last-commit/jake-stewart/normon.nvim) ![](https://img.shields.io/github/commit-activity/y/jake-stewart/normon.nvim)
- [comfysage/keymaps.nvim](https://github.com/comfysage/keymaps.nvim) ![](https://img.shields.io/github/stars/comfysage/keymaps.nvim) ![](https://img.shields.io/github/last-commit/comfysage/keymaps.nvim) ![](https://img.shields.io/github/commit-activity/y/comfysage/keymaps.nvim)
- [kamalsacranie/nvim-mapper](https://github.com/kamalsacranie/nvim-mapper) ![](https://img.shields.io/github/stars/kamalsacranie/nvim-mapper) ![](https://img.shields.io/github/last-commit/kamalsacranie/nvim-mapper) ![](https://img.shields.io/github/commit-activity/y/kamalsacranie/nvim-mapper)
- [jedi-knights/operator.nvim](https://github.com/jedi-knights/operator.nvim) ![](https://img.shields.io/github/stars/jedi-knights/operator.nvim) ![](https://img.shields.io/github/last-commit/jedi-knights/operator.nvim) ![](https://img.shields.io/github/commit-activity/y/jedi-knights/operator.nvim)
- [kibi2/keyevent.nvim](https://github.com/kibi2/keyevent.nvim) ![](https://img.shields.io/github/stars/kibi2/keyevent.nvim) ![](https://img.shields.io/github/last-commit/kibi2/keyevent.nvim) ![](https://img.shields.io/github/commit-activity/y/kibi2/keyevent.nvim)

## Command

- [CWood-sdf/cmdTree.nvim](https://github.com/CWood-sdf/cmdTree.nvim) ![](https://img.shields.io/github/stars/CWood-sdf/cmdTree.nvim) ![](https://img.shields.io/github/last-commit/CWood-sdf/cmdTree.nvim) ![](https://img.shields.io/github/commit-activity/y/CWood-sdf/cmdTree.nvim)

## autocmd

- [mvllow/matcha.nvim](https://github.com/mvllow/matcha.nvim) ![](https://img.shields.io/github/stars/mvllow/matcha.nvim) ![](https://img.shields.io/github/last-commit/mvllow/matcha.nvim) ![](https://img.shields.io/github/commit-activity/y/mvllow/matcha.nvim)
- [CWood-sdf/future.nvim](https://github.com/CWood-sdf/future.nvim) ![](https://img.shields.io/github/stars/CWood-sdf/future.nvim) ![](https://img.shields.io/github/last-commit/CWood-sdf/future.nvim) ![](https://img.shields.io/github/commit-activity/y/CWood-sdf/future.nvim)
- [gregorias/predicate-autocmd.nvim](https://github.com/gregorias/predicate-autocmd.nvim) ![](https://img.shields.io/github/stars/gregorias/predicate-autocmd.nvim) ![](https://img.shields.io/github/last-commit/gregorias/predicate-autocmd.nvim) ![](https://img.shields.io/github/commit-activity/y/gregorias/predicate-autocmd.nvim)
- [Wppopqpu/crook.nvim](https://github.com/Wppopqpu/crook.nvim) ![](https://img.shields.io/github/stars/Wppopqpu/crook.nvim) ![](https://img.shields.io/github/last-commit/Wppopqpu/crook.nvim) ![](https://img.shields.io/github/commit-activity/y/Wppopqpu/crook.nvim)

## Color

- [oleksiiluchnikov/gradient.nvim](https://github.com/oleksiiluchnikov/gradient.nvim) ![](https://img.shields.io/github/stars/oleksiiluchnikov/gradient.nvim) ![](https://img.shields.io/github/last-commit/oleksiiluchnikov/gradient.nvim) ![](https://img.shields.io/github/commit-activity/y/oleksiiluchnikov/gradient.nvim)
- [loganswartz/polychrome.nvim](https://github.com/loganswartz/polychrome.nvim) ![](https://img.shields.io/github/stars/loganswartz/polychrome.nvim) ![](https://img.shields.io/github/last-commit/loganswartz/polychrome.nvim) ![](https://img.shields.io/github/commit-activity/y/loganswartz/polychrome.nvim)
- [OXY2DEV/colors.nvim](https://github.com/OXY2DEV/colors.nvim) ![](https://img.shields.io/github/stars/OXY2DEV/colors.nvim) ![](https://img.shields.io/github/last-commit/OXY2DEV/colors.nvim) ![](https://img.shields.io/github/commit-activity/y/OXY2DEV/colors.nvim)
- [KijitoraFinch/bocchi-the-lch.nvim](https://github.com/KijitoraFinch/bocchi-the-lch.nvim) ![](https://img.shields.io/github/stars/KijitoraFinch/bocchi-the-lch.nvim) ![](https://img.shields.io/github/last-commit/KijitoraFinch/bocchi-the-lch.nvim) ![](https://img.shields.io/github/commit-activity/y/KijitoraFinch/bocchi-the-lch.nvim)

## Date

- [oleksiiluchnikov/dates.nvim](https://github.com/oleksiiluchnikov/dates.nvim) ![](https://img.shields.io/github/stars/oleksiiluchnikov/dates.nvim) ![](https://img.shields.io/github/last-commit/oleksiiluchnikov/dates.nvim) ![](https://img.shields.io/github/commit-activity/y/oleksiiluchnikov/dates.nvim)

## Unicode

- [uga-rosa/utf8.nvim](https://github.com/uga-rosa/utf8.nvim) ![](https://img.shields.io/github/stars/uga-rosa/utf8.nvim) ![](https://img.shields.io/github/last-commit/uga-rosa/utf8.nvim) ![](https://img.shields.io/github/commit-activity/y/uga-rosa/utf8.nvim)

## random variable names

- [ghidalgo93/boring_wozniak.nvim](https://github.com/ghidalgo93/boring_wozniak.nvim) ![](https://img.shields.io/github/stars/ghidalgo93/boring_wozniak.nvim) ![](https://img.shields.io/github/last-commit/ghidalgo93/boring_wozniak.nvim) ![](https://img.shields.io/github/commit-activity/y/ghidalgo93/boring_wozniak.nvim)

## Mathematics

- [jbyuki/swan.lua](https://github.com/jbyuki/swan.lua) ![](https://img.shields.io/github/stars/jbyuki/swan.lua) ![](https://img.shields.io/github/last-commit/jbyuki/swan.lua) ![](https://img.shields.io/github/commit-activity/y/jbyuki/swan.lua)

## Treesitter

- [tjdevries/tree-sitter-lua](https://github.com/tjdevries/tree-sitter-lua) ![](https://img.shields.io/github/stars/tjdevries/tree-sitter-lua) ![](https://img.shields.io/github/last-commit/tjdevries/tree-sitter-lua) ![](https://img.shields.io/github/commit-activity/y/tjdevries/tree-sitter-lua)

## Neovim Server

- [phanen/ui-proxy.nvim](https://github.com/phanen/ui-proxy.nvim) ![](https://img.shields.io/github/stars/phanen/ui-proxy.nvim) ![](https://img.shields.io/github/last-commit/phanen/ui-proxy.nvim) ![](https://img.shields.io/github/commit-activity/y/phanen/ui-proxy.nvim)
- [sigasigasiga/nvim-switch](https://github.com/sigasigasiga/nvim-switch) ![](https://img.shields.io/github/stars/sigasigasiga/nvim-switch) ![](https://img.shields.io/github/last-commit/sigasigasiga/nvim-switch) ![](https://img.shields.io/github/commit-activity/y/sigasigasiga/nvim-switch)

## Integration with CLI

- [gfontenot/nvim-external-tui](https://github.com/gfontenot/nvim-external-tui) ![](https://img.shields.io/github/stars/gfontenot/nvim-external-tui) ![](https://img.shields.io/github/last-commit/gfontenot/nvim-external-tui) ![](https://img.shields.io/github/commit-activity/y/gfontenot/nvim-external-tui)

## Tokenizer

- [sirasagi62/tinysegmenter.nvim](https://github.com/sirasagi62/tinysegmenter.nvim) ![](https://img.shields.io/github/stars/sirasagi62/tinysegmenter.nvim) ![](https://img.shields.io/github/last-commit/sirasagi62/tinysegmenter.nvim) ![](https://img.shields.io/github/commit-activity/y/sirasagi62/tinysegmenter.nvim)

## Enhanced Standard Features

- [delphinus/f_meta.nvim](https://github.com/delphinus/f_meta.nvim) ![](https://img.shields.io/github/stars/delphinus/f_meta.nvim) ![](https://img.shields.io/github/last-commit/delphinus/f_meta.nvim) ![](https://img.shields.io/github/commit-activity/y/delphinus/f_meta.nvim)

## Completion

- [hrsh7th/nvim-cmp-kit](https://github.com/hrsh7th/nvim-cmp-kit) ![](https://img.shields.io/github/stars/hrsh7th/nvim-cmp-kit) ![](https://img.shields.io/github/last-commit/hrsh7th/nvim-cmp-kit) ![](https://img.shields.io/github/commit-activity/y/hrsh7th/nvim-cmp-kit)

## Progress bar

- [drehren/fltprogr.nvim](https://github.com/drehren/fltprogr.nvim) ![](https://img.shields.io/github/stars/drehren/fltprogr.nvim) ![](https://img.shields.io/github/last-commit/drehren/fltprogr.nvim) ![](https://img.shields.io/github/commit-activity/y/drehren/fltprogr.nvim)

## Markdown

- [goropikari/front-matter.nvim](https://github.com/goropikari/front-matter.nvim) ![](https://img.shields.io/github/stars/goropikari/front-matter.nvim) ![](https://img.shields.io/github/last-commit/goropikari/front-matter.nvim) ![](https://img.shields.io/github/commit-activity/y/goropikari/front-matter.nvim)
- [EmilOhlsson/mdrender.nvim](https://github.com/EmilOhlsson/mdrender.nvim) ![](https://img.shields.io/github/stars/EmilOhlsson/mdrender.nvim) ![](https://img.shields.io/github/last-commit/EmilOhlsson/mdrender.nvim) ![](https://img.shields.io/github/commit-activity/y/EmilOhlsson/mdrender.nvim)

## Language

### Japanese

- [atusy/budoux.lua](https://github.com/atusy/budoux.lua) ![](https://img.shields.io/github/stars/atusy/budoux.lua) ![](https://img.shields.io/github/last-commit/atusy/budoux.lua) ![](https://img.shields.io/github/commit-activity/y/atusy/budoux.lua)
- [atusy/budouxify.nvim](https://github.com/atusy/budouxify.nvim) ![](https://img.shields.io/github/stars/atusy/budouxify.nvim) ![](https://img.shields.io/github/last-commit/atusy/budouxify.nvim) ![](https://img.shields.io/github/commit-activity/y/atusy/budouxify.nvim)

## Util wrapper

- [nvim-lua/plenary.nvim](https://github.com/nvim-lua/plenary.nvim) ![](https://img.shields.io/github/stars/nvim-lua/plenary.nvim) ![](https://img.shields.io/github/last-commit/nvim-lua/plenary.nvim) ![](https://img.shields.io/github/commit-activity/y/nvim-lua/plenary.nvim)
- [anuvyklack/nvim-api-wrappers](https://github.com/anuvyklack/nvim-api-wrappers) ![](https://img.shields.io/github/stars/anuvyklack/nvim-api-wrappers) ![](https://img.shields.io/github/last-commit/anuvyklack/nvim-api-wrappers) ![](https://img.shields.io/github/commit-activity/y/anuvyklack/nvim-api-wrappers)
- [tenxsoydev/nx.nvim](https://github.com/tenxsoydev/nx.nvim) ![](https://img.shields.io/github/stars/tenxsoydev/nx.nvim) ![](https://img.shields.io/github/last-commit/tenxsoydev/nx.nvim) ![](https://img.shields.io/github/commit-activity/y/tenxsoydev/nx.nvim)
- [ollbx/nvim-utility-lib.nvim](https://github.com/ollbx/nvim-utility-lib.nvim) ![](https://img.shields.io/github/stars/ollbx/nvim-utility-lib.nvim) ![](https://img.shields.io/github/last-commit/ollbx/nvim-utility-lib.nvim) ![](https://img.shields.io/github/commit-activity/y/ollbx/nvim-utility-lib.nvim)
- [wrightjjw/cool.nvim](https://github.com/wrightjjw/cool.nvim) ![](https://img.shields.io/github/stars/wrightjjw/cool.nvim) ![](https://img.shields.io/github/last-commit/wrightjjw/cool.nvim) ![](https://img.shields.io/github/commit-activity/y/wrightjjw/cool.nvim)
- [linrongbin16/commons.nvim](https://github.com/linrongbin16/commons.nvim) ![](https://img.shields.io/github/stars/linrongbin16/commons.nvim) ![](https://img.shields.io/github/last-commit/linrongbin16/commons.nvim) ![](https://img.shields.io/github/commit-activity/y/linrongbin16/commons.nvim)
- [nvim-neorg/lua-utils.nvim](https://github.com/nvim-neorg/lua-utils.nvim) ![](https://img.shields.io/github/stars/nvim-neorg/lua-utils.nvim) ![](https://img.shields.io/github/last-commit/nvim-neorg/lua-utils.nvim) ![](https://img.shields.io/github/commit-activity/y/nvim-neorg/lua-utils.nvim)
- [niuiic/omega.nvim](https://github.com/niuiic/omega.nvim) ![](https://img.shields.io/github/stars/niuiic/omega.nvim) ![](https://img.shields.io/github/last-commit/niuiic/omega.nvim) ![](https://img.shields.io/github/commit-activity/y/niuiic/omega.nvim)
- [2kabhishek/utils.nvim](https://github.com/2kabhishek/utils.nvim) ![](https://img.shields.io/github/stars/2kabhishek/utils.nvim) ![](https://img.shields.io/github/last-commit/2kabhishek/utils.nvim) ![](https://img.shields.io/github/commit-activity/y/2kabhishek/utils.nvim)
- [AgatZan/vie.nvim](https://github.com/AgatZan/vie.nvim) ![](https://img.shields.io/github/stars/AgatZan/vie.nvim) ![](https://img.shields.io/github/last-commit/AgatZan/vie.nvim) ![](https://img.shields.io/github/commit-activity/y/AgatZan/vie.nvim)
- [boazj/nvim-core-utils](https://github.com/boazj/nvim-core-utils) ![](https://img.shields.io/github/stars/boazj/nvim-core-utils) ![](https://img.shields.io/github/last-commit/boazj/nvim-core-utils) ![](https://img.shields.io/github/commit-activity/y/boazj/nvim-core-utils)
- [nvim-mini/mini.extra](https://github.com/nvim-mini/mini.extra) ![](https://img.shields.io/github/stars/nvim-mini/mini.extra) ![](https://img.shields.io/github/last-commit/nvim-mini/mini.extra) ![](https://img.shields.io/github/commit-activity/y/nvim-mini/mini.extra)
- [snuffish/utils.nvim](https://github.com/snuffish/utils.nvim) ![](https://img.shields.io/github/stars/snuffish/utils.nvim) ![](https://img.shields.io/github/last-commit/snuffish/utils.nvim) ![](https://img.shields.io/github/commit-activity/y/snuffish/utils.nvim)
- [Grub4K/glib.nvim](https://github.com/Grub4K/glib.nvim) ![](https://img.shields.io/github/stars/Grub4K/glib.nvim) ![](https://img.shields.io/github/last-commit/Grub4K/glib.nvim) ![](https://img.shields.io/github/commit-activity/y/Grub4K/glib.nvim)
- [dont-be-evil-company/bub.nvim](https://github.com/dont-be-evil-company/bub.nvim) ![](https://img.shields.io/github/stars/dont-be-evil-company/bub.nvim) ![](https://img.shields.io/github/last-commit/dont-be-evil-company/bub.nvim) ![](https://img.shields.io/github/commit-activity/y/dont-be-evil-company/bub.nvim)
- [WKDSteve/lib.nvim](https://github.com/WKDSteve/lib.nvim) ![](https://img.shields.io/github/stars/WKDSteve/lib.nvim) ![](https://img.shields.io/github/last-commit/WKDSteve/lib.nvim) ![](https://img.shields.io/github/commit-activity/y/WKDSteve/lib.nvim)
- [wet-sandwich/toolbox.nvim](https://github.com/wet-sandwich/toolbox.nvim) ![](https://img.shields.io/github/stars/wet-sandwich/toolbox.nvim) ![](https://img.shields.io/github/last-commit/wet-sandwich/toolbox.nvim) ![](https://img.shields.io/github/commit-activity/y/wet-sandwich/toolbox.nvim)
- [DhirajBhakta/depcopy.nvim](https://github.com/DhirajBhakta/depcopy.nvim) ![](https://img.shields.io/github/stars/DhirajBhakta/depcopy.nvim) ![](https://img.shields.io/github/last-commit/DhirajBhakta/depcopy.nvim) ![](https://img.shields.io/github/commit-activity/y/DhirajBhakta/depcopy.nvim)
- [jkaraskiewicz/utils.nvim](https://github.com/jkaraskiewicz/utils.nvim) ![](https://img.shields.io/github/stars/jkaraskiewicz/utils.nvim) ![](https://img.shields.io/github/last-commit/jkaraskiewicz/utils.nvim) ![](https://img.shields.io/github/commit-activity/y/jkaraskiewicz/utils.nvim)
- [jedi-knights/yoda-core.nvim](https://github.com/jedi-knights/yoda-core.nvim) ![](https://img.shields.io/github/stars/jedi-knights/yoda-core.nvim) ![](https://img.shields.io/github/last-commit/jedi-knights/yoda-core.nvim) ![](https://img.shields.io/github/commit-activity/y/jedi-knights/yoda-core.nvim)
- [phanen/with.nvim](https://github.com/phanen/with.nvim) ![](https://img.shields.io/github/stars/phanen/with.nvim) ![](https://img.shields.io/github/last-commit/phanen/with.nvim) ![](https://img.shields.io/github/commit-activity/y/phanen/with.nvim)
- [yongjohnlee80/auto-core.nvim](https://github.com/yongjohnlee80/auto-core.nvim) ![](https://img.shields.io/github/stars/yongjohnlee80/auto-core.nvim) ![](https://img.shields.io/github/last-commit/yongjohnlee80/auto-core.nvim) ![](https://img.shields.io/github/commit-activity/y/yongjohnlee80/auto-core.nvim)
- [cds-io/cds-lua](https://github.com/cds-io/cds-lua) ![](https://img.shields.io/github/stars/cds-io/cds-lua) ![](https://img.shields.io/github/last-commit/cds-io/cds-lua) ![](https://img.shields.io/github/commit-activity/y/cds-io/cds-lua)
- [tox2ik/genja-util.nvim](https://github.com/tox2ik/genja-util.nvim) ![](https://img.shields.io/github/stars/tox2ik/genja-util.nvim) ![](https://img.shields.io/github/last-commit/tox2ik/genja-util.nvim) ![](https://img.shields.io/github/commit-activity/y/tox2ik/genja-util.nvim)
- [johannes-kaindl/nvim-kit](https://github.com/johannes-kaindl/nvim-kit) ![](https://img.shields.io/github/stars/johannes-kaindl/nvim-kit) ![](https://img.shields.io/github/last-commit/johannes-kaindl/nvim-kit) ![](https://img.shields.io/github/commit-activity/y/johannes-kaindl/nvim-kit)
- [Jacky-Lzx/base-tools.nvim](https://github.com/Jacky-Lzx/base-tools.nvim) ![](https://img.shields.io/github/stars/Jacky-Lzx/base-tools.nvim) ![](https://img.shields.io/github/last-commit/Jacky-Lzx/base-tools.nvim) ![](https://img.shields.io/github/commit-activity/y/Jacky-Lzx/base-tools.nvim)

## Audio

- [condexpr01/nvim-audio.nvim](https://github.com/condexpr01/nvim-audio.nvim) ![](https://img.shields.io/github/stars/condexpr01/nvim-audio.nvim) ![](https://img.shields.io/github/last-commit/condexpr01/nvim-audio.nvim) ![](https://img.shields.io/github/commit-activity/y/condexpr01/nvim-audio.nvim)
