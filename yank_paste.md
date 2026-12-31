# Table of Contents

<!-- toc -->

- [Yank](#yank)
  - [yank highlight](#yank-highlight)
  - [Copy with line info](#copy-with-line-info)
  - [yank node](#yank-node)
  - [remove indent](#remove-indent)
  - [URL](#url)
  - [Buffer](#buffer)
  - [Path](#path)
  - [Register Selector](#register-selector)
  - [Edit Register](#edit-register)
  - [Lock Register](#lock-register)
  - [Line Number](#line-number)
  - [OSC52](#osc52)
  - [System Clipboard](#system-clipboard)
    - [WSL clipboard](#wsl-clipboard)
    - [Maccy](#maccy)
    - [Clipper](#clipper)
  - [Save](#save)
- [Paste](#paste)
  - [Wise paste](#wise-paste)
  - [Cyclic paste](#cyclic-paste)
  - [Mac](#mac)
- [Cut](#cut)

<!-- tocstop -->

## Yank

- [tenxsoydev/karen-yank.nvim](https://github.com/tenxsoydev/karen-yank.nvim) ![](https://img.shields.io/github/stars/tenxsoydev/karen-yank.nvim) ![](https://img.shields.io/github/last-commit/tenxsoydev/karen-yank.nvim) ![](https://img.shields.io/github/commit-activity/y/tenxsoydev/karen-yank.nvim)
- [vodrazka/paster.nvim](https://github.com/vodrazka/paster.nvim) ![](https://img.shields.io/github/stars/vodrazka/paster.nvim) ![](https://img.shields.io/github/last-commit/vodrazka/paster.nvim) ![](https://img.shields.io/github/commit-activity/y/vodrazka/paster.nvim)
- [austinliuigi/lasso.nvim](https://github.com/austinliuigi/lasso.nvim) ![](https://img.shields.io/github/stars/austinliuigi/lasso.nvim) ![](https://img.shields.io/github/last-commit/austinliuigi/lasso.nvim) ![](https://img.shields.io/github/commit-activity/y/austinliuigi/lasso.nvim)
- [tsukimizake/nvim-fcopy](https://github.com/tsukimizake/nvim-fcopy) ![](https://img.shields.io/github/stars/tsukimizake/nvim-fcopy) ![](https://img.shields.io/github/last-commit/tsukimizake/nvim-fcopy) ![](https://img.shields.io/github/commit-activity/y/tsukimizake/nvim-fcopy)
- [Noah4ever/yanklist.nvim](https://github.com/Noah4ever/yanklist.nvim) ![](https://img.shields.io/github/stars/Noah4ever/yanklist.nvim) ![](https://img.shields.io/github/last-commit/Noah4ever/yanklist.nvim) ![](https://img.shields.io/github/commit-activity/y/Noah4ever/yanklist.nvim)
- [suba327777/yank-diag.nvim](https://github.com/suba327777/yank-diag.nvim) ![](https://img.shields.io/github/stars/suba327777/yank-diag.nvim) ![](https://img.shields.io/github/last-commit/suba327777/yank-diag.nvim) ![](https://img.shields.io/github/commit-activity/y/suba327777/yank-diag.nvim)
- [dam9000/classic-copy-paste.nvim](https://github.com/dam9000/classic-copy-paste.nvim) ![](https://img.shields.io/github/stars/dam9000/classic-copy-paste.nvim) ![](https://img.shields.io/github/last-commit/dam9000/classic-copy-paste.nvim) ![](https://img.shields.io/github/commit-activity/y/dam9000/classic-copy-paste.nvim)
- [jake-stewart/append-unnamed.nvim](https://github.com/jake-stewart/append-unnamed.nvim) ![](https://img.shields.io/github/stars/jake-stewart/append-unnamed.nvim) ![](https://img.shields.io/github/last-commit/jake-stewart/append-unnamed.nvim) ![](https://img.shields.io/github/commit-activity/y/jake-stewart/append-unnamed.nvim)
- [RomanoZumbe/yanki.nvim](https://github.com/RomanoZumbe/yanki.nvim) ![](https://img.shields.io/github/stars/RomanoZumbe/yanki.nvim) ![](https://img.shields.io/github/last-commit/RomanoZumbe/yanki.nvim) ![](https://img.shields.io/github/commit-activity/y/RomanoZumbe/yanki.nvim)
- [raghue9/nvim-relativelinecopy](https://github.com/raghue9/nvim-relativelinecopy) ![](https://img.shields.io/github/stars/raghue9/nvim-relativelinecopy) ![](https://img.shields.io/github/last-commit/raghue9/nvim-relativelinecopy) ![](https://img.shields.io/github/commit-activity/y/raghue9/nvim-relativelinecopy)
- [petersid2022/clippy.nvim](https://github.com/petersid2022/clippy.nvim) ![](https://img.shields.io/github/stars/petersid2022/clippy.nvim) ![](https://img.shields.io/github/last-commit/petersid2022/clippy.nvim) ![](https://img.shields.io/github/commit-activity/y/petersid2022/clippy.nvim)
- [kilavila/nvim-yoink](https://github.com/kilavila/nvim-yoink) ![](https://img.shields.io/github/stars/kilavila/nvim-yoink) ![](https://img.shields.io/github/last-commit/kilavila/nvim-yoink) ![](https://img.shields.io/github/commit-activity/y/kilavila/nvim-yoink)
- [pthapli/nvim-clipboard](https://github.com/pthapli/nvim-clipboard) ![](https://img.shields.io/github/stars/pthapli/nvim-clipboard) ![](https://img.shields.io/github/last-commit/pthapli/nvim-clipboard) ![](https://img.shields.io/github/commit-activity/y/pthapli/nvim-clipboard)
- [catlee/spin-clipboard.nvim](https://github.com/catlee/spin-clipboard.nvim) ![](https://img.shields.io/github/stars/catlee/spin-clipboard.nvim) ![](https://img.shields.io/github/last-commit/catlee/spin-clipboard.nvim) ![](https://img.shields.io/github/commit-activity/y/catlee/spin-clipboard.nvim)
- [svban/YankAssassin.nvim](https://github.com/svban/YankAssassin.nvim) ![](https://img.shields.io/github/stars/svban/YankAssassin.nvim) ![](https://img.shields.io/github/last-commit/svban/YankAssassin.nvim) ![](https://img.shields.io/github/commit-activity/y/svban/YankAssassin.nvim)
- [olrtg/nvim-copy-deep-path](https://github.com/olrtg/nvim-copy-deep-path) ![](https://img.shields.io/github/stars/olrtg/nvim-copy-deep-path) ![](https://img.shields.io/github/last-commit/olrtg/nvim-copy-deep-path) ![](https://img.shields.io/github/commit-activity/y/olrtg/nvim-copy-deep-path)
- [DJARUUN/clipboard.nvim](https://github.com/DJARUUN/clipboard.nvim) ![](https://img.shields.io/github/stars/DJARUUN/clipboard.nvim) ![](https://img.shields.io/github/last-commit/DJARUUN/clipboard.nvim) ![](https://img.shields.io/github/commit-activity/y/DJARUUN/clipboard.nvim)
- [gcmt/regtee.nvim](https://github.com/gcmt/regtee.nvim) ![](https://img.shields.io/github/stars/gcmt/regtee.nvim) ![](https://img.shields.io/github/last-commit/gcmt/regtee.nvim) ![](https://img.shields.io/github/commit-activity/y/gcmt/regtee.nvim)
- [kushaldas/pastewindow.nvim](https://github.com/kushaldas/pastewindow.nvim) ![](https://img.shields.io/github/stars/kushaldas/pastewindow.nvim) ![](https://img.shields.io/github/last-commit/kushaldas/pastewindow.nvim) ![](https://img.shields.io/github/commit-activity/y/kushaldas/pastewindow.nvim)
- [swaits/universal-clipboard.nvim](https://github.com/swaits/universal-clipboard.nvim) ![](https://img.shields.io/github/stars/swaits/universal-clipboard.nvim) ![](https://img.shields.io/github/last-commit/swaits/universal-clipboard.nvim) ![](https://img.shields.io/github/commit-activity/y/swaits/universal-clipboard.nvim)
- [YounesElhjouji/nvim-copy](https://github.com/YounesElhjouji/nvim-copy) ![](https://img.shields.io/github/stars/YounesElhjouji/nvim-copy) ![](https://img.shields.io/github/last-commit/YounesElhjouji/nvim-copy) ![](https://img.shields.io/github/commit-activity/y/YounesElhjouji/nvim-copy)
- [AndreiNekrasOn/pinned.nvim](https://github.com/AndreiNekrasOn/pinned.nvim) ![](https://img.shields.io/github/stars/AndreiNekrasOn/pinned.nvim) ![](https://img.shields.io/github/last-commit/AndreiNekrasOn/pinned.nvim) ![](https://img.shields.io/github/commit-activity/y/AndreiNekrasOn/pinned.nvim)
- [herisetiawan00/eskopi.nvim](https://github.com/herisetiawan00/eskopi.nvim) ![](https://img.shields.io/github/stars/herisetiawan00/eskopi.nvim) ![](https://img.shields.io/github/last-commit/herisetiawan00/eskopi.nvim) ![](https://img.shields.io/github/commit-activity/y/herisetiawan00/eskopi.nvim)
- [hamzahshahbazkhan/floatingClipboard.nvim](https://github.com/hamzahshahbazkhan/floatingClipboard.nvim) ![](https://img.shields.io/github/stars/hamzahshahbazkhan/floatingClipboard.nvim) ![](https://img.shields.io/github/last-commit/hamzahshahbazkhan/floatingClipboard.nvim) ![](https://img.shields.io/github/commit-activity/y/hamzahshahbazkhan/floatingClipboard.nvim)
- [Geertsky/edit_and_yank.nvim](https://github.com/Geertsky/edit_and_yank.nvim) ![](https://img.shields.io/github/stars/Geertsky/edit_and_yank.nvim) ![](https://img.shields.io/github/last-commit/Geertsky/edit_and_yank.nvim) ![](https://img.shields.io/github/commit-activity/y/Geertsky/edit_and_yank.nvim)
- [adia-dev/cpy_buffers.nvim](https://github.com/adia-dev/cpy_buffers.nvim) ![](https://img.shields.io/github/stars/adia-dev/cpy_buffers.nvim) ![](https://img.shields.io/github/last-commit/adia-dev/cpy_buffers.nvim) ![](https://img.shields.io/github/commit-activity/y/adia-dev/cpy_buffers.nvim)

### yank highlight

- [DeamonDev/yank-highlighter.nvim](https://github.com/DeamonDev/yank-highlighter.nvim) ![](https://img.shields.io/github/stars/DeamonDev/yank-highlighter.nvim) ![](https://img.shields.io/github/last-commit/DeamonDev/yank-highlighter.nvim) ![](https://img.shields.io/github/commit-activity/y/DeamonDev/yank-highlighter.nvim)
- [rachartier/tiny-glimmer.nvim](https://github.com/rachartier/tiny-glimmer.nvim) ![](https://img.shields.io/github/stars/rachartier/tiny-glimmer.nvim) ![](https://img.shields.io/github/last-commit/rachartier/tiny-glimmer.nvim) ![](https://img.shields.io/github/commit-activity/y/rachartier/tiny-glimmer.nvim)
- [marcoSven/blink-cmp-yanky](https://github.com/marcoSven/blink-cmp-yanky) ![](https://img.shields.io/github/stars/marcoSven/blink-cmp-yanky) ![](https://img.shields.io/github/last-commit/marcoSven/blink-cmp-yanky) ![](https://img.shields.io/github/commit-activity/y/marcoSven/blink-cmp-yanky)

### Copy with line info

- [h-cow/nvim-cow-copy-lines](https://github.com/h-cow/nvim-cow-copy-lines) ![](https://img.shields.io/github/stars/h-cow/nvim-cow-copy-lines) ![](https://img.shields.io/github/last-commit/h-cow/nvim-cow-copy-lines) ![](https://img.shields.io/github/commit-activity/y/h-cow/nvim-cow-copy-lines)
- [xpcoffee/nvim-copy-code-link](https://github.com/xpcoffee/nvim-copy-code-link) ![](https://img.shields.io/github/stars/xpcoffee/nvim-copy-code-link) ![](https://img.shields.io/github/last-commit/xpcoffee/nvim-copy-code-link) ![](https://img.shields.io/github/commit-activity/y/xpcoffee/nvim-copy-code-link)
- [Andrew-Pynch/nvim-ctx-dump](https://github.com/Andrew-Pynch/nvim-ctx-dump) ![](https://img.shields.io/github/stars/Andrew-Pynch/nvim-ctx-dump) ![](https://img.shields.io/github/last-commit/Andrew-Pynch/nvim-ctx-dump) ![](https://img.shields.io/github/commit-activity/y/Andrew-Pynch/nvim-ctx-dump)
- [zhisme/copy_with_context.nvim](https://github.com/zhisme/copy_with_context.nvim) ![](https://img.shields.io/github/stars/zhisme/copy_with_context.nvim) ![](https://img.shields.io/github/last-commit/zhisme/copy_with_context.nvim) ![](https://img.shields.io/github/commit-activity/y/zhisme/copy_with_context.nvim)
- [mikailbayram/buffer-batch.nvim](https://github.com/mikailbayram/buffer-batch.nvim) ![](https://img.shields.io/github/stars/mikailbayram/buffer-batch.nvim) ![](https://img.shields.io/github/last-commit/mikailbayram/buffer-batch.nvim) ![](https://img.shields.io/github/commit-activity/y/mikailbayram/buffer-batch.nvim)
- [swit33/context-yank.nvim](https://github.com/swit33/context-yank.nvim) ![](https://img.shields.io/github/stars/swit33/context-yank.nvim) ![](https://img.shields.io/github/last-commit/swit33/context-yank.nvim) ![](https://img.shields.io/github/commit-activity/y/swit33/context-yank.nvim)
- [AaronLasseigne/yank-code.nvim](https://github.com/AaronLasseigne/yank-code.nvim) ![](https://img.shields.io/github/stars/AaronLasseigne/yank-code.nvim) ![](https://img.shields.io/github/last-commit/AaronLasseigne/yank-code.nvim) ![](https://img.shields.io/github/commit-activity/y/AaronLasseigne/yank-code.nvim)
- [cajames/copy-reference.nvim](https://github.com/cajames/copy-reference.nvim) ![](https://img.shields.io/github/stars/cajames/copy-reference.nvim) ![](https://img.shields.io/github/last-commit/cajames/copy-reference.nvim) ![](https://img.shields.io/github/commit-activity/y/cajames/copy-reference.nvim)
- [Zlatej/ctx-copy.nvim](https://github.com/Zlatej/ctx-copy.nvim) ![](https://img.shields.io/github/stars/Zlatej/ctx-copy.nvim) ![](https://img.shields.io/github/last-commit/Zlatej/ctx-copy.nvim) ![](https://img.shields.io/github/commit-activity/y/Zlatej/ctx-copy.nvim)
- [kenfdev/nvim-clip-line-ref](https://github.com/kenfdev/nvim-clip-line-ref) ![](https://img.shields.io/github/stars/kenfdev/nvim-clip-line-ref) ![](https://img.shields.io/github/last-commit/kenfdev/nvim-clip-line-ref) ![](https://img.shields.io/github/commit-activity/y/kenfdev/nvim-clip-line-ref)
- [chadnorvell/yank-ref.nvim](https://github.com/chadnorvell/yank-ref.nvim) ![](https://img.shields.io/github/stars/chadnorvell/yank-ref.nvim) ![](https://img.shields.io/github/last-commit/chadnorvell/yank-ref.nvim) ![](https://img.shields.io/github/commit-activity/y/chadnorvell/yank-ref.nvim)
- [KudoLayton/refcopy.nvim](https://github.com/KudoLayton/refcopy.nvim) ![](https://img.shields.io/github/stars/KudoLayton/refcopy.nvim) ![](https://img.shields.io/github/last-commit/KudoLayton/refcopy.nvim) ![](https://img.shields.io/github/commit-activity/y/KudoLayton/refcopy.nvim)
- [erodactyl/reference-yank.nvim](https://github.com/erodactyl/reference-yank.nvim) ![](https://img.shields.io/github/stars/erodactyl/reference-yank.nvim) ![](https://img.shields.io/github/last-commit/erodactyl/reference-yank.nvim) ![](https://img.shields.io/github/commit-activity/y/erodactyl/reference-yank.nvim)
- [KanielDasper/codepointer.nvim](https://github.com/KanielDasper/codepointer.nvim) ![](https://img.shields.io/github/stars/KanielDasper/codepointer.nvim) ![](https://img.shields.io/github/last-commit/KanielDasper/codepointer.nvim) ![](https://img.shields.io/github/commit-activity/y/KanielDasper/codepointer.nvim)
- [pqppq/point.nvim](https://github.com/pqppq/point.nvim) ![](https://img.shields.io/github/stars/pqppq/point.nvim) ![](https://img.shields.io/github/last-commit/pqppq/point.nvim) ![](https://img.shields.io/github/commit-activity/y/pqppq/point.nvim)
- [7KiLL/copybara.nvim](https://github.com/7KiLL/copybara.nvim) ![](https://img.shields.io/github/stars/7KiLL/copybara.nvim) ![](https://img.shields.io/github/last-commit/7KiLL/copybara.nvim) ![](https://img.shields.io/github/commit-activity/y/7KiLL/copybara.nvim)
- [timwmillard/codecopy.nvim](https://github.com/timwmillard/codecopy.nvim) ![](https://img.shields.io/github/stars/timwmillard/codecopy.nvim) ![](https://img.shields.io/github/last-commit/timwmillard/codecopy.nvim) ![](https://img.shields.io/github/commit-activity/y/timwmillard/codecopy.nvim)
- [mr6r4y/coderange.nvim](https://github.com/mr6r4y/coderange.nvim) ![](https://img.shields.io/github/stars/mr6r4y/coderange.nvim) ![](https://img.shields.io/github/last-commit/mr6r4y/coderange.nvim) ![](https://img.shields.io/github/commit-activity/y/mr6r4y/coderange.nvim)
- [AxelGard/yanklocation.nvim](https://github.com/AxelGard/yanklocation.nvim) ![](https://img.shields.io/github/stars/AxelGard/yanklocation.nvim) ![](https://img.shields.io/github/last-commit/AxelGard/yanklocation.nvim) ![](https://img.shields.io/github/commit-activity/y/AxelGard/yanklocation.nvim)
- [tsuyoshi-yarimizu/copy-ref.nvim](https://github.com/tsuyoshi-yarimizu/copy-ref.nvim) ![](https://img.shields.io/github/stars/tsuyoshi-yarimizu/copy-ref.nvim) ![](https://img.shields.io/github/last-commit/tsuyoshi-yarimizu/copy-ref.nvim) ![](https://img.shields.io/github/commit-activity/y/tsuyoshi-yarimizu/copy-ref.nvim)

### yank node

- [nounder/tree-copy.nvim](https://github.com/nounder/tree-copy.nvim) ![](https://img.shields.io/github/stars/nounder/tree-copy.nvim) ![](https://img.shields.io/github/last-commit/nounder/tree-copy.nvim) ![](https://img.shields.io/github/commit-activity/y/nounder/tree-copy.nvim)

### remove indent

- [k2589/LLuMinate.nvim](https://github.com/k2589/LLuMinate.nvim) ![](https://img.shields.io/github/stars/k2589/LLuMinate.nvim) ![](https://img.shields.io/github/last-commit/k2589/LLuMinate.nvim) ![](https://img.shields.io/github/commit-activity/y/k2589/LLuMinate.nvim)

### URL

- [salvaft/copyurl.nvim](https://github.com/salvaft/copyurl.nvim) ![](https://img.shields.io/github/stars/salvaft/copyurl.nvim) ![](https://img.shields.io/github/last-commit/salvaft/copyurl.nvim) ![](https://img.shields.io/github/commit-activity/y/salvaft/copyurl.nvim)

### Buffer

- [hesiod-au/bufclip.nvim](https://github.com/hesiod-au/bufclip.nvim) ![](https://img.shields.io/github/stars/hesiod-au/bufclip.nvim) ![](https://img.shields.io/github/last-commit/hesiod-au/bufclip.nvim) ![](https://img.shields.io/github/commit-activity/y/hesiod-au/bufclip.nvim)

### Path

- [tolluset/yankpath.nvim](https://github.com/tolluset/yankpath.nvim) ![](https://img.shields.io/github/stars/tolluset/yankpath.nvim) ![](https://img.shields.io/github/last-commit/tolluset/yankpath.nvim) ![](https://img.shields.io/github/commit-activity/y/tolluset/yankpath.nvim)
- [neumachen/yank-path.nvim](https://github.com/neumachen/yank-path.nvim) ![](https://img.shields.io/github/stars/neumachen/yank-path.nvim) ![](https://img.shields.io/github/last-commit/neumachen/yank-path.nvim) ![](https://img.shields.io/github/commit-activity/y/neumachen/yank-path.nvim)
- [57656E6474/snatch.nvim](https://github.com/57656E6474/snatch.nvim) ![](https://img.shields.io/github/stars/57656E6474/snatch.nvim) ![](https://img.shields.io/github/last-commit/57656E6474/snatch.nvim) ![](https://img.shields.io/github/commit-activity/y/57656E6474/snatch.nvim)
- [senkentarou/telescope-copy-path.nvim](https://github.com/senkentarou/telescope-copy-path.nvim) ![](https://img.shields.io/github/stars/senkentarou/telescope-copy-path.nvim) ![](https://img.shields.io/github/last-commit/senkentarou/telescope-copy-path.nvim) ![](https://img.shields.io/github/commit-activity/y/senkentarou/telescope-copy-path.nvim)
- [mikko-kohtala/copy-filepath.nvim](https://github.com/mikko-kohtala/copy-filepath.nvim) ![](https://img.shields.io/github/stars/mikko-kohtala/copy-filepath.nvim) ![](https://img.shields.io/github/last-commit/mikko-kohtala/copy-filepath.nvim) ![](https://img.shields.io/github/commit-activity/y/mikko-kohtala/copy-filepath.nvim)
- [ywpkwon/yank-path.nvim](https://github.com/ywpkwon/yank-path.nvim) ![](https://img.shields.io/github/stars/ywpkwon/yank-path.nvim) ![](https://img.shields.io/github/last-commit/ywpkwon/yank-path.nvim) ![](https://img.shields.io/github/commit-activity/y/ywpkwon/yank-path.nvim)
- [axlebedev/yank-filename.nvim](https://github.com/axlebedev/yank-filename.nvim) ![](https://img.shields.io/github/stars/axlebedev/yank-filename.nvim) ![](https://img.shields.io/github/last-commit/axlebedev/yank-filename.nvim) ![](https://img.shields.io/github/commit-activity/y/axlebedev/yank-filename.nvim)
- [ireydiak/le-chemin.nvim](https://github.com/ireydiak/le-chemin.nvim) ![](https://img.shields.io/github/stars/ireydiak/le-chemin.nvim) ![](https://img.shields.io/github/last-commit/ireydiak/le-chemin.nvim) ![](https://img.shields.io/github/commit-activity/y/ireydiak/le-chemin.nvim)
- [lamecksilva/lameck-copypath.nvim](https://github.com/lamecksilva/lameck-copypath.nvim) ![](https://img.shields.io/github/stars/lamecksilva/lameck-copypath.nvim) ![](https://img.shields.io/github/last-commit/lamecksilva/lameck-copypath.nvim) ![](https://img.shields.io/github/commit-activity/y/lamecksilva/lameck-copypath.nvim)
- [hong4rc/copy-path.nvim](https://github.com/hong4rc/copy-path.nvim) ![](https://img.shields.io/github/stars/hong4rc/copy-path.nvim) ![](https://img.shields.io/github/last-commit/hong4rc/copy-path.nvim) ![](https://img.shields.io/github/commit-activity/y/hong4rc/copy-path.nvim)
- [kluzny/yank-path.nvim](https://github.com/kluzny/yank-path.nvim) ![](https://img.shields.io/github/stars/kluzny/yank-path.nvim) ![](https://img.shields.io/github/last-commit/kluzny/yank-path.nvim) ![](https://img.shields.io/github/commit-activity/y/kluzny/yank-path.nvim)
- [ArtBears/copypath.nvim](https://github.com/ArtBears/copypath.nvim) ![](https://img.shields.io/github/stars/ArtBears/copypath.nvim) ![](https://img.shields.io/github/last-commit/ArtBears/copypath.nvim) ![](https://img.shields.io/github/commit-activity/y/ArtBears/copypath.nvim)
- [hhuang91/yfp.nvim](https://github.com/hhuang91/yfp.nvim) ![](https://img.shields.io/github/stars/hhuang91/yfp.nvim) ![](https://img.shields.io/github/last-commit/hhuang91/yfp.nvim) ![](https://img.shields.io/github/commit-activity/y/hhuang91/yfp.nvim)
- [sh1Nome/yank-file-path.nvim](https://github.com/sh1Nome/yank-file-path.nvim) ![](https://img.shields.io/github/stars/sh1Nome/yank-file-path.nvim) ![](https://img.shields.io/github/last-commit/sh1Nome/yank-file-path.nvim) ![](https://img.shields.io/github/commit-activity/y/sh1Nome/yank-file-path.nvim)
- [MasterTemple/pathkit.nvim](https://github.com/MasterTemple/pathkit.nvim) ![](https://img.shields.io/github/stars/MasterTemple/pathkit.nvim) ![](https://img.shields.io/github/last-commit/MasterTemple/pathkit.nvim) ![](https://img.shields.io/github/commit-activity/y/MasterTemple/pathkit.nvim)
- [lucasgrvarela/pathpick.nvim](https://github.com/lucasgrvarela/pathpick.nvim) ![](https://img.shields.io/github/stars/lucasgrvarela/pathpick.nvim) ![](https://img.shields.io/github/last-commit/lucasgrvarela/pathpick.nvim) ![](https://img.shields.io/github/commit-activity/y/lucasgrvarela/pathpick.nvim)
- [westend-hideout/westend.nvim](https://github.com/westend-hideout/westend.nvim) ![](https://img.shields.io/github/stars/westend-hideout/westend.nvim) ![](https://img.shields.io/github/last-commit/westend-hideout/westend.nvim) ![](https://img.shields.io/github/commit-activity/y/westend-hideout/westend.nvim)

### Register Selector

- [gennaro-tedesco/nvim-peekup](https://github.com/gennaro-tedesco/nvim-peekup) ![](https://img.shields.io/github/stars/gennaro-tedesco/nvim-peekup) ![](https://img.shields.io/github/last-commit/gennaro-tedesco/nvim-peekup) ![](https://img.shields.io/github/commit-activity/y/gennaro-tedesco/nvim-peekup)
- [acksld/nvim-neoclip.lua](https://github.com/AckslD/nvim-neoclip.lua) ![](https://img.shields.io/github/stars/acksld/nvim-neoclip.lua) ![](https://img.shields.io/github/last-commit/acksld/nvim-neoclip.lua) ![](https://img.shields.io/github/commit-activity/y/acksld/nvim-neoclip.lua)
- [Piotr1215/yanksearch.nvim](https://github.com/Piotr1215/yanksearch.nvim) ![](https://img.shields.io/github/stars/Piotr1215/yanksearch.nvim) ![](https://img.shields.io/github/last-commit/Piotr1215/yanksearch.nvim) ![](https://img.shields.io/github/commit-activity/y/Piotr1215/yanksearch.nvim)
- [bartdorsey/quickclip.nvim](https://github.com/bartdorsey/quickclip.nvim) ![](https://img.shields.io/github/stars/bartdorsey/quickclip.nvim) ![](https://img.shields.io/github/last-commit/bartdorsey/quickclip.nvim) ![](https://img.shields.io/github/commit-activity/y/bartdorsey/quickclip.nvim)
- [ptdewey/yankbank-nvim](https://github.com/ptdewey/yankbank-nvim) ![](https://img.shields.io/github/stars/ptdewey/yankbank-nvim) ![](https://img.shields.io/github/last-commit/ptdewey/yankbank-nvim) ![](https://img.shields.io/github/commit-activity/y/ptdewey/yankbank-nvim)
- [Axlefublr/edister.nvim](https://github.com/Axlefublr/edister.nvim) ![](https://img.shields.io/github/stars/Axlefublr/edister.nvim) ![](https://img.shields.io/github/last-commit/Axlefublr/edister.nvim) ![](https://img.shields.io/github/commit-activity/y/Axlefublr/edister.nvim)
- [siquitch/pasted.nvim](https://github.com/siquitch/pasted.nvim) ![](https://img.shields.io/github/stars/siquitch/pasted.nvim) ![](https://img.shields.io/github/last-commit/siquitch/pasted.nvim) ![](https://img.shields.io/github/commit-activity/y/siquitch/pasted.nvim)
- [joelflaig/clip.nvim](https://github.com/joelflaig/clip.nvim) ![](https://img.shields.io/github/stars/joelflaig/clip.nvim) ![](https://img.shields.io/github/last-commit/joelflaig/clip.nvim) ![](https://img.shields.io/github/commit-activity/y/joelflaig/clip.nvim)
- [royanirudd/clipboard-history.nvim](https://github.com/royanirudd/clipboard-history.nvim) ![](https://img.shields.io/github/stars/royanirudd/clipboard-history.nvim) ![](https://img.shields.io/github/last-commit/royanirudd/clipboard-history.nvim) ![](https://img.shields.io/github/commit-activity/y/royanirudd/clipboard-history.nvim)
- [perfectyang/view-register.nvim](https://github.com/perfectyang/view-register.nvim) ![](https://img.shields.io/github/stars/perfectyang/view-register.nvim) ![](https://img.shields.io/github/last-commit/perfectyang/view-register.nvim) ![](https://img.shields.io/github/commit-activity/y/perfectyang/view-register.nvim)
- [mathiasuk/telescope-registers.nvim](https://github.com/mathiasuk/telescope-registers.nvim) ![](https://img.shields.io/github/stars/mathiasuk/telescope-registers.nvim) ![](https://img.shields.io/github/last-commit/mathiasuk/telescope-registers.nvim) ![](https://img.shields.io/github/commit-activity/y/mathiasuk/telescope-registers.nvim)
- [Sebb57/clipThat.nvim](https://github.com/Sebb57/clipThat.nvim) ![](https://img.shields.io/github/stars/Sebb57/clipThat.nvim) ![](https://img.shields.io/github/last-commit/Sebb57/clipThat.nvim) ![](https://img.shields.io/github/commit-activity/y/Sebb57/clipThat.nvim)
- [johnpmitsch/bolso.nvim](https://github.com/johnpmitsch/bolso.nvim) ![](https://img.shields.io/github/stars/johnpmitsch/bolso.nvim) ![](https://img.shields.io/github/last-commit/johnpmitsch/bolso.nvim) ![](https://img.shields.io/github/commit-activity/y/johnpmitsch/bolso.nvim)
- [Leonie-Theobald/regput](https://github.com/Leonie-Theobald/regput) ![](https://img.shields.io/github/stars/Leonie-Theobald/regput) ![](https://img.shields.io/github/last-commit/Leonie-Theobald/regput) ![](https://img.shields.io/github/commit-activity/y/Leonie-Theobald/regput)
- [alexesba/clipring.nvim](https://github.com/alexesba/clipring.nvim) ![](https://img.shields.io/github/stars/alexesba/clipring.nvim) ![](https://img.shields.io/github/last-commit/alexesba/clipring.nvim) ![](https://img.shields.io/github/commit-activity/y/alexesba/clipring.nvim)
- [janecodelife/copy-history.nvim](https://github.com/janecodelife/copy-history.nvim) ![](https://img.shields.io/github/stars/janecodelife/copy-history.nvim) ![](https://img.shields.io/github/last-commit/janecodelife/copy-history.nvim) ![](https://img.shields.io/github/commit-activity/y/janecodelife/copy-history.nvim)

### Edit Register

- [simondwall/edit_register.nvim](https://github.com/simondwall/edit_register.nvim) ![](https://img.shields.io/github/stars/simondwall/edit_register.nvim) ![](https://img.shields.io/github/last-commit/simondwall/edit_register.nvim) ![](https://img.shields.io/github/commit-activity/y/simondwall/edit_register.nvim)
- [FireIsGood/nvim-clear-registers](https://github.com/FireIsGood/nvim-clear-registers) ![](https://img.shields.io/github/stars/FireIsGood/nvim-clear-registers) ![](https://img.shields.io/github/last-commit/FireIsGood/nvim-clear-registers) ![](https://img.shields.io/github/commit-activity/y/FireIsGood/nvim-clear-registers)
- [ravibrock/regisfilter.nvim](https://github.com/ravibrock/regisfilter.nvim) ![](https://img.shields.io/github/stars/ravibrock/regisfilter.nvim) ![](https://img.shields.io/github/last-commit/ravibrock/regisfilter.nvim) ![](https://img.shields.io/github/commit-activity/y/ravibrock/regisfilter.nvim)
- [sunesimonsen/killring.nvim](https://github.com/sunesimonsen/killring.nvim) ![](https://img.shields.io/github/stars/sunesimonsen/killring.nvim) ![](https://img.shields.io/github/last-commit/sunesimonsen/killring.nvim) ![](https://img.shields.io/github/commit-activity/y/sunesimonsen/killring.nvim)
- [Skyppex/punch-card.nvim](https://github.com/Skyppex/punch-card.nvim) ![](https://img.shields.io/github/stars/Skyppex/punch-card.nvim) ![](https://img.shields.io/github/last-commit/Skyppex/punch-card.nvim) ![](https://img.shields.io/github/commit-activity/y/Skyppex/punch-card.nvim)
- [tlarivier/repreg.nvim](https://github.com/tlarivier/repreg.nvim) ![](https://img.shields.io/github/stars/tlarivier/repreg.nvim) ![](https://img.shields.io/github/last-commit/tlarivier/repreg.nvim) ![](https://img.shields.io/github/commit-activity/y/tlarivier/repreg.nvim)

### Lock Register

- [daltongd/yanklock.nvim](https://github.com/daltongd/yanklock.nvim) ![](https://img.shields.io/github/stars/daltongd/yanklock.nvim) ![](https://img.shields.io/github/last-commit/daltongd/yanklock.nvim) ![](https://img.shields.io/github/commit-activity/y/daltongd/yanklock.nvim)

### Line Number

- [akiyosi/copysource.nvim](https://github.com/akiyosi/copysource.nvim) ![](https://img.shields.io/github/stars/akiyosi/copysource.nvim) ![](https://img.shields.io/github/last-commit/akiyosi/copysource.nvim) ![](https://img.shields.io/github/commit-activity/y/akiyosi/copysource.nvim)
- [yuchanns/ccr.nvim](https://github.com/yuchanns/ccr.nvim) ![](https://img.shields.io/github/stars/yuchanns/ccr.nvim) ![](https://img.shields.io/github/last-commit/yuchanns/ccr.nvim) ![](https://img.shields.io/github/commit-activity/y/yuchanns/ccr.nvim)
- [stevewallis/yank-ref.nvim](https://github.com/stevewallis/yank-ref.nvim) ![](https://img.shields.io/github/stars/stevewallis/yank-ref.nvim) ![](https://img.shields.io/github/last-commit/stevewallis/yank-ref.nvim) ![](https://img.shields.io/github/commit-activity/y/stevewallis/yank-ref.nvim)

### OSC52

- [ojroques/nvim-osc52](https://github.com/ojroques/nvim-osc52) ![](https://img.shields.io/github/stars/ojroques/nvim-osc52) ![](https://img.shields.io/github/last-commit/ojroques/nvim-osc52) ![](https://img.shields.io/github/commit-activity/y/ojroques/nvim-osc52)
- [ibhagwan/smartyank.nvim](https://github.com/ibhagwan/smartyank.nvim) ![](https://img.shields.io/github/stars/ibhagwan/smartyank.nvim) ![](https://img.shields.io/github/last-commit/ibhagwan/smartyank.nvim) ![](https://img.shields.io/github/commit-activity/y/ibhagwan/smartyank.nvim)
- [yutkat/osc52.nvim](https://github.com/yutkat/osc52.nvim) ![](https://img.shields.io/github/stars/yutkat/osc52.nvim) ![](https://img.shields.io/github/last-commit/yutkat/osc52.nvim) ![](https://img.shields.io/github/commit-activity/y/yutkat/osc52.nvim)
- [bobrippling/nvim-osc52-tmux](https://github.com/bobrippling/nvim-osc52-tmux) ![](https://img.shields.io/github/stars/bobrippling/nvim-osc52-tmux) ![](https://img.shields.io/github/last-commit/bobrippling/nvim-osc52-tmux) ![](https://img.shields.io/github/commit-activity/y/bobrippling/nvim-osc52-tmux)
- [xynorash/xyno-clipboard.nvim](https://github.com/xynorash/xyno-clipboard.nvim) ![](https://img.shields.io/github/stars/xynorash/xyno-clipboard.nvim) ![](https://img.shields.io/github/last-commit/xynorash/xyno-clipboard.nvim) ![](https://img.shields.io/github/commit-activity/y/xynorash/xyno-clipboard.nvim)

### System Clipboard

- [haphamdev/copier.nvim](https://github.com/haphamdev/copier.nvim) ![](https://img.shields.io/github/stars/haphamdev/copier.nvim) ![](https://img.shields.io/github/last-commit/haphamdev/copier.nvim) ![](https://img.shields.io/github/commit-activity/y/haphamdev/copier.nvim)
- [beeender/richclip.nvim](https://github.com/beeender/richclip.nvim) ![](https://img.shields.io/github/stars/beeender/richclip.nvim) ![](https://img.shields.io/github/last-commit/beeender/richclip.nvim) ![](https://img.shields.io/github/commit-activity/y/beeender/richclip.nvim)
- [Frosthaven/yank-system-ops.nvim](https://github.com/Frosthaven/yank-system-ops.nvim) ![](https://img.shields.io/github/stars/Frosthaven/yank-system-ops.nvim) ![](https://img.shields.io/github/last-commit/Frosthaven/yank-system-ops.nvim) ![](https://img.shields.io/github/commit-activity/y/Frosthaven/yank-system-ops.nvim)
- [Frosthaven/native-clipboard.nvim](https://github.com/Frosthaven/native-clipboard.nvim) ![](https://img.shields.io/github/stars/Frosthaven/native-clipboard.nvim) ![](https://img.shields.io/github/last-commit/Frosthaven/native-clipboard.nvim) ![](https://img.shields.io/github/commit-activity/y/Frosthaven/native-clipboard.nvim)
- [adam-szaj/nvim-rclipboard](https://github.com/adam-szaj/nvim-rclipboard) ![](https://img.shields.io/github/stars/adam-szaj/nvim-rclipboard) ![](https://img.shields.io/github/last-commit/adam-szaj/nvim-rclipboard) ![](https://img.shields.io/github/commit-activity/y/adam-szaj/nvim-rclipboard)
- [pugarte7/clip-paste.nvim](https://github.com/pugarte7/clip-paste.nvim) ![](https://img.shields.io/github/stars/pugarte7/clip-paste.nvim) ![](https://img.shields.io/github/last-commit/pugarte7/clip-paste.nvim) ![](https://img.shields.io/github/commit-activity/y/pugarte7/clip-paste.nvim)
- [kbuley/suffuse.nvim](https://github.com/kbuley/suffuse.nvim) ![](https://img.shields.io/github/stars/kbuley/suffuse.nvim) ![](https://img.shields.io/github/last-commit/kbuley/suffuse.nvim) ![](https://img.shields.io/github/commit-activity/y/kbuley/suffuse.nvim)
- [zencraftr/clipboard.nvim](https://github.com/zencraftr/clipboard.nvim) ![](https://img.shields.io/github/stars/zencraftr/clipboard.nvim) ![](https://img.shields.io/github/last-commit/zencraftr/clipboard.nvim) ![](https://img.shields.io/github/commit-activity/y/zencraftr/clipboard.nvim)
- [Kaiskii/winclip.nvim](https://github.com/Kaiskii/winclip.nvim) ![](https://img.shields.io/github/stars/Kaiskii/winclip.nvim) ![](https://img.shields.io/github/last-commit/Kaiskii/winclip.nvim) ![](https://img.shields.io/github/commit-activity/y/Kaiskii/winclip.nvim)
- [c12i/nvim-clipy](https://github.com/c12i/nvim-clipy) ![](https://img.shields.io/github/stars/c12i/nvim-clipy) ![](https://img.shields.io/github/last-commit/c12i/nvim-clipy) ![](https://img.shields.io/github/commit-activity/y/c12i/nvim-clipy)
- [Inndy/win32clip.nvim](https://github.com/Inndy/win32clip.nvim) ![](https://img.shields.io/github/stars/Inndy/win32clip.nvim) ![](https://img.shields.io/github/last-commit/Inndy/win32clip.nvim) ![](https://img.shields.io/github/commit-activity/y/Inndy/win32clip.nvim)
- [NitroVim/cliptree.nvim](https://github.com/NitroVim/cliptree.nvim) ![](https://img.shields.io/github/stars/NitroVim/cliptree.nvim) ![](https://img.shields.io/github/last-commit/NitroVim/cliptree.nvim) ![](https://img.shields.io/github/commit-activity/y/NitroVim/cliptree.nvim)
- [whxcode/flash-copy.nvim](https://github.com/whxcode/flash-copy.nvim) ![](https://img.shields.io/github/stars/whxcode/flash-copy.nvim) ![](https://img.shields.io/github/last-commit/whxcode/flash-copy.nvim) ![](https://img.shields.io/github/commit-activity/y/whxcode/flash-copy.nvim)

#### WSL clipboard

- [kenis1108/wslcwin.nvim](https://github.com/kenis1108/wslcwin.nvim) ![](https://img.shields.io/github/stars/kenis1108/wslcwin.nvim) ![](https://img.shields.io/github/last-commit/kenis1108/wslcwin.nvim) ![](https://img.shields.io/github/commit-activity/y/kenis1108/wslcwin.nvim)

#### Maccy

- [viligante8/maccy.nvim](https://github.com/viligante8/maccy.nvim) ![](https://img.shields.io/github/stars/viligante8/maccy.nvim) ![](https://img.shields.io/github/last-commit/viligante8/maccy.nvim) ![](https://img.shields.io/github/commit-activity/y/viligante8/maccy.nvim)

#### Clipper

- [wincent/nvim-clipper](https://github.com/wincent/nvim-clipper) ![](https://img.shields.io/github/stars/wincent/nvim-clipper) ![](https://img.shields.io/github/last-commit/wincent/nvim-clipper) ![](https://img.shields.io/github/commit-activity/y/wincent/nvim-clipper)

### Save

- [yutkat/save-clipboard-on-exit.nvim](https://github.com/yutkat/save-clipboard-on-exit.nvim) ![](https://img.shields.io/github/stars/yutkat/save-clipboard-on-exit.nvim) ![](https://img.shields.io/github/last-commit/yutkat/save-clipboard-on-exit.nvim) ![](https://img.shields.io/github/commit-activity/y/yutkat/save-clipboard-on-exit.nvim)

## Paste

### Wise paste

- [AckslD/nvim-anywise-reg.lua](https://github.com/AckslD/nvim-anywise-reg.lua) ![](https://img.shields.io/github/stars/AckslD/nvim-anywise-reg.lua) ![](https://img.shields.io/github/last-commit/AckslD/nvim-anywise-reg.lua) ![](https://img.shields.io/github/commit-activity/y/AckslD/nvim-anywise-reg.lua)
- [minamorl/nvim-clean-paste](https://github.com/minamorl/nvim-clean-paste) ![](https://img.shields.io/github/stars/minamorl/nvim-clean-paste) ![](https://img.shields.io/github/last-commit/minamorl/nvim-clean-paste) ![](https://img.shields.io/github/commit-activity/y/minamorl/nvim-clean-paste)
- [arakkkkk/smart-paste.nvim](https://github.com/arakkkkk/smart-paste.nvim) ![](https://img.shields.io/github/stars/arakkkkk/smart-paste.nvim) ![](https://img.shields.io/github/last-commit/arakkkkk/smart-paste.nvim) ![](https://img.shields.io/github/commit-activity/y/arakkkkk/smart-paste.nvim)
- [whoop-t/dupe.nvim](https://github.com/whoop-t/dupe.nvim) ![](https://img.shields.io/github/stars/whoop-t/dupe.nvim) ![](https://img.shields.io/github/last-commit/whoop-t/dupe.nvim) ![](https://img.shields.io/github/commit-activity/y/whoop-t/dupe.nvim)
- [carlosgrillet/demo-paste.nvim](https://github.com/carlosgrillet/demo-paste.nvim) ![](https://img.shields.io/github/stars/carlosgrillet/demo-paste.nvim) ![](https://img.shields.io/github/last-commit/carlosgrillet/demo-paste.nvim) ![](https://img.shields.io/github/commit-activity/y/carlosgrillet/demo-paste.nvim)
- [tzhouhc/interspaced.nvim](https://github.com/tzhouhc/interspaced.nvim) ![](https://img.shields.io/github/stars/tzhouhc/interspaced.nvim) ![](https://img.shields.io/github/last-commit/tzhouhc/interspaced.nvim) ![](https://img.shields.io/github/commit-activity/y/tzhouhc/interspaced.nvim)
- [ZreXoc/smart-paste.nvim](https://github.com/ZreXoc/smart-paste.nvim) ![](https://img.shields.io/github/stars/ZreXoc/smart-paste.nvim) ![](https://img.shields.io/github/last-commit/ZreXoc/smart-paste.nvim) ![](https://img.shields.io/github/commit-activity/y/ZreXoc/smart-paste.nvim)
- [nemanjamalesija/smart-paste.nvim](https://github.com/nemanjamalesija/smart-paste.nvim) ![](https://img.shields.io/github/stars/nemanjamalesija/smart-paste.nvim) ![](https://img.shields.io/github/last-commit/nemanjamalesija/smart-paste.nvim) ![](https://img.shields.io/github/commit-activity/y/nemanjamalesija/smart-paste.nvim)
- [tenmo2003/stringscape.nvim](https://github.com/tenmo2003/stringscape.nvim) ![](https://img.shields.io/github/stars/tenmo2003/stringscape.nvim) ![](https://img.shields.io/github/last-commit/tenmo2003/stringscape.nvim) ![](https://img.shields.io/github/commit-activity/y/tenmo2003/stringscape.nvim)
- [ntk148v/yankdown.nvim](https://github.com/ntk148v/yankdown.nvim) ![](https://img.shields.io/github/stars/ntk148v/yankdown.nvim) ![](https://img.shields.io/github/last-commit/ntk148v/yankdown.nvim) ![](https://img.shields.io/github/commit-activity/y/ntk148v/yankdown.nvim)
- [gpappasunb/insert-visual-paste.nvim](https://github.com/gpappasunb/insert-visual-paste.nvim) ![](https://img.shields.io/github/stars/gpappasunb/insert-visual-paste.nvim) ![](https://img.shields.io/github/last-commit/gpappasunb/insert-visual-paste.nvim) ![](https://img.shields.io/github/commit-activity/y/gpappasunb/insert-visual-paste.nvim)
- [alpayne/normalize-paste.nvim](https://github.com/alpayne/normalize-paste.nvim) ![](https://img.shields.io/github/stars/alpayne/normalize-paste.nvim) ![](https://img.shields.io/github/last-commit/alpayne/normalize-paste.nvim) ![](https://img.shields.io/github/commit-activity/y/alpayne/normalize-paste.nvim)

### Cyclic paste

- [gbprod/yanky.nvim](https://github.com/gbprod/yanky.nvim) ![](https://img.shields.io/github/stars/gbprod/yanky.nvim) ![](https://img.shields.io/github/last-commit/gbprod/yanky.nvim) ![](https://img.shields.io/github/commit-activity/y/gbprod/yanky.nvim)
- [bfredl/nvim-miniyank](https://github.com/bfredl/nvim-miniyank) ![](https://img.shields.io/github/stars/bfredl/nvim-miniyank) ![](https://img.shields.io/github/last-commit/bfredl/nvim-miniyank) ![](https://img.shields.io/github/commit-activity/y/bfredl/nvim-miniyank)
- [hrsh7th/nvim-pasta](https://github.com/hrsh7th/nvim-pasta) ![](https://img.shields.io/github/stars/hrsh7th/nvim-pasta) ![](https://img.shields.io/github/last-commit/hrsh7th/nvim-pasta) ![](https://img.shields.io/github/commit-activity/y/hrsh7th/nvim-pasta)
- [notomo/clpb.nvim](https://github.com/notomo/clpb.nvim) ![](https://img.shields.io/github/stars/notomo/clpb.nvim) ![](https://img.shields.io/github/last-commit/notomo/clpb.nvim) ![](https://img.shields.io/github/commit-activity/y/notomo/clpb.nvim)

### Mac

- [mattdibi/incolla.nvim](https://github.com/mattdibi/incolla.nvim) ![](https://img.shields.io/github/stars/mattdibi/incolla.nvim) ![](https://img.shields.io/github/last-commit/mattdibi/incolla.nvim) ![](https://img.shields.io/github/commit-activity/y/mattdibi/incolla.nvim)

## Cut

- [maarutan/nvim-nocut](https://github.com/maarutan/nvim-nocut) ![](https://img.shields.io/github/stars/maarutan/nvim-nocut) ![](https://img.shields.io/github/last-commit/maarutan/nvim-nocut) ![](https://img.shields.io/github/commit-activity/y/maarutan/nvim-nocut)
- [Bajortski/ghost-cut.nvim](https://github.com/Bajortski/ghost-cut.nvim) ![](https://img.shields.io/github/stars/Bajortski/ghost-cut.nvim) ![](https://img.shields.io/github/last-commit/Bajortski/ghost-cut.nvim) ![](https://img.shields.io/github/commit-activity/y/Bajortski/ghost-cut.nvim)
