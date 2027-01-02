# Table of Contents

<!-- toc -->

- [Highlight](#highlight)
  - [Delimiter](#delimiter)
  - [Arguments](#arguments)
  - [URL](#url)
  - [Placeholder](#placeholder)
  - [Whitespace](#whitespace)
  - [Dim](#dim)
- [Syntax](#syntax)
  - [Semantic highlight](#semantic-highlight)
  - [Colorizer](#colorizer)
  - [Color picker](#color-picker)
  - [Color Creator](#color-creator)
  - [ANSI Colorize](#ansi-colorize)
    - [ANSI Converter](#ansi-converter)
  - [Colorscheme switcher](#colorscheme-switcher)
  - [Colorscheme overwrite](#colorscheme-overwrite)
  - [Colorscheme export](#colorscheme-export)
  - [Colorscheme transparent](#colorscheme-transparent)
  - [Colorscheme session](#colorscheme-session)
  - [Colorscheme file](#colorscheme-file)
  - [filetype colorscheme](#filetype-colorscheme)
  - [Auto generate colorscheme](#auto-generate-colorscheme)
  - [Colorsheme Compiler](#colorsheme-compiler)
  - [Color name](#color-name)
  - [RGB](#rgb)
  - [Long line highlight](#long-line-highlight)
  - [Current word highlight](#current-word-highlight)
  - [Current block highlight](#current-block-highlight)
  - [block highlight](#block-highlight)
  - [Multiple word highlight](#multiple-word-highlight)
  - [Cursor Jump highlight](#cursor-jump-highlight)
  - [Variable color](#variable-color)
  - [Edit highlight](#edit-highlight)
  - [Error highlight](#error-highlight)
  - [Night Mode](#night-mode)
  - [Tree-sitter injection](#tree-sitter-injection)
  - [OSC color](#osc-color)

<!-- tocstop -->

## Highlight

- [pocco81/high-str.nvim](https://github.com/pocco81/high-str.nvim) ![](https://img.shields.io/github/stars/pocco81/high-str.nvim) ![](https://img.shields.io/github/last-commit/pocco81/high-str.nvim) ![](https://img.shields.io/github/commit-activity/y/pocco81/high-str.nvim)
- [winston0410/range-highlight.nvim](https://github.com/winston0410/range-highlight.nvim) ![](https://img.shields.io/github/stars/winston0410/range-highlight.nvim) ![](https://img.shields.io/github/last-commit/winston0410/range-highlight.nvim) ![](https://img.shields.io/github/commit-activity/y/winston0410/range-highlight.nvim)
- [ivyl/highlight-annotate.nvim](https://github.com/ivyl/highlight-annotate.nvim) ![](https://img.shields.io/github/stars/ivyl/highlight-annotate.nvim) ![](https://img.shields.io/github/last-commit/ivyl/highlight-annotate.nvim) ![](https://img.shields.io/github/commit-activity/y/ivyl/highlight-annotate.nvim)
- [ccbiozhaw/block-highlight.nvim](https://github.com/ccbiozhaw/block-highlight.nvim) ![](https://img.shields.io/github/stars/ccbiozhaw/block-highlight.nvim) ![](https://img.shields.io/github/last-commit/ccbiozhaw/block-highlight.nvim) ![](https://img.shields.io/github/commit-activity/y/ccbiozhaw/block-highlight.nvim)
- [folke/paint.nvim](https://github.com/folke/paint.nvim) ![](https://img.shields.io/github/stars/folke/paint.nvim) ![](https://img.shields.io/github/last-commit/folke/paint.nvim) ![](https://img.shields.io/github/commit-activity/y/folke/paint.nvim)
- [litoj/reform.nvim](https://github.com/litoj/reform.nvim) ![](https://img.shields.io/github/stars/litoj/reform.nvim) ![](https://img.shields.io/github/last-commit/litoj/reform.nvim) ![](https://img.shields.io/github/commit-activity/y/litoj/reform.nvim)
- [JoseConseco/hl_manager.nvim](https://github.com/JoseConseco/hl_manager.nvim) ![](https://img.shields.io/github/stars/JoseConseco/hl_manager.nvim) ![](https://img.shields.io/github/last-commit/JoseConseco/hl_manager.nvim) ![](https://img.shields.io/github/commit-activity/y/JoseConseco/hl_manager.nvim)
- [bwpge/colorful.nvim](https://github.com/bwpge/colorful.nvim) ![](https://img.shields.io/github/stars/bwpge/colorful.nvim) ![](https://img.shields.io/github/last-commit/bwpge/colorful.nvim) ![](https://img.shields.io/github/commit-activity/y/bwpge/colorful.nvim)
- [trippwill/modechar.nvim](https://github.com/trippwill/modechar.nvim) ![](https://img.shields.io/github/stars/trippwill/modechar.nvim) ![](https://img.shields.io/github/last-commit/trippwill/modechar.nvim) ![](https://img.shields.io/github/commit-activity/y/trippwill/modechar.nvim)
- [racakenon/vscode-unicode-highlight.nvim](https://github.com/racakenon/vscode-unicode-highlight.nvim) ![](https://img.shields.io/github/stars/racakenon/vscode-unicode-highlight.nvim) ![](https://img.shields.io/github/last-commit/racakenon/vscode-unicode-highlight.nvim) ![](https://img.shields.io/github/commit-activity/y/racakenon/vscode-unicode-highlight.nvim)
- [vsuhanov/region-highlight.nvim](https://github.com/vsuhanov/region-highlight.nvim) ![](https://img.shields.io/github/stars/vsuhanov/region-highlight.nvim) ![](https://img.shields.io/github/last-commit/vsuhanov/region-highlight.nvim) ![](https://img.shields.io/github/commit-activity/y/vsuhanov/region-highlight.nvim)
- [Felix-Kettnaker/region-highlight.nvim](https://github.com/Felix-Kettnaker/region-highlight.nvim) ![](https://img.shields.io/github/stars/Felix-Kettnaker/region-highlight.nvim) ![](https://img.shields.io/github/last-commit/Felix-Kettnaker/region-highlight.nvim) ![](https://img.shields.io/github/commit-activity/y/Felix-Kettnaker/region-highlight.nvim)
- [starbaser/prism.nvim](https://github.com/starbaser/prism.nvim) ![](https://img.shields.io/github/stars/starbaser/prism.nvim) ![](https://img.shields.io/github/last-commit/starbaser/prism.nvim) ![](https://img.shields.io/github/commit-activity/y/starbaser/prism.nvim)
- [gjazali/hlswitch.nvim](https://github.com/gjazali/hlswitch.nvim) ![](https://img.shields.io/github/stars/gjazali/hlswitch.nvim) ![](https://img.shields.io/github/last-commit/gjazali/hlswitch.nvim) ![](https://img.shields.io/github/commit-activity/y/gjazali/hlswitch.nvim)
- [Luquor/swordfish.nvim](https://github.com/Luquor/swordfish.nvim) ![](https://img.shields.io/github/stars/Luquor/swordfish.nvim) ![](https://img.shields.io/github/last-commit/Luquor/swordfish.nvim) ![](https://img.shields.io/github/commit-activity/y/Luquor/swordfish.nvim)

### Delimiter

- [HiPhish/rainbow-delimiters.nvim](https://github.com/HiPhish/rainbow-delimiters.nvim) ![](https://img.shields.io/github/stars/HiPhish/rainbow-delimiters.nvim) ![](https://img.shields.io/github/last-commit/HiPhish/rainbow-delimiters.nvim) ![](https://img.shields.io/github/commit-activity/y/HiPhish/rainbow-delimiters.nvim)
- [beixiyo/vv-rainbow.nvim](https://github.com/beixiyo/vv-rainbow.nvim) ![](https://img.shields.io/github/stars/beixiyo/vv-rainbow.nvim) ![](https://img.shields.io/github/last-commit/beixiyo/vv-rainbow.nvim) ![](https://img.shields.io/github/commit-activity/y/beixiyo/vv-rainbow.nvim)
- [octoant/ratatouille.nvim](https://github.com/octoant/ratatouille.nvim) ![](https://img.shields.io/github/stars/octoant/ratatouille.nvim) ![](https://img.shields.io/github/last-commit/octoant/ratatouille.nvim) ![](https://img.shields.io/github/commit-activity/y/octoant/ratatouille.nvim)

### Arguments

- [m-demare/hlargs.nvim](https://github.com/m-demare/hlargs.nvim) ![](https://img.shields.io/github/stars/m-demare/hlargs.nvim) ![](https://img.shields.io/github/last-commit/m-demare/hlargs.nvim) ![](https://img.shields.io/github/commit-activity/y/m-demare/hlargs.nvim)
- [nvim-jo/highlightargs.nvim](https://github.com/nvim-jo/highlightargs.nvim) ![](https://img.shields.io/github/stars/nvim-jo/highlightargs.nvim) ![](https://img.shields.io/github/last-commit/nvim-jo/highlightargs.nvim) ![](https://img.shields.io/github/commit-activity/y/nvim-jo/highlightargs.nvim)

### URL

- [rubiin/highlighturl.nvim](https://github.com/rubiin/highlighturl.nvim) ![](https://img.shields.io/github/stars/rubiin/highlighturl.nvim) ![](https://img.shields.io/github/last-commit/rubiin/highlighturl.nvim) ![](https://img.shields.io/github/commit-activity/y/rubiin/highlighturl.nvim)
- [mcauley-penney/jacked-links.nvim](https://github.com/mcauley-penney/jacked-links.nvim) ![](https://img.shields.io/github/stars/mcauley-penney/jacked-links.nvim) ![](https://img.shields.io/github/last-commit/mcauley-penney/jacked-links.nvim) ![](https://img.shields.io/github/commit-activity/y/mcauley-penney/jacked-links.nvim)

### Placeholder

- [Joreh-T/placeholder_highlighter.nvim](https://github.com/Joreh-T/placeholder_highlighter.nvim) ![](https://img.shields.io/github/stars/Joreh-T/placeholder_highlighter.nvim) ![](https://img.shields.io/github/last-commit/Joreh-T/placeholder_highlighter.nvim) ![](https://img.shields.io/github/commit-activity/y/Joreh-T/placeholder_highlighter.nvim)

### Whitespace

- [aidancz/whitespace.nvim](https://github.com/aidancz/whitespace.nvim) ![](https://img.shields.io/github/stars/aidancz/whitespace.nvim) ![](https://img.shields.io/github/last-commit/aidancz/whitespace.nvim) ![](https://img.shields.io/github/commit-activity/y/aidancz/whitespace.nvim)
- [sorenrichenberg/render-whitespace.nvim](https://github.com/sorenrichenberg/render-whitespace.nvim) ![](https://img.shields.io/github/stars/sorenrichenberg/render-whitespace.nvim) ![](https://img.shields.io/github/last-commit/sorenrichenberg/render-whitespace.nvim) ![](https://img.shields.io/github/commit-activity/y/sorenrichenberg/render-whitespace.nvim)

### Dim

- [ck-zhang/obfuscate.nvim](https://github.com/ck-zhang/obfuscate.nvim) ![](https://img.shields.io/github/stars/ck-zhang/obfuscate.nvim) ![](https://img.shields.io/github/last-commit/ck-zhang/obfuscate.nvim) ![](https://img.shields.io/github/commit-activity/y/ck-zhang/obfuscate.nvim)
- [nvim-jo/conceal.nvim](https://github.com/nvim-jo/conceal.nvim) ![](https://img.shields.io/github/stars/nvim-jo/conceal.nvim) ![](https://img.shields.io/github/last-commit/nvim-jo/conceal.nvim) ![](https://img.shields.io/github/commit-activity/y/nvim-jo/conceal.nvim)
- [ADemkin/dim.nvim](https://github.com/ADemkin/dim.nvim) ![](https://img.shields.io/github/stars/ADemkin/dim.nvim) ![](https://img.shields.io/github/last-commit/ADemkin/dim.nvim) ![](https://img.shields.io/github/commit-activity/y/ADemkin/dim.nvim)
- [usefulmove/dimparens.nvim](https://github.com/usefulmove/dimparens.nvim) ![](https://img.shields.io/github/stars/usefulmove/dimparens.nvim) ![](https://img.shields.io/github/last-commit/usefulmove/dimparens.nvim) ![](https://img.shields.io/github/commit-activity/y/usefulmove/dimparens.nvim)
- [tunachip/dimit.nvim](https://github.com/tunachip/dimit.nvim) ![](https://img.shields.io/github/stars/tunachip/dimit.nvim) ![](https://img.shields.io/github/last-commit/tunachip/dimit.nvim) ![](https://img.shields.io/github/commit-activity/y/tunachip/dimit.nvim)
- [Fau818/fade.nvim](https://github.com/Fau818/fade.nvim) ![](https://img.shields.io/github/stars/Fau818/fade.nvim) ![](https://img.shields.io/github/last-commit/Fau818/fade.nvim) ![](https://img.shields.io/github/commit-activity/y/Fau818/fade.nvim)

## Syntax

- [icedman/nvim-textmate](https://github.com/icedman/nvim-textmate) ![](https://img.shields.io/github/stars/icedman/nvim-textmate) ![](https://img.shields.io/github/last-commit/icedman/nvim-textmate) ![](https://img.shields.io/github/commit-activity/y/icedman/nvim-textmate)
- [notxkcd/nvim-jasmin](https://github.com/notxkcd/nvim-jasmin) ![](https://img.shields.io/github/stars/notxkcd/nvim-jasmin) ![](https://img.shields.io/github/last-commit/notxkcd/nvim-jasmin) ![](https://img.shields.io/github/commit-activity/y/notxkcd/nvim-jasmin)
- [KiliLoje/rapresence.nvim](https://github.com/KiliLoje/rapresence.nvim) ![](https://img.shields.io/github/stars/KiliLoje/rapresence.nvim) ![](https://img.shields.io/github/last-commit/KiliLoje/rapresence.nvim) ![](https://img.shields.io/github/commit-activity/y/KiliLoje/rapresence.nvim)
- [hennique/twee.nvim](https://github.com/hennique/twee.nvim) ![](https://img.shields.io/github/stars/hennique/twee.nvim) ![](https://img.shields.io/github/last-commit/hennique/twee.nvim) ![](https://img.shields.io/github/commit-activity/y/hennique/twee.nvim)
- [hwhang0917/nvim-rosella](https://github.com/hwhang0917/nvim-rosella) ![](https://img.shields.io/github/stars/hwhang0917/nvim-rosella) ![](https://img.shields.io/github/last-commit/hwhang0917/nvim-rosella) ![](https://img.shields.io/github/commit-activity/y/hwhang0917/nvim-rosella)

### Semantic highlight

- [meznaric/nvim-controlflow-queries](https://github.com/meznaric/nvim-controlflow-queries) ![](https://img.shields.io/github/stars/meznaric/nvim-controlflow-queries) ![](https://img.shields.io/github/last-commit/meznaric/nvim-controlflow-queries) ![](https://img.shields.io/github/commit-activity/y/meznaric/nvim-controlflow-queries)
- [CypDasHuhn/code-intent.nvim](https://github.com/CypDasHuhn/code-intent.nvim) ![](https://img.shields.io/github/stars/CypDasHuhn/code-intent.nvim) ![](https://img.shields.io/github/last-commit/CypDasHuhn/code-intent.nvim) ![](https://img.shields.io/github/commit-activity/y/CypDasHuhn/code-intent.nvim)

### Colorizer

- [norcalli/nvim-colorizer.lua](https://github.com/norcalli/nvim-colorizer.lua) ![](https://img.shields.io/github/stars/norcalli/nvim-colorizer.lua) ![](https://img.shields.io/github/last-commit/norcalli/nvim-colorizer.lua) ![](https://img.shields.io/github/commit-activity/y/norcalli/nvim-colorizer.lua)
- [brenoprata10/nvim-highlight-colors](https://github.com/brenoprata10/nvim-highlight-colors) ![](https://img.shields.io/github/stars/brenoprata10/nvim-highlight-colors) ![](https://img.shields.io/github/last-commit/brenoprata10/nvim-highlight-colors) ![](https://img.shields.io/github/commit-activity/y/brenoprata10/nvim-highlight-colors)
- [uga-rosa/ccc.nvim(colorizer)](https://github.com/uga-rosa/ccc.nvim) ![](https://img.shields.io/github/stars/uga-rosa/ccc.nvim) ![](https://img.shields.io/github/last-commit/uga-rosa/ccc.nvim) ![](https://img.shields.io/github/commit-activity/y/uga-rosa/ccc.nvim)
- [nvim-mini/mini.hipatterns](https://github.com/nvim-mini/mini.hipatterns) ![](https://img.shields.io/github/stars/nvim-mini/mini.hipatterns) ![](https://img.shields.io/github/last-commit/nvim-mini/mini.hipatterns) ![](https://img.shields.io/github/commit-activity/y/nvim-mini/mini.hipatterns)
- [Minnowo/sch.nvim](https://github.com/Minnowo/sch.nvim) ![](https://img.shields.io/github/stars/Minnowo/sch.nvim) ![](https://img.shields.io/github/last-commit/Minnowo/sch.nvim) ![](https://img.shields.io/github/commit-activity/y/Minnowo/sch.nvim)
- [rocktimsaikia/color-switch.nvim](https://github.com/rocktimsaikia/color-switch.nvim) ![](https://img.shields.io/github/stars/rocktimsaikia/color-switch.nvim) ![](https://img.shields.io/github/last-commit/rocktimsaikia/color-switch.nvim) ![](https://img.shields.io/github/commit-activity/y/rocktimsaikia/color-switch.nvim)
- [joelflaig/colorify.nvim](https://github.com/joelflaig/colorify.nvim) ![](https://img.shields.io/github/stars/joelflaig/colorify.nvim) ![](https://img.shields.io/github/last-commit/joelflaig/colorify.nvim) ![](https://img.shields.io/github/commit-activity/y/joelflaig/colorify.nvim)
- [nilsojunior/colours.nvim](https://github.com/nilsojunior/colours.nvim) ![](https://img.shields.io/github/stars/nilsojunior/colours.nvim) ![](https://img.shields.io/github/last-commit/nilsojunior/colours.nvim) ![](https://img.shields.io/github/commit-activity/y/nilsojunior/colours.nvim)
- [Leonardo-Luz/showcolors.nvim](https://github.com/Leonardo-Luz/showcolors.nvim) ![](https://img.shields.io/github/stars/Leonardo-Luz/showcolors.nvim) ![](https://img.shields.io/github/last-commit/Leonardo-Luz/showcolors.nvim) ![](https://img.shields.io/github/commit-activity/y/Leonardo-Luz/showcolors.nvim)
- [Bishop-Fox/colorblocks.nvim](https://github.com/Bishop-Fox/colorblocks.nvim) ![](https://img.shields.io/github/stars/Bishop-Fox/colorblocks.nvim) ![](https://img.shields.io/github/last-commit/Bishop-Fox/colorblocks.nvim) ![](https://img.shields.io/github/commit-activity/y/Bishop-Fox/colorblocks.nvim)
- [ImmanuelHaffner/pigmentor.nvim](https://github.com/ImmanuelHaffner/pigmentor.nvim) ![](https://img.shields.io/github/stars/ImmanuelHaffner/pigmentor.nvim) ![](https://img.shields.io/github/last-commit/ImmanuelHaffner/pigmentor.nvim) ![](https://img.shields.io/github/commit-activity/y/ImmanuelHaffner/pigmentor.nvim)
- [0xJWLabs/highlight-colors.nvim](https://github.com/0xJWLabs/highlight-colors.nvim) ![](https://img.shields.io/github/stars/0xJWLabs/highlight-colors.nvim) ![](https://img.shields.io/github/last-commit/0xJWLabs/highlight-colors.nvim) ![](https://img.shields.io/github/commit-activity/y/0xJWLabs/highlight-colors.nvim)
- [rehd1/colorviewer.nvim](https://github.com/rehd1/colorviewer.nvim) ![](https://img.shields.io/github/stars/rehd1/colorviewer.nvim) ![](https://img.shields.io/github/last-commit/rehd1/colorviewer.nvim) ![](https://img.shields.io/github/commit-activity/y/rehd1/colorviewer.nvim)
- [aki-masaki/nvim-virtual-colors](https://github.com/aki-masaki/nvim-virtual-colors) ![](https://img.shields.io/github/stars/aki-masaki/nvim-virtual-colors) ![](https://img.shields.io/github/last-commit/aki-masaki/nvim-virtual-colors) ![](https://img.shields.io/github/commit-activity/y/aki-masaki/nvim-virtual-colors)
- [gzitei/paint.nvim](https://github.com/gzitei/paint.nvim) ![](https://img.shields.io/github/stars/gzitei/paint.nvim) ![](https://img.shields.io/github/last-commit/gzitei/paint.nvim) ![](https://img.shields.io/github/commit-activity/y/gzitei/paint.nvim)
- [dinh-khuong/csscolor.nvim](https://github.com/dinh-khuong/csscolor.nvim) ![](https://img.shields.io/github/stars/dinh-khuong/csscolor.nvim) ![](https://img.shields.io/github/last-commit/dinh-khuong/csscolor.nvim) ![](https://img.shields.io/github/commit-activity/y/dinh-khuong/csscolor.nvim)
- [chikof/colors.nvim](https://github.com/chikof/colors.nvim) ![](https://img.shields.io/github/stars/chikof/colors.nvim) ![](https://img.shields.io/github/last-commit/chikof/colors.nvim) ![](https://img.shields.io/github/commit-activity/y/chikof/colors.nvim)
- [VyLowry7337/VyShade.nvim](https://github.com/VyLowry7337/VyShade.nvim) ![](https://img.shields.io/github/stars/VyLowry7337/VyShade.nvim) ![](https://img.shields.io/github/last-commit/VyLowry7337/VyShade.nvim) ![](https://img.shields.io/github/commit-activity/y/VyLowry7337/VyShade.nvim)
- [SayanShankhari/colordot.nvim](https://github.com/SayanShankhari/colordot.nvim) ![](https://img.shields.io/github/stars/SayanShankhari/colordot.nvim) ![](https://img.shields.io/github/last-commit/SayanShankhari/colordot.nvim) ![](https://img.shields.io/github/commit-activity/y/SayanShankhari/colordot.nvim)
- [8lackfish/ccute.nvim](https://github.com/8lackfish/ccute.nvim) ![](https://img.shields.io/github/stars/8lackfish/ccute.nvim) ![](https://img.shields.io/github/last-commit/8lackfish/ccute.nvim) ![](https://img.shields.io/github/commit-activity/y/8lackfish/ccute.nvim)
- [sontungexpt/witch-colors](https://github.com/sontungexpt/witch-colors) ![](https://img.shields.io/github/stars/sontungexpt/witch-colors) ![](https://img.shields.io/github/last-commit/sontungexpt/witch-colors) ![](https://img.shields.io/github/commit-activity/y/sontungexpt/witch-colors)

### Color picker

- [neph-iap/easycolor.nvim](https://github.com/neph-iap/easycolor.nvim) ![](https://img.shields.io/github/stars/neph-iap/easycolor.nvim) ![](https://img.shields.io/github/last-commit/neph-iap/easycolor.nvim) ![](https://img.shields.io/github/commit-activity/y/neph-iap/easycolor.nvim)
- [roycrippen4/colors.nvim](https://github.com/roycrippen4/colors.nvim) ![](https://img.shields.io/github/stars/roycrippen4/colors.nvim) ![](https://img.shields.io/github/last-commit/roycrippen4/colors.nvim) ![](https://img.shields.io/github/commit-activity/y/roycrippen4/colors.nvim)
- [Omixxx/pastelli.nvim](https://github.com/Omixxx/pastelli.nvim) ![](https://img.shields.io/github/stars/Omixxx/pastelli.nvim) ![](https://img.shields.io/github/last-commit/Omixxx/pastelli.nvim) ![](https://img.shields.io/github/commit-activity/y/Omixxx/pastelli.nvim)
- [kolja/loriini.nvim](https://github.com/kolja/loriini.nvim) ![](https://img.shields.io/github/stars/kolja/loriini.nvim) ![](https://img.shields.io/github/last-commit/kolja/loriini.nvim) ![](https://img.shields.io/github/commit-activity/y/kolja/loriini.nvim)
- [petraszd/telescope-file-colors.nvim](https://github.com/petraszd/telescope-file-colors.nvim) ![](https://img.shields.io/github/stars/petraszd/telescope-file-colors.nvim) ![](https://img.shields.io/github/last-commit/petraszd/telescope-file-colors.nvim) ![](https://img.shields.io/github/commit-activity/y/petraszd/telescope-file-colors.nvim)
- [wsdjeg/cpicker.nvim](https://github.com/wsdjeg/cpicker.nvim) ![](https://img.shields.io/github/stars/wsdjeg/cpicker.nvim) ![](https://img.shields.io/github/last-commit/wsdjeg/cpicker.nvim) ![](https://img.shields.io/github/commit-activity/y/wsdjeg/cpicker.nvim)
- [MarcosTypeAP/color-picker.nvim](https://github.com/MarcosTypeAP/color-picker.nvim) ![](https://img.shields.io/github/stars/MarcosTypeAP/color-picker.nvim) ![](https://img.shields.io/github/last-commit/MarcosTypeAP/color-picker.nvim) ![](https://img.shields.io/github/commit-activity/y/MarcosTypeAP/color-picker.nvim)
- [eero-lehtinen/oklch-color-picker.nvim](https://github.com/eero-lehtinen/oklch-color-picker.nvim) ![](https://img.shields.io/github/stars/eero-lehtinen/oklch-color-picker.nvim) ![](https://img.shields.io/github/last-commit/eero-lehtinen/oklch-color-picker.nvim) ![](https://img.shields.io/github/commit-activity/y/eero-lehtinen/oklch-color-picker.nvim)
- [ChausseBenjamin/termpicker.nvim](https://github.com/ChausseBenjamin/termpicker.nvim) ![](https://img.shields.io/github/stars/ChausseBenjamin/termpicker.nvim) ![](https://img.shields.io/github/last-commit/ChausseBenjamin/termpicker.nvim) ![](https://img.shields.io/github/commit-activity/y/ChausseBenjamin/termpicker.nvim)
- [r7sqtr/spectra.nvim](https://github.com/r7sqtr/spectra.nvim) ![](https://img.shields.io/github/stars/r7sqtr/spectra.nvim) ![](https://img.shields.io/github/last-commit/r7sqtr/spectra.nvim) ![](https://img.shields.io/github/commit-activity/y/r7sqtr/spectra.nvim)
- [qrikko/csi-picker.nvim](https://github.com/qrikko/csi-picker.nvim) ![](https://img.shields.io/github/stars/qrikko/csi-picker.nvim) ![](https://img.shields.io/github/last-commit/qrikko/csi-picker.nvim) ![](https://img.shields.io/github/commit-activity/y/qrikko/csi-picker.nvim)
- [gzitei/color-picker.nvim](https://github.com/gzitei/color-picker.nvim) ![](https://img.shields.io/github/stars/gzitei/color-picker.nvim) ![](https://img.shields.io/github/last-commit/gzitei/color-picker.nvim) ![](https://img.shields.io/github/commit-activity/y/gzitei/color-picker.nvim)
- [inteist/chroma.nvim](https://github.com/inteist/chroma.nvim) ![](https://img.shields.io/github/stars/inteist/chroma.nvim) ![](https://img.shields.io/github/last-commit/inteist/chroma.nvim) ![](https://img.shields.io/github/commit-activity/y/inteist/chroma.nvim)

### Color Creator

- [nvzone/minty](https://github.com/nvzone/minty) ![](https://img.shields.io/github/stars/nvzone/minty) ![](https://img.shields.io/github/last-commit/nvzone/minty) ![](https://img.shields.io/github/commit-activity/y/nvzone/minty)
- [shushtain/spectrolite.nvim](https://github.com/shushtain/spectrolite.nvim) ![](https://img.shields.io/github/stars/shushtain/spectrolite.nvim) ![](https://img.shields.io/github/last-commit/shushtain/spectrolite.nvim) ![](https://img.shields.io/github/commit-activity/y/shushtain/spectrolite.nvim)
- [nerd-cat/matugen.nvim](https://github.com/nerd-cat/matugen.nvim) ![](https://img.shields.io/github/stars/nerd-cat/matugen.nvim) ![](https://img.shields.io/github/last-commit/nerd-cat/matugen.nvim) ![](https://img.shields.io/github/commit-activity/y/nerd-cat/matugen.nvim)

### ANSI Colorize

- [m00qek/baleia.nvim](https://github.com/m00qek/baleia.nvim) ![](https://img.shields.io/github/stars/m00qek/baleia.nvim) ![](https://img.shields.io/github/last-commit/m00qek/baleia.nvim) ![](https://img.shields.io/github/commit-activity/y/m00qek/baleia.nvim)
- [freddyJarva/hipe.nvim](https://github.com/freddyJarva/hipe.nvim) ![](https://img.shields.io/github/stars/freddyJarva/hipe.nvim) ![](https://img.shields.io/github/last-commit/freddyJarva/hipe.nvim) ![](https://img.shields.io/github/commit-activity/y/freddyJarva/hipe.nvim)
- [0xferrous/ansi.nvim](https://github.com/0xferrous/ansi.nvim) ![](https://img.shields.io/github/stars/0xferrous/ansi.nvim) ![](https://img.shields.io/github/last-commit/0xferrous/ansi.nvim) ![](https://img.shields.io/github/commit-activity/y/0xferrous/ansi.nvim)
- [cohml/ansillary.nvim](https://github.com/cohml/ansillary.nvim) ![](https://img.shields.io/github/stars/cohml/ansillary.nvim) ![](https://img.shields.io/github/last-commit/cohml/ansillary.nvim) ![](https://img.shields.io/github/commit-activity/y/cohml/ansillary.nvim)
- [Qeuroal/ansiesc.nvim](https://github.com/Qeuroal/ansiesc.nvim) ![](https://img.shields.io/github/stars/Qeuroal/ansiesc.nvim) ![](https://img.shields.io/github/last-commit/Qeuroal/ansiesc.nvim) ![](https://img.shields.io/github/commit-activity/y/Qeuroal/ansiesc.nvim)
- [Foxinio/term-color-parser.nvim](https://github.com/Foxinio/term-color-parser.nvim) ![](https://img.shields.io/github/stars/Foxinio/term-color-parser.nvim) ![](https://img.shields.io/github/last-commit/Foxinio/term-color-parser.nvim) ![](https://img.shields.io/github/commit-activity/y/Foxinio/term-color-parser.nvim)

#### ANSI Converter

- [jannis-baum/highlight2ansi.nvim](https://github.com/jannis-baum/highlight2ansi.nvim) ![](https://img.shields.io/github/stars/jannis-baum/highlight2ansi.nvim) ![](https://img.shields.io/github/last-commit/jannis-baum/highlight2ansi.nvim) ![](https://img.shields.io/github/commit-activity/y/jannis-baum/highlight2ansi.nvim)

### Colorscheme switcher

- [NTBBloodbath/daylight.nvim](https://github.com/NTBBloodbath/daylight.nvim) ![](https://img.shields.io/github/stars/NTBBloodbath/daylight.nvim) ![](https://img.shields.io/github/last-commit/NTBBloodbath/daylight.nvim) ![](https://img.shields.io/github/commit-activity/y/NTBBloodbath/daylight.nvim)
- [propet/colorscheme-persist.nvim](https://github.com/propet/colorscheme-persist.nvim) ![](https://img.shields.io/github/stars/propet/colorscheme-persist.nvim) ![](https://img.shields.io/github/last-commit/propet/colorscheme-persist.nvim) ![](https://img.shields.io/github/commit-activity/y/propet/colorscheme-persist.nvim)
- [raddari/last-color.nvim](https://github.com/raddari/last-color.nvim) ![](https://img.shields.io/github/stars/raddari/last-color.nvim) ![](https://img.shields.io/github/last-commit/raddari/last-color.nvim) ![](https://img.shields.io/github/commit-activity/y/raddari/last-color.nvim)
- [ksk0/nvim-fade-color](https://github.com/ksk0/nvim-fade-color) ![](https://img.shields.io/github/stars/ksk0/nvim-fade-color) ![](https://img.shields.io/github/last-commit/ksk0/nvim-fade-color) ![](https://img.shields.io/github/commit-activity/y/ksk0/nvim-fade-color)
- [AdrianETP/AutoColor.nvim](https://github.com/AdrianETP/AutoColor.nvim) ![](https://img.shields.io/github/stars/AdrianETP/AutoColor.nvim) ![](https://img.shields.io/github/last-commit/AdrianETP/AutoColor.nvim) ![](https://img.shields.io/github/commit-activity/y/AdrianETP/AutoColor.nvim)
- [lrangell/theme-cycler.nvim](https://github.com/lrangell/theme-cycler.nvim) ![](https://img.shields.io/github/stars/lrangell/theme-cycler.nvim) ![](https://img.shields.io/github/last-commit/lrangell/theme-cycler.nvim) ![](https://img.shields.io/github/commit-activity/y/lrangell/theme-cycler.nvim)
- [ZenLian/winddown.nvim](https://github.com/ZenLian/winddown.nvim) ![](https://img.shields.io/github/stars/ZenLian/winddown.nvim) ![](https://img.shields.io/github/last-commit/ZenLian/winddown.nvim) ![](https://img.shields.io/github/commit-activity/y/ZenLian/winddown.nvim)
- [ollbx/dark-mode-win.nvim](https://github.com/ollbx/dark-mode-win.nvim) ![](https://img.shields.io/github/stars/ollbx/dark-mode-win.nvim) ![](https://img.shields.io/github/last-commit/ollbx/dark-mode-win.nvim) ![](https://img.shields.io/github/commit-activity/y/ollbx/dark-mode-win.nvim)
- [duboisf/crepuscule.nvim](https://github.com/duboisf/crepuscule.nvim) ![](https://img.shields.io/github/stars/duboisf/crepuscule.nvim) ![](https://img.shields.io/github/last-commit/duboisf/crepuscule.nvim) ![](https://img.shields.io/github/commit-activity/y/duboisf/crepuscule.nvim)
- [zaldih/themery.nvim](https://github.com/zaldih/themery.nvim) ![](https://img.shields.io/github/stars/zaldih/themery.nvim) ![](https://img.shields.io/github/last-commit/zaldih/themery.nvim) ![](https://img.shields.io/github/commit-activity/y/zaldih/themery.nvim)
- [dimitriosvalodimos/chameleon.nvim](https://github.com/dimitriosvalodimos/chameleon.nvim) ![](https://img.shields.io/github/stars/dimitriosvalodimos/chameleon.nvim) ![](https://img.shields.io/github/last-commit/dimitriosvalodimos/chameleon.nvim) ![](https://img.shields.io/github/commit-activity/y/dimitriosvalodimos/chameleon.nvim)
- [runih/colorscheme-picker.nvim](https://github.com/runih/colorscheme-picker.nvim) ![](https://img.shields.io/github/stars/runih/colorscheme-picker.nvim) ![](https://img.shields.io/github/last-commit/runih/colorscheme-picker.nvim) ![](https://img.shields.io/github/commit-activity/y/runih/colorscheme-picker.nvim)
- [CWood-sdf/pineapple](https://github.com/CWood-sdf/pineapple) ![](https://img.shields.io/github/stars/CWood-sdf/pineapple) ![](https://img.shields.io/github/last-commit/CWood-sdf/pineapple) ![](https://img.shields.io/github/commit-activity/y/CWood-sdf/pineapple)
- [vague2k/huez.nvim](https://github.com/vague2k/huez.nvim) ![](https://img.shields.io/github/stars/vague2k/huez.nvim) ![](https://img.shields.io/github/last-commit/vague2k/huez.nvim) ![](https://img.shields.io/github/commit-activity/y/vague2k/huez.nvim)
- [andrewberty/telescope-themes](https://github.com/andrewberty/telescope-themes) ![](https://img.shields.io/github/stars/andrewberty/telescope-themes) ![](https://img.shields.io/github/last-commit/andrewberty/telescope-themes) ![](https://img.shields.io/github/commit-activity/y/andrewberty/telescope-themes)
- [willsantiagomedina/themedash.nvim](https://github.com/willsantiagomedina/themedash.nvim) ![](https://img.shields.io/github/stars/willsantiagomedina/themedash.nvim) ![](https://img.shields.io/github/last-commit/willsantiagomedina/themedash.nvim) ![](https://img.shields.io/github/commit-activity/y/willsantiagomedina/themedash.nvim)
- [linrongbin16/colorbox.nvim](https://github.com/linrongbin16/colorbox.nvim) ![](https://img.shields.io/github/stars/linrongbin16/colorbox.nvim) ![](https://img.shields.io/github/last-commit/linrongbin16/colorbox.nvim) ![](https://img.shields.io/github/commit-activity/y/linrongbin16/colorbox.nvim)
- [liamrlawrence/crayons.nvim](https://github.com/liamrlawrence/crayons.nvim) ![](https://img.shields.io/github/stars/liamrlawrence/crayons.nvim) ![](https://img.shields.io/github/last-commit/liamrlawrence/crayons.nvim) ![](https://img.shields.io/github/commit-activity/y/liamrlawrence/crayons.nvim)
- [oonamo/manage-my-colors.nvim](https://github.com/oonamo/manage-my-colors.nvim) ![](https://img.shields.io/github/stars/oonamo/manage-my-colors.nvim) ![](https://img.shields.io/github/last-commit/oonamo/manage-my-colors.nvim) ![](https://img.shields.io/github/commit-activity/y/oonamo/manage-my-colors.nvim)
- [harrisonbierman/picasso.nvim](https://github.com/harrisonbierman/picasso.nvim) ![](https://img.shields.io/github/stars/harrisonbierman/picasso.nvim) ![](https://img.shields.io/github/last-commit/harrisonbierman/picasso.nvim) ![](https://img.shields.io/github/commit-activity/y/harrisonbierman/picasso.nvim)
- [kutiny/colors.nvim](https://github.com/kutiny/colors.nvim) ![](https://img.shields.io/github/stars/kutiny/colors.nvim) ![](https://img.shields.io/github/last-commit/kutiny/colors.nvim) ![](https://img.shields.io/github/commit-activity/y/kutiny/colors.nvim)
- [Araozu/colorize.nvim](https://github.com/Araozu/colorize.nvim) ![](https://img.shields.io/github/stars/Araozu/colorize.nvim) ![](https://img.shields.io/github/last-commit/Araozu/colorize.nvim) ![](https://img.shields.io/github/commit-activity/y/Araozu/colorize.nvim)
- [felipesere/darkmode.nvim](https://github.com/felipesere/darkmode.nvim) ![](https://img.shields.io/github/stars/felipesere/darkmode.nvim) ![](https://img.shields.io/github/last-commit/felipesere/darkmode.nvim) ![](https://img.shields.io/github/commit-activity/y/felipesere/darkmode.nvim)
- [marcos-venicius/tms.nvim](https://github.com/marcos-venicius/tms.nvim) ![](https://img.shields.io/github/stars/marcos-venicius/tms.nvim) ![](https://img.shields.io/github/last-commit/marcos-venicius/tms.nvim) ![](https://img.shields.io/github/commit-activity/y/marcos-venicius/tms.nvim)
- [LmanTW/themify.nvim](https://github.com/LmanTW/themify.nvim) ![](https://img.shields.io/github/stars/LmanTW/themify.nvim) ![](https://img.shields.io/github/last-commit/LmanTW/themify.nvim) ![](https://img.shields.io/github/commit-activity/y/LmanTW/themify.nvim)
- [tingey21/telescope-colorscheme-persist.nvim](https://github.com/tingey21/telescope-colorscheme-persist.nvim) ![](https://img.shields.io/github/stars/tingey21/telescope-colorscheme-persist.nvim) ![](https://img.shields.io/github/last-commit/tingey21/telescope-colorscheme-persist.nvim) ![](https://img.shields.io/github/commit-activity/y/tingey21/telescope-colorscheme-persist.nvim)
- [Diogo364/colorscheme-manager.nvim](https://github.com/Diogo364/colorscheme-manager.nvim) ![](https://img.shields.io/github/stars/Diogo364/colorscheme-manager.nvim) ![](https://img.shields.io/github/last-commit/Diogo364/colorscheme-manager.nvim) ![](https://img.shields.io/github/commit-activity/y/Diogo364/colorscheme-manager.nvim)
- [Styzex/RandTheme.nvim](https://github.com/Styzex/RandTheme.nvim) ![](https://img.shields.io/github/stars/Styzex/RandTheme.nvim) ![](https://img.shields.io/github/last-commit/Styzex/RandTheme.nvim) ![](https://img.shields.io/github/commit-activity/y/Styzex/RandTheme.nvim)
- [panghu-huang/theme-picker.nvim](https://github.com/panghu-huang/theme-picker.nvim) ![](https://img.shields.io/github/stars/panghu-huang/theme-picker.nvim) ![](https://img.shields.io/github/last-commit/panghu-huang/theme-picker.nvim) ![](https://img.shields.io/github/commit-activity/y/panghu-huang/theme-picker.nvim)
- [jdtron/randomcs.nvim](https://github.com/jdtron/randomcs.nvim) ![](https://img.shields.io/github/stars/jdtron/randomcs.nvim) ![](https://img.shields.io/github/last-commit/jdtron/randomcs.nvim) ![](https://img.shields.io/github/commit-activity/y/jdtron/randomcs.nvim)
- [MrSloth-dev/Switcheroo.nvim](https://github.com/MrSloth-dev/Switcheroo.nvim) ![](https://img.shields.io/github/stars/MrSloth-dev/Switcheroo.nvim) ![](https://img.shields.io/github/last-commit/MrSloth-dev/Switcheroo.nvim) ![](https://img.shields.io/github/commit-activity/y/MrSloth-dev/Switcheroo.nvim)
- [artyultra/colorscheme-picker.nvim](https://github.com/artyultra/colorscheme-picker.nvim) ![](https://img.shields.io/github/stars/artyultra/colorscheme-picker.nvim) ![](https://img.shields.io/github/last-commit/artyultra/colorscheme-picker.nvim) ![](https://img.shields.io/github/commit-activity/y/artyultra/colorscheme-picker.nvim)
- [vunhatchuong/themify-extras.nvim](https://github.com/vunhatchuong/themify-extras.nvim) ![](https://img.shields.io/github/stars/vunhatchuong/themify-extras.nvim) ![](https://img.shields.io/github/last-commit/vunhatchuong/themify-extras.nvim) ![](https://img.shields.io/github/commit-activity/y/vunhatchuong/themify-extras.nvim)
- [rene-hess/randomcolorscheme.nvim](https://github.com/rene-hess/randomcolorscheme.nvim) ![](https://img.shields.io/github/stars/rene-hess/randomcolorscheme.nvim) ![](https://img.shields.io/github/last-commit/rene-hess/randomcolorscheme.nvim) ![](https://img.shields.io/github/commit-activity/y/rene-hess/randomcolorscheme.nvim)
- [Sulring/suthema.nvim](https://github.com/Sulring/suthema.nvim) ![](https://img.shields.io/github/stars/Sulring/suthema.nvim) ![](https://img.shields.io/github/last-commit/Sulring/suthema.nvim) ![](https://img.shields.io/github/commit-activity/y/Sulring/suthema.nvim)
- [louriest/themeui.nvim](https://github.com/louriest/themeui.nvim) ![](https://img.shields.io/github/stars/louriest/themeui.nvim) ![](https://img.shields.io/github/last-commit/louriest/themeui.nvim) ![](https://img.shields.io/github/commit-activity/y/louriest/themeui.nvim)
- [Rimkomatic/switchscheme.nvim](https://github.com/Rimkomatic/switchscheme.nvim) ![](https://img.shields.io/github/stars/Rimkomatic/switchscheme.nvim) ![](https://img.shields.io/github/last-commit/Rimkomatic/switchscheme.nvim) ![](https://img.shields.io/github/commit-activity/y/Rimkomatic/switchscheme.nvim)
- [lokop5116/ThemeControl.nvim](https://github.com/lokop5116/ThemeControl.nvim) ![](https://img.shields.io/github/stars/lokop5116/ThemeControl.nvim) ![](https://img.shields.io/github/last-commit/lokop5116/ThemeControl.nvim) ![](https://img.shields.io/github/commit-activity/y/lokop5116/ThemeControl.nvim)
- [statiolake/colorset.nvim](https://github.com/statiolake/colorset.nvim) ![](https://img.shields.io/github/stars/statiolake/colorset.nvim) ![](https://img.shields.io/github/last-commit/statiolake/colorset.nvim) ![](https://img.shields.io/github/commit-activity/y/statiolake/colorset.nvim)
- [nishu-murmu/ThemeSwitch.nvim](https://github.com/nishu-murmu/ThemeSwitch.nvim) ![](https://img.shields.io/github/stars/nishu-murmu/ThemeSwitch.nvim) ![](https://img.shields.io/github/last-commit/nishu-murmu/ThemeSwitch.nvim) ![](https://img.shields.io/github/commit-activity/y/nishu-murmu/ThemeSwitch.nvim)
- [mdonaka/color-manager.nvim](https://github.com/mdonaka/color-manager.nvim) ![](https://img.shields.io/github/stars/mdonaka/color-manager.nvim) ![](https://img.shields.io/github/last-commit/mdonaka/color-manager.nvim) ![](https://img.shields.io/github/commit-activity/y/mdonaka/color-manager.nvim)
- [CongLuanTran/hyde-theme.nvim](https://github.com/CongLuanTran/hyde-theme.nvim) ![](https://img.shields.io/github/stars/CongLuanTran/hyde-theme.nvim) ![](https://img.shields.io/github/last-commit/CongLuanTran/hyde-theme.nvim) ![](https://img.shields.io/github/commit-activity/y/CongLuanTran/hyde-theme.nvim)
- [BillieLurk/autoScheme.nvim](https://github.com/BillieLurk/autoScheme.nvim) ![](https://img.shields.io/github/stars/BillieLurk/autoScheme.nvim) ![](https://img.shields.io/github/last-commit/BillieLurk/autoScheme.nvim) ![](https://img.shields.io/github/commit-activity/y/BillieLurk/autoScheme.nvim)
- [tahayvr/chameleon.nvim](https://github.com/tahayvr/chameleon.nvim) ![](https://img.shields.io/github/stars/tahayvr/chameleon.nvim) ![](https://img.shields.io/github/last-commit/tahayvr/chameleon.nvim) ![](https://img.shields.io/github/commit-activity/y/tahayvr/chameleon.nvim)
- [Erl-koenig/theme-hub.nvim](https://github.com/Erl-koenig/theme-hub.nvim) ![](https://img.shields.io/github/stars/Erl-koenig/theme-hub.nvim) ![](https://img.shields.io/github/last-commit/Erl-koenig/theme-hub.nvim) ![](https://img.shields.io/github/commit-activity/y/Erl-koenig/theme-hub.nvim)
- [the-mayankjha/fkthemes.nvim](https://github.com/the-mayankjha/fkthemes.nvim) ![](https://img.shields.io/github/stars/the-mayankjha/fkthemes.nvim) ![](https://img.shields.io/github/last-commit/the-mayankjha/fkthemes.nvim) ![](https://img.shields.io/github/commit-activity/y/the-mayankjha/fkthemes.nvim)
- [mavomen/raphael.nvim](https://github.com/mavomen/raphael.nvim) ![](https://img.shields.io/github/stars/mavomen/raphael.nvim) ![](https://img.shields.io/github/last-commit/mavomen/raphael.nvim) ![](https://img.shields.io/github/commit-activity/y/mavomen/raphael.nvim)
- [jkaraskiewicz/colorscheme-picker.nvim](https://github.com/jkaraskiewicz/colorscheme-picker.nvim) ![](https://img.shields.io/github/stars/jkaraskiewicz/colorscheme-picker.nvim) ![](https://img.shields.io/github/last-commit/jkaraskiewicz/colorscheme-picker.nvim) ![](https://img.shields.io/github/commit-activity/y/jkaraskiewicz/colorscheme-picker.nvim)
- [danhat1020/colorscheme-picker.nvim](https://github.com/danhat1020/colorscheme-picker.nvim) ![](https://img.shields.io/github/stars/danhat1020/colorscheme-picker.nvim) ![](https://img.shields.io/github/last-commit/danhat1020/colorscheme-picker.nvim) ![](https://img.shields.io/github/commit-activity/y/danhat1020/colorscheme-picker.nvim)
- [m4c4r0n1n/theme-switcher.nvim](https://github.com/m4c4r0n1n/theme-switcher.nvim) ![](https://img.shields.io/github/stars/m4c4r0n1n/theme-switcher.nvim) ![](https://img.shields.io/github/last-commit/m4c4r0n1n/theme-switcher.nvim) ![](https://img.shields.io/github/commit-activity/y/m4c4r0n1n/theme-switcher.nvim)
- [dangho1/theme-switcher.nvim](https://github.com/dangho1/theme-switcher.nvim) ![](https://img.shields.io/github/stars/dangho1/theme-switcher.nvim) ![](https://img.shields.io/github/last-commit/dangho1/theme-switcher.nvim) ![](https://img.shields.io/github/commit-activity/y/dangho1/theme-switcher.nvim)
- [DrKJeff16/which-colorscheme.nvim](https://github.com/DrKJeff16/which-colorscheme.nvim) ![](https://img.shields.io/github/stars/DrKJeff16/which-colorscheme.nvim) ![](https://img.shields.io/github/last-commit/DrKJeff16/which-colorscheme.nvim) ![](https://img.shields.io/github/commit-activity/y/DrKJeff16/which-colorscheme.nvim)
- [samesense/savitsky.nvim](https://github.com/samesense/savitsky.nvim) ![](https://img.shields.io/github/stars/samesense/savitsky.nvim) ![](https://img.shields.io/github/last-commit/samesense/savitsky.nvim) ![](https://img.shields.io/github/commit-activity/y/samesense/savitsky.nvim)
- [nickshiro/better-colorscheme.nvim](https://github.com/nickshiro/better-colorscheme.nvim) ![](https://img.shields.io/github/stars/nickshiro/better-colorscheme.nvim) ![](https://img.shields.io/github/last-commit/nickshiro/better-colorscheme.nvim) ![](https://img.shields.io/github/commit-activity/y/nickshiro/better-colorscheme.nvim)
- [JohnnyJumper/theme-peeper.nvim](https://github.com/JohnnyJumper/theme-peeper.nvim) ![](https://img.shields.io/github/stars/JohnnyJumper/theme-peeper.nvim) ![](https://img.shields.io/github/last-commit/JohnnyJumper/theme-peeper.nvim) ![](https://img.shields.io/github/commit-activity/y/JohnnyJumper/theme-peeper.nvim)
- [kevincfisher/nvim-themepicker](https://github.com/kevincfisher/nvim-themepicker) ![](https://img.shields.io/github/stars/kevincfisher/nvim-themepicker) ![](https://img.shields.io/github/last-commit/kevincfisher/nvim-themepicker) ![](https://img.shields.io/github/commit-activity/y/kevincfisher/nvim-themepicker)
- [spenserlee/theme-switch.nvim](https://github.com/spenserlee/theme-switch.nvim) ![](https://img.shields.io/github/stars/spenserlee/theme-switch.nvim) ![](https://img.shields.io/github/last-commit/spenserlee/theme-switch.nvim) ![](https://img.shields.io/github/commit-activity/y/spenserlee/theme-switch.nvim)
- [5ohue/nova_cs.nvim](https://github.com/5ohue/nova_cs.nvim) ![](https://img.shields.io/github/stars/5ohue/nova_cs.nvim) ![](https://img.shields.io/github/last-commit/5ohue/nova_cs.nvim) ![](https://img.shields.io/github/commit-activity/y/5ohue/nova_cs.nvim)
- [huoxj/theme.nvim](https://github.com/huoxj/theme.nvim) ![](https://img.shields.io/github/stars/huoxj/theme.nvim) ![](https://img.shields.io/github/last-commit/huoxj/theme.nvim) ![](https://img.shields.io/github/commit-activity/y/huoxj/theme.nvim)
- [benabernathy/colorcycle.nvim](https://github.com/benabernathy/colorcycle.nvim) ![](https://img.shields.io/github/stars/benabernathy/colorcycle.nvim) ![](https://img.shields.io/github/last-commit/benabernathy/colorcycle.nvim) ![](https://img.shields.io/github/commit-activity/y/benabernathy/colorcycle.nvim)
- [NasriAnis/themepick.nvim](https://github.com/NasriAnis/themepick.nvim) ![](https://img.shields.io/github/stars/NasriAnis/themepick.nvim) ![](https://img.shields.io/github/last-commit/NasriAnis/themepick.nvim) ![](https://img.shields.io/github/commit-activity/y/NasriAnis/themepick.nvim)

### Colorscheme overwrite

- [mvllow/naif.nvim](https://github.com/mvllow/naif.nvim) ![](https://img.shields.io/github/stars/mvllow/naif.nvim) ![](https://img.shields.io/github/last-commit/mvllow/naif.nvim) ![](https://img.shields.io/github/commit-activity/y/mvllow/naif.nvim)
- [JasonBoyett/Goethe.nvim](https://github.com/JasonBoyett/Goethe.nvim) ![](https://img.shields.io/github/stars/JasonBoyett/Goethe.nvim) ![](https://img.shields.io/github/last-commit/JasonBoyett/Goethe.nvim) ![](https://img.shields.io/github/commit-activity/y/JasonBoyett/Goethe.nvim)
- [3dyuval/colortweak.nvim](https://github.com/3dyuval/colortweak.nvim) ![](https://img.shields.io/github/stars/3dyuval/colortweak.nvim) ![](https://img.shields.io/github/last-commit/3dyuval/colortweak.nvim) ![](https://img.shields.io/github/commit-activity/y/3dyuval/colortweak.nvim)
- [cosmicbuffalo/tweaker.nvim](https://github.com/cosmicbuffalo/tweaker.nvim) ![](https://img.shields.io/github/stars/cosmicbuffalo/tweaker.nvim) ![](https://img.shields.io/github/last-commit/cosmicbuffalo/tweaker.nvim) ![](https://img.shields.io/github/commit-activity/y/cosmicbuffalo/tweaker.nvim)
- [AlexanderGolys/fansi.nvim](https://github.com/AlexanderGolys/fansi.nvim) ![](https://img.shields.io/github/stars/AlexanderGolys/fansi.nvim) ![](https://img.shields.io/github/last-commit/AlexanderGolys/fansi.nvim) ![](https://img.shields.io/github/commit-activity/y/AlexanderGolys/fansi.nvim)
- [SunnyTamang/converge.nvim](https://github.com/SunnyTamang/converge.nvim) ![](https://img.shields.io/github/stars/SunnyTamang/converge.nvim) ![](https://img.shields.io/github/last-commit/SunnyTamang/converge.nvim) ![](https://img.shields.io/github/commit-activity/y/SunnyTamang/converge.nvim)

### Colorscheme export

- [bhugoVilela/palette.nvim](https://github.com/bhugoVilela/palette.nvim) ![](https://img.shields.io/github/stars/bhugoVilela/palette.nvim) ![](https://img.shields.io/github/last-commit/bhugoVilela/palette.nvim) ![](https://img.shields.io/github/commit-activity/y/bhugoVilela/palette.nvim)

### Colorscheme transparent

- [GusJelly/transparent.nvim](https://github.com/GusJelly/transparent.nvim) ![](https://img.shields.io/github/stars/GusJelly/transparent.nvim) ![](https://img.shields.io/github/last-commit/GusJelly/transparent.nvim) ![](https://img.shields.io/github/commit-activity/y/GusJelly/transparent.nvim)

### Colorscheme session

- [swaits/colorsaver.nvim](https://github.com/swaits/colorsaver.nvim) ![](https://img.shields.io/github/stars/swaits/colorsaver.nvim) ![](https://img.shields.io/github/last-commit/swaits/colorsaver.nvim) ![](https://img.shields.io/github/commit-activity/y/swaits/colorsaver.nvim)

### Colorscheme file

- [mr55p-dev/color-control.nvim](https://github.com/mr55p-dev/color-control.nvim) ![](https://img.shields.io/github/stars/mr55p-dev/color-control.nvim) ![](https://img.shields.io/github/last-commit/mr55p-dev/color-control.nvim) ![](https://img.shields.io/github/commit-activity/y/mr55p-dev/color-control.nvim)

### filetype colorscheme

### Auto generate colorscheme

- [svermeulen/text-to-colorscheme](https://github.com/svermeulen/text-to-colorscheme) ![](https://img.shields.io/github/stars/svermeulen/text-to-colorscheme) ![](https://img.shields.io/github/last-commit/svermeulen/text-to-colorscheme) ![](https://img.shields.io/github/commit-activity/y/svermeulen/text-to-colorscheme)
- [JoseMM2002/walltheme.nvim](https://github.com/JoseMM2002/walltheme.nvim) ![](https://img.shields.io/github/stars/JoseMM2002/walltheme.nvim) ![](https://img.shields.io/github/last-commit/JoseMM2002/walltheme.nvim) ![](https://img.shields.io/github/commit-activity/y/JoseMM2002/walltheme.nvim)
- [daddodev/pimp.nvim](https://github.com/daddodev/pimp.nvim) ![](https://img.shields.io/github/stars/daddodev/pimp.nvim) ![](https://img.shields.io/github/last-commit/daddodev/pimp.nvim) ![](https://img.shields.io/github/commit-activity/y/daddodev/pimp.nvim)
- [jackhamilton/themester.nvim](https://github.com/jackhamilton/themester.nvim) ![](https://img.shields.io/github/stars/jackhamilton/themester.nvim) ![](https://img.shields.io/github/last-commit/jackhamilton/themester.nvim) ![](https://img.shields.io/github/commit-activity/y/jackhamilton/themester.nvim)
- [mattia-marini/silk.nvim](https://github.com/mattia-marini/silk.nvim) ![](https://img.shields.io/github/stars/mattia-marini/silk.nvim) ![](https://img.shields.io/github/last-commit/mattia-marini/silk.nvim) ![](https://img.shields.io/github/commit-activity/y/mattia-marini/silk.nvim)
- [parthbatra99/hexwitch.nvim](https://github.com/parthbatra99/hexwitch.nvim) ![](https://img.shields.io/github/stars/parthbatra99/hexwitch.nvim) ![](https://img.shields.io/github/last-commit/parthbatra99/hexwitch.nvim) ![](https://img.shields.io/github/commit-activity/y/parthbatra99/hexwitch.nvim)
- [kyza-builds/xeno.nvim](https://github.com/kyza-builds/xeno.nvim) ![](https://img.shields.io/github/stars/kyza-builds/xeno.nvim) ![](https://img.shields.io/github/last-commit/kyza-builds/xeno.nvim) ![](https://img.shields.io/github/commit-activity/y/kyza-builds/xeno.nvim)

### Colorsheme Compiler

- [paradoxical-dev/color-compiler.nvim](https://github.com/paradoxical-dev/color-compiler.nvim) ![](https://img.shields.io/github/stars/paradoxical-dev/color-compiler.nvim) ![](https://img.shields.io/github/last-commit/paradoxical-dev/color-compiler.nvim) ![](https://img.shields.io/github/commit-activity/y/paradoxical-dev/color-compiler.nvim)
- [Gnibor/chromaflow.nvim](https://github.com/Gnibor/chromaflow.nvim) ![](https://img.shields.io/github/stars/Gnibor/chromaflow.nvim) ![](https://img.shields.io/github/last-commit/Gnibor/chromaflow.nvim) ![](https://img.shields.io/github/commit-activity/y/Gnibor/chromaflow.nvim)

### Color name

- [nat-418/telescope-color-names.nvim](https://github.com/nat-418/telescope-color-names.nvim) ![](https://img.shields.io/github/stars/nat-418/telescope-color-names.nvim) ![](https://img.shields.io/github/last-commit/nat-418/telescope-color-names.nvim) ![](https://img.shields.io/github/commit-activity/y/nat-418/telescope-color-names.nvim)
- [nat-418/cmp-color-names.nvim](https://github.com/nat-418/cmp-color-names.nvim) ![](https://img.shields.io/github/stars/nat-418/cmp-color-names.nvim) ![](https://img.shields.io/github/last-commit/nat-418/cmp-color-names.nvim) ![](https://img.shields.io/github/commit-activity/y/nat-418/cmp-color-names.nvim)
- [dam9000/show-highlight.nvim](https://github.com/dam9000/show-highlight.nvim) ![](https://img.shields.io/github/stars/dam9000/show-highlight.nvim) ![](https://img.shields.io/github/last-commit/dam9000/show-highlight.nvim) ![](https://img.shields.io/github/commit-activity/y/dam9000/show-highlight.nvim)

### RGB

- [austinwilcox/hex2rgba](https://github.com/austinwilcox/hex2rgba) ![](https://img.shields.io/github/stars/austinwilcox/hex2rgba) ![](https://img.shields.io/github/last-commit/austinwilcox/hex2rgba) ![](https://img.shields.io/github/commit-activity/y/austinwilcox/hex2rgba)

### Long line highlight

- [lcheylus/overlength.nvim](https://github.com/lcheylus/overlength.nvim) ![](https://img.shields.io/github/stars/lcheylus/overlength.nvim) ![](https://img.shields.io/github/last-commit/lcheylus/overlength.nvim) ![](https://img.shields.io/github/commit-activity/y/lcheylus/overlength.nvim)
- [coconutscrack/trespass.nvim](https://github.com/coconutscrack/trespass.nvim) ![](https://img.shields.io/github/stars/coconutscrack/trespass.nvim) ![](https://img.shields.io/github/last-commit/coconutscrack/trespass.nvim) ![](https://img.shields.io/github/commit-activity/y/coconutscrack/trespass.nvim)

### Current word highlight

- [xiyaowong/nvim-cursorword](https://github.com/xiyaowong/nvim-cursorword) ![](https://img.shields.io/github/stars/xiyaowong/nvim-cursorword) ![](https://img.shields.io/github/last-commit/xiyaowong/nvim-cursorword) ![](https://img.shields.io/github/commit-activity/y/xiyaowong/nvim-cursorword)
- [nvim-mini/mini.cursorword](https://github.com/nvim-mini/mini.cursorword) ![](https://img.shields.io/github/stars/nvim-mini/mini.cursorword) ![](https://img.shields.io/github/last-commit/nvim-mini/mini.cursorword) ![](https://img.shields.io/github/commit-activity/y/nvim-mini/mini.cursorword)
- [nyngwang/murmur.lua](https://github.com/nyngwang/murmur.lua) ![](https://img.shields.io/github/stars/nyngwang/murmur.lua) ![](https://img.shields.io/github/last-commit/nyngwang/murmur.lua) ![](https://img.shields.io/github/commit-activity/y/nyngwang/murmur.lua)
- [elfenpiff/nvim-word-highlight](https://github.com/elfenpiff/nvim-word-highlight) ![](https://img.shields.io/github/stars/elfenpiff/nvim-word-highlight) ![](https://img.shields.io/github/last-commit/elfenpiff/nvim-word-highlight) ![](https://img.shields.io/github/commit-activity/y/elfenpiff/nvim-word-highlight)
- [tzachar/local-highlight.nvim](https://github.com/tzachar/local-highlight.nvim) ![](https://img.shields.io/github/stars/tzachar/local-highlight.nvim) ![](https://img.shields.io/dvoytik/hi-my-words.nvimgithub/last-commit/tzachar/local-highlight.nvim) ![](https://img.shields.io/github/commit-activity/y/tzachar/local-highlight.nvim)
- [sontungexpt/stcursorword](https://github.com/sontungexpt/stcursorword) ![](https://img.shields.io/github/stars/sontungexpt/stcursorword) ![](https://img.shields.io/github/last-commit/sontungexpt/stcursorword) ![](https://img.shields.io/github/commit-activity/y/sontungexpt/stcursorword)
- [mei28/blink-bang-word-light.nvim](https://github.com/mei28/blink-bang-word-light.nvim) ![](https://img.shields.io/github/stars/mei28/blink-bang-word-light.nvim) ![](https://img.shields.io/github/last-commit/mei28/blink-bang-word-light.nvim) ![](https://img.shields.io/github/commit-activity/y/mei28/blink-bang-word-light.nvim)
- [EmilOhlsson/highlighter.nvim](https://github.com/EmilOhlsson/highlighter.nvim) ![](https://img.shields.io/github/stars/EmilOhlsson/highlighter.nvim) ![](https://img.shields.io/github/last-commit/EmilOhlsson/highlighter.nvim) ![](https://img.shields.io/github/commit-activity/y/EmilOhlsson/highlighter.nvim)
- [utubo/hlpairs.nvim](https://github.com/utubo/hlpairs.nvim) ![](https://img.shields.io/github/stars/utubo/hlpairs.nvim) ![](https://img.shields.io/github/last-commit/utubo/hlpairs.nvim) ![](https://img.shields.io/github/commit-activity/y/utubo/hlpairs.nvim)
- [saliola/accentuate.nvim](https://github.com/saliola/accentuate.nvim) ![](https://img.shields.io/github/stars/saliola/accentuate.nvim) ![](https://img.shields.io/github/last-commit/saliola/accentuate.nvim) ![](https://img.shields.io/github/commit-activity/y/saliola/accentuate.nvim)
- [hamidi-dev/kaleidosearch.nvim](https://github.com/hamidi-dev/kaleidosearch.nvim) ![](https://img.shields.io/github/stars/hamidi-dev/kaleidosearch.nvim) ![](https://img.shields.io/github/last-commit/hamidi-dev/kaleidosearch.nvim) ![](https://img.shields.io/github/commit-activity/y/hamidi-dev/kaleidosearch.nvim)
- [g0t4/illuminate.nvim](https://github.com/g0t4/illuminate.nvim) ![](https://img.shields.io/github/stars/g0t4/illuminate.nvim) ![](https://img.shields.io/github/last-commit/g0t4/illuminate.nvim) ![](https://img.shields.io/github/commit-activity/y/g0t4/illuminate.nvim)
- [LucasGualtieri/visual-highlight.nvim](https://github.com/LucasGualtieri/visual-highlight.nvim) ![](https://img.shields.io/github/stars/LucasGualtieri/visual-highlight.nvim) ![](https://img.shields.io/github/last-commit/LucasGualtieri/visual-highlight.nvim) ![](https://img.shields.io/github/commit-activity/y/LucasGualtieri/visual-highlight.nvim)
- [lost22git/highlight-visual.nvim](https://github.com/lost22git/highlight-visual.nvim) ![](https://img.shields.io/github/stars/lost22git/highlight-visual.nvim) ![](https://img.shields.io/github/last-commit/lost22git/highlight-visual.nvim) ![](https://img.shields.io/github/commit-activity/y/lost22git/highlight-visual.nvim)
- [BaoSiZe-bot/symbol-overlay.nvim](https://github.com/BaoSiZe-bot/symbol-overlay.nvim) ![](https://img.shields.io/github/stars/BaoSiZe-bot/symbol-overlay.nvim) ![](https://img.shields.io/github/last-commit/BaoSiZe-bot/symbol-overlay.nvim) ![](https://img.shields.io/github/commit-activity/y/BaoSiZe-bot/symbol-overlay.nvim)
- [claydugo/showtime.nvim](https://github.com/claydugo/showtime.nvim) ![](https://img.shields.io/github/stars/claydugo/showtime.nvim) ![](https://img.shields.io/github/last-commit/claydugo/showtime.nvim) ![](https://img.shields.io/github/commit-activity/y/claydugo/showtime.nvim)
- [YichenShen0103/wordscope.nvim](https://github.com/YichenShen0103/wordscope.nvim) ![](https://img.shields.io/github/stars/YichenShen0103/wordscope.nvim) ![](https://img.shields.io/github/last-commit/YichenShen0103/wordscope.nvim) ![](https://img.shields.io/github/commit-activity/y/YichenShen0103/wordscope.nvim)

### Current block highlight

- [ArijanJ/sexp-highlight.nvim](https://github.com/ArijanJ/sexp-highlight.nvim) ![](https://img.shields.io/github/stars/ArijanJ/sexp-highlight.nvim) ![](https://img.shields.io/github/last-commit/ArijanJ/sexp-highlight.nvim) ![](https://img.shields.io/github/commit-activity/y/ArijanJ/sexp-highlight.nvim)
- [vhsconnect/scope-gutter.nvim](https://github.com/vhsconnect/scope-gutter.nvim) ![](https://img.shields.io/github/stars/vhsconnect/scope-gutter.nvim) ![](https://img.shields.io/github/last-commit/vhsconnect/scope-gutter.nvim) ![](https://img.shields.io/github/commit-activity/y/vhsconnect/scope-gutter.nvim)
- [qrazil/current-block.nvim](https://github.com/qrazil/current-block.nvim) ![](https://img.shields.io/github/stars/qrazil/current-block.nvim) ![](https://img.shields.io/github/last-commit/qrazil/current-block.nvim) ![](https://img.shields.io/github/commit-activity/y/qrazil/current-block.nvim)
- [mkonig/ork-o-scope.nvim](https://github.com/mkonig/ork-o-scope.nvim) ![](https://img.shields.io/github/stars/mkonig/ork-o-scope.nvim) ![](https://img.shields.io/github/last-commit/mkonig/ork-o-scope.nvim) ![](https://img.shields.io/github/commit-activity/y/mkonig/ork-o-scope.nvim)
- [wom/wombient](https://github.com/wom/wombient) ![](https://img.shields.io/github/stars/wom/wombient) ![](https://img.shields.io/github/last-commit/wom/wombient) ![](https://img.shields.io/github/commit-activity/y/wom/wombient)

### block highlight

- [nabekou29/pair-lens.nvim](https://github.com/nabekou29/pair-lens.nvim) ![](https://img.shields.io/github/stars/nabekou29/pair-lens.nvim) ![](https://img.shields.io/github/last-commit/nabekou29/pair-lens.nvim) ![](https://img.shields.io/github/commit-activity/y/nabekou29/pair-lens.nvim)

### Multiple word highlight

- [hek14/symbol-overlay.nvim](https://github.com/hek14/symbol-overlay.nvim) ![](https://img.shields.io/github/stars/hek14/symbol-overlay.nvim) ![](https://img.shields.io/github/last-commit/hek14/symbol-overlay.nvim) ![](https://img.shields.io/github/commit-activity/y/hek14/symbol-overlay.nvim)
- [dvoytik/hi-my-words.nvim](https://github.com/dvoytik/hi-my-words.nvim) ![](https://img.shields.io/github/stars/dvoytik/hi-my-words.nvim) ![](https://img.shields.io/github/last-commit/dvoytik/hi-my-words.nvim) ![](https://img.shields.io/github/commit-activity/y/dvoytik/hi-my-words.nvim)
- [Mr-LLLLL/interestingwords.nvim](https://github.com/Mr-LLLLL/interestingwords.nvim) ![](https://img.shields.io/github/stars/Mr-LLLLL/interestingwords.nvim) ![](https://img.shields.io/github/last-commit/Mr-LLLLL/interestingwords.nvim) ![](https://img.shields.io/github/commit-activity/y/Mr-LLLLL/interestingwords.nvim)
- [leisiji/interestingwords.nvim](https://github.com/leisiji/interestingwords.nvim) ![](https://img.shields.io/github/stars/leisiji/interestingwords.nvim) ![](https://img.shields.io/github/last-commit/leisiji/interestingwords.nvim) ![](https://img.shields.io/github/commit-activity/y/leisiji/interestingwords.nvim)
- [IsaacTay/chromaword.nvim](https://github.com/IsaacTay/chromaword.nvim) ![](https://img.shields.io/github/stars/IsaacTay/chromaword.nvim) ![](https://img.shields.io/github/last-commit/IsaacTay/chromaword.nvim) ![](https://img.shields.io/github/commit-activity/y/IsaacTay/chromaword.nvim)
- [dwrdx/mywords.nvim](https://github.com/dwrdx/mywords.nvim) ![](https://img.shields.io/github/stars/dwrdx/mywords.nvim) ![](https://img.shields.io/github/last-commit/dwrdx/mywords.nvim) ![](https://img.shields.io/github/commit-activity/y/dwrdx/mywords.nvim)
- [AT-AT/hlwords.nvim](https://github.com/AT-AT/hlwords.nvim) ![](https://img.shields.io/github/stars/AT-AT/hlwords.nvim) ![](https://img.shields.io/github/last-commit/AT-AT/hlwords.nvim) ![](https://img.shields.io/github/commit-activity/y/AT-AT/hlwords.nvim)
- [TheLazyCat00/buffon-colors.nvim](https://github.com/TheLazyCat00/buffon-colors.nvim) ![](https://img.shields.io/github/stars/TheLazyCat00/buffon-colors.nvim) ![](https://img.shields.io/github/last-commit/TheLazyCat00/buffon-colors.nvim) ![](https://img.shields.io/github/commit-activity/y/TheLazyCat00/buffon-colors.nvim)
- [shazow/paint.nvim](https://github.com/shazow/paint.nvim) ![](https://img.shields.io/github/stars/shazow/paint.nvim) ![](https://img.shields.io/github/last-commit/shazow/paint.nvim) ![](https://img.shields.io/github/commit-activity/y/shazow/paint.nvim)
- [hendrikyang/nvim-wordhighlighter](https://github.com/hendrikyang/nvim-wordhighlighter) ![](https://img.shields.io/github/stars/hendrikyang/nvim-wordhighlighter) ![](https://img.shields.io/github/last-commit/hendrikyang/nvim-wordhighlighter) ![](https://img.shields.io/github/commit-activity/y/hendrikyang/nvim-wordhighlighter)
- [jwu/easyhl.nvim](https://github.com/jwu/easyhl.nvim) ![](https://img.shields.io/github/stars/jwu/easyhl.nvim) ![](https://img.shields.io/github/last-commit/jwu/easyhl.nvim) ![](https://img.shields.io/github/commit-activity/y/jwu/easyhl.nvim)
- [roife/symbol-marks.nvim](https://github.com/roife/symbol-marks.nvim) ![](https://img.shields.io/github/stars/roife/symbol-marks.nvim) ![](https://img.shields.io/github/last-commit/roife/symbol-marks.nvim) ![](https://img.shields.io/github/commit-activity/y/roife/symbol-marks.nvim)
- [gagapony/highlight.nvim](https://github.com/gagapony/highlight.nvim) ![](https://img.shields.io/github/stars/gagapony/highlight.nvim) ![](https://img.shields.io/github/last-commit/gagapony/highlight.nvim) ![](https://img.shields.io/github/commit-activity/y/gagapony/highlight.nvim)
- [t0w2/multi-highlight.nvim](https://github.com/t0w2/multi-highlight.nvim) ![](https://img.shields.io/github/stars/t0w2/multi-highlight.nvim) ![](https://img.shields.io/github/last-commit/t0w2/multi-highlight.nvim) ![](https://img.shields.io/github/commit-activity/y/t0w2/multi-highlight.nvim)
- [MasterTemple/multi-highlighter.nvim](https://github.com/MasterTemple/multi-highlighter.nvim) ![](https://img.shields.io/github/stars/MasterTemple/multi-highlighter.nvim) ![](https://img.shields.io/github/last-commit/MasterTemple/multi-highlighter.nvim) ![](https://img.shields.io/github/commit-activity/y/MasterTemple/multi-highlighter.nvim)
- [pradhyu/super-highlighter.nvim](https://github.com/pradhyu/super-highlighter.nvim) ![](https://img.shields.io/github/stars/pradhyu/super-highlighter.nvim) ![](https://img.shields.io/github/last-commit/pradhyu/super-highlighter.nvim) ![](https://img.shields.io/github/commit-activity/y/pradhyu/super-highlighter.nvim)
- [Kaiser-Yang/pinhl.nvim](https://github.com/Kaiser-Yang/pinhl.nvim) ![](https://img.shields.io/github/stars/Kaiser-Yang/pinhl.nvim) ![](https://img.shields.io/github/last-commit/Kaiser-Yang/pinhl.nvim) ![](https://img.shields.io/github/commit-activity/y/Kaiser-Yang/pinhl.nvim)

### Cursor Jump highlight

- [edluffy/specs.nvim](https://github.com/edluffy/specs.nvim) ![](https://img.shields.io/github/stars/edluffy/specs.nvim) ![](https://img.shields.io/github/last-commit/edluffy/specs.nvim) ![](https://img.shields.io/github/commit-activity/y/edluffy/specs.nvim)
- [stonelasley/flare.nvim](https://github.com/stonelasley/flare.nvim) ![](https://img.shields.io/github/stars/stonelasley/flare.nvim) ![](https://img.shields.io/github/last-commit/stonelasley/flare.nvim) ![](https://img.shields.io/github/commit-activity/y/stonelasley/flare.nvim)
- [rainbowhxch/beacon.nvim](https://github.com/rainbowhxch/beacon.nvim) ![](https://img.shields.io/github/stars/rainbowhxch/beacon.nvim) ![](https://img.shields.io/github/last-commit/rainbowhxch/beacon.nvim) ![](https://img.shields.io/github/commit-activity/y/rainbowhxch/beacon.nvim)
- [mei28/luminate.nvim](https://github.com/mei28/luminate.nvim) ![](https://img.shields.io/github/stars/mei28/luminate.nvim) ![](https://img.shields.io/github/last-commit/mei28/luminate.nvim) ![](https://img.shields.io/github/commit-activity/y/mei28/luminate.nvim)
- [Aaroncantfindausername/highlight-gi.nvim](https://github.com/Aaroncantfindausername/highlight-gi.nvim) ![](https://img.shields.io/github/stars/Aaroncantfindausername/highlight-gi.nvim) ![](https://img.shields.io/github/last-commit/Aaroncantfindausername/highlight-gi.nvim) ![](https://img.shields.io/github/commit-activity/y/Aaroncantfindausername/highlight-gi.nvim)
- [kibi2/xhair.nvim](https://github.com/kibi2/xhair.nvim) ![](https://img.shields.io/github/stars/kibi2/xhair.nvim) ![](https://img.shields.io/github/last-commit/kibi2/xhair.nvim) ![](https://img.shields.io/github/commit-activity/y/kibi2/xhair.nvim)

### Variable color

- [goldos24/rainbow-variables-nvim](https://github.com/goldos24/rainbow-variables-nvim) ![](https://img.shields.io/github/stars/goldos24/rainbow-variables-nvim) ![](https://img.shields.io/github/last-commit/goldos24/rainbow-variables-nvim) ![](https://img.shields.io/github/commit-activity/y/goldos24/rainbow-variables-nvim)

### Edit highlight

### Error highlight

- [GeekMasher/securitree.nvim](https://github.com/GeekMasher/securitree.nvim) ![](https://img.shields.io/github/stars/GeekMasher/securitree.nvim) ![](https://img.shields.io/github/last-commit/GeekMasher/securitree.nvim) ![](https://img.shields.io/github/commit-activity/y/GeekMasher/securitree.nvim)

### Night Mode

- [coreyb-git/night-mode.nvim](https://github.com/coreyb-git/night-mode.nvim) ![](https://img.shields.io/github/stars/coreyb-git/night-mode.nvim) ![](https://img.shields.io/github/last-commit/coreyb-git/night-mode.nvim) ![](https://img.shields.io/github/commit-activity/y/coreyb-git/night-mode.nvim)

### Tree-sitter injection

- [getviset/viset.nvim](https://github.com/getviset/viset.nvim) ![](https://img.shields.io/github/stars/getviset/viset.nvim) ![](https://img.shields.io/github/last-commit/getviset/viset.nvim) ![](https://img.shields.io/github/commit-activity/y/getviset/viset.nvim)
- [VectorZeroAI/lang_injector.nvim](https://github.com/VectorZeroAI/lang_injector.nvim) ![](https://img.shields.io/github/stars/VectorZeroAI/lang_injector.nvim) ![](https://img.shields.io/github/last-commit/VectorZeroAI/lang_injector.nvim) ![](https://img.shields.io/github/commit-activity/y/VectorZeroAI/lang_injector.nvim)

### OSC color

- [GooseRooster/osc-colors.nvim](https://github.com/GooseRooster/osc-colors.nvim) ![](https://img.shields.io/github/stars/GooseRooster/osc-colors.nvim) ![](https://img.shields.io/github/last-commit/GooseRooster/osc-colors.nvim) ![](https://img.shields.io/github/commit-activity/y/GooseRooster/osc-colors.nvim)
