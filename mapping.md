# Table of Contents

<!-- toc -->

- [Keymap](#keymap)
  - [map function utiliy](#map-function-utiliy)
  - [instant mapping](#instant-mapping)
  - [callback](#callback)
  - [Bracket](#bracket)
  - [Remap](#remap)
  - [Remove default](#remove-default)
  - [Mapping search](#mapping-search)
  - [Show assigned](#show-assigned)
  - [Prefix Key Binding](#prefix-key-binding)
  - [Layout Switch](#layout-switch)
    - [Colemak-HD](#colemak-hd)
  - [Mapping toggle](#mapping-toggle)
  - [Improve Mappings](#improve-mappings)
    - [Repeatable](#repeatable)
  - [Key](#key)
    - [Escape](#escape)
    - [CapsLock](#capslock)
    - [Tab](#tab)
    - [Backspace](#backspace)
    - [Normal Mode](#normal-mode)
      - [Word Motion](#word-motion)
    - [Insert Mode](#insert-mode)
      - [Delete word](#delete-word)
      - [Home key](#home-key)
    - [Command mode](#command-mode)
    - [Cyrillic](#cyrillic)
    - [Numpad](#numpad)

<!-- tocstop -->

## Keymap

- [max397574/better-escape.nvim](https://github.com/max397574/better-escape.nvim) ![](https://img.shields.io/github/stars/max397574/better-escape.nvim) ![](https://img.shields.io/github/last-commit/max397574/better-escape.nvim) ![](https://img.shields.io/github/commit-activity/y/max397574/better-escape.nvim)
- [slugbyte/unruly-worker.nvim](https://github.com/slugbyte/unruly-worker.nvim) ![](https://img.shields.io/github/stars/slugbyte/unruly-worker.nvim) ![](https://img.shields.io/github/last-commit/slugbyte/unruly-worker.nvim) ![](https://img.shields.io/github/commit-activity/y/slugbyte/unruly-worker.nvim)
- [arnamak/stay-centered.nvim](https://github.com/arnamak/stay-centered.nvim) ![](https://img.shields.io/github/stars/arnamak/stay-centered.nvim) ![](https://img.shields.io/github/last-commit/arnamak/stay-centered.nvim) ![](https://img.shields.io/github/commit-activity/y/arnamak/stay-centered.nvim)
- [eugenpt/lite-xl-vibe](https://github.com/eugenpt/lite-xl-vibe) ![](https://img.shields.io/github/stars/eugenpt/lite-xl-vibe) ![](https://img.shields.io/github/last-commit/eugenpt/lite-xl-vibe) ![](https://img.shields.io/github/commit-activity/y/eugenpt/lite-xl-vibe)
- [anuvyklack/keymap-amend.nvim](https://github.com/anuvyklack/keymap-amend.nvim) ![](https://img.shields.io/github/stars/anuvyklack/keymap-amend.nvim) ![](https://img.shields.io/github/last-commit/anuvyklack/keymap-amend.nvim) ![](https://img.shields.io/github/commit-activity/y/anuvyklack/keymap-amend.nvim)
- [gbprod/stay-in-place.nvim](https://github.com/gbprod/stay-in-place.nvim) ![](https://img.shields.io/github/stars/gbprod/stay-in-place.nvim) ![](https://img.shields.io/github/last-commit/gbprod/stay-in-place.nvim) ![](https://img.shields.io/github/commit-activity/y/gbprod/stay-in-place.nvim)
- [Cassin01/emacs-key-source.nvim](https://github.com/Cassin01/emacs-key-source.nvim) ![](https://img.shields.io/github/stars/Cassin01/emacs-key-source.nvim) ![](https://img.shields.io/github/last-commit/Cassin01/emacs-key-source.nvim) ![](https://img.shields.io/github/commit-activity/y/Cassin01/emacs-key-source.nvim)
- [FLinguenheld/potpourri.nvim](https://github.com/FLinguenheld/potpourri.nvim) ![](https://img.shields.io/github/stars/FLinguenheld/potpourri.nvim) ![](https://img.shields.io/github/last-commit/FLinguenheld/potpourri.nvim) ![](https://img.shields.io/github/commit-activity/y/FLinguenheld/potpourri.nvim)
- [liangxianzhe/nap.nvim](https://github.com/liangxianzhe/nap.nvim) ![](https://img.shields.io/github/stars/liangxianzhe/nap.nvim) ![](https://img.shields.io/github/last-commit/liangxianzhe/nap.nvim) ![](https://img.shields.io/github/commit-activity/y/liangxianzhe/nap.nvim)
- [lumiknit/emacs-keys.nvim](https://github.com/lumiknit/emacs-keys.nvim) ![](https://img.shields.io/github/stars/lumiknit/emacs-keys.nvim) ![](https://img.shields.io/github/last-commit/lumiknit/emacs-keys.nvim) ![](https://img.shields.io/github/commit-activity/y/lumiknit/emacs-keys.nvim)
- [mfussenegger/nvim-overfly](https://github.com/mfussenegger/nvim-overfly) ![](https://img.shields.io/github/stars/mfussenegger/nvim-overfly) ![](https://img.shields.io/github/last-commit/mfussenegger/nvim-overfly) ![](https://img.shields.io/github/commit-activity/y/mfussenegger/nvim-overfly)
- [lumiknit/alty-keys.nvim](https://github.com/lumiknit/alty-keys.nvim) ![](https://img.shields.io/github/stars/lumiknit/alty-keys.nvim) ![](https://img.shields.io/github/last-commit/lumiknit/alty-keys.nvim) ![](https://img.shields.io/github/commit-activity/y/lumiknit/alty-keys.nvim)
- [drybalka/clean.nvim](https://github.com/drybalka/clean.nvim) ![](https://img.shields.io/github/stars/drybalka/clean.nvim) ![](https://img.shields.io/github/last-commit/drybalka/clean.nvim) ![](https://img.shields.io/github/commit-activity/y/drybalka/clean.nvim)
- [mirlge/kak.nvim](https://github.com/mirlge/kak.nvim) ![](https://img.shields.io/github/stars/mirlge/kak.nvim) ![](https://img.shields.io/github/last-commit/mirlge/kak.nvim) ![](https://img.shields.io/github/commit-activity/y/mirlge/kak.nvim)
- [lthms/bepo-tsrn.nvim](https://github.com/lthms/bepo-tsrn.nvim) ![](https://img.shields.io/github/stars/lthms/bepo-tsrn.nvim) ![](https://img.shields.io/github/last-commit/lthms/bepo-tsrn.nvim) ![](https://img.shields.io/github/commit-activity/y/lthms/bepo-tsrn.nvim)
- [groutoutlook/emacsinsert.nvim](https://github.com/groutoutlook/emacsinsert.nvim) ![](https://img.shields.io/github/stars/groutoutlook/emacsinsert.nvim) ![](https://img.shields.io/github/last-commit/groutoutlook/emacsinsert.nvim) ![](https://img.shields.io/github/commit-activity/y/groutoutlook/emacsinsert.nvim)
- [fholmer/no.nvim](https://github.com/fholmer/no.nvim) ![](https://img.shields.io/github/stars/fholmer/no.nvim) ![](https://img.shields.io/github/last-commit/fholmer/no.nvim) ![](https://img.shields.io/github/commit-activity/y/fholmer/no.nvim)
- [chachacollins/emacs.nvim](https://github.com/chachacollins/emacs.nvim) ![](https://img.shields.io/github/stars/chachacollins/emacs.nvim) ![](https://img.shields.io/github/last-commit/chachacollins/emacs.nvim) ![](https://img.shields.io/github/commit-activity/y/chachacollins/emacs.nvim)
- [colomb8/rambo.nvim](https://github.com/colomb8/rambo.nvim) ![](https://img.shields.io/github/stars/colomb8/rambo.nvim) ![](https://img.shields.io/github/last-commit/colomb8/rambo.nvim) ![](https://img.shields.io/github/commit-activity/y/colomb8/rambo.nvim)
- [codebam/easymode.nvim](https://github.com/codebam/easymode.nvim) ![](https://img.shields.io/github/stars/codebam/easymode.nvim) ![](https://img.shields.io/github/last-commit/codebam/easymode.nvim) ![](https://img.shields.io/github/commit-activity/y/codebam/easymode.nvim)
- [StackInTheWild/elevator.nvim](https://github.com/StackInTheWild/elevator.nvim) ![](https://img.shields.io/github/stars/StackInTheWild/elevator.nvim) ![](https://img.shields.io/github/last-commit/StackInTheWild/elevator.nvim) ![](https://img.shields.io/github/commit-activity/y/StackInTheWild/elevator.nvim)
- [Kaiser-Yang/maplayer.nvim](https://github.com/Kaiser-Yang/maplayer.nvim) ![](https://img.shields.io/github/stars/Kaiser-Yang/maplayer.nvim) ![](https://img.shields.io/github/last-commit/Kaiser-Yang/maplayer.nvim) ![](https://img.shields.io/github/commit-activity/y/Kaiser-Yang/maplayer.nvim)
- [marvfb/eclectic.nvim](https://github.com/marvfb/eclectic.nvim) ![](https://img.shields.io/github/stars/marvfb/eclectic.nvim) ![](https://img.shields.io/github/last-commit/marvfb/eclectic.nvim) ![](https://img.shields.io/github/commit-activity/y/marvfb/eclectic.nvim)
- [Only-Moon/gui-keymap.nvim](https://github.com/Only-Moon/gui-keymap.nvim) ![](https://img.shields.io/github/stars/Only-Moon/gui-keymap.nvim) ![](https://img.shields.io/github/last-commit/Only-Moon/gui-keymap.nvim) ![](https://img.shields.io/github/commit-activity/y/Only-Moon/gui-keymap.nvim)

### map function utiliy

- [LionC/nest.nvim](https://github.com/LionC/nest.nvim) ![](https://img.shields.io/github/stars/LionC/nest.nvim) ![](https://img.shields.io/github/last-commit/LionC/nest.nvim) ![](https://img.shields.io/github/commit-activity/y/LionC/nest.nvim)
- [Iron-E/nvim-cartographer](https://github.com/Iron-E/nvim-cartographer) ![](https://img.shields.io/github/stars/Iron-E/nvim-cartographer) ![](https://img.shields.io/github/last-commit/Iron-E/nvim-cartographer) ![](https://img.shields.io/github/commit-activity/y/Iron-E/nvim-cartographer)
- [Chaitanyabsprip/hashish.nvim](https://github.com/Chaitanyabsprip/hashish.nvim) ![](https://img.shields.io/github/stars/Chaitanyabsprip/hashish.nvim) ![](https://img.shields.io/github/last-commit/Chaitanyabsprip/hashish.nvim) ![](https://img.shields.io/github/commit-activity/y/Chaitanyabsprip/hashish.nvim)
- [Std-Enigma/mapper.nvim](https://github.com/Std-Enigma/mapper.nvim) ![](https://img.shields.io/github/stars/Std-Enigma/mapper.nvim) ![](https://img.shields.io/github/last-commit/Std-Enigma/mapper.nvim) ![](https://img.shields.io/github/commit-activity/y/Std-Enigma/mapper.nvim)
- [phanen/m.m.nvim](https://github.com/phanen/m.m.nvim) ![](https://img.shields.io/github/stars/phanen/m.m.nvim) ![](https://img.shields.io/github/last-commit/phanen/m.m.nvim) ![](https://img.shields.io/github/commit-activity/y/phanen/m.m.nvim)
- [holyprin/keymap-utils.nvim](https://github.com/holyprin/keymap-utils.nvim) ![](https://img.shields.io/github/stars/holyprin/keymap-utils.nvim) ![](https://img.shields.io/github/last-commit/holyprin/keymap-utils.nvim) ![](https://img.shields.io/github/commit-activity/y/holyprin/keymap-utils.nvim)
- [shuber2/oneshotstubs.nvim](https://github.com/shuber2/oneshotstubs.nvim) ![](https://img.shields.io/github/stars/shuber2/oneshotstubs.nvim) ![](https://img.shields.io/github/last-commit/shuber2/oneshotstubs.nvim) ![](https://img.shields.io/github/commit-activity/y/shuber2/oneshotstubs.nvim)
- [nvim-mini/mini.keymap](https://github.com/nvim-mini/mini.keymap) ![](https://img.shields.io/github/stars/nvim-mini/mini.keymap) ![](https://img.shields.io/github/last-commit/nvim-mini/mini.keymap) ![](https://img.shields.io/github/commit-activity/y/nvim-mini/mini.keymap)
- [mtkld/keypoint.nvim](https://github.com/mtkld/keypoint.nvim) ![](https://img.shields.io/github/stars/mtkld/keypoint.nvim) ![](https://img.shields.io/github/last-commit/mtkld/keypoint.nvim) ![](https://img.shields.io/github/commit-activity/y/mtkld/keypoint.nvim)
- [mtkld/dynkey.nvim](https://github.com/mtkld/dynkey.nvim) ![](https://img.shields.io/github/stars/mtkld/dynkey.nvim) ![](https://img.shields.io/github/last-commit/mtkld/dynkey.nvim) ![](https://img.shields.io/github/commit-activity/y/mtkld/dynkey.nvim)
- [va9iff/lil](https://github.com/va9iff/lil) ![](https://img.shields.io/github/stars/va9iff/lil) ![](https://img.shields.io/github/last-commit/va9iff/lil) ![](https://img.shields.io/github/commit-activity/y/va9iff/lil)
- [piersolenski/plugin-addict.nvim](https://github.com/piersolenski/plugin-addict.nvim) ![](https://img.shields.io/github/stars/piersolenski/plugin-addict.nvim) ![](https://img.shields.io/github/last-commit/piersolenski/plugin-addict.nvim) ![](https://img.shields.io/github/commit-activity/y/piersolenski/plugin-addict.nvim)
- [HunterretnuH/map.nvim](https://github.com/HunterretnuH/map.nvim) ![](https://img.shields.io/github/stars/HunterretnuH/map.nvim) ![](https://img.shields.io/github/last-commit/HunterretnuH/map.nvim) ![](https://img.shields.io/github/commit-activity/y/HunterretnuH/map.nvim)
- [Hdoc1509/vim-map-side.nvim](https://github.com/Hdoc1509/vim-map-side.nvim) ![](https://img.shields.io/github/stars/Hdoc1509/vim-map-side.nvim) ![](https://img.shields.io/github/last-commit/Hdoc1509/vim-map-side.nvim) ![](https://img.shields.io/github/commit-activity/y/Hdoc1509/vim-map-side.nvim)
- [jemjam/settable.nvim](https://github.com/jemjam/settable.nvim) ![](https://img.shields.io/github/stars/jemjam/settable.nvim) ![](https://img.shields.io/github/last-commit/jemjam/settable.nvim) ![](https://img.shields.io/github/commit-activity/y/jemjam/settable.nvim)
- [yuki-yano/fallback-map.nvim](https://github.com/yuki-yano/fallback-map.nvim) ![](https://img.shields.io/github/stars/yuki-yano/fallback-map.nvim) ![](https://img.shields.io/github/last-commit/yuki-yano/fallback-map.nvim) ![](https://img.shields.io/github/commit-activity/y/yuki-yano/fallback-map.nvim)
- [wsdjeg/keymap-guide.nvim](https://github.com/wsdjeg/keymap-guide.nvim) ![](https://img.shields.io/github/stars/wsdjeg/keymap-guide.nvim) ![](https://img.shields.io/github/last-commit/wsdjeg/keymap-guide.nvim) ![](https://img.shields.io/github/commit-activity/y/wsdjeg/keymap-guide.nvim)
- [sohanemon/keymap.nvim](https://github.com/sohanemon/keymap.nvim) ![](https://img.shields.io/github/stars/sohanemon/keymap.nvim) ![](https://img.shields.io/github/last-commit/sohanemon/keymap.nvim) ![](https://img.shields.io/github/commit-activity/y/sohanemon/keymap.nvim)
- [Picalines/mappet.nvim](https://github.com/Picalines/mappet.nvim) ![](https://img.shields.io/github/stars/Picalines/mappet.nvim) ![](https://img.shields.io/github/last-commit/Picalines/mappet.nvim) ![](https://img.shields.io/github/commit-activity/y/Picalines/mappet.nvim)
- [dirichy/keyflow.nvim](https://github.com/dirichy/keyflow.nvim) ![](https://img.shields.io/github/stars/dirichy/keyflow.nvim) ![](https://img.shields.io/github/last-commit/dirichy/keyflow.nvim) ![](https://img.shields.io/github/commit-activity/y/dirichy/keyflow.nvim)
- [Madhanraj-official/keymap-helper.nvim](https://github.com/Madhanraj-official/keymap-helper.nvim) ![](https://img.shields.io/github/stars/Madhanraj-official/keymap-helper.nvim) ![](https://img.shields.io/github/last-commit/Madhanraj-official/keymap-helper.nvim) ![](https://img.shields.io/github/commit-activity/y/Madhanraj-official/keymap-helper.nvim)
- [103sbavert/keymap_stack.nvim](https://github.com/103sbavert/keymap_stack.nvim) ![](https://img.shields.io/github/stars/103sbavert/keymap_stack.nvim) ![](https://img.shields.io/github/last-commit/103sbavert/keymap_stack.nvim) ![](https://img.shields.io/github/commit-activity/y/103sbavert/keymap_stack.nvim)

### instant mapping

- [shmerl/session-keys](https://github.com/shmerl/session-keys) ![](https://img.shields.io/github/stars/shmerl/session-keys) ![](https://img.shields.io/github/last-commit/shmerl/session-keys) ![](https://img.shields.io/github/commit-activity/y/shmerl/session-keys)

### callback

### Bracket

- [nvim-mini/mini.bracketed](https://github.com/nvim-mini/mini.bracketed) ![](https://img.shields.io/github/stars/nvim-mini/mini.bracketed) ![](https://img.shields.io/github/last-commit/nvim-mini/mini.bracketed) ![](https://img.shields.io/github/commit-activity/y/nvim-mini/mini.bracketed)

### Remap

- [codescovery/lazy-remap.nvim](https://github.com/codescovery/lazy-remap.nvim) ![](https://img.shields.io/github/stars/codescovery/lazy-remap.nvim) ![](https://img.shields.io/github/last-commit/codescovery/lazy-remap.nvim) ![](https://img.shields.io/github/commit-activity/y/codescovery/lazy-remap.nvim)
- [meerkat-b/remapper.nvim](https://github.com/meerkat-b/remapper.nvim) ![](https://img.shields.io/github/stars/meerkat-b/remapper.nvim) ![](https://img.shields.io/github/last-commit/meerkat-b/remapper.nvim) ![](https://img.shields.io/github/commit-activity/y/meerkat-b/remapper.nvim)

### Remove default

- [ryoppippi/nvim-reset](https://github.com/ryoppippi/nvim-reset) ![](https://img.shields.io/github/stars/ryoppippi/nvim-reset) ![](https://img.shields.io/github/last-commit/ryoppippi/nvim-reset) ![](https://img.shields.io/github/commit-activity/y/ryoppippi/nvim-reset)
- [kaievns/nuclear-option.nvim](https://github.com/kaievns/nuclear-option.nvim) ![](https://img.shields.io/github/stars/kaievns/nuclear-option.nvim) ![](https://img.shields.io/github/last-commit/kaievns/nuclear-option.nvim) ![](https://img.shields.io/github/commit-activity/y/kaievns/nuclear-option.nvim)

### Mapping search

- [folke/which-key.nvim](https://github.com/folke/which-key.nvim) ![](https://img.shields.io/github/stars/folke/which-key.nvim) ![](https://img.shields.io/github/last-commit/folke/which-key.nvim) ![](https://img.shields.io/github/commit-activity/y/folke/which-key.nvim)
  - [afreakk/unimpaired-which-key.nvim](https://github.com/afreakk/unimpaired-which-key.nvim) ![](https://img.shields.io/github/stars/afreakk/unimpaired-which-key.nvim) ![](https://img.shields.io/github/last-commit/afreakk/unimpaired-which-key.nvim) ![](https://img.shields.io/github/commit-activity/y/afreakk/unimpaired-which-key.nvim)
- [chaosbaby/hydra-which.nvim](https://github.com/chaosbaby/hydra-which.nvim) ![](https://img.shields.io/github/stars/chaosbaby/hydra-which.nvim) ![](https://img.shields.io/github/last-commit/chaosbaby/hydra-which.nvim) ![](https://img.shields.io/github/commit-activity/y/chaosbaby/hydra-which.nvim)
- [AckslD/nvim-whichkey-setup.lua](https://github.com/AckslD/nvim-whichkey-setup.lua) ![](https://img.shields.io/github/stars/AckslD/nvim-whichkey-setup.lua) ![](https://img.shields.io/github/last-commit/AckslD/nvim-whichkey-setup.lua) ![](https://img.shields.io/github/commit-activity/y/AckslD/nvim-whichkey-setup.lua)
- [bgrohman/nvim-keymapper](https://github.com/bgrohman/nvim-keymapper) ![](https://img.shields.io/github/stars/bgrohman/nvim-keymapper) ![](https://img.shields.io/github/last-commit/bgrohman/nvim-keymapper) ![](https://img.shields.io/github/commit-activity/y/bgrohman/nvim-keymapper)
- [Cassin01/wf.nvim](https://github.com/Cassin01/wf.nvim) ![](https://img.shields.io/github/stars/Cassin01/wf.nvim) ![](https://img.shields.io/github/last-commit/Cassin01/wf.nvim) ![](https://img.shields.io/github/commit-activity/y/Cassin01/wf.nvim)
- [tris203/hawtkeys.nvim](https://github.com/tris203/hawtkeys.nvim) ![](https://img.shields.io/github/stars/tris203/hawtkeys.nvim) ![](https://img.shields.io/github/last-commit/tris203/hawtkeys.nvim) ![](https://img.shields.io/github/commit-activity/y/tris203/hawtkeys.nvim)
- [wd40bug/Hints.nvim](https://github.com/wd40bug/Hints.nvim) ![](https://img.shields.io/github/stars/wd40bug/Hints.nvim) ![](https://img.shields.io/github/last-commit/wd40bug/Hints.nvim) ![](https://img.shields.io/github/commit-activity/y/wd40bug/Hints.nvim)
- [dirichy/mapper.nvim](https://github.com/dirichy/mapper.nvim) ![](https://img.shields.io/github/stars/dirichy/mapper.nvim) ![](https://img.shields.io/github/last-commit/dirichy/mapper.nvim) ![](https://img.shields.io/github/commit-activity/y/dirichy/mapper.nvim)
- [Nkr1shna/nlhelp.nvim](https://github.com/Nkr1shna/nlhelp.nvim) ![](https://img.shields.io/github/stars/Nkr1shna/nlhelp.nvim) ![](https://img.shields.io/github/last-commit/Nkr1shna/nlhelp.nvim) ![](https://img.shields.io/github/commit-activity/y/Nkr1shna/nlhelp.nvim)
- [theinventorylib/inline_hints.nvim](https://github.com/theinventorylib/inline_hints.nvim) ![](https://img.shields.io/github/stars/theinventorylib/inline_hints.nvim) ![](https://img.shields.io/github/last-commit/theinventorylib/inline_hints.nvim) ![](https://img.shields.io/github/commit-activity/y/theinventorylib/inline_hints.nvim)
- [nvim-mini/mini.clue](https://github.com/nvim-mini/mini.clue) ![](https://img.shields.io/github/stars/nvim-mini/mini.clue) ![](https://img.shields.io/github/last-commit/nvim-mini/mini.clue) ![](https://img.shields.io/github/commit-activity/y/nvim-mini/mini.clue)
- [sud977/nemo.nvim](https://github.com/sud977/nemo.nvim) ![](https://img.shields.io/github/stars/sud977/nemo.nvim) ![](https://img.shields.io/github/last-commit/sud977/nemo.nvim) ![](https://img.shields.io/github/commit-activity/y/sud977/nemo.nvim)
- [marnickvda/huh.nvim](https://github.com/marnickvda/huh.nvim) ![](https://img.shields.io/github/stars/marnickvda/huh.nvim) ![](https://img.shields.io/github/last-commit/marnickvda/huh.nvim) ![](https://img.shields.io/github/commit-activity/y/marnickvda/huh.nvim)
- [jkwill87/claude-keyfinder.nvim](https://github.com/jkwill87/claude-keyfinder.nvim) ![](https://img.shields.io/github/stars/jkwill87/claude-keyfinder.nvim) ![](https://img.shields.io/github/last-commit/jkwill87/claude-keyfinder.nvim) ![](https://img.shields.io/github/commit-activity/y/jkwill87/claude-keyfinder.nvim)
- [pradhyu/super-keychord.nvim](https://github.com/pradhyu/super-keychord.nvim) ![](https://img.shields.io/github/stars/pradhyu/super-keychord.nvim) ![](https://img.shields.io/github/last-commit/pradhyu/super-keychord.nvim) ![](https://img.shields.io/github/commit-activity/y/pradhyu/super-keychord.nvim)

### Show assigned

- [jokajak/keyseer.nvim](https://github.com/jokajak/keyseer.nvim) ![](https://img.shields.io/github/stars/jokajak/keyseer.nvim) ![](https://img.shields.io/github/last-commit/jokajak/keyseer.nvim) ![](https://img.shields.io/github/commit-activity/y/jokajak/keyseer.nvim)
- [cronJohn/keytex.nvim](https://github.com/cronJohn/keytex.nvim) ![](https://img.shields.io/github/stars/cronJohn/keytex.nvim) ![](https://img.shields.io/github/last-commit/cronJohn/keytex.nvim) ![](https://img.shields.io/github/commit-activity/y/cronJohn/keytex.nvim)
- [punktigel/key-tree.nvim](https://github.com/punktigel/key-tree.nvim) ![](https://img.shields.io/github/stars/punktigel/key-tree.nvim) ![](https://img.shields.io/github/last-commit/punktigel/key-tree.nvim) ![](https://img.shields.io/github/commit-activity/y/punktigel/key-tree.nvim)
- [tsilvs/kbdcheat.nvim](https://github.com/tsilvs/kbdcheat.nvim) ![](https://img.shields.io/github/stars/tsilvs/kbdcheat.nvim) ![](https://img.shields.io/github/last-commit/tsilvs/kbdcheat.nvim) ![](https://img.shields.io/github/commit-activity/y/tsilvs/kbdcheat.nvim)
- [AlexanderHott/keyquest.nvim](https://github.com/AlexanderHott/keyquest.nvim) ![](https://img.shields.io/github/stars/AlexanderHott/keyquest.nvim) ![](https://img.shields.io/github/last-commit/AlexanderHott/keyquest.nvim) ![](https://img.shields.io/github/commit-activity/y/AlexanderHott/keyquest.nvim)
- [meznaric/key-analyzer.nvim](https://github.com/meznaric/key-analyzer.nvim) ![](https://img.shields.io/github/stars/meznaric/key-analyzer.nvim) ![](https://img.shields.io/github/last-commit/meznaric/key-analyzer.nvim) ![](https://img.shields.io/github/commit-activity/y/meznaric/key-analyzer.nvim)
- [JulianNymark/telescope-grouped-keymaps.nvim](https://github.com/JulianNymark/telescope-grouped-keymaps.nvim) ![](https://img.shields.io/github/stars/JulianNymark/telescope-grouped-keymaps.nvim) ![](https://img.shields.io/github/last-commit/JulianNymark/telescope-grouped-keymaps.nvim) ![](https://img.shields.io/github/commit-activity/y/JulianNymark/telescope-grouped-keymaps.nvim)
- [yuri-rage/nvim-keybind-tracker](https://github.com/yuri-rage/nvim-keybind-tracker) ![](https://img.shields.io/github/stars/yuri-rage/nvim-keybind-tracker) ![](https://img.shields.io/github/last-commit/yuri-rage/nvim-keybind-tracker) ![](https://img.shields.io/github/commit-activity/y/yuri-rage/nvim-keybind-tracker)
- [HunterretnuH/map-tree.nvim](https://github.com/HunterretnuH/map-tree.nvim) ![](https://img.shields.io/github/stars/HunterretnuH/map-tree.nvim) ![](https://img.shields.io/github/last-commit/HunterretnuH/map-tree.nvim) ![](https://img.shields.io/github/commit-activity/y/HunterretnuH/map-tree.nvim)
- [sk1t0n/vim-top-keymaps.nvim](https://github.com/sk1t0n/vim-top-keymaps.nvim) ![](https://img.shields.io/github/stars/sk1t0n/vim-top-keymaps.nvim) ![](https://img.shields.io/github/last-commit/sk1t0n/vim-top-keymaps.nvim) ![](https://img.shields.io/github/commit-activity/y/sk1t0n/vim-top-keymaps.nvim)
- [bezlant/unused.nvim](https://github.com/bezlant/unused.nvim) ![](https://img.shields.io/github/stars/bezlant/unused.nvim) ![](https://img.shields.io/github/last-commit/bezlant/unused.nvim) ![](https://img.shields.io/github/commit-activity/y/bezlant/unused.nvim)
- [abdul-hamid-achik/keymaps.nvim](https://github.com/abdul-hamid-achik/keymaps.nvim) ![](https://img.shields.io/github/stars/abdul-hamid-achik/keymaps.nvim) ![](https://img.shields.io/github/last-commit/abdul-hamid-achik/keymaps.nvim) ![](https://img.shields.io/github/commit-activity/y/abdul-hamid-achik/keymaps.nvim)
- [vsyaco/keymaps-help.nvim](https://github.com/vsyaco/keymaps-help.nvim) ![](https://img.shields.io/github/stars/vsyaco/keymaps-help.nvim) ![](https://img.shields.io/github/last-commit/vsyaco/keymaps-help.nvim) ![](https://img.shields.io/github/commit-activity/y/vsyaco/keymaps-help.nvim)
- [aikhe/wrapped.nvim](https://github.com/aikhe/wrapped.nvim) ![](https://img.shields.io/github/stars/aikhe/wrapped.nvim) ![](https://img.shields.io/github/last-commit/aikhe/wrapped.nvim) ![](https://img.shields.io/github/commit-activity/y/aikhe/wrapped.nvim)
- [rnemeth90/nvim-show-keymaps](https://github.com/rnemeth90/nvim-show-keymaps) ![](https://img.shields.io/github/stars/rnemeth90/nvim-show-keymaps) ![](https://img.shields.io/github/last-commit/rnemeth90/nvim-show-keymaps) ![](https://img.shields.io/github/commit-activity/y/rnemeth90/nvim-show-keymaps)
- [cmtonkinson/map-list.nvim](https://github.com/cmtonkinson/map-list.nvim) ![](https://img.shields.io/github/stars/cmtonkinson/map-list.nvim) ![](https://img.shields.io/github/last-commit/cmtonkinson/map-list.nvim) ![](https://img.shields.io/github/commit-activity/y/cmtonkinson/map-list.nvim)
- [kei-gnu/nvim-keymap-panel](https://github.com/kei-gnu/nvim-keymap-panel) ![](https://img.shields.io/github/stars/kei-gnu/nvim-keymap-panel) ![](https://img.shields.io/github/last-commit/kei-gnu/nvim-keymap-panel) ![](https://img.shields.io/github/commit-activity/y/kei-gnu/nvim-keymap-panel)
- [jaehyung-ca/shortcuts.nvim](https://github.com/jaehyung-ca/shortcuts.nvim) ![](https://img.shields.io/github/stars/jaehyung-ca/shortcuts.nvim) ![](https://img.shields.io/github/last-commit/jaehyung-ca/shortcuts.nvim) ![](https://img.shields.io/github/commit-activity/y/jaehyung-ca/shortcuts.nvim)
- [jedi-knights/keymap-forensics.nvim](https://github.com/jedi-knights/keymap-forensics.nvim) ![](https://img.shields.io/github/stars/jedi-knights/keymap-forensics.nvim) ![](https://img.shields.io/github/last-commit/jedi-knights/keymap-forensics.nvim) ![](https://img.shields.io/github/commit-activity/y/jedi-knights/keymap-forensics.nvim)
- [tauzahmd/keysage.nvim](https://github.com/tauzahmd/keysage.nvim) ![](https://img.shields.io/github/stars/tauzahmd/keysage.nvim) ![](https://img.shields.io/github/last-commit/tauzahmd/keysage.nvim) ![](https://img.shields.io/github/commit-activity/y/tauzahmd/keysage.nvim)
- [ahmedalhulaibi/which-key-gamepad.nvim](https://github.com/ahmedalhulaibi/which-key-gamepad.nvim) ![](https://img.shields.io/github/stars/ahmedalhulaibi/which-key-gamepad.nvim) ![](https://img.shields.io/github/last-commit/ahmedalhulaibi/which-key-gamepad.nvim) ![](https://img.shields.io/github/commit-activity/y/ahmedalhulaibi/which-key-gamepad.nvim)
- [Jacky-Lzx/keymap-tools.nvim](https://github.com/Jacky-Lzx/keymap-tools.nvim) ![](https://img.shields.io/github/stars/Jacky-Lzx/keymap-tools.nvim) ![](https://img.shields.io/github/last-commit/Jacky-Lzx/keymap-tools.nvim) ![](https://img.shields.io/github/commit-activity/y/Jacky-Lzx/keymap-tools.nvim)
- [Battlelamb/keyshelf.nvim](https://github.com/Battlelamb/keyshelf.nvim) ![](https://img.shields.io/github/stars/Battlelamb/keyshelf.nvim) ![](https://img.shields.io/github/last-commit/Battlelamb/keyshelf.nvim) ![](https://img.shields.io/github/commit-activity/y/Battlelamb/keyshelf.nvim)

### Prefix Key Binding

- [anuvyklack/hydra.nvim](https://github.com/anuvyklack/hydra.nvim) ![](https://img.shields.io/github/stars/anuvyklack/hydra.nvim) ![](https://img.shields.io/github/last-commit/anuvyklack/hydra.nvim) ![](https://img.shields.io/github/commit-activity/y/anuvyklack/hydra.nvim)
  - [nvim-island/hydra.nvim](https://github.com/nvim-island/hydra.nvim) ![](https://img.shields.io/github/stars/nvim-island/hydra.nvim) ![](https://img.shields.io/github/last-commit/nvim-island/hydra.nvim) ![](https://img.shields.io/github/commit-activity/y/nvim-island/hydra.nvim)
  - [nvimtools/hydra.nvim](https://github.com/nvimtools/hydra.nvim) ![](https://img.shields.io/github/stars/nvimtools/hydra.nvim) ![](https://img.shields.io/github/last-commit/nvimtools/hydra.nvim) ![](https://img.shields.io/github/commit-activity/y/nvimtools/hydra.nvim)
- [Jxstxs/keystack.nvim](https://github.com/Jxstxs/keystack.nvim) ![](https://img.shields.io/github/stars/Jxstxs/keystack.nvim) ![](https://img.shields.io/github/last-commit/Jxstxs/keystack.nvim) ![](https://img.shields.io/github/commit-activity/y/Jxstxs/keystack.nvim)
- [N4nid/easynums.nvim](https://github.com/N4nid/easynums.nvim) ![](https://img.shields.io/github/stars/N4nid/easynums.nvim) ![](https://img.shields.io/github/last-commit/N4nid/easynums.nvim) ![](https://img.shields.io/github/commit-activity/y/N4nid/easynums.nvim)
- [debugloop/layers.nvim](https://github.com/debugloop/layers.nvim) ![](https://img.shields.io/github/stars/debugloop/layers.nvim) ![](https://img.shields.io/github/last-commit/debugloop/layers.nvim) ![](https://img.shields.io/github/commit-activity/y/debugloop/layers.nvim)

### Layout Switch

- [Andrew-the-Programmer/layout-switcher.nvim](https://github.com/Andrew-the-Programmer/layout-switcher.nvim) ![](https://img.shields.io/github/stars/Andrew-the-Programmer/layout-switcher.nvim) ![](https://img.shields.io/github/last-commit/Andrew-the-Programmer/layout-switcher.nvim) ![](https://img.shields.io/github/commit-activity/y/Andrew-the-Programmer/layout-switcher.nvim)

#### Colemak-HD

### Mapping toggle

- [tjdevries/stackmap.nvim](https://github.com/tjdevries/stackmap.nvim) ![](https://img.shields.io/github/stars/tjdevries/stackmap.nvim) ![](https://img.shields.io/github/last-commit/tjdevries/stackmap.nvim) ![](https://img.shields.io/github/commit-activity/y/tjdevries/stackmap.nvim)

### Improve Mappings

#### Repeatable

- [jake-stewart/repeatable.nvim](https://github.com/jake-stewart/repeatable.nvim) ![](https://img.shields.io/github/stars/jake-stewart/repeatable.nvim) ![](https://img.shields.io/github/last-commit/jake-stewart/repeatable.nvim) ![](https://img.shields.io/github/commit-activity/y/jake-stewart/repeatable.nvim)
- [dvrlabs/takeout.nvim](https://github.com/dvrlabs/takeout.nvim) ![](https://img.shields.io/github/stars/dvrlabs/takeout.nvim) ![](https://img.shields.io/github/last-commit/dvrlabs/takeout.nvim) ![](https://img.shields.io/github/commit-activity/y/dvrlabs/takeout.nvim)
- [genesy/repeatable.nvim](https://github.com/genesy/repeatable.nvim) ![](https://img.shields.io/github/stars/genesy/repeatable.nvim) ![](https://img.shields.io/github/last-commit/genesy/repeatable.nvim) ![](https://img.shields.io/github/commit-activity/y/genesy/repeatable.nvim)
- [juk3-min/dejavu.nvim](https://github.com/juk3-min/dejavu.nvim) ![](https://img.shields.io/github/stars/juk3-min/dejavu.nvim) ![](https://img.shields.io/github/last-commit/juk3-min/dejavu.nvim) ![](https://img.shields.io/github/commit-activity/y/juk3-min/dejavu.nvim)

### Key

#### Escape

- [TheBlob42/houdini.nvim](https://github.com/TheBlob42/houdini.nvim) ![](https://img.shields.io/github/stars/TheBlob42/houdini.nvim) ![](https://img.shields.io/github/last-commit/TheBlob42/houdini.nvim) ![](https://img.shields.io/github/commit-activity/y/TheBlob42/houdini.nvim)
- [fuyu510/escape.nvim](https://github.com/fuyu510/escape.nvim) ![](https://img.shields.io/github/stars/fuyu510/escape.nvim) ![](https://img.shields.io/github/last-commit/fuyu510/escape.nvim) ![](https://img.shields.io/github/commit-activity/y/fuyu510/escape.nvim)

#### CapsLock

- [dmtrKovalenko/caps-word.nvim](https://github.com/dmtrKovalenko/caps-word.nvim) ![](https://img.shields.io/github/stars/dmtrKovalenko/caps-word.nvim) ![](https://img.shields.io/github/last-commit/dmtrKovalenko/caps-word.nvim) ![](https://img.shields.io/github/commit-activity/y/dmtrKovalenko/caps-word.nvim)
- [zongben/capsoff.nvim](https://github.com/zongben/capsoff.nvim) ![](https://img.shields.io/github/stars/zongben/capsoff.nvim) ![](https://img.shields.io/github/last-commit/zongben/capsoff.nvim) ![](https://img.shields.io/github/commit-activity/y/zongben/capsoff.nvim)
- [YellowForLight/cap-esc.nvim](https://github.com/YellowForLight/cap-esc.nvim) ![](https://img.shields.io/github/stars/YellowForLight/cap-esc.nvim) ![](https://img.shields.io/github/last-commit/YellowForLight/cap-esc.nvim) ![](https://img.shields.io/github/commit-activity/y/YellowForLight/cap-esc.nvim)
- [nikita-edel/capsdetect.nvim](https://github.com/nikita-edel/capsdetect.nvim) ![](https://img.shields.io/github/stars/nikita-edel/capsdetect.nvim) ![](https://img.shields.io/github/last-commit/nikita-edel/capsdetect.nvim) ![](https://img.shields.io/github/commit-activity/y/nikita-edel/capsdetect.nvim)

#### Tab

- [hisbaan/supertab.nvim](https://github.com/hisbaan/supertab.nvim) ![](https://img.shields.io/github/stars/hisbaan/supertab.nvim) ![](https://img.shields.io/github/last-commit/hisbaan/supertab.nvim) ![](https://img.shields.io/github/commit-activity/y/hisbaan/supertab.nvim)

#### Backspace

- [qwavies/smart-backspace.nvim](https://github.com/qwavies/smart-backspace.nvim) ![](https://img.shields.io/github/stars/qwavies/smart-backspace.nvim) ![](https://img.shields.io/github/last-commit/qwavies/smart-backspace.nvim) ![](https://img.shields.io/github/commit-activity/y/qwavies/smart-backspace.nvim)
- [cotrin8672/wise-backspace.nvim](https://github.com/cotrin8672/wise-backspace.nvim) ![](https://img.shields.io/github/stars/cotrin8672/wise-backspace.nvim) ![](https://img.shields.io/github/last-commit/cotrin8672/wise-backspace.nvim) ![](https://img.shields.io/github/commit-activity/y/cotrin8672/wise-backspace.nvim)

#### Normal Mode

- [hiberabyss/readline.nvim](https://github.com/hiberabyss/readline.nvim) ![](https://img.shields.io/github/stars/hiberabyss/readline.nvim) ![](https://img.shields.io/github/last-commit/hiberabyss/readline.nvim) ![](https://img.shields.io/github/commit-activity/y/hiberabyss/readline.nvim)

##### Word Motion

- [yutkat/wb-only-current-line.nvim](https://github.com/yutkat/wb-only-current-line.nvim) ![](https://img.shields.io/github/stars/yutkat/wb-only-current-line.nvim) ![](https://img.shields.io/github/last-commit/yutkat/wb-only-current-line.nvim) ![](https://img.shields.io/github/commit-activity/y/yutkat/wb-only-current-line.nvim)

#### Insert Mode

##### Delete word

- [yutkat/delete-word-to-chars.nvim](https://github.com/yutkat/delete-word-to-chars.nvim) ![](https://img.shields.io/github/stars/yutkat/delete-word-to-chars.nvim) ![](https://img.shields.io/github/last-commit/yutkat/delete-word-to-chars.nvim) ![](https://img.shields.io/github/commit-activity/y/yutkat/delete-word-to-chars.nvim)

##### Home key

- [bwpge/homekey.nvim](https://github.com/bwpge/homekey.nvim) ![](https://img.shields.io/github/stars/bwpge/homekey.nvim) ![](https://img.shields.io/github/last-commit/bwpge/homekey.nvim) ![](https://img.shields.io/github/commit-activity/y/bwpge/homekey.nvim)

#### Command mode

- [edte/normal-colon.nvim](https://github.com/edte/normal-colon.nvim) ![](https://img.shields.io/github/stars/edte/normal-colon.nvim) ![](https://img.shields.io/github/last-commit/edte/normal-colon.nvim) ![](https://img.shields.io/github/commit-activity/y/edte/normal-colon.nvim)
- [phanen/matchprune.nvim](https://github.com/phanen/matchprune.nvim) ![](https://img.shields.io/github/stars/phanen/matchprune.nvim) ![](https://img.shields.io/github/last-commit/phanen/matchprune.nvim) ![](https://img.shields.io/github/commit-activity/y/phanen/matchprune.nvim)

#### Cyrillic

- [nativerv/cyrillic.nvim](https://github.com/nativerv/cyrillic.nvim) ![](https://img.shields.io/github/stars/nativerv/cyrillic.nvim) ![](https://img.shields.io/github/last-commit/nativerv/cyrillic.nvim) ![](https://img.shields.io/github/commit-activity/y/nativerv/cyrillic.nvim)
- [stsg/punto.nvim](https://github.com/stsg/punto.nvim) ![](https://img.shields.io/github/stars/stsg/punto.nvim) ![](https://img.shields.io/github/last-commit/stsg/punto.nvim) ![](https://img.shields.io/github/commit-activity/y/stsg/punto.nvim)

#### Numpad

- [coreyb-git/numpad.nvim](https://github.com/coreyb-git/numpad.nvim) ![](https://img.shields.io/github/stars/coreyb-git/numpad.nvim) ![](https://img.shields.io/github/last-commit/coreyb-git/numpad.nvim) ![](https://img.shields.io/github/commit-activity/y/coreyb-git/numpad.nvim)
