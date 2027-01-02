# Table of Contents

<!-- toc -->

- [Search](#search)
  - [Window local search](#window-local-search)
  - [Line search](#line-search)
  - [Range Search](#range-search)
  - [n/N Improvement](#nn-improvement)
  - [Current Word Search](#current-word-search)
  - [Search count](#search-count)
  - [Word Count](#word-count)
  - [Line Count](#line-count)
  - [Comment search](#comment-search)
  - [Search highlight](#search-highlight)
  - [Visual search](#visual-search)
  - [File search](#file-search)
  - [Multi-line search](#multi-line-search)
- [Replace](#replace)
  - [Rename](#rename)
  - [Replace character](#replace-character)
- [Grep](#grep)
  - [AST (Semantic search)](#ast-semantic-search)
  - [Zoket(google)](#zoketgoogle)
  - [Ripgrep](#ripgrep)
- [Select](#select)
  - [Bracket and quote](#bracket-and-quote)
  - [Region info](#region-info)
  - [expand region](#expand-region)
  - [narrowing](#narrowing)
  - [Select Number](#select-number)
  - [Multi Cursor](#multi-cursor)
  - [Incremental selection](#incremental-selection)
  - [Around select](#around-select)

<!-- tocstop -->

## Search

- [rktjmp/highlight-current-n.nvim](https://github.com/rktjmp/highlight-current-n.nvim) ![](https://img.shields.io/github/stars/rktjmp/highlight-current-n.nvim) ![](https://img.shields.io/github/last-commit/rktjmp/highlight-current-n.nvim) ![](https://img.shields.io/github/commit-activity/y/rktjmp/highlight-current-n.nvim)
- [gaborvecsei/memento.nvim](https://github.com/gaborvecsei/memento.nvim) ![](https://img.shields.io/github/stars/gaborvecsei/memento.nvim) ![](https://img.shields.io/github/last-commit/gaborvecsei/memento.nvim) ![](https://img.shields.io/github/commit-activity/y/gaborvecsei/memento.nvim)
- [VonHeikemen/searchbox.nvim](https://github.com/VonHeikemen/searchbox.nvim) ![](https://img.shields.io/github/stars/VonHeikemen/searchbox.nvim) ![](https://img.shields.io/github/last-commit/VonHeikemen/searchbox.nvim) ![](https://img.shields.io/github/commit-activity/y/VonHeikemen/searchbox.nvim)
- [ironhouzi/starlite-nvim](https://github.com/ironhouzi/starlite-nvim) ![](https://img.shields.io/github/stars/ironhouzi/starlite-nvim) ![](https://img.shields.io/github/last-commit/ironhouzi/starlite-nvim) ![](https://img.shields.io/github/commit-activity/y/ironhouzi/starlite-nvim)
- [rapan931/lasterisk.nvim](https://github.com/rapan931/lasterisk.nvim) ![](https://img.shields.io/github/stars/rapan931/lasterisk.nvim) ![](https://img.shields.io/github/last-commit/rapan931/lasterisk.nvim) ![](https://img.shields.io/github/commit-activity/y/rapan931/lasterisk.nvim)
- [rapan931/utahraptor.nvim](https://github.com/rapan931/utahraptor.nvim) ![](https://img.shields.io/github/stars/rapan931/utahraptor.nvim) ![](https://img.shields.io/github/last-commit/rapan931/utahraptor.nvim) ![](https://img.shields.io/github/commit-activity/y/rapan931/utahraptor.nvim)
- [nat-418/castabout.nvim](https://github.com/nat-418/castabout.nvim) ![](https://img.shields.io/github/stars/nat-418/castabout.nvim) ![](https://img.shields.io/github/last-commit/nat-418/castabout.nvim) ![](https://img.shields.io/github/commit-activity/y/nat-418/castabout.nvim)
- [ArnauPrat/nvim-gotoerror](https://github.com/ArnauPrat/nvim-gotoerror) ![](https://img.shields.io/github/stars/ArnauPrat/nvim-gotoerror) ![](https://img.shields.io/github/last-commit/ArnauPrat/nvim-gotoerror) ![](https://img.shields.io/github/commit-activity/y/ArnauPrat/nvim-gotoerror)
- [monaqa/modesearch.nvim](https://github.com/monaqa/modesearch.nvim) ![](https://img.shields.io/github/stars/monaqa/modesearch.nvim) ![](https://img.shields.io/github/last-commit/monaqa/modesearch.nvim) ![](https://img.shields.io/github/commit-activity/y/monaqa/modesearch.nvim)
- [MaximilianLloyd/patternvault.nvim](https://github.com/MaximilianLloyd/patternvault.nvim) ![](https://img.shields.io/github/stars/MaximilianLloyd/patternvault.nvim) ![](https://img.shields.io/github/last-commit/MaximilianLloyd/patternvault.nvim) ![](https://img.shields.io/github/commit-activity/y/MaximilianLloyd/patternvault.nvim)
- [IndianBoy42/fuzzy_slash.nvim](https://github.com/IndianBoy42/fuzzy_slash.nvim) ![](https://img.shields.io/github/stars/IndianBoy42/fuzzy_slash.nvim) ![](https://img.shields.io/github/last-commit/IndianBoy42/fuzzy_slash.nvim) ![](https://img.shields.io/github/commit-activity/y/IndianBoy42/fuzzy_slash.nvim)
- [fsantand/magnifier.nvim](https://github.com/fsantand/magnifier.nvim) ![](https://img.shields.io/github/stars/fsantand/magnifier.nvim) ![](https://img.shields.io/github/last-commit/fsantand/magnifier.nvim) ![](https://img.shields.io/github/commit-activity/y/fsantand/magnifier.nvim)
- [barklan/searchword.nvim](https://github.com/barklan/searchword.nvim) ![](https://img.shields.io/github/stars/barklan/searchword.nvim) ![](https://img.shields.io/github/last-commit/barklan/searchword.nvim) ![](https://img.shields.io/github/commit-activity/y/barklan/searchword.nvim)
- [SDGLBL/hapigo.nvim](https://github.com/SDGLBL/hapigo.nvim) ![](https://img.shields.io/github/stars/SDGLBL/hapigo.nvim) ![](https://img.shields.io/github/last-commit/SDGLBL/hapigo.nvim) ![](https://img.shields.io/github/commit-activity/y/SDGLBL/hapigo.nvim)
- [neonvoidx/search-replace.nvim](https://github.com/neonvoidx/search-replace.nvim) ![](https://img.shields.io/github/stars/neonvoidx/search-replace.nvim) ![](https://img.shields.io/github/last-commit/neonvoidx/search-replace.nvim) ![](https://img.shields.io/github/commit-activity/y/neonvoidx/search-replace.nvim)
- [kilavila/nvim-quick-search](https://github.com/kilavila/nvim-quick-search) ![](https://img.shields.io/github/stars/kilavila/nvim-quick-search) ![](https://img.shields.io/github/last-commit/kilavila/nvim-quick-search) ![](https://img.shields.io/github/commit-activity/y/kilavila/nvim-quick-search)
- [yujinyuz/vms.nvim](https://github.com/yujinyuz/vms.nvim) ![](https://img.shields.io/github/stars/yujinyuz/vms.nvim) ![](https://img.shields.io/github/last-commit/yujinyuz/vms.nvim) ![](https://img.shields.io/github/commit-activity/y/yujinyuz/vms.nvim)
- [m6vrm/svart.nvim](https://github.com/m6vrm/svart.nvim) ![](https://img.shields.io/github/stars/m6vrm/svart.nvim) ![](https://img.shields.io/github/last-commit/m6vrm/svart.nvim) ![](https://img.shields.io/github/commit-activity/y/m6vrm/svart.nvim)
- [zaucy/nos.nvim](https://github.com/zaucy/nos.nvim) ![](https://img.shields.io/github/stars/zaucy/nos.nvim) ![](https://img.shields.io/github/last-commit/zaucy/nos.nvim) ![](https://img.shields.io/github/commit-activity/y/zaucy/nos.nvim)
- [ollbx/match-list.nvim](https://github.com/ollbx/match-list.nvim) ![](https://img.shields.io/github/stars/ollbx/match-list.nvim) ![](https://img.shields.io/github/last-commit/ollbx/match-list.nvim) ![](https://img.shields.io/github/commit-activity/y/ollbx/match-list.nvim)
- [Natestah/blitzsearch.nvim](https://github.com/Natestah/blitzsearch.nvim) ![](https://img.shields.io/github/stars/Natestah/blitzsearch.nvim) ![](https://img.shields.io/github/last-commit/Natestah/blitzsearch.nvim) ![](https://img.shields.io/github/commit-activity/y/Natestah/blitzsearch.nvim)
- [andmarek/yas.nvim](https://github.com/andmarek/yas.nvim) ![](https://img.shields.io/github/stars/andmarek/yas.nvim) ![](https://img.shields.io/github/last-commit/andmarek/yas.nvim) ![](https://img.shields.io/github/commit-activity/y/andmarek/yas.nvim)
- [jwbla/search-tree.nvim](https://github.com/jwbla/search-tree.nvim) ![](https://img.shields.io/github/stars/jwbla/search-tree.nvim) ![](https://img.shields.io/github/last-commit/jwbla/search-tree.nvim) ![](https://img.shields.io/github/commit-activity/y/jwbla/search-tree.nvim)
- [teppei22/nvim-log-search](https://github.com/teppei22/nvim-log-search) ![](https://img.shields.io/github/stars/teppei22/nvim-log-search) ![](https://img.shields.io/github/last-commit/teppei22/nvim-log-search) ![](https://img.shields.io/github/commit-activity/y/teppei22/nvim-log-search)
- [xHugo21/globtrotter.nvim](https://github.com/xHugo21/globtrotter.nvim) ![](https://img.shields.io/github/stars/xHugo21/globtrotter.nvim) ![](https://img.shields.io/github/last-commit/xHugo21/globtrotter.nvim) ![](https://img.shields.io/github/commit-activity/y/xHugo21/globtrotter.nvim)
- [ericspiddev/nvim-scout](https://github.com/ericspiddev/nvim-scout) ![](https://img.shields.io/github/stars/ericspiddev/nvim-scout) ![](https://img.shields.io/github/last-commit/ericspiddev/nvim-scout) ![](https://img.shields.io/github/commit-activity/y/ericspiddev/nvim-scout)
- [maureyesdev/accio.nvim](https://github.com/maureyesdev/accio.nvim) ![](https://img.shields.io/github/stars/maureyesdev/accio.nvim) ![](https://img.shields.io/github/last-commit/maureyesdev/accio.nvim) ![](https://img.shields.io/github/commit-activity/y/maureyesdev/accio.nvim)
- [jugarpeupv/jsregex.nvim](https://github.com/jugarpeupv/jsregex.nvim) ![](https://img.shields.io/github/stars/jugarpeupv/jsregex.nvim) ![](https://img.shields.io/github/last-commit/jugarpeupv/jsregex.nvim) ![](https://img.shields.io/github/commit-activity/y/jugarpeupv/jsregex.nvim)
- [regomne/nvim-step-search.lua](https://github.com/regomne/nvim-step-search.lua) ![](https://img.shields.io/github/stars/regomne/nvim-step-search.lua) ![](https://img.shields.io/github/last-commit/regomne/nvim-step-search.lua) ![](https://img.shields.io/github/commit-activity/y/regomne/nvim-step-search.lua)
- [jwu/searchcmp.nvim](https://github.com/jwu/searchcmp.nvim) ![](https://img.shields.io/github/stars/jwu/searchcmp.nvim) ![](https://img.shields.io/github/last-commit/jwu/searchcmp.nvim) ![](https://img.shields.io/github/commit-activity/y/jwu/searchcmp.nvim)
- [sabbaghpierre/vsfind.nvim](https://github.com/sabbaghpierre/vsfind.nvim) ![](https://img.shields.io/github/stars/sabbaghpierre/vsfind.nvim) ![](https://img.shields.io/github/last-commit/sabbaghpierre/vsfind.nvim) ![](https://img.shields.io/github/commit-activity/y/sabbaghpierre/vsfind.nvim)
- [didedoshka/pcre.nvim](https://github.com/didedoshka/pcre.nvim) ![](https://img.shields.io/github/stars/didedoshka/pcre.nvim) ![](https://img.shields.io/github/last-commit/didedoshka/pcre.nvim) ![](https://img.shields.io/github/commit-activity/y/didedoshka/pcre.nvim)
- [onurcancamci/nvim-ai-search](https://github.com/onurcancamci/nvim-ai-search) ![](https://img.shields.io/github/stars/onurcancamci/nvim-ai-search) ![](https://img.shields.io/github/last-commit/onurcancamci/nvim-ai-search) ![](https://img.shields.io/github/commit-activity/y/onurcancamci/nvim-ai-search)

### Window local search

- [xiaoqixian/winlocal-search.nvim](https://github.com/xiaoqixian/winlocal-search.nvim) ![](https://img.shields.io/github/stars/xiaoqixian/winlocal-search.nvim) ![](https://img.shields.io/github/last-commit/xiaoqixian/winlocal-search.nvim) ![](https://img.shields.io/github/commit-activity/y/xiaoqixian/winlocal-search.nvim)

### Line search

- [neanias/telescope-lines.nvim](https://github.com/neanias/telescope-lines.nvim) ![](https://img.shields.io/github/stars/neanias/telescope-lines.nvim) ![](https://img.shields.io/github/last-commit/neanias/telescope-lines.nvim) ![](https://img.shields.io/github/commit-activity/y/neanias/telescope-lines.nvim)
- [jtroo/telescope-buffer-extract](https://github.com/jtroo/telescope-buffer-extract) ![](https://img.shields.io/github/stars/jtroo/telescope-buffer-extract) ![](https://img.shields.io/github/last-commit/jtroo/telescope-buffer-extract) ![](https://img.shields.io/github/commit-activity/y/jtroo/telescope-buffer-extract)
- [jkhas8/linefinder.nvim](https://github.com/jkhas8/linefinder.nvim) ![](https://img.shields.io/github/stars/jkhas8/linefinder.nvim) ![](https://img.shields.io/github/last-commit/jkhas8/linefinder.nvim) ![](https://img.shields.io/github/commit-activity/y/jkhas8/linefinder.nvim)

### Range Search

- [Ajnasz/nvim-rfind](https://github.com/Ajnasz/nvim-rfind) ![](https://img.shields.io/github/stars/Ajnasz/nvim-rfind) ![](https://img.shields.io/github/last-commit/Ajnasz/nvim-rfind) ![](https://img.shields.io/github/commit-activity/y/Ajnasz/nvim-rfind)

### n/N Improvement

- [shiradofu/nice-scroll.nvim](https://github.com/shiradofu/nice-scroll.nvim) ![](https://img.shields.io/github/stars/shiradofu/nice-scroll.nvim) ![](https://img.shields.io/github/last-commit/shiradofu/nice-scroll.nvim) ![](https://img.shields.io/github/commit-activity/y/shiradofu/nice-scroll.nvim)
- [ivyl/bling.nvim](https://github.com/ivyl/bling.nvim) ![](https://img.shields.io/github/stars/ivyl/bling.nvim) ![](https://img.shields.io/github/last-commit/ivyl/bling.nvim) ![](https://img.shields.io/github/commit-activity/y/ivyl/bling.nvim)
- [liamvdvyver/smarten.nvim](https://github.com/liamvdvyver/smarten.nvim) ![](https://img.shields.io/github/stars/liamvdvyver/smarten.nvim) ![](https://img.shields.io/github/last-commit/liamvdvyver/smarten.nvim) ![](https://img.shields.io/github/commit-activity/y/liamvdvyver/smarten.nvim)

### Current Word Search

- [loqusion/star.nvim](https://github.com/loqusion/star.nvim) ![](https://img.shields.io/github/stars/loqusion/star.nvim) ![](https://img.shields.io/github/last-commit/loqusion/star.nvim) ![](https://img.shields.io/github/commit-activity/y/loqusion/star.nvim)
- [fmillone/lsp-highlight.nvim](https://github.com/fmillone/lsp-highlight.nvim) ![](https://img.shields.io/github/stars/fmillone/lsp-highlight.nvim) ![](https://img.shields.io/github/last-commit/fmillone/lsp-highlight.nvim) ![](https://img.shields.io/github/commit-activity/y/fmillone/lsp-highlight.nvim)
- [Axlefublr/lupa.nvim](https://github.com/Axlefublr/lupa.nvim) ![](https://img.shields.io/github/stars/Axlefublr/lupa.nvim) ![](https://img.shields.io/github/last-commit/Axlefublr/lupa.nvim) ![](https://img.shields.io/github/commit-activity/y/Axlefublr/lupa.nvim)
- [JefferyBoy/keyword_search.nvim](https://github.com/JefferyBoy/keyword_search.nvim) ![](https://img.shields.io/github/stars/JefferyBoy/keyword_search.nvim) ![](https://img.shields.io/github/last-commit/JefferyBoy/keyword_search.nvim) ![](https://img.shields.io/github/commit-activity/y/JefferyBoy/keyword_search.nvim)
- [yuki-yano/asterisk.nvim](https://github.com/yuki-yano/asterisk.nvim) ![](https://img.shields.io/github/stars/yuki-yano/asterisk.nvim) ![](https://img.shields.io/github/last-commit/yuki-yano/asterisk.nvim) ![](https://img.shields.io/github/commit-activity/y/yuki-yano/asterisk.nvim)
- [liuwankang/f_find.nvim](https://github.com/liuwankang/f_find.nvim) ![](https://img.shields.io/github/stars/liuwankang/f_find.nvim) ![](https://img.shields.io/github/last-commit/liuwankang/f_find.nvim) ![](https://img.shields.io/github/commit-activity/y/liuwankang/f_find.nvim)
- [lth-go/nvim-asterisk](https://github.com/lth-go/nvim-asterisk) ![](https://img.shields.io/github/stars/lth-go/nvim-asterisk) ![](https://img.shields.io/github/last-commit/lth-go/nvim-asterisk) ![](https://img.shields.io/github/commit-activity/y/lth-go/nvim-asterisk)

### Search count

- [kevinhwang91/nvim-hlslens](https://github.com/kevinhwang91/nvim-hlslens) ![](https://img.shields.io/github/stars/kevinhwang91/nvim-hlslens) ![](https://img.shields.io/github/last-commit/kevinhwang91/nvim-hlslens) ![](https://img.shields.io/github/commit-activity/y/kevinhwang91/nvim-hlslens)
- [rapan931/bistahieversor.nvim](https://github.com/rapan931/bistahieversor.nvim) ![](https://img.shields.io/github/stars/rapan931/bistahieversor.nvim) ![](https://img.shields.io/github/last-commit/rapan931/bistahieversor.nvim) ![](https://img.shields.io/github/commit-activity/y/rapan931/bistahieversor.nvim)
- [softglitch/nvim-search-count-at-cursor](https://github.com/softglitch/nvim-search-count-at-cursor) ![](https://img.shields.io/github/stars/softglitch/nvim-search-count-at-cursor) ![](https://img.shields.io/github/last-commit/softglitch/nvim-search-count-at-cursor) ![](https://img.shields.io/github/commit-activity/y/softglitch/nvim-search-count-at-cursor)

### Word Count

- [skwee357/nvim-prose](https://github.com/skwee357/nvim-prose) ![](https://img.shields.io/github/stars/skwee357/nvim-prose) ![](https://img.shields.io/github/last-commit/skwee357/nvim-prose) ![](https://img.shields.io/github/commit-activity/y/skwee357/nvim-prose)
- [backdround/improved-search.nvim](https://github.com/backdround/improved-search.nvim) ![](https://img.shields.io/github/stars/backdround/improved-search.nvim) ![](https://img.shields.io/github/last-commit/backdround/improved-search.nvim) ![](https://img.shields.io/github/commit-activity/y/backdround/improved-search.nvim)
- [soryu-ryouji/nvim-ccount.lua](https://github.com/soryu-ryouji/nvim-ccount.lua) ![](https://img.shields.io/github/stars/soryu-ryouji/nvim-ccount.lua) ![](https://img.shields.io/github/last-commit/soryu-ryouji/nvim-ccount.lua) ![](https://img.shields.io/github/commit-activity/y/soryu-ryouji/nvim-ccount.lua)
- [Ullreich/wordcount.nvim](https://github.com/Ullreich/wordcount.nvim) ![](https://img.shields.io/github/stars/Ullreich/wordcount.nvim) ![](https://img.shields.io/github/last-commit/Ullreich/wordcount.nvim) ![](https://img.shields.io/github/commit-activity/y/Ullreich/wordcount.nvim)
- [kghose/lekha.nvim](https://github.com/kghose/lekha.nvim) ![](https://img.shields.io/github/stars/kghose/lekha.nvim) ![](https://img.shields.io/github/last-commit/kghose/lekha.nvim) ![](https://img.shields.io/github/commit-activity/y/kghose/lekha.nvim)
- [mig-ael/charcount.nvim](https://github.com/mig-ael/charcount.nvim) ![](https://img.shields.io/github/stars/mig-ael/charcount.nvim) ![](https://img.shields.io/github/last-commit/mig-ael/charcount.nvim) ![](https://img.shields.io/github/commit-activity/y/mig-ael/charcount.nvim)
- [cxwx/wordCountZh.nvim](https://github.com/cxwx/wordCountZh.nvim) ![](https://img.shields.io/github/stars/cxwx/wordCountZh.nvim) ![](https://img.shields.io/github/last-commit/cxwx/wordCountZh.nvim) ![](https://img.shields.io/github/commit-activity/y/cxwx/wordCountZh.nvim)
- [nazozokc/wordcount.nvim](https://github.com/nazozokc/wordcount.nvim) ![](https://img.shields.io/github/stars/nazozokc/wordcount.nvim) ![](https://img.shields.io/github/last-commit/nazozokc/wordcount.nvim) ![](https://img.shields.io/github/commit-activity/y/nazozokc/wordcount.nvim)

### Line Count

- [TuTaRdrgZ/ft_count_lines.nvim](https://github.com/TuTaRdrgZ/ft_count_lines.nvim) ![](https://img.shields.io/github/stars/TuTaRdrgZ/ft_count_lines.nvim) ![](https://img.shields.io/github/last-commit/TuTaRdrgZ/ft_count_lines.nvim) ![](https://img.shields.io/github/commit-activity/y/TuTaRdrgZ/ft_count_lines.nvim)
- [gcanoxl/cloc.nvim](https://github.com/gcanoxl/cloc.nvim) ![](https://img.shields.io/github/stars/gcanoxl/cloc.nvim) ![](https://img.shields.io/github/last-commit/gcanoxl/cloc.nvim) ![](https://img.shields.io/github/commit-activity/y/gcanoxl/cloc.nvim)

### Comment search

- [ram02z/dev-comments.nvim](https://github.com/ram02z/dev-comments.nvim) ![](https://img.shields.io/github/stars/ram02z/dev-comments.nvim) ![](https://img.shields.io/github/last-commit/ram02z/dev-comments.nvim) ![](https://img.shields.io/github/commit-activity/y/ram02z/dev-comments.nvim)

### Search highlight

- [nvimdev/hlsearch.nvim](https://github.com/nvimdev/hlsearch.nvim) ![](https://img.shields.io/github/stars/nvimdev/hlsearch.nvim) ![](https://img.shields.io/github/last-commit/nvimdev/hlsearch.nvim) ![](https://img.shields.io/github/commit-activity/y/nvimdev/hlsearch.nvim)
- [asiryk/auto-hlsearch.nvim](https://github.com/asiryk/auto-hlsearch.nvim) ![](https://img.shields.io/github/stars/asiryk/auto-hlsearch.nvim) ![](https://img.shields.io/github/last-commit/asiryk/auto-hlsearch.nvim) ![](https://img.shields.io/github/commit-activity/y/asiryk/auto-hlsearch.nvim)
- [sahltedx/timed-highlight.nvim](https://github.com/sahltedx/timed-highlight.nvim) ![](https://img.shields.io/github/stars/sahltedx/timed-highlight.nvim) ![](https://img.shields.io/github/last-commit/sahltedx/timed-highlight.nvim) ![](https://img.shields.io/github/commit-activity/y/sahltedx/timed-highlight.nvim)
- [am2b/stardust.nvim](https://github.com/am2b/stardust.nvim) ![](https://img.shields.io/github/stars/am2b/stardust.nvim) ![](https://img.shields.io/github/last-commit/am2b/stardust.nvim) ![](https://img.shields.io/github/commit-activity/y/am2b/stardust.nvim)
- [Euro20179/find-highlight.nvim](https://github.com/Euro20179/find-highlight.nvim) ![](https://img.shields.io/github/stars/Euro20179/find-highlight.nvim) ![](https://img.shields.io/github/last-commit/Euro20179/find-highlight.nvim) ![](https://img.shields.io/github/commit-activity/y/Euro20179/find-highlight.nvim)
- [mhiro2/pinwords.nvim](https://github.com/mhiro2/pinwords.nvim) ![](https://img.shields.io/github/stars/mhiro2/pinwords.nvim) ![](https://img.shields.io/github/last-commit/mhiro2/pinwords.nvim) ![](https://img.shields.io/github/commit-activity/y/mhiro2/pinwords.nvim)
- [tummetott/smart-hlsearch.nvim](https://github.com/tummetott/smart-hlsearch.nvim) ![](https://img.shields.io/github/stars/tummetott/smart-hlsearch.nvim) ![](https://img.shields.io/github/last-commit/tummetott/smart-hlsearch.nvim) ![](https://img.shields.io/github/commit-activity/y/tummetott/smart-hlsearch.nvim)
- [WKDSteve/spotlight.nvim](https://github.com/WKDSteve/spotlight.nvim) ![](https://img.shields.io/github/stars/WKDSteve/spotlight.nvim) ![](https://img.shields.io/github/last-commit/WKDSteve/spotlight.nvim) ![](https://img.shields.io/github/commit-activity/y/WKDSteve/spotlight.nvim)
- [JefferyBoy/search_highlight.nvim](https://github.com/JefferyBoy/search_highlight.nvim) ![](https://img.shields.io/github/stars/JefferyBoy/search_highlight.nvim) ![](https://img.shields.io/github/last-commit/JefferyBoy/search_highlight.nvim) ![](https://img.shields.io/github/commit-activity/y/JefferyBoy/search_highlight.nvim)

### Visual search

- [bagohart/search-in-visual-selection.nvim](https://github.com/bagohart/search-in-visual-selection.nvim) ![](https://img.shields.io/github/stars/bagohart/search-in-visual-selection.nvim) ![](https://img.shields.io/github/last-commit/bagohart/search-in-visual-selection.nvim) ![](https://img.shields.io/github/commit-activity/y/bagohart/search-in-visual-selection.nvim)

### File search

- [CTNOriginals/findfiles.nvim](https://github.com/CTNOriginals/findfiles.nvim) ![](https://img.shields.io/github/stars/CTNOriginals/findfiles.nvim) ![](https://img.shields.io/github/last-commit/CTNOriginals/findfiles.nvim) ![](https://img.shields.io/github/commit-activity/y/CTNOriginals/findfiles.nvim)
- [fdschmidt93/telescope-corrode.nvim](https://github.com/fdschmidt93/telescope-corrode.nvim) ![](https://img.shields.io/github/stars/fdschmidt93/telescope-corrode.nvim) ![](https://img.shields.io/github/last-commit/fdschmidt93/telescope-corrode.nvim) ![](https://img.shields.io/github/commit-activity/y/fdschmidt93/telescope-corrode.nvim)
- [ALPHAvibe/telescope-find-file-vibes.nvim](https://github.com/ALPHAvibe/telescope-find-file-vibes.nvim) ![](https://img.shields.io/github/stars/ALPHAvibe/telescope-find-file-vibes.nvim) ![](https://img.shields.io/github/last-commit/ALPHAvibe/telescope-find-file-vibes.nvim) ![](https://img.shields.io/github/commit-activity/y/ALPHAvibe/telescope-find-file-vibes.nvim)
- [dtormoen/neural-open.nvim](https://github.com/dtormoen/neural-open.nvim) ![](https://img.shields.io/github/stars/dtormoen/neural-open.nvim) ![](https://img.shields.io/github/last-commit/dtormoen/neural-open.nvim) ![](https://img.shields.io/github/commit-activity/y/dtormoen/neural-open.nvim)
- [Punity122333/snipe.nvim](https://github.com/Punity122333/snipe.nvim) ![](https://img.shields.io/github/stars/Punity122333/snipe.nvim) ![](https://img.shields.io/github/last-commit/Punity122333/snipe.nvim) ![](https://img.shields.io/github/commit-activity/y/Punity122333/snipe.nvim)
- [sbradl/matching-file.nvim](https://github.com/sbradl/matching-file.nvim) ![](https://img.shields.io/github/stars/sbradl/matching-file.nvim) ![](https://img.shields.io/github/last-commit/sbradl/matching-file.nvim) ![](https://img.shields.io/github/commit-activity/y/sbradl/matching-file.nvim)
- [zitrocode/spot.nvim](https://github.com/zitrocode/spot.nvim) ![](https://img.shields.io/github/stars/zitrocode/spot.nvim) ![](https://img.shields.io/github/last-commit/zitrocode/spot.nvim) ![](https://img.shields.io/github/commit-activity/y/zitrocode/spot.nvim)
- [err0r500/scoped.nvim](https://github.com/err0r500/scoped.nvim) ![](https://img.shields.io/github/stars/err0r500/scoped.nvim) ![](https://img.shields.io/github/last-commit/err0r500/scoped.nvim) ![](https://img.shields.io/github/commit-activity/y/err0r500/scoped.nvim)
- [446r/nvim-quick-finder](https://github.com/446r/nvim-quick-finder) ![](https://img.shields.io/github/stars/446r/nvim-quick-finder) ![](https://img.shields.io/github/last-commit/446r/nvim-quick-finder) ![](https://img.shields.io/github/commit-activity/y/446r/nvim-quick-finder)
- [446r/nvim-fd](https://github.com/446r/nvim-fd) ![](https://img.shields.io/github/stars/446r/nvim-fd) ![](https://img.shields.io/github/last-commit/446r/nvim-fd) ![](https://img.shields.io/github/commit-activity/y/446r/nvim-fd)
- [lararosekelley/recoll.nvim](https://github.com/lararosekelley/recoll.nvim) ![](https://img.shields.io/github/stars/lararosekelley/recoll.nvim) ![](https://img.shields.io/github/last-commit/lararosekelley/recoll.nvim) ![](https://img.shields.io/github/commit-activity/y/lararosekelley/recoll.nvim)
- [sashazjukov/neo-tree-filter](https://github.com/sashazjukov/neo-tree-filter) ![](https://img.shields.io/github/stars/sashazjukov/neo-tree-filter) ![](https://img.shields.io/github/last-commit/sashazjukov/neo-tree-filter) ![](https://img.shields.io/github/commit-activity/y/sashazjukov/neo-tree-filter)
- [yogeshdhamija/editable-file-search.nvim](https://github.com/yogeshdhamija/editable-file-search.nvim) ![](https://img.shields.io/github/stars/yogeshdhamija/editable-file-search.nvim) ![](https://img.shields.io/github/last-commit/yogeshdhamija/editable-file-search.nvim) ![](https://img.shields.io/github/commit-activity/y/yogeshdhamija/editable-file-search.nvim)
- [sergii-dudar/deps-explorer.nvim](https://github.com/sergii-dudar/deps-explorer.nvim) ![](https://img.shields.io/github/stars/sergii-dudar/deps-explorer.nvim) ![](https://img.shields.io/github/last-commit/sergii-dudar/deps-explorer.nvim) ![](https://img.shields.io/github/commit-activity/y/sergii-dudar/deps-explorer.nvim)

### Multi-line search

- [Chiarandini/wrapsearch.nvim](https://github.com/Chiarandini/wrapsearch.nvim) ![](https://img.shields.io/github/stars/Chiarandini/wrapsearch.nvim) ![](https://img.shields.io/github/last-commit/Chiarandini/wrapsearch.nvim) ![](https://img.shields.io/github/commit-activity/y/Chiarandini/wrapsearch.nvim)

## Replace

- [cshuaimin/ssr.nvim](https://github.com/cshuaimin/ssr.nvim) ![](https://img.shields.io/github/stars/cshuaimin/ssr.nvim) ![](https://img.shields.io/github/last-commit/cshuaimin/ssr.nvim) ![](https://img.shields.io/github/commit-activity/y/cshuaimin/ssr.nvim)
- [filipdutescu/renamer.nvim](https://github.com/filipdutescu/renamer.nvim) ![](https://img.shields.io/github/stars/filipdutescu/renamer.nvim) ![](https://img.shields.io/github/last-commit/filipdutescu/renamer.nvim) ![](https://img.shields.io/github/commit-activity/y/filipdutescu/renamer.nvim)
- [Blackmorse/buffersed.nvim](https://github.com/Blackmorse/buffersed.nvim) ![](https://img.shields.io/github/stars/Blackmorse/buffersed.nvim) ![](https://img.shields.io/github/last-commit/Blackmorse/buffersed.nvim) ![](https://img.shields.io/github/commit-activity/y/Blackmorse/buffersed.nvim)
- [ray-x/sad.nvim](https://github.com/ray-x/sad.nvim) ![](https://img.shields.io/github/stars/ray-x/sad.nvim) ![](https://img.shields.io/github/last-commit/ray-x/sad.nvim) ![](https://img.shields.io/github/commit-activity/y/ray-x/sad.nvim)
- [roobert/search-replace.nvim](https://github.com/roobert/search-replace.nvim) ![](https://img.shields.io/github/stars/roobert/search-replace.nvim) ![](https://img.shields.io/github/last-commit/roobert/search-replace.nvim) ![](https://img.shields.io/github/commit-activity/y/roobert/search-replace.nvim)
- [s1n7ax/nvim-search-and-replace](https://github.com/s1n7ax/nvim-search-and-replace) ![](https://img.shields.io/github/stars/s1n7ax/nvim-search-and-replace) ![](https://img.shields.io/github/last-commit/s1n7ax/nvim-search-and-replace) ![](https://img.shields.io/github/commit-activity/y/s1n7ax/nvim-search-and-replace)
- [mihaicristianfarcas/nvim-search-and-replace](https://github.com/mihaicristianfarcas/nvim-search-and-replace) ![](https://img.shields.io/github/stars/mihaicristianfarcas/nvim-search-and-replace) ![](https://img.shields.io/github/last-commit/mihaicristianfarcas/nvim-search-and-replace) ![](https://img.shields.io/github/commit-activity/y/mihaicristianfarcas/nvim-search-and-replace)
- [lucaspellegrinelli/rip.nvim](https://github.com/lucaspellegrinelli/rip.nvim) ![](https://img.shields.io/github/stars/lucaspellegrinelli/rip.nvim) ![](https://img.shields.io/github/last-commit/lucaspellegrinelli/rip.nvim) ![](https://img.shields.io/github/commit-activity/y/lucaspellegrinelli/rip.nvim)
- [AckslD/muren.nvim](https://github.com/AckslD/muren.nvim) ![](https://img.shields.io/github/stars/AckslD/muren.nvim) ![](https://img.shields.io/github/last-commit/AckslD/muren.nvim) ![](https://img.shields.io/github/commit-activity/y/AckslD/muren.nvim)
- [deponian/nvim-scalpelua](https://github.com/deponian/nvim-scalpelua) ![](https://img.shields.io/github/stars/deponian/nvim-scalpelua) ![](https://img.shields.io/github/last-commit/deponian/nvim-scalpelua) ![](https://img.shields.io/github/commit-activity/y/deponian/nvim-scalpelua)
- [dikkadev/quicksub.nvim](https://github.com/dikkadev/quicksub.nvim) ![](https://img.shields.io/github/stars/dikkadev/quicksub.nvim) ![](https://img.shields.io/github/last-commit/dikkadev/quicksub.nvim) ![](https://img.shields.io/github/commit-activity/y/dikkadev/quicksub.nvim)
- [14096/nvim-replace](https://github.com/14096/nvim-replace) ![](https://img.shields.io/github/stars/14096/nvim-replace) ![](https://img.shields.io/github/last-commit/14096/nvim-replace) ![](https://img.shields.io/github/commit-activity/y/14096/nvim-replace)
- [ctimmins96/fnr.nvim](https://github.com/ctimmins96/fnr.nvim) ![](https://img.shields.io/github/stars/ctimmins96/fnr.nvim) ![](https://img.shields.io/github/last-commit/ctimmins96/fnr.nvim) ![](https://img.shields.io/github/commit-activity/y/ctimmins96/fnr.nvim)
- [wassimk/scalpel.nvim](https://github.com/wassimk/scalpel.nvim) ![](https://img.shields.io/github/stars/wassimk/scalpel.nvim) ![](https://img.shields.io/github/last-commit/wassimk/scalpel.nvim) ![](https://img.shields.io/github/commit-activity/y/wassimk/scalpel.nvim)
- [chrisgrieser/nvim-rip-substitute](https://github.com/chrisgrieser/nvim-rip-substitute) ![](https://img.shields.io/github/stars/chrisgrieser/nvim-rip-substitute) ![](https://img.shields.io/github/last-commit/chrisgrieser/nvim-rip-substitute) ![](https://img.shields.io/github/commit-activity/y/chrisgrieser/nvim-rip-substitute)
- [bbbkbc/find-replace.nvim](https://github.com/bbbkbc/find-replace.nvim) ![](https://img.shields.io/github/stars/bbbkbc/find-replace.nvim) ![](https://img.shields.io/github/last-commit/bbbkbc/find-replace.nvim) ![](https://img.shields.io/github/commit-activity/y/bbbkbc/find-replace.nvim)
- [Async10/nvim-keepcase](https://github.com/Async10/nvim-keepcase) ![](https://img.shields.io/github/stars/Async10/nvim-keepcase) ![](https://img.shields.io/github/last-commit/Async10/nvim-keepcase) ![](https://img.shields.io/github/commit-activity/y/Async10/nvim-keepcase)
- [mt-shihab26/sr.nvim](https://github.com/mt-shihab26/sr.nvim) ![](https://img.shields.io/github/stars/mt-shihab26/sr.nvim) ![](https://img.shields.io/github/last-commit/mt-shihab26/sr.nvim) ![](https://img.shields.io/github/commit-activity/y/mt-shihab26/sr.nvim)
- [vi013t/dragonfly.nvim](https://github.com/vi013t/dragonfly.nvim) ![](https://img.shields.io/github/stars/vi013t/dragonfly.nvim) ![](https://img.shields.io/github/last-commit/vi013t/dragonfly.nvim) ![](https://img.shields.io/github/commit-activity/y/vi013t/dragonfly.nvim)
- [randybits/easyedit.nvim](https://github.com/randybits/easyedit.nvim) ![](https://img.shields.io/github/stars/randybits/easyedit.nvim) ![](https://img.shields.io/github/last-commit/randybits/easyedit.nvim) ![](https://img.shields.io/github/commit-activity/y/randybits/easyedit.nvim)
- [Airbag65/slurp.nvim](https://github.com/Airbag65/slurp.nvim) ![](https://img.shields.io/github/stars/Airbag65/slurp.nvim) ![](https://img.shields.io/github/last-commit/Airbag65/slurp.nvim) ![](https://img.shields.io/github/commit-activity/y/Airbag65/slurp.nvim)
- [mahyarmirrashed/search-and-replace.nvim](https://github.com/mahyarmirrashed/search-and-replace.nvim) ![](https://img.shields.io/github/stars/mahyarmirrashed/search-and-replace.nvim) ![](https://img.shields.io/github/last-commit/mahyarmirrashed/search-and-replace.nvim) ![](https://img.shields.io/github/commit-activity/y/mahyarmirrashed/search-and-replace.nvim)
- [vigneshbalan-mvgs/nvim-ripreplace](https://github.com/vigneshbalan-mvgs/nvim-ripreplace) ![](https://img.shields.io/github/stars/vigneshbalan-mvgs/nvim-ripreplace) ![](https://img.shields.io/github/last-commit/vigneshbalan-mvgs/nvim-ripreplace) ![](https://img.shields.io/github/commit-activity/y/vigneshbalan-mvgs/nvim-ripreplace)
- [utkayd/wherewolf.nvim](https://github.com/utkayd/wherewolf.nvim) ![](https://img.shields.io/github/stars/utkayd/wherewolf.nvim) ![](https://img.shields.io/github/last-commit/utkayd/wherewolf.nvim) ![](https://img.shields.io/github/commit-activity/y/utkayd/wherewolf.nvim)
- [TobiasLaross/find-replace.nvim](https://github.com/TobiasLaross/find-replace.nvim) ![](https://img.shields.io/github/stars/TobiasLaross/find-replace.nvim) ![](https://img.shields.io/github/last-commit/TobiasLaross/find-replace.nvim) ![](https://img.shields.io/github/commit-activity/y/TobiasLaross/find-replace.nvim)
- [ankushbhagats/match.nvim](https://github.com/ankushbhagats/match.nvim) ![](https://img.shields.io/github/stars/ankushbhagats/match.nvim) ![](https://img.shields.io/github/last-commit/ankushbhagats/match.nvim) ![](https://img.shields.io/github/commit-activity/y/ankushbhagats/match.nvim)
- [Jason-Bai/search-replace.nvim](https://github.com/Jason-Bai/search-replace.nvim) ![](https://img.shields.io/github/stars/Jason-Bai/search-replace.nvim) ![](https://img.shields.io/github/last-commit/Jason-Bai/search-replace.nvim) ![](https://img.shields.io/github/commit-activity/y/Jason-Bai/search-replace.nvim)
- [mosheavni/search-replace.nvim](https://github.com/mosheavni/search-replace.nvim) ![](https://img.shields.io/github/stars/mosheavni/search-replace.nvim) ![](https://img.shields.io/github/last-commit/mosheavni/search-replace.nvim) ![](https://img.shields.io/github/commit-activity/y/mosheavni/search-replace.nvim)
- [dantevazquez/one-replace.nvim](https://github.com/dantevazquez/one-replace.nvim) ![](https://img.shields.io/github/stars/dantevazquez/one-replace.nvim) ![](https://img.shields.io/github/last-commit/dantevazquez/one-replace.nvim) ![](https://img.shields.io/github/commit-activity/y/dantevazquez/one-replace.nvim)
- [gagath/nvim-replayce](https://github.com/gagath/nvim-replayce) ![](https://img.shields.io/github/stars/gagath/nvim-replayce) ![](https://img.shields.io/github/last-commit/gagath/nvim-replayce) ![](https://img.shields.io/github/commit-activity/y/gagath/nvim-replayce)
- [modulomedito/rookie_enhance_telescope.nvim](https://github.com/modulomedito/rookie_enhance_telescope.nvim) ![](https://img.shields.io/github/stars/modulomedito/rookie_enhance_telescope.nvim) ![](https://img.shields.io/github/last-commit/modulomedito/rookie_enhance_telescope.nvim) ![](https://img.shields.io/github/commit-activity/y/modulomedito/rookie_enhance_telescope.nvim)
- [yukimemi/autoreplacer.nvim](https://github.com/yukimemi/autoreplacer.nvim) ![](https://img.shields.io/github/stars/yukimemi/autoreplacer.nvim) ![](https://img.shields.io/github/last-commit/yukimemi/autoreplacer.nvim) ![](https://img.shields.io/github/commit-activity/y/yukimemi/autoreplacer.nvim)
- [erayack/live-sub.nvim](https://github.com/erayack/live-sub.nvim) ![](https://img.shields.io/github/stars/erayack/live-sub.nvim) ![](https://img.shields.io/github/last-commit/erayack/live-sub.nvim) ![](https://img.shields.io/github/commit-activity/y/erayack/live-sub.nvim)
- [imdevan/page-replace.nvim](https://github.com/imdevan/page-replace.nvim) ![](https://img.shields.io/github/stars/imdevan/page-replace.nvim) ![](https://img.shields.io/github/last-commit/imdevan/page-replace.nvim) ![](https://img.shields.io/github/commit-activity/y/imdevan/page-replace.nvim)
- [Foxinio/search-replace.nvim](https://github.com/Foxinio/search-replace.nvim) ![](https://img.shields.io/github/stars/Foxinio/search-replace.nvim) ![](https://img.shields.io/github/last-commit/Foxinio/search-replace.nvim) ![](https://img.shields.io/github/commit-activity/y/Foxinio/search-replace.nvim)
- [hungnguyen1503/nvim-vscode-search-replace](https://github.com/hungnguyen1503/nvim-vscode-search-replace) ![](https://img.shields.io/github/stars/hungnguyen1503/nvim-vscode-search-replace) ![](https://img.shields.io/github/last-commit/hungnguyen1503/nvim-vscode-search-replace) ![](https://img.shields.io/github/commit-activity/y/hungnguyen1503/nvim-vscode-search-replace)
- [rashedInt32/switcheroo.nvim](https://github.com/rashedInt32/switcheroo.nvim) ![](https://img.shields.io/github/stars/rashedInt32/switcheroo.nvim) ![](https://img.shields.io/github/last-commit/rashedInt32/switcheroo.nvim) ![](https://img.shields.io/github/commit-activity/y/rashedInt32/switcheroo.nvim)
- [harila/search-replace.nvim](https://github.com/harila/search-replace.nvim) ![](https://img.shields.io/github/stars/harila/search-replace.nvim) ![](https://img.shields.io/github/last-commit/harila/search-replace.nvim) ![](https://img.shields.io/github/commit-activity/y/harila/search-replace.nvim)
- [heggrik/search-replace.nvim](https://github.com/heggrik/search-replace.nvim) ![](https://img.shields.io/github/stars/heggrik/search-replace.nvim) ![](https://img.shields.io/github/last-commit/heggrik/search-replace.nvim) ![](https://img.shields.io/github/commit-activity/y/heggrik/search-replace.nvim)
- [tea-baron/replacement.nvim](https://github.com/tea-baron/replacement.nvim) ![](https://img.shields.io/github/stars/tea-baron/replacement.nvim) ![](https://img.shields.io/github/last-commit/tea-baron/replacement.nvim) ![](https://img.shields.io/github/commit-activity/y/tea-baron/replacement.nvim)

### Rename

- [seasonalmatcha/symbol-renamer.nvim](https://github.com/seasonalmatcha/symbol-renamer.nvim) ![](https://img.shields.io/github/stars/seasonalmatcha/symbol-renamer.nvim) ![](https://img.shields.io/github/last-commit/seasonalmatcha/symbol-renamer.nvim) ![](https://img.shields.io/github/commit-activity/y/seasonalmatcha/symbol-renamer.nvim)
- [mei28/instant-rename.nvim](https://github.com/mei28/instant-rename.nvim) ![](https://img.shields.io/github/stars/mei28/instant-rename.nvim) ![](https://img.shields.io/github/last-commit/mei28/instant-rename.nvim) ![](https://img.shields.io/github/commit-activity/y/mei28/instant-rename.nvim)
- [tunachip/casket.nvim](https://github.com/tunachip/casket.nvim) ![](https://img.shields.io/github/stars/tunachip/casket.nvim) ![](https://img.shields.io/github/last-commit/tunachip/casket.nvim) ![](https://img.shields.io/github/commit-activity/y/tunachip/casket.nvim)
- [AlexPhoenix42/rename-in-scoop.nvim](https://github.com/AlexPhoenix42/rename-in-scoop.nvim) ![](https://img.shields.io/github/stars/AlexPhoenix42/rename-in-scoop.nvim) ![](https://img.shields.io/github/last-commit/AlexPhoenix42/rename-in-scoop.nvim) ![](https://img.shields.io/github/commit-activity/y/AlexPhoenix42/rename-in-scoop.nvim)
- [petergs/symbe.nvim](https://github.com/petergs/symbe.nvim) ![](https://img.shields.io/github/stars/petergs/symbe.nvim) ![](https://img.shields.io/github/last-commit/petergs/symbe.nvim) ![](https://img.shields.io/github/commit-activity/y/petergs/symbe.nvim)

### Replace character

- [gi8lino/cleantext.nvim](https://github.com/gi8lino/cleantext.nvim) ![](https://img.shields.io/github/stars/gi8lino/cleantext.nvim) ![](https://img.shields.io/github/last-commit/gi8lino/cleantext.nvim) ![](https://img.shields.io/github/commit-activity/y/gi8lino/cleantext.nvim)

## Grep

- [axieax/urlview.nvim](https://github.com/axieax/urlview.nvim) ![](https://img.shields.io/github/stars/axieax/urlview.nvim) ![](https://img.shields.io/github/last-commit/axieax/urlview.nvim) ![](https://img.shields.io/github/commit-activity/y/axieax/urlview.nvim)
- [nvim-pack/nvim-spectre](https://github.com/nvim-pack/nvim-spectre) ![](https://img.shields.io/github/stars/nvim-pack/nvim-spectre) ![](https://img.shields.io/github/last-commit/nvim-pack/nvim-spectre) ![](https://img.shields.io/github/commit-activity/y/nvim-pack/nvim-spectre)
- [lmenou/qfunleashed.nvim](https://github.com/lmenou/qfunleashed.nvim) ![](https://img.shields.io/github/stars/lmenou/qfunleashed.nvim) ![](https://img.shields.io/github/last-commit/lmenou/qfunleashed.nvim) ![](https://img.shields.io/github/commit-activity/y/lmenou/qfunleashed.nvim)
- [nathanmsmith/livegrep.nvim](https://github.com/nathanmsmith/livegrep.nvim) ![](https://img.shields.io/github/stars/nathanmsmith/livegrep.nvim) ![](https://img.shields.io/github/last-commit/nathanmsmith/livegrep.nvim) ![](https://img.shields.io/github/commit-activity/y/nathanmsmith/livegrep.nvim)
- [wwcd/nvim-ack](https://github.com/wwcd/nvim-ack) ![](https://img.shields.io/github/stars/wwcd/nvim-ack) ![](https://img.shields.io/github/last-commit/wwcd/nvim-ack) ![](https://img.shields.io/github/commit-activity/y/wwcd/nvim-ack)
- [princejoogie/dir-telescope.nvim](https://github.com/princejoogie/dir-telescope.nvim) ![](https://img.shields.io/github/stars/princejoogie/dir-telescope.nvim) ![](https://img.shields.io/github/last-commit/princejoogie/dir-telescope.nvim) ![](https://img.shields.io/github/commit-activity/y/princejoogie/dir-telescope.nvim)
- [smilovanovic/telescope-search-dir-picker.nvim](https://github.com/smilovanovic/telescope-search-dir-picker.nvim) ![](https://img.shields.io/github/stars/smilovanovic/telescope-search-dir-picker.nvim) ![](https://img.shields.io/github/last-commit/smilovanovic/telescope-search-dir-picker.nvim) ![](https://img.shields.io/github/commit-activity/y/smilovanovic/telescope-search-dir-picker.nvim)
- [molecule-man/telescope-menufacture](https://github.com/molecule-man/telescope-menufacture) ![](https://img.shields.io/github/stars/molecule-man/telescope-menufacture) ![](https://img.shields.io/github/last-commit/molecule-man/telescope-menufacture) ![](https://img.shields.io/github/commit-activity/y/molecule-man/telescope-menufacture)
- [brookhong/telescope-pathogen.nvim](https://github.com/brookhong/telescope-pathogen.nvim) ![](https://img.shields.io/github/stars/brookhong/telescope-pathogen.nvim) ![](https://img.shields.io/github/last-commit/brookhong/telescope-pathogen.nvim) ![](https://img.shields.io/github/commit-activity/y/brookhong/telescope-pathogen.nvim)
- [fdschmidt93/telescope-egrepify.nvim](https://github.com/fdschmidt93/telescope-egrepify.nvim) ![](https://img.shields.io/github/stars/fdschmidt93/telescope-egrepify.nvim) ![](https://img.shields.io/github/last-commit/fdschmidt93/telescope-egrepify.nvim) ![](https://img.shields.io/github/commit-activity/y/fdschmidt93/telescope-egrepify.nvim)
- [napisani/nvim-search-rules](https://github.com/napisani/nvim-search-rules) ![](https://img.shields.io/github/stars/napisani/nvim-search-rules) ![](https://img.shields.io/github/last-commit/napisani/nvim-search-rules) ![](https://img.shields.io/github/commit-activity/y/napisani/nvim-search-rules)
- [mertzt89/grep-op.nvim](https://github.com/mertzt89/grep-op.nvim) ![](https://img.shields.io/github/stars/mertzt89/grep-op.nvim) ![](https://img.shields.io/github/last-commit/mertzt89/grep-op.nvim) ![](https://img.shields.io/github/commit-activity/y/mertzt89/grep-op.nvim)
- [SalOrak/whaler.nvim](https://github.com/SalOrak/whaler.nvim) ![](https://img.shields.io/github/stars/SalOrak/whaler.nvim) ![](https://img.shields.io/github/last-commit/SalOrak/whaler.nvim) ![](https://img.shields.io/github/commit-activity/y/SalOrak/whaler.nvim)
- [Sharonex/grape.nvim](https://github.com/Sharonex/grape.nvim) ![](https://img.shields.io/github/stars/Sharonex/grape.nvim) ![](https://img.shields.io/github/last-commit/Sharonex/grape.nvim) ![](https://img.shields.io/github/commit-activity/y/Sharonex/grape.nvim)
- [mangelozzi/rgflow.nvim](https://github.com/mangelozzi/rgflow.nvim) ![](https://img.shields.io/github/stars/mangelozzi/rgflow.nvim) ![](https://img.shields.io/github/last-commit/mangelozzi/rgflow.nvim) ![](https://img.shields.io/github/commit-activity/y/mangelozzi/rgflow.nvim)
- [ctfrancia/locate.nvim](https://github.com/ctfrancia/locate.nvim) ![](https://img.shields.io/github/stars/ctfrancia/locate.nvim) ![](https://img.shields.io/github/last-commit/ctfrancia/locate.nvim) ![](https://img.shields.io/github/commit-activity/y/ctfrancia/locate.nvim)
- [P4Cu/ctrlsf-ui.nvim](https://github.com/P4Cu/ctrlsf-ui.nvim) ![](https://img.shields.io/github/stars/P4Cu/ctrlsf-ui.nvim) ![](https://img.shields.io/github/last-commit/P4Cu/ctrlsf-ui.nvim) ![](https://img.shields.io/github/commit-activity/y/P4Cu/ctrlsf-ui.nvim)
- [cristy-the-one/es.nvim](https://github.com/cristy-the-one/es.nvim) ![](https://img.shields.io/github/stars/cristy-the-one/es.nvim) ![](https://img.shields.io/github/last-commit/cristy-the-one/es.nvim) ![](https://img.shields.io/github/commit-activity/y/cristy-the-one/es.nvim)
- [gklodfox/fox-grep.nvim](https://github.com/gklodfox/fox-grep.nvim) ![](https://img.shields.io/github/stars/gklodfox/fox-grep.nvim) ![](https://img.shields.io/github/last-commit/gklodfox/fox-grep.nvim) ![](https://img.shields.io/github/commit-activity/y/gklodfox/fox-grep.nvim)
- [allcentury/telescope_csearch.nvim](https://github.com/allcentury/telescope_csearch.nvim) ![](https://img.shields.io/github/stars/allcentury/telescope_csearch.nvim) ![](https://img.shields.io/github/last-commit/allcentury/telescope_csearch.nvim) ![](https://img.shields.io/github/commit-activity/y/allcentury/telescope_csearch.nvim)
- [wsdjeg/flygrep.nvim](https://github.com/wsdjeg/flygrep.nvim) ![](https://img.shields.io/github/stars/wsdjeg/flygrep.nvim) ![](https://img.shields.io/github/last-commit/wsdjeg/flygrep.nvim) ![](https://img.shields.io/github/commit-activity/y/wsdjeg/flygrep.nvim)
- [hsk-kr/licovim.nvim](https://github.com/hsk-kr/licovim.nvim) ![](https://img.shields.io/github/stars/hsk-kr/licovim.nvim) ![](https://img.shields.io/github/last-commit/hsk-kr/licovim.nvim) ![](https://img.shields.io/github/commit-activity/y/hsk-kr/licovim.nvim)
- [happy663/telescope-livegrep-history.nvim](https://github.com/happy663/telescope-livegrep-history.nvim) ![](https://img.shields.io/github/stars/happy663/telescope-livegrep-history.nvim) ![](https://img.shields.io/github/last-commit/happy663/telescope-livegrep-history.nvim) ![](https://img.shields.io/github/commit-activity/y/happy663/telescope-livegrep-history.nvim)
- [MagerlinC/vsearch.nvim](https://github.com/MagerlinC/vsearch.nvim) ![](https://img.shields.io/github/stars/MagerlinC/vsearch.nvim) ![](https://img.shields.io/github/last-commit/MagerlinC/vsearch.nvim) ![](https://img.shields.io/github/commit-activity/y/MagerlinC/vsearch.nvim)
- [jborkowski/telescope-inflect.nvim](https://github.com/jborkowski/telescope-inflect.nvim) ![](https://img.shields.io/github/stars/jborkowski/telescope-inflect.nvim) ![](https://img.shields.io/github/last-commit/jborkowski/telescope-inflect.nvim) ![](https://img.shields.io/github/commit-activity/y/jborkowski/telescope-inflect.nvim)
- [elanmed/rg-glob-builder.nvim](https://github.com/elanmed/rg-glob-builder.nvim) ![](https://img.shields.io/github/stars/elanmed/rg-glob-builder.nvim) ![](https://img.shields.io/github/last-commit/elanmed/rg-glob-builder.nvim) ![](https://img.shields.io/github/commit-activity/y/elanmed/rg-glob-builder.nvim)
- [stuckinsnow/rg-lua.nvim](https://github.com/stuckinsnow/rg-lua.nvim) ![](https://img.shields.io/github/stars/stuckinsnow/rg-lua.nvim) ![](https://img.shields.io/github/last-commit/stuckinsnow/rg-lua.nvim) ![](https://img.shields.io/github/commit-activity/y/stuckinsnow/rg-lua.nvim)
- [mtkld/rxgrep.nvim](https://github.com/mtkld/rxgrep.nvim) ![](https://img.shields.io/github/stars/mtkld/rxgrep.nvim) ![](https://img.shields.io/github/last-commit/mtkld/rxgrep.nvim) ![](https://img.shields.io/github/commit-activity/y/mtkld/rxgrep.nvim)
- [Saverio976/telescope-cross-live-grep.nvim](https://github.com/Saverio976/telescope-cross-live-grep.nvim) ![](https://img.shields.io/github/stars/Saverio976/telescope-cross-live-grep.nvim) ![](https://img.shields.io/github/last-commit/Saverio976/telescope-cross-live-grep.nvim) ![](https://img.shields.io/github/commit-activity/y/Saverio976/telescope-cross-live-grep.nvim)
- [naughie/rg-fancy.nvim](https://github.com/naughie/rg-fancy.nvim) ![](https://img.shields.io/github/stars/naughie/rg-fancy.nvim) ![](https://img.shields.io/github/last-commit/naughie/rg-fancy.nvim) ![](https://img.shields.io/github/commit-activity/y/naughie/rg-fancy.nvim)
- [aiya000/nvim-just-stay-search](https://github.com/aiya000/nvim-just-stay-search) ![](https://img.shields.io/github/stars/aiya000/nvim-just-stay-search) ![](https://img.shields.io/github/last-commit/aiya000/nvim-just-stay-search) ![](https://img.shields.io/github/commit-activity/y/aiya000/nvim-just-stay-search)
- [nvim-telescope/telescope-live-grep-args.nvim](https://github.com/nvim-telescope/telescope-live-grep-args.nvim) ![](https://img.shields.io/github/stars/nvim-telescope/telescope-live-grep-args.nvim) ![](https://img.shields.io/github/last-commit/nvim-telescope/telescope-live-grep-args.nvim) ![](https://img.shields.io/github/commit-activity/y/nvim-telescope/telescope-live-grep-args.nvim)
- [thenbe/telescope-glob.nvim](https://github.com/thenbe/telescope-glob.nvim) ![](https://img.shields.io/github/stars/thenbe/telescope-glob.nvim) ![](https://img.shields.io/github/last-commit/thenbe/telescope-glob.nvim) ![](https://img.shields.io/github/commit-activity/y/thenbe/telescope-glob.nvim)
- [ALPHAvibe/telescope-grep-vibes.nvim](https://github.com/ALPHAvibe/telescope-grep-vibes.nvim) ![](https://img.shields.io/github/stars/ALPHAvibe/telescope-grep-vibes.nvim) ![](https://img.shields.io/github/last-commit/ALPHAvibe/telescope-grep-vibes.nvim) ![](https://img.shields.io/github/commit-activity/y/ALPHAvibe/telescope-grep-vibes.nvim)
- [elanmed/rg-far.nvim](https://github.com/elanmed/rg-far.nvim) ![](https://img.shields.io/github/stars/elanmed/rg-far.nvim) ![](https://img.shields.io/github/last-commit/elanmed/rg-far.nvim) ![](https://img.shields.io/github/commit-activity/y/elanmed/rg-far.nvim)
- [ashwinp88/egrep.nvim](https://github.com/ashwinp88/egrep.nvim) ![](https://img.shields.io/github/stars/ashwinp88/egrep.nvim) ![](https://img.shields.io/github/last-commit/ashwinp88/egrep.nvim) ![](https://img.shields.io/github/commit-activity/y/ashwinp88/egrep.nvim)
- [naranyala/ag_filepicker.nvim](https://github.com/naranyala/ag_filepicker.nvim) ![](https://img.shields.io/github/stars/naranyala/ag_filepicker.nvim) ![](https://img.shields.io/github/last-commit/naranyala/ag_filepicker.nvim) ![](https://img.shields.io/github/commit-activity/y/naranyala/ag_filepicker.nvim)
- [bravoecho/brook.nvim](https://github.com/bravoecho/brook.nvim) ![](https://img.shields.io/github/stars/bravoecho/brook.nvim) ![](https://img.shields.io/github/last-commit/bravoecho/brook.nvim) ![](https://img.shields.io/github/commit-activity/y/bravoecho/brook.nvim)
- [mistgc/grp.nvim](https://github.com/mistgc/grp.nvim) ![](https://img.shields.io/github/stars/mistgc/grp.nvim) ![](https://img.shields.io/github/last-commit/mistgc/grp.nvim) ![](https://img.shields.io/github/commit-activity/y/mistgc/grp.nvim)
- [nick-orton/token-grep.nvim](https://github.com/nick-orton/token-grep.nvim) ![](https://img.shields.io/github/stars/nick-orton/token-grep.nvim) ![](https://img.shields.io/github/last-commit/nick-orton/token-grep.nvim) ![](https://img.shields.io/github/commit-activity/y/nick-orton/token-grep.nvim)
- [drop-stones/grepscope.nvim](https://github.com/drop-stones/grepscope.nvim) ![](https://img.shields.io/github/stars/drop-stones/grepscope.nvim) ![](https://img.shields.io/github/last-commit/drop-stones/grepscope.nvim) ![](https://img.shields.io/github/commit-activity/y/drop-stones/grepscope.nvim)
- [CoderLambert/lazy-project-search.nvim](https://github.com/CoderLambert/lazy-project-search.nvim) ![](https://img.shields.io/github/stars/CoderLambert/lazy-project-search.nvim) ![](https://img.shields.io/github/last-commit/CoderLambert/lazy-project-search.nvim) ![](https://img.shields.io/github/commit-activity/y/CoderLambert/lazy-project-search.nvim)
- [ginkohub/markit.nvim](https://github.com/ginkohub/markit.nvim) ![](https://img.shields.io/github/stars/ginkohub/markit.nvim) ![](https://img.shields.io/github/last-commit/ginkohub/markit.nvim) ![](https://img.shields.io/github/commit-activity/y/ginkohub/markit.nvim)
- [modulomedito/rookie_rg.nvim](https://github.com/modulomedito/rookie_rg.nvim) ![](https://img.shields.io/github/stars/modulomedito/rookie_rg.nvim) ![](https://img.shields.io/github/last-commit/modulomedito/rookie_rg.nvim) ![](https://img.shields.io/github/commit-activity/y/modulomedito/rookie_rg.nvim)
- [446r/nvim-rg](https://github.com/446r/nvim-rg) ![](https://img.shields.io/github/stars/446r/nvim-rg) ![](https://img.shields.io/github/last-commit/446r/nvim-rg) ![](https://img.shields.io/github/commit-activity/y/446r/nvim-rg)
- [tumillanino/semgrep.nvim](https://github.com/tumillanino/semgrep.nvim) ![](https://img.shields.io/github/stars/tumillanino/semgrep.nvim) ![](https://img.shields.io/github/last-commit/tumillanino/semgrep.nvim) ![](https://img.shields.io/github/commit-activity/y/tumillanino/semgrep.nvim)
- [jwu/gsearch.nvim](https://github.com/jwu/gsearch.nvim) ![](https://img.shields.io/github/stars/jwu/gsearch.nvim) ![](https://img.shields.io/github/last-commit/jwu/gsearch.nvim) ![](https://img.shields.io/github/commit-activity/y/jwu/gsearch.nvim)
- [JohnKingKong/globular-telescope.nvim](https://github.com/JohnKingKong/globular-telescope.nvim) ![](https://img.shields.io/github/stars/JohnKingKong/globular-telescope.nvim) ![](https://img.shields.io/github/last-commit/JohnKingKong/globular-telescope.nvim) ![](https://img.shields.io/github/commit-activity/y/JohnKingKong/globular-telescope.nvim)
- [AlexandrosAlexiou/sakuin.nvim](https://github.com/AlexandrosAlexiou/sakuin.nvim) ![](https://img.shields.io/github/stars/AlexandrosAlexiou/sakuin.nvim) ![](https://img.shields.io/github/last-commit/AlexandrosAlexiou/sakuin.nvim) ![](https://img.shields.io/github/commit-activity/y/AlexandrosAlexiou/sakuin.nvim)
- [sh1Nome/mini-pick-tgrep.nvim](https://github.com/sh1Nome/mini-pick-tgrep.nvim) ![](https://img.shields.io/github/stars/sh1Nome/mini-pick-tgrep.nvim) ![](https://img.shields.io/github/last-commit/sh1Nome/mini-pick-tgrep.nvim) ![](https://img.shields.io/github/commit-activity/y/sh1Nome/mini-pick-tgrep.nvim)
- [hood/trig.nvim](https://github.com/hood/trig.nvim) ![](https://img.shields.io/github/stars/hood/trig.nvim) ![](https://img.shields.io/github/last-commit/hood/trig.nvim) ![](https://img.shields.io/github/commit-activity/y/hood/trig.nvim)
- [4thwithme/ss.nvim](https://github.com/4thwithme/ss.nvim) ![](https://img.shields.io/github/stars/4thwithme/ss.nvim) ![](https://img.shields.io/github/last-commit/4thwithme/ss.nvim) ![](https://img.shields.io/github/commit-activity/y/4thwithme/ss.nvim)

### AST (Semantic search)

- [Marskey/telescope-sg](https://github.com/Marskey/telescope-sg) ![](https://img.shields.io/github/stars/Marskey/telescope-sg) ![](https://img.shields.io/github/last-commit/Marskey/telescope-sg) ![](https://img.shields.io/github/commit-activity/y/Marskey/telescope-sg)
- [ray-x/telescope-ast-grep.nvim](https://github.com/ray-x/telescope-ast-grep.nvim) ![](https://img.shields.io/github/stars/ray-x/telescope-ast-grep.nvim) ![](https://img.shields.io/github/last-commit/ray-x/telescope-ast-grep.nvim) ![](https://img.shields.io/github/commit-activity/y/ray-x/telescope-ast-grep.nvim)
- [l3-h6/nSearch.nvim](https://github.com/l3-h6/nSearch.nvim) ![](https://img.shields.io/github/stars/l3-h6/nSearch.nvim) ![](https://img.shields.io/github/last-commit/l3-h6/nSearch.nvim) ![](https://img.shields.io/github/commit-activity/y/l3-h6/nSearch.nvim)
- [newtoallofthis123/goated.nvim](https://github.com/newtoallofthis123/goated.nvim) ![](https://img.shields.io/github/stars/newtoallofthis123/goated.nvim) ![](https://img.shields.io/github/last-commit/newtoallofthis123/goated.nvim) ![](https://img.shields.io/github/commit-activity/y/newtoallofthis123/goated.nvim)
- [dk949/ast-search.nvim](https://github.com/dk949/ast-search.nvim) ![](https://img.shields.io/github/stars/dk949/ast-search.nvim) ![](https://img.shields.io/github/last-commit/dk949/ast-search.nvim) ![](https://img.shields.io/github/commit-activity/y/dk949/ast-search.nvim)
- [KyleKing/codanna.nvim](https://github.com/KyleKing/codanna.nvim) ![](https://img.shields.io/github/stars/KyleKing/codanna.nvim) ![](https://img.shields.io/github/last-commit/KyleKing/codanna.nvim) ![](https://img.shields.io/github/commit-activity/y/KyleKing/codanna.nvim)
- [ryanmab/onoma.nvim](https://github.com/ryanmab/onoma.nvim) ![](https://img.shields.io/github/stars/ryanmab/onoma.nvim) ![](https://img.shields.io/github/last-commit/ryanmab/onoma.nvim) ![](https://img.shields.io/github/commit-activity/y/ryanmab/onoma.nvim)
- [anaypurohit0907/sem-search.nvim](https://github.com/anaypurohit0907/sem-search.nvim) ![](https://img.shields.io/github/stars/anaypurohit0907/sem-search.nvim) ![](https://img.shields.io/github/last-commit/anaypurohit0907/sem-search.nvim) ![](https://img.shields.io/github/commit-activity/y/anaypurohit0907/sem-search.nvim)
- [martintrojer/vecgrep.nvim](https://github.com/martintrojer/vecgrep.nvim) ![](https://img.shields.io/github/stars/martintrojer/vecgrep.nvim) ![](https://img.shields.io/github/last-commit/martintrojer/vecgrep.nvim) ![](https://img.shields.io/github/commit-activity/y/martintrojer/vecgrep.nvim)
- [valentynkit/jev.nvim](https://github.com/valentynkit/jev.nvim) ![](https://img.shields.io/github/stars/valentynkit/jev.nvim) ![](https://img.shields.io/github/last-commit/valentynkit/jev.nvim) ![](https://img.shields.io/github/commit-activity/y/valentynkit/jev.nvim)
- [crafts69guy/cocoindex.nvim](https://github.com/crafts69guy/cocoindex.nvim) ![](https://img.shields.io/github/stars/crafts69guy/cocoindex.nvim) ![](https://img.shields.io/github/last-commit/crafts69guy/cocoindex.nvim) ![](https://img.shields.io/github/commit-activity/y/crafts69guy/cocoindex.nvim)
- [FoamScience/m2v.nvim](https://github.com/FoamScience/m2v.nvim) ![](https://img.shields.io/github/stars/FoamScience/m2v.nvim) ![](https://img.shields.io/github/last-commit/FoamScience/m2v.nvim) ![](https://img.shields.io/github/commit-activity/y/FoamScience/m2v.nvim)
- [makefunstuff/semantic-grep.nvim](https://github.com/makefunstuff/semantic-grep.nvim) ![](https://img.shields.io/github/stars/makefunstuff/semantic-grep.nvim) ![](https://img.shields.io/github/last-commit/makefunstuff/semantic-grep.nvim) ![](https://img.shields.io/github/commit-activity/y/makefunstuff/semantic-grep.nvim)
- [nenesekai/semantic-find.nvim](https://github.com/nenesekai/semantic-find.nvim) ![](https://img.shields.io/github/stars/nenesekai/semantic-find.nvim) ![](https://img.shields.io/github/last-commit/nenesekai/semantic-find.nvim) ![](https://img.shields.io/github/commit-activity/y/nenesekai/semantic-find.nvim)

### Zoket(google)

- [kentzhang-geek/zoekt.nvim](https://github.com/kentzhang-geek/zoekt.nvim) ![](https://img.shields.io/github/stars/kentzhang-geek/zoekt.nvim) ![](https://img.shields.io/github/last-commit/kentzhang-geek/zoekt.nvim) ![](https://img.shields.io/github/commit-activity/y/kentzhang-geek/zoekt.nvim)
- [jupblb/zoekt.nvim](https://github.com/jupblb/zoekt.nvim) ![](https://img.shields.io/github/stars/jupblb/zoekt.nvim) ![](https://img.shields.io/github/last-commit/jupblb/zoekt.nvim) ![](https://img.shields.io/github/commit-activity/y/jupblb/zoekt.nvim)

### Ripgrep

- [xXAbieGamingXx/myrg.nvim](https://github.com/xXAbieGamingXx/myrg.nvim) ![](https://img.shields.io/github/stars/xXAbieGamingXx/myrg.nvim) ![](https://img.shields.io/github/last-commit/xXAbieGamingXx/myrg.nvim) ![](https://img.shields.io/github/commit-activity/y/xXAbieGamingXx/myrg.nvim)
- [bash-mobarmeg/rgx.nvim](https://github.com/bash-mobarmeg/rgx.nvim) ![](https://img.shields.io/github/stars/bash-mobarmeg/rgx.nvim) ![](https://img.shields.io/github/last-commit/bash-mobarmeg/rgx.nvim) ![](https://img.shields.io/github/commit-activity/y/bash-mobarmeg/rgx.nvim)
- [lfreixial/better-fzf.nvim](https://github.com/lfreixial/better-fzf.nvim) ![](https://img.shields.io/github/stars/lfreixial/better-fzf.nvim) ![](https://img.shields.io/github/last-commit/lfreixial/better-fzf.nvim) ![](https://img.shields.io/github/commit-activity/y/lfreixial/better-fzf.nvim)
- [bryanmcnulty/nvim-rga](https://github.com/bryanmcnulty/nvim-rga) ![](https://img.shields.io/github/stars/bryanmcnulty/nvim-rga) ![](https://img.shields.io/github/last-commit/bryanmcnulty/nvim-rga) ![](https://img.shields.io/github/commit-activity/y/bryanmcnulty/nvim-rga)

## Select

- [Dkendal/nvim-treeclimber](https://github.com/Dkendal/nvim-treeclimber) ![](https://img.shields.io/github/stars/Dkendal/nvim-treeclimber) ![](https://img.shields.io/github/last-commit/Dkendal/nvim-treeclimber) ![](https://img.shields.io/github/commit-activity/y/Dkendal/nvim-treeclimber)
- [m-gail/escape.nvim](https://github.com/m-gail/escape.nvim) ![](https://img.shields.io/github/stars/m-gail/escape.nvim) ![](https://img.shields.io/github/last-commit/m-gail/escape.nvim) ![](https://img.shields.io/github/commit-activity/y/m-gail/escape.nvim)
- [karim-hammami/selector.nvim](https://github.com/karim-hammami/selector.nvim) ![](https://img.shields.io/github/stars/karim-hammami/selector.nvim) ![](https://img.shields.io/github/last-commit/karim-hammami/selector.nvim) ![](https://img.shields.io/github/commit-activity/y/karim-hammami/selector.nvim)
- [yowcow/partial.nvim](https://github.com/yowcow/partial.nvim) ![](https://img.shields.io/github/stars/yowcow/partial.nvim) ![](https://img.shields.io/github/last-commit/yowcow/partial.nvim) ![](https://img.shields.io/github/commit-activity/y/yowcow/partial.nvim)
- [vanaigr/motion.nvim](https://github.com/vanaigr/motion.nvim) ![](https://img.shields.io/github/stars/vanaigr/motion.nvim) ![](https://img.shields.io/github/last-commit/vanaigr/motion.nvim) ![](https://img.shields.io/github/commit-activity/y/vanaigr/motion.nvim)
- [Goose97/rearrange.nvim](https://github.com/Goose97/rearrange.nvim) ![](https://img.shields.io/github/stars/Goose97/rearrange.nvim) ![](https://img.shields.io/github/last-commit/Goose97/rearrange.nvim) ![](https://img.shields.io/github/commit-activity/y/Goose97/rearrange.nvim)
- [Yinameah/nvim-gvhist](https://github.com/Yinameah/nvim-gvhist) ![](https://img.shields.io/github/stars/Yinameah/nvim-gvhist) ![](https://img.shields.io/github/last-commit/Yinameah/nvim-gvhist) ![](https://img.shields.io/github/commit-activity/y/Yinameah/nvim-gvhist)
- [Morass/repo-grepo.nvim](https://github.com/Morass/repo-grepo.nvim) ![](https://img.shields.io/github/stars/Morass/repo-grepo.nvim) ![](https://img.shields.io/github/last-commit/Morass/repo-grepo.nvim) ![](https://img.shields.io/github/commit-activity/y/Morass/repo-grepo.nvim)
- [sdkitagawa/visor.nvim](https://github.com/sdkitagawa/visor.nvim) ![](https://img.shields.io/github/stars/sdkitagawa/visor.nvim) ![](https://img.shields.io/github/last-commit/sdkitagawa/visor.nvim) ![](https://img.shields.io/github/commit-activity/y/sdkitagawa/visor.nvim)

### Bracket and quote

- [EdgardoArriagada/vaquero-shoot.nvim](https://github.com/EdgardoArriagada/vaquero-shoot.nvim) ![](https://img.shields.io/github/stars/EdgardoArriagada/vaquero-shoot.nvim) ![](https://img.shields.io/github/last-commit/EdgardoArriagada/vaquero-shoot.nvim) ![](https://img.shields.io/github/commit-activity/y/EdgardoArriagada/vaquero-shoot.nvim)

### Region info

- [gadkadosh/vimsum.nvim](https://github.com/gadkadosh/vimsum.nvim) ![](https://img.shields.io/github/stars/gadkadosh/vimsum.nvim) ![](https://img.shields.io/github/last-commit/gadkadosh/vimsum.nvim) ![](https://img.shields.io/github/commit-activity/y/gadkadosh/vimsum.nvim)

### expand region

- [darrell-pittman/wgc-expand-region.nvim](https://github.com/darrell-pittman/wgc-expand-region.nvim) ![](https://img.shields.io/github/stars/darrell-pittman/wgc-expand-region.nvim) ![](https://img.shields.io/github/last-commit/darrell-pittman/wgc-expand-region.nvim) ![](https://img.shields.io/github/commit-activity/y/darrell-pittman/wgc-expand-region.nvim)

### narrowing

- [bagohart/minimal-narrow-region.nvim](https://github.com/bagohart/minimal-narrow-region.nvim) ![](https://img.shields.io/github/stars/bagohart/minimal-narrow-region.nvim) ![](https://img.shields.io/github/last-commit/bagohart/minimal-narrow-region.nvim) ![](https://img.shields.io/github/commit-activity/y/bagohart/minimal-narrow-region.nvim)

### Select Number

- [joncrangle/visual-lines.nvim](https://github.com/joncrangle/visual-lines.nvim) ![](https://img.shields.io/github/stars/joncrangle/visual-lines.nvim) ![](https://img.shields.io/github/last-commit/joncrangle/visual-lines.nvim) ![](https://img.shields.io/github/commit-activity/y/joncrangle/visual-lines.nvim)
- [tzhouhc/virt-counter.nvim](https://github.com/tzhouhc/virt-counter.nvim) ![](https://img.shields.io/github/stars/tzhouhc/virt-counter.nvim) ![](https://img.shields.io/github/last-commit/tzhouhc/virt-counter.nvim) ![](https://img.shields.io/github/commit-activity/y/tzhouhc/virt-counter.nvim)

### Multi Cursor

- [otavioschwanck/cool-substitute.nvim](https://github.com/otavioschwanck/cool-substitute.nvim) ![](https://img.shields.io/github/stars/otavioschwanck/cool-substitute.nvim) ![](https://img.shields.io/github/last-commit/otavioschwanck/cool-substitute.nvim) ![](https://img.shields.io/github/commit-activity/y/otavioschwanck/cool-substitute.nvim)
- [YacineDo/mc.nvim](https://github.com/YacineDo/mc.nvim) ![](https://img.shields.io/github/stars/YacineDo/mc.nvim) ![](https://img.shields.io/github/last-commit/YacineDo/mc.nvim) ![](https://img.shields.io/github/commit-activity/y/YacineDo/mc.nvim)
- [smoka7/multicursors.nvim](https://github.com/smoka7/multicursors.nvim) ![](https://img.shields.io/github/stars/smoka7/multicursors.nvim) ![](https://img.shields.io/github/last-commit/smoka7/multicursors.nvim) ![](https://img.shields.io/github/commit-activity/y/smoka7/multicursors.nvim)
- [brenton-leighton/multiple-cursors.nvim](https://github.com/brenton-leighton/multiple-cursors.nvim) ![](https://img.shields.io/github/stars/brenton-leighton/multiple-cursors.nvim) ![](https://img.shields.io/github/last-commit/brenton-leighton/multiple-cursors.nvim) ![](https://img.shields.io/github/commit-activity/y/brenton-leighton/multiple-cursors.nvim)
- [lincheney/nvim-multi-cursor](https://github.com/lincheney/nvim-multi-cursor) ![](https://img.shields.io/github/stars/lincheney/nvim-multi-cursor) ![](https://img.shields.io/github/last-commit/lincheney/nvim-multi-cursor) ![](https://img.shields.io/github/commit-activity/y/lincheney/nvim-multi-cursor)
- [altermo/iedit.nvim](https://github.com/altermo/iedit.nvim) ![](https://img.shields.io/github/stars/altermo/iedit.nvim) ![](https://img.shields.io/github/last-commit/altermo/iedit.nvim) ![](https://img.shields.io/github/commit-activity/y/altermo/iedit.nvim)
- [jake-stewart/multicursor.nvim](https://github.com/jake-stewart/multicursor.nvim) ![](https://img.shields.io/github/stars/jake-stewart/multicursor.nvim) ![](https://img.shields.io/github/last-commit/jake-stewart/multicursor.nvim) ![](https://img.shields.io/github/commit-activity/y/jake-stewart/multicursor.nvim)
  - [zaucy/mcos.nvim](https://github.com/zaucy/mcos.nvim) ![](https://img.shields.io/github/stars/zaucy/mcos.nvim) ![](https://img.shields.io/github/last-commit/zaucy/mcos.nvim) ![](https://img.shields.io/github/commit-activity/y/zaucy/mcos.nvim)
- [xzbdmw/clasp.nvim](https://github.com/xzbdmw/clasp.nvim) ![](https://img.shields.io/github/stars/xzbdmw/clasp.nvim) ![](https://img.shields.io/github/last-commit/xzbdmw/clasp.nvim) ![](https://img.shields.io/github/commit-activity/y/xzbdmw/clasp.nvim)
- [wsdjeg/iedit.nvim](https://github.com/wsdjeg/iedit.nvim) ![](https://img.shields.io/github/stars/wsdjeg/iedit.nvim) ![](https://img.shields.io/github/last-commit/wsdjeg/iedit.nvim) ![](https://img.shields.io/github/commit-activity/y/wsdjeg/iedit.nvim)
- [khoido2003/multiple-cursor.nvim](https://github.com/khoido2003/multiple-cursor.nvim) ![](https://img.shields.io/github/stars/khoido2003/multiple-cursor.nvim) ![](https://img.shields.io/github/last-commit/khoido2003/multiple-cursor.nvim) ![](https://img.shields.io/github/commit-activity/y/khoido2003/multiple-cursor.nvim)
- [superNGA/AlignEm.nvim](https://github.com/superNGA/AlignEm.nvim) ![](https://img.shields.io/github/stars/superNGA/AlignEm.nvim) ![](https://img.shields.io/github/last-commit/superNGA/AlignEm.nvim) ![](https://img.shields.io/github/commit-activity/y/superNGA/AlignEm.nvim)
- [sndrummer/phantom-cursors.nvim](https://github.com/sndrummer/phantom-cursors.nvim) ![](https://img.shields.io/github/stars/sndrummer/phantom-cursors.nvim) ![](https://img.shields.io/github/last-commit/sndrummer/phantom-cursors.nvim) ![](https://img.shields.io/github/commit-activity/y/sndrummer/phantom-cursors.nvim)
- [bernys/swarm.nvim](https://github.com/bernys/swarm.nvim) ![](https://img.shields.io/github/stars/bernys/swarm.nvim) ![](https://img.shields.io/github/last-commit/bernys/swarm.nvim) ![](https://img.shields.io/github/commit-activity/y/bernys/swarm.nvim)
- [yaocccc/visual-multi.nvim](https://github.com/yaocccc/visual-multi.nvim) ![](https://img.shields.io/github/stars/yaocccc/visual-multi.nvim) ![](https://img.shields.io/github/last-commit/yaocccc/visual-multi.nvim) ![](https://img.shields.io/github/commit-activity/y/yaocccc/visual-multi.nvim)
- [colomb8/mc-cavallo.nvim](https://github.com/colomb8/mc-cavallo.nvim) ![](https://img.shields.io/github/stars/colomb8/mc-cavallo.nvim) ![](https://img.shields.io/github/last-commit/colomb8/mc-cavallo.nvim) ![](https://img.shields.io/github/commit-activity/y/colomb8/mc-cavallo.nvim)
- [jceb/multicursor-mappings.nvim](https://github.com/jceb/multicursor-mappings.nvim) ![](https://img.shields.io/github/stars/jceb/multicursor-mappings.nvim) ![](https://img.shields.io/github/last-commit/jceb/multicursor-mappings.nvim) ![](https://img.shields.io/github/commit-activity/y/jceb/multicursor-mappings.nvim)
- [iamcheyan/multicursor-line.nvim](https://github.com/iamcheyan/multicursor-line.nvim) ![](https://img.shields.io/github/stars/iamcheyan/multicursor-line.nvim) ![](https://img.shields.io/github/last-commit/iamcheyan/multicursor-line.nvim) ![](https://img.shields.io/github/commit-activity/y/iamcheyan/multicursor-line.nvim)
- [noppGithub/nvim-multi-cursors-vsc](https://github.com/noppGithub/nvim-multi-cursors-vsc) ![](https://img.shields.io/github/stars/noppGithub/nvim-multi-cursors-vsc) ![](https://img.shields.io/github/last-commit/noppGithub/nvim-multi-cursors-vsc) ![](https://img.shields.io/github/commit-activity/y/noppGithub/nvim-multi-cursors-vsc)
- [neur1n/mcursor.nvim](https://github.com/neur1n/mcursor.nvim) ![](https://img.shields.io/github/stars/neur1n/mcursor.nvim) ![](https://img.shields.io/github/last-commit/neur1n/mcursor.nvim) ![](https://img.shields.io/github/commit-activity/y/neur1n/mcursor.nvim)
- [l4zygreed/lazy-multicursor.nvim](https://github.com/l4zygreed/lazy-multicursor.nvim) ![](https://img.shields.io/github/stars/l4zygreed/lazy-multicursor.nvim) ![](https://img.shields.io/github/last-commit/l4zygreed/lazy-multicursor.nvim) ![](https://img.shields.io/github/commit-activity/y/l4zygreed/lazy-multicursor.nvim)
- [yonchando/multicursor.nvim](https://github.com/yonchando/multicursor.nvim) ![](https://img.shields.io/github/stars/yonchando/multicursor.nvim) ![](https://img.shields.io/github/last-commit/yonchando/multicursor.nvim) ![](https://img.shields.io/github/commit-activity/y/yonchando/multicursor.nvim)

### Incremental selection

- [shushtain/incselect.nvim](https://github.com/shushtain/incselect.nvim) ![](https://img.shields.io/github/stars/shushtain/incselect.nvim) ![](https://img.shields.io/github/last-commit/shushtain/incselect.nvim) ![](https://img.shields.io/github/commit-activity/y/shushtain/incselect.nvim)
- [zetatez/quickselect.nvim](https://github.com/zetatez/quickselect.nvim) ![](https://img.shields.io/github/stars/zetatez/quickselect.nvim) ![](https://img.shields.io/github/last-commit/zetatez/quickselect.nvim) ![](https://img.shields.io/github/commit-activity/y/zetatez/quickselect.nvim)
- [d-itu/incsel.nvim](https://github.com/d-itu/incsel.nvim) ![](https://img.shields.io/github/stars/d-itu/incsel.nvim) ![](https://img.shields.io/github/last-commit/d-itu/incsel.nvim) ![](https://img.shields.io/github/commit-activity/y/d-itu/incsel.nvim)
- [maxischmaxi/inc-select.nvim](https://github.com/maxischmaxi/inc-select.nvim) ![](https://img.shields.io/github/stars/maxischmaxi/inc-select.nvim) ![](https://img.shields.io/github/last-commit/maxischmaxi/inc-select.nvim) ![](https://img.shields.io/github/commit-activity/y/maxischmaxi/inc-select.nvim)

### Around select

- [lhedeby/around.nvim](https://github.com/lhedeby/around.nvim) ![](https://img.shields.io/github/stars/lhedeby/around.nvim) ![](https://img.shields.io/github/last-commit/lhedeby/around.nvim) ![](https://img.shields.io/github/commit-activity/y/lhedeby/around.nvim)
