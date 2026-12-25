# Table of Contents

<!-- toc -->

- [Javascript/Typescript](#javascripttypescript)
  - [string](#string)
  - [import](#import)
  - [console.log](#consolelog)
  - [export](#export)
  - [Type](#type)
  - [index.js](#indexjs)
  - [Package](#package)
    - [i18next](#i18next)
    - [UI](#ui)
      - [shadcn](#shadcn)
  - [Jsx](#jsx)
- [Toolchain](#toolchain)
  - [tsc(TypeScript compiler)](#tsctypescript-compiler)
  - [typescript-go](#typescript-go)
  - [Type check](#type-check)
  - [Formatter](#formatter)
  - [Lint](#lint)
    - [eslint](#eslint)
    - [OXC](#oxc)
  - [tsserver](#tsserver)
  - [JSON](#json)
  - [Test](#test)
    - [Jasmine](#jasmine)
  - [Debug](#debug)
  - [jsdoc](#jsdoc)
  - [Task Runner](#task-runner)
    - [yarn](#yarn)
    - [npm](#npm)
    - [pnpm](#pnpm)
    - [Biome](#biome)
    - [Vite](#vite)
    - [Playground](#playground)
  - [refactor](#refactor)
- [HTML](#html)
  - [conceal](#conceal)
  - [live server](#live-server)
  - [Static site](#static-site)
- [CSS](#css)
  - [tailwind](#tailwind)
  - [SCSS](#scss)
  - [pixel size](#pixel-size)
  - [Bulma](#bulma)
- [Framework](#framework)
  - [React](#react)
    - [Next.js](#nextjs)
  - [Vue](#vue)
    - [Vleam](#vleam)
    - [Nuxt](#nuxt)
  - [Angular](#angular)
  - [Alpine.js](#alpinejs)
  - [Svelte](#svelte)
  - [WebJS](#webjs)
  - [Node.js](#nodejs)
  - [Deno](#deno)
  - [Bun](#bun)
  - [NestJS](#nestjs)
  - [AdonisJS](#adonisjs)
  - [Electron](#electron)
  - [Bootstrap](#bootstrap)
  - [mjml](#mjml)
  - [Hygen](#hygen)
  - [Ember](#ember)
    - [p5.js](#p5js)
  - [Elemix](#elemix)
  - [Datastar](#datastar)
  - [Megh](#megh)
- [Template Engine](#template-engine)
  - [Jinja](#jinja)
  - [Edge.js](#edgejs)
  - [EJS](#ejs)

<!-- tocstop -->

## Javascript/Typescript

- [ray-x/web-tools.nvim](https://github.com/ray-x/web-tools.nvim) ![](https://img.shields.io/github/stars/ray-x/web-tools.nvim) ![](https://img.shields.io/github/last-commit/ray-x/web-tools.nvim) ![](https://img.shields.io/github/commit-activity/y/ray-x/web-tools.nvim)
- [blevantovych/printer.nvim](https://github.com/blevantovych/printer.nvim) ![](https://img.shields.io/github/stars/blevantovych/printer.nvim) ![](https://img.shields.io/github/last-commit/blevantovych/printer.nvim) ![](https://img.shields.io/github/commit-activity/y/blevantovych/printer.nvim)
- [yioneko/nvim-vtsls](https://github.com/yioneko/nvim-vtsls) ![](https://img.shields.io/github/stars/yioneko/nvim-vtsls) ![](https://img.shields.io/github/last-commit/yioneko/nvim-vtsls) ![](https://img.shields.io/github/commit-activity/y/yioneko/nvim-vtsls)
- [marilari88/twoslash-queries.nvim](https://github.com/marilari88/twoslash-queries.nvim) ![](https://img.shields.io/github/stars/marilari88/twoslash-queries.nvim) ![](https://img.shields.io/github/last-commit/marilari88/twoslash-queries.nvim) ![](https://img.shields.io/github/commit-activity/y/marilari88/twoslash-queries.nvim)
- [bennypowers/template-literal-comments.nvim](https://github.com/bennypowers/template-literal-comments.nvim) ![](https://img.shields.io/github/stars/bennypowers/template-literal-comments.nvim) ![](https://img.shields.io/github/last-commit/bennypowers/template-literal-comments.nvim) ![](https://img.shields.io/github/commit-activity/y/bennypowers/template-literal-comments.nvim)
- [pmizio/typescript-tools.nvim](https://github.com/pmizio/typescript-tools.nvim) ![](https://img.shields.io/github/stars/pmizio/typescript-tools.nvim) ![](https://img.shields.io/github/last-commit/pmizio/typescript-tools.nvim) ![](https://img.shields.io/github/commit-activity/y/pmizio/typescript-tools.nvim)
- [llllvvuu/nvim-js-actions](https://github.com/llllvvuu/nvim-js-actions) ![](https://img.shields.io/github/stars/llllvvuu/nvim-js-actions) ![](https://img.shields.io/github/last-commit/llllvvuu/nvim-js-actions) ![](https://img.shields.io/github/commit-activity/y/llllvvuu/nvim-js-actions)
- [github-naresh/auto-fold-imports.nvim](https://github.com/github-naresh/auto-fold-imports.nvim) ![](https://img.shields.io/github/stars/github-naresh/auto-fold-imports.nvim) ![](https://img.shields.io/github/last-commit/github-naresh/auto-fold-imports.nvim) ![](https://img.shields.io/github/commit-activity/y/github-naresh/auto-fold-imports.nvim)
- [ewal/ember-altrel.nvim](https://github.com/ewal/ember-altrel.nvim) ![](https://img.shields.io/github/stars/ewal/ember-altrel.nvim) ![](https://img.shields.io/github/last-commit/ewal/ember-altrel.nvim) ![](https://img.shields.io/github/commit-activity/y/ewal/ember-altrel.nvim)
- [roycrippen4/webdev.nvim](https://github.com/roycrippen4/webdev.nvim) ![](https://img.shields.io/github/stars/roycrippen4/webdev.nvim) ![](https://img.shields.io/github/last-commit/roycrippen4/webdev.nvim) ![](https://img.shields.io/github/commit-activity/y/roycrippen4/webdev.nvim)
- [diananem/ascend.nvim](https://github.com/diananem/ascend.nvim) ![](https://img.shields.io/github/stars/diananem/ascend.nvim) ![](https://img.shields.io/github/last-commit/diananem/ascend.nvim) ![](https://img.shields.io/github/commit-activity/y/diananem/ascend.nvim)
- [RielJ/ts-sql.nvim](https://github.com/RielJ/ts-sql.nvim) ![](https://img.shields.io/github/stars/RielJ/ts-sql.nvim) ![](https://img.shields.io/github/last-commit/RielJ/ts-sql.nvim) ![](https://img.shields.io/github/commit-activity/y/RielJ/ts-sql.nvim)
- [rashedInt32/hitch.nvim](https://github.com/rashedInt32/hitch.nvim) ![](https://img.shields.io/github/stars/rashedInt32/hitch.nvim) ![](https://img.shields.io/github/last-commit/rashedInt32/hitch.nvim) ![](https://img.shields.io/github/commit-activity/y/rashedInt32/hitch.nvim)

### string

- [fmillone/string-quotes.nvim](https://github.com/fmillone/string-quotes.nvim) ![](https://img.shields.io/github/stars/fmillone/string-quotes.nvim) ![](https://img.shields.io/github/last-commit/fmillone/string-quotes.nvim) ![](https://img.shields.io/github/commit-activity/y/fmillone/string-quotes.nvim)
- [aaaaargZombies/webcomponent-template-editor.nvim](https://github.com/aaaaargZombies/webcomponent-template-editor.nvim) ![](https://img.shields.io/github/stars/aaaaargZombies/webcomponent-template-editor.nvim) ![](https://img.shields.io/github/last-commit/aaaaargZombies/webcomponent-template-editor.nvim) ![](https://img.shields.io/github/commit-activity/y/aaaaargZombies/webcomponent-template-editor.nvim)
- [HSMF/autotemplate.nvim](https://github.com/HSMF/autotemplate.nvim) ![](https://img.shields.io/github/stars/HSMF/autotemplate.nvim) ![](https://img.shields.io/github/last-commit/HSMF/autotemplate.nvim) ![](https://img.shields.io/github/commit-activity/y/HSMF/autotemplate.nvim)

### import

- [dorage/ts-manual-import.nvim](https://github.com/dorage/ts-manual-import.nvim) ![](https://img.shields.io/github/stars/dorage/ts-manual-import.nvim) ![](https://img.shields.io/github/last-commit/dorage/ts-manual-import.nvim) ![](https://img.shields.io/github/commit-activity/y/dorage/ts-manual-import.nvim)
- [dimpu/import-size.nvim](https://github.com/dimpu/import-size.nvim) ![](https://img.shields.io/github/stars/dimpu/import-size.nvim) ![](https://img.shields.io/github/last-commit/dimpu/import-size.nvim) ![](https://img.shields.io/github/commit-activity/y/dimpu/import-size.nvim)
- [ducks/nvim-vandelay](https://github.com/ducks/nvim-vandelay) ![](https://img.shields.io/github/stars/ducks/nvim-vandelay) ![](https://img.shields.io/github/last-commit/ducks/nvim-vandelay) ![](https://img.shields.io/github/commit-activity/y/ducks/nvim-vandelay)
- [stuckinsnow/import-size.nvim](https://github.com/stuckinsnow/import-size.nvim) ![](https://img.shields.io/github/stars/stuckinsnow/import-size.nvim) ![](https://img.shields.io/github/last-commit/stuckinsnow/import-size.nvim) ![](https://img.shields.io/github/commit-activity/y/stuckinsnow/import-size.nvim)
- [h-jennings/import-tree.nvim](https://github.com/h-jennings/import-tree.nvim) ![](https://img.shields.io/github/stars/h-jennings/import-tree.nvim) ![](https://img.shields.io/github/last-commit/h-jennings/import-tree.nvim) ![](https://img.shields.io/github/commit-activity/y/h-jennings/import-tree.nvim)
- [sdgluck/import-goto.nvim](https://github.com/sdgluck/import-goto.nvim) ![](https://img.shields.io/github/stars/sdgluck/import-goto.nvim) ![](https://img.shields.io/github/last-commit/sdgluck/import-goto.nvim) ![](https://img.shields.io/github/commit-activity/y/sdgluck/import-goto.nvim)

### console.log

- [bad4iz/console.log.nvim](https://github.com/bad4iz/console.log.nvim) ![](https://img.shields.io/github/stars/bad4iz/console.log.nvim) ![](https://img.shields.io/github/last-commit/bad4iz/console.log.nvim) ![](https://img.shields.io/github/commit-activity/y/bad4iz/console.log.nvim)
- [sabinsthnp/nvim-log-insert](https://github.com/sabinsthnp/nvim-log-insert) ![](https://img.shields.io/github/stars/sabinsthnp/nvim-log-insert) ![](https://img.shields.io/github/last-commit/sabinsthnp/nvim-log-insert) ![](https://img.shields.io/github/commit-activity/y/sabinsthnp/nvim-log-insert)

### export

- [OsmarJoseph/Export.nvim](https://github.com/OsmarJoseph/Export.nvim) ![](https://img.shields.io/github/stars/OsmarJoseph/Export.nvim) ![](https://img.shields.io/github/last-commit/OsmarJoseph/Export.nvim) ![](https://img.shields.io/github/commit-activity/y/OsmarJoseph/Export.nvim)

### Type

- [marcos-brasil/fix-ts-var-hints.nvim](https://github.com/marcos-brasil/fix-ts-var-hints.nvim) ![](https://img.shields.io/github/stars/marcos-brasil/fix-ts-var-hints.nvim) ![](https://img.shields.io/github/last-commit/marcos-brasil/fix-ts-var-hints.nvim) ![](https://img.shields.io/github/commit-activity/y/marcos-brasil/fix-ts-var-hints.nvim)

### index.js

- [try-to-fly/create-index.nvim](https://github.com/try-to-fly/create-index.nvim) ![](https://img.shields.io/github/stars/try-to-fly/create-index.nvim) ![](https://img.shields.io/github/last-commit/try-to-fly/create-index.nvim) ![](https://img.shields.io/github/commit-activity/y/try-to-fly/create-index.nvim)
- [da-b1rmuda/autobarrel.nvim](https://github.com/da-b1rmuda/autobarrel.nvim) ![](https://img.shields.io/github/stars/da-b1rmuda/autobarrel.nvim) ![](https://img.shields.io/github/last-commit/da-b1rmuda/autobarrel.nvim) ![](https://img.shields.io/github/commit-activity/y/da-b1rmuda/autobarrel.nvim)

### Package

#### i18next

- [nabekou29/js-i18n.nvim](https://github.com/nabekou29/js-i18n.nvim) ![](https://img.shields.io/github/stars/nabekou29/js-i18n.nvim) ![](https://img.shields.io/github/last-commit/nabekou29/js-i18n.nvim) ![](https://img.shields.io/github/commit-activity/y/nabekou29/js-i18n.nvim)

#### UI

##### shadcn

- [BibekBhusal0/nvim-shadcn](https://github.com/BibekBhusal0/nvim-shadcn) ![](https://img.shields.io/github/stars/BibekBhusal0/nvim-shadcn) ![](https://img.shields.io/github/last-commit/BibekBhusal0/nvim-shadcn) ![](https://img.shields.io/github/commit-activity/y/BibekBhusal0/nvim-shadcn)

### Jsx

- [Apfelfrosch/jsxcomments.nvim](https://github.com/Apfelfrosch/jsxcomments.nvim) ![](https://img.shields.io/github/stars/Apfelfrosch/jsxcomments.nvim) ![](https://img.shields.io/github/last-commit/Apfelfrosch/jsxcomments.nvim) ![](https://img.shields.io/github/commit-activity/y/Apfelfrosch/jsxcomments.nvim)
- [nicholasxjy/rainbow-tags.nvim](https://github.com/nicholasxjy/rainbow-tags.nvim) ![](https://img.shields.io/github/stars/nicholasxjy/rainbow-tags.nvim) ![](https://img.shields.io/github/last-commit/nicholasxjy/rainbow-tags.nvim) ![](https://img.shields.io/github/commit-activity/y/nicholasxjy/rainbow-tags.nvim)

## Toolchain

### tsc(TypeScript compiler)

- [dmmulroy/tsc.nvim](https://github.com/dmmulroy/tsc.nvim) ![](https://img.shields.io/github/stars/dmmulroy/tsc.nvim) ![](https://img.shields.io/github/last-commit/dmmulroy/tsc.nvim) ![](https://img.shields.io/github/commit-activity/y/dmmulroy/tsc.nvim)
- [OlegGulevskyy/better-ts-errors.nvim](https://github.com/OlegGulevskyy/better-ts-errors.nvim) ![](https://img.shields.io/github/stars/OlegGulevskyy/better-ts-errors.nvim) ![](https://img.shields.io/github/last-commit/OlegGulevskyy/better-ts-errors.nvim) ![](https://img.shields.io/github/commit-activity/y/OlegGulevskyy/better-ts-errors.nvim)
- [dmmulroy/ts-error-translator.nvim](https://github.com/dmmulroy/ts-error-translator.nvim) ![](https://img.shields.io/github/stars/dmmulroy/ts-error-translator.nvim) ![](https://img.shields.io/github/last-commit/dmmulroy/ts-error-translator.nvim) ![](https://img.shields.io/github/commit-activity/y/dmmulroy/ts-error-translator.nvim)
- [LongYinStudio/ts-error-translator-plus.nvim](https://github.com/LongYinStudio/ts-error-translator-plus.nvim) ![](https://img.shields.io/github/stars/LongYinStudio/ts-error-translator-plus.nvim) ![](https://img.shields.io/github/last-commit/LongYinStudio/ts-error-translator-plus.nvim) ![](https://img.shields.io/github/commit-activity/y/LongYinStudio/ts-error-translator-plus.nvim)
- [MichaelOstermann/nvim-tsc](https://github.com/MichaelOstermann/nvim-tsc) ![](https://img.shields.io/github/stars/MichaelOstermann/nvim-tsc) ![](https://img.shields.io/github/last-commit/MichaelOstermann/nvim-tsc) ![](https://img.shields.io/github/commit-activity/y/MichaelOstermann/nvim-tsc)
- [EthanJWright/it-compiles.nvim](https://github.com/EthanJWright/it-compiles.nvim) ![](https://img.shields.io/github/stars/EthanJWright/it-compiles.nvim) ![](https://img.shields.io/github/last-commit/EthanJWright/it-compiles.nvim) ![](https://img.shields.io/github/commit-activity/y/EthanJWright/it-compiles.nvim)
- [jpwallace22/typelens.nvim](https://github.com/jpwallace22/typelens.nvim) ![](https://img.shields.io/github/stars/jpwallace22/typelens.nvim) ![](https://img.shields.io/github/last-commit/jpwallace22/typelens.nvim) ![](https://img.shields.io/github/commit-activity/y/jpwallace22/typelens.nvim)
- [jacksonmelcher/pretty-ts-errors.nvim](https://github.com/jacksonmelcher/pretty-ts-errors.nvim) ![](https://img.shields.io/github/stars/jacksonmelcher/pretty-ts-errors.nvim) ![](https://img.shields.io/github/last-commit/jacksonmelcher/pretty-ts-errors.nvim) ![](https://img.shields.io/github/commit-activity/y/jacksonmelcher/pretty-ts-errors.nvim)
- [rafaelmian1/tsc-errors.nvim](https://github.com/rafaelmian1/tsc-errors.nvim) ![](https://img.shields.io/github/stars/rafaelmian1/tsc-errors.nvim) ![](https://img.shields.io/github/last-commit/rafaelmian1/tsc-errors.nvim) ![](https://img.shields.io/github/commit-activity/y/rafaelmian1/tsc-errors.nvim)
- [youyoumu/pretty-ts-errors.nvim](https://github.com/youyoumu/pretty-ts-errors.nvim) ![](https://img.shields.io/github/stars/youyoumu/pretty-ts-errors.nvim) ![](https://img.shields.io/github/last-commit/youyoumu/pretty-ts-errors.nvim) ![](https://img.shields.io/github/commit-activity/y/youyoumu/pretty-ts-errors.nvim)
- [fulopkovacs/fix-ts-props.nvim](https://github.com/fulopkovacs/fix-ts-props.nvim) ![](https://img.shields.io/github/stars/fulopkovacs/fix-ts-props.nvim) ![](https://img.shields.io/github/last-commit/fulopkovacs/fix-ts-props.nvim) ![](https://img.shields.io/github/commit-activity/y/fulopkovacs/fix-ts-props.nvim)
- [enochchau/nvim-pretty-ts-errors](https://github.com/enochchau/nvim-pretty-ts-errors) ![](https://img.shields.io/github/stars/enochchau/nvim-pretty-ts-errors) ![](https://img.shields.io/github/last-commit/enochchau/nvim-pretty-ts-errors) ![](https://img.shields.io/github/commit-activity/y/enochchau/nvim-pretty-ts-errors)
- [rashedInt32/effect-error-pretty.nvim](https://github.com/rashedInt32/effect-error-pretty.nvim) ![](https://img.shields.io/github/stars/rashedInt32/effect-error-pretty.nvim) ![](https://img.shields.io/github/last-commit/rashedInt32/effect-error-pretty.nvim) ![](https://img.shields.io/github/commit-activity/y/rashedInt32/effect-error-pretty.nvim)
- [rashedInt32/jury.nvim](https://github.com/rashedInt32/jury.nvim) ![](https://img.shields.io/github/stars/rashedInt32/jury.nvim) ![](https://img.shields.io/github/last-commit/rashedInt32/jury.nvim) ![](https://img.shields.io/github/commit-activity/y/rashedInt32/jury.nvim)
- [harukikuri/tsconfig-lens.nvim](https://github.com/harukikuri/tsconfig-lens.nvim) ![](https://img.shields.io/github/stars/harukikuri/tsconfig-lens.nvim) ![](https://img.shields.io/github/last-commit/harukikuri/tsconfig-lens.nvim) ![](https://img.shields.io/github/commit-activity/y/harukikuri/tsconfig-lens.nvim)

### typescript-go

- [josa42/nvim-tsgo](https://github.com/josa42/nvim-tsgo) ![](https://img.shields.io/github/stars/josa42/nvim-tsgo) ![](https://img.shields.io/github/last-commit/josa42/nvim-tsgo) ![](https://img.shields.io/github/commit-activity/y/josa42/nvim-tsgo)
- [faruzzy/tsgo.nvim](https://github.com/faruzzy/tsgo.nvim) ![](https://img.shields.io/github/stars/faruzzy/tsgo.nvim) ![](https://img.shields.io/github/last-commit/faruzzy/tsgo.nvim) ![](https://img.shields.io/github/commit-activity/y/faruzzy/tsgo.nvim)

### Type check

- [jellydn/typecheck.nvim](https://github.com/jellydn/typecheck.nvim) ![](https://img.shields.io/github/stars/jellydn/typecheck.nvim) ![](https://img.shields.io/github/last-commit/jellydn/typecheck.nvim) ![](https://img.shields.io/github/commit-activity/y/jellydn/typecheck.nvim)
- [Canciller/typescript-type-checker.nvim](https://github.com/Canciller/typescript-type-checker.nvim) ![](https://img.shields.io/github/stars/Canciller/typescript-type-checker.nvim) ![](https://img.shields.io/github/last-commit/Canciller/typescript-type-checker.nvim) ![](https://img.shields.io/github/commit-activity/y/Canciller/typescript-type-checker.nvim)

### Formatter

- [MunifTanjim/prettier.nvim](https://github.com/MunifTanjim/prettier.nvim) ![](https://img.shields.io/github/stars/MunifTanjim/prettier.nvim) ![](https://img.shields.io/github/last-commit/MunifTanjim/prettier.nvim) ![](https://img.shields.io/github/commit-activity/y/MunifTanjim/prettier.nvim)
- [numToStr/prettierrc.nvim](https://github.com/numToStr/prettierrc.nvim) ![](https://img.shields.io/github/stars/numToStr/prettierrc.nvim) ![](https://img.shields.io/github/last-commit/numToStr/prettierrc.nvim) ![](https://img.shields.io/github/commit-activity/y/numToStr/prettierrc.nvim)
- [AlejandroSuero/pretty-ts-errors.nvim](https://github.com/AlejandroSuero/pretty-ts-errors.nvim) ![](https://img.shields.io/github/stars/AlejandroSuero/pretty-ts-errors.nvim) ![](https://img.shields.io/github/last-commit/AlejandroSuero/pretty-ts-errors.nvim) ![](https://img.shields.io/github/commit-activity/y/AlejandroSuero/pretty-ts-errors.nvim)
- [z0rzi/format-ts-errors.nvim](https://github.com/z0rzi/format-ts-errors.nvim) ![](https://img.shields.io/github/stars/z0rzi/format-ts-errors.nvim) ![](https://img.shields.io/github/last-commit/z0rzi/format-ts-errors.nvim) ![](https://img.shields.io/github/commit-activity/y/z0rzi/format-ts-errors.nvim)
- [simeonoff/telescope-pretty-pickers.nvim](https://github.com/simeonoff/telescope-pretty-pickers.nvim) ![](https://img.shields.io/github/stars/simeonoff/telescope-pretty-pickers.nvim) ![](https://img.shields.io/github/last-commit/simeonoff/telescope-pretty-pickers.nvim) ![](https://img.shields.io/github/commit-activity/y/simeonoff/telescope-pretty-pickers.nvim)

### Lint

- [xeind/vallow.nvim](https://github.com/xeind/vallow.nvim) ![](https://img.shields.io/github/stars/xeind/vallow.nvim) ![](https://img.shields.io/github/last-commit/xeind/vallow.nvim) ![](https://img.shields.io/github/commit-activity/y/xeind/vallow.nvim)

#### eslint

- [ceceppa/lint.nvim](https://github.com/ceceppa/lint.nvim) ![](https://img.shields.io/github/stars/ceceppa/lint.nvim) ![](https://img.shields.io/github/last-commit/ceceppa/lint.nvim) ![](https://img.shields.io/github/commit-activity/y/ceceppa/lint.nvim)
- [gi4c0/lint-node.nvim](https://github.com/gi4c0/lint-node.nvim) ![](https://img.shields.io/github/stars/gi4c0/lint-node.nvim) ![](https://img.shields.io/github/last-commit/gi4c0/lint-node.nvim) ![](https://img.shields.io/github/commit-activity/y/gi4c0/lint-node.nvim)
- [stornquist/eslint-workspace-linter.nvim](https://github.com/stornquist/eslint-workspace-linter.nvim) ![](https://img.shields.io/github/stars/stornquist/eslint-workspace-linter.nvim) ![](https://img.shields.io/github/last-commit/stornquist/eslint-workspace-linter.nvim) ![](https://img.shields.io/github/commit-activity/y/stornquist/eslint-workspace-linter.nvim)
- [esmuellert/nvim-eslint](https://github.com/esmuellert/nvim-eslint) ![](https://img.shields.io/github/stars/esmuellert/nvim-eslint) ![](https://img.shields.io/github/last-commit/esmuellert/nvim-eslint) ![](https://img.shields.io/github/commit-activity/y/esmuellert/nvim-eslint)

#### OXC

- [soulsam480/nvim-oxlint](https://github.com/soulsam480/nvim-oxlint) ![](https://img.shields.io/github/stars/soulsam480/nvim-oxlint) ![](https://img.shields.io/github/last-commit/soulsam480/nvim-oxlint) ![](https://img.shields.io/github/commit-activity/y/soulsam480/nvim-oxlint)
- [SimeonGrancharov/nvim-oxlint-fix-on-save](https://github.com/SimeonGrancharov/nvim-oxlint-fix-on-save) ![](https://img.shields.io/github/stars/SimeonGrancharov/nvim-oxlint-fix-on-save) ![](https://img.shields.io/github/last-commit/SimeonGrancharov/nvim-oxlint-fix-on-save) ![](https://img.shields.io/github/commit-activity/y/SimeonGrancharov/nvim-oxlint-fix-on-save)

### tsserver

- [davidosomething/format-ts-errors.nvim](https://github.com/davidosomething/format-ts-errors.nvim) ![](https://img.shields.io/github/stars/davidosomething/format-ts-errors.nvim) ![](https://img.shields.io/github/last-commit/davidosomething/format-ts-errors.nvim) ![](https://img.shields.io/github/commit-activity/y/davidosomething/format-ts-errors.nvim)
- [stornquist/tsserver-workspace-linter.nvim](https://github.com/stornquist/tsserver-workspace-linter.nvim) ![](https://img.shields.io/github/stars/stornquist/tsserver-workspace-linter.nvim) ![](https://img.shields.io/github/last-commit/stornquist/tsserver-workspace-linter.nvim) ![](https://img.shields.io/github/commit-activity/y/stornquist/tsserver-workspace-linter.nvim)
- [davidfriar/tserrors.nvim](https://github.com/davidfriar/tserrors.nvim) ![](https://img.shields.io/github/stars/davidfriar/tserrors.nvim) ![](https://img.shields.io/github/last-commit/davidfriar/tserrors.nvim) ![](https://img.shields.io/github/commit-activity/y/davidfriar/tserrors.nvim)

### JSON

- [redoxahmii/json-to-types.nvim](https://github.com/redoxahmii/json-to-types.nvim) ![](https://img.shields.io/github/stars/redoxahmii/json-to-types.nvim) ![](https://img.shields.io/github/last-commit/redoxahmii/json-to-types.nvim) ![](https://img.shields.io/github/commit-activity/y/redoxahmii/json-to-types.nvim)
- [koengommers/telescope-data-paths.nvim](https://github.com/koengommers/telescope-data-paths.nvim) ![](https://img.shields.io/github/stars/koengommers/telescope-data-paths.nvim) ![](https://img.shields.io/github/last-commit/koengommers/telescope-data-paths.nvim) ![](https://img.shields.io/github/commit-activity/y/koengommers/telescope-data-paths.nvim)

### Test

- [David-Kunz/jester](https://github.com/David-Kunz/jester) ![](https://img.shields.io/github/stars/David-Kunz/jester) ![](https://img.shields.io/github/last-commit/David-Kunz/jester) ![](https://img.shields.io/github/commit-activity/y/David-Kunz/jester)
- [chuck-flowers/jest.nvim](https://github.com/chuck-flowers/jest.nvim) ![](https://img.shields.io/github/stars/chuck-flowers/jest.nvim) ![](https://img.shields.io/github/last-commit/chuck-flowers/jest.nvim) ![](https://img.shields.io/github/commit-activity/y/chuck-flowers/jest.nvim)
- [justinrassier/jesting.nvim](https://github.com/justinrassier/jesting.nvim) ![](https://img.shields.io/github/stars/justinrassier/jesting.nvim) ![](https://img.shields.io/github/last-commit/justinrassier/jesting.nvim) ![](https://img.shields.io/github/commit-activity/y/justinrassier/jesting.nvim)
- [adl3879/jest-runner.nvim](https://github.com/adl3879/jest-runner.nvim) ![](https://img.shields.io/github/stars/adl3879/jest-runner.nvim) ![](https://img.shields.io/github/last-commit/adl3879/jest-runner.nvim) ![](https://img.shields.io/github/commit-activity/y/adl3879/jest-runner.nvim)
- [raine/testonly.nvim](https://github.com/raine/testonly.nvim) ![](https://img.shields.io/github/stars/raine/testonly.nvim) ![](https://img.shields.io/github/last-commit/raine/testonly.nvim) ![](https://img.shields.io/github/commit-activity/y/raine/testonly.nvim)
- [zivlakmilos/TestRunner.nvim](https://github.com/zivlakmilos/TestRunner.nvim) ![](https://img.shields.io/github/stars/zivlakmilos/TestRunner.nvim) ![](https://img.shields.io/github/last-commit/zivlakmilos/TestRunner.nvim) ![](https://img.shields.io/github/commit-activity/y/zivlakmilos/TestRunner.nvim)
- [agus-ameig/jest-test.nvim](https://github.com/agus-ameig/jest-test.nvim) ![](https://img.shields.io/github/stars/agus-ameig/jest-test.nvim) ![](https://img.shields.io/github/last-commit/agus-ameig/jest-test.nvim) ![](https://img.shields.io/github/commit-activity/y/agus-ameig/jest-test.nvim)
- [sashankr98/nvim-jester](https://github.com/sashankr98/nvim-jester) ![](https://img.shields.io/github/stars/sashankr98/nvim-jester) ![](https://img.shields.io/github/last-commit/sashankr98/nvim-jester) ![](https://img.shields.io/github/commit-activity/y/sashankr98/nvim-jester)
- [nicolasgandrade/jest-runner.nvim](https://github.com/nicolasgandrade/jest-runner.nvim) ![](https://img.shields.io/github/stars/nicolasgandrade/jest-runner.nvim) ![](https://img.shields.io/github/last-commit/nicolasgandrade/jest-runner.nvim) ![](https://img.shields.io/github/commit-activity/y/nicolasgandrade/jest-runner.nvim)
- [hxsggsz/test-it.nvim](https://github.com/hxsggsz/test-it.nvim) ![](https://img.shields.io/github/stars/hxsggsz/test-it.nvim) ![](https://img.shields.io/github/last-commit/hxsggsz/test-it.nvim) ![](https://img.shields.io/github/commit-activity/y/hxsggsz/test-it.nvim)

#### Jasmine

- [greggannicott/jasmine-toggle.nvim](https://github.com/greggannicott/jasmine-toggle.nvim) ![](https://img.shields.io/github/stars/greggannicott/jasmine-toggle.nvim) ![](https://img.shields.io/github/last-commit/greggannicott/jasmine-toggle.nvim) ![](https://img.shields.io/github/commit-activity/y/greggannicott/jasmine-toggle.nvim)

### Debug

- [M1z23R/quicks.nvim](https://github.com/M1z23R/quicks.nvim) ![](https://img.shields.io/github/stars/M1z23R/quicks.nvim) ![](https://img.shields.io/github/last-commit/M1z23R/quicks.nvim) ![](https://img.shields.io/github/commit-activity/y/M1z23R/quicks.nvim)

### jsdoc

- [joeldotdias/jsdoc-switch.nvim](https://github.com/joeldotdias/jsdoc-switch.nvim) ![](https://img.shields.io/github/stars/joeldotdias/jsdoc-switch.nvim) ![](https://img.shields.io/github/last-commit/joeldotdias/jsdoc-switch.nvim) ![](https://img.shields.io/github/commit-activity/y/joeldotdias/jsdoc-switch.nvim)
- [anmol-fzr/js-docs-mdn.nvim](https://github.com/anmol-fzr/js-docs-mdn.nvim) ![](https://img.shields.io/github/stars/anmol-fzr/js-docs-mdn.nvim) ![](https://img.shields.io/github/last-commit/anmol-fzr/js-docs-mdn.nvim) ![](https://img.shields.io/github/commit-activity/y/anmol-fzr/js-docs-mdn.nvim)

### Task Runner

#### yarn

- [gugahoi/yarn.nvim](https://github.com/gugahoi/yarn.nvim) ![](https://img.shields.io/github/stars/gugahoi/yarn.nvim) ![](https://img.shields.io/github/last-commit/gugahoi/yarn.nvim) ![](https://img.shields.io/github/commit-activity/y/gugahoi/yarn.nvim)

#### npm

- [vuki656/package-info.nvim](https://github.com/vuki656/package-info.nvim) ![](https://img.shields.io/github/stars/vuki656/package-info.nvim) ![](https://img.shields.io/github/last-commit/vuki656/package-info.nvim) ![](https://img.shields.io/github/commit-activity/y/vuki656/package-info.nvim)
- [nvim-telescope/telescope-node-modules.nvim](https://github.com/nvim-telescope/telescope-node-modules.nvim) ![](https://img.shields.io/github/stars/nvim-telescope/telescope-node-modules.nvim) ![](https://img.shields.io/github/last-commit/nvim-telescope/telescope-node-modules.nvim) ![](https://img.shields.io/github/commit-activity/y/nvim-telescope/telescope-node-modules.nvim)
- [elianiva/telescope-npm.nvim](https://github.com/elianiva/telescope-npm.nvim) ![](https://img.shields.io/github/stars/elianiva/telescope-npm.nvim) ![](https://img.shields.io/github/last-commit/elianiva/telescope-npm.nvim) ![](https://img.shields.io/github/commit-activity/y/elianiva/telescope-npm.nvim)
- [azizgharbi/nodePackageCheck.nvim](https://github.com/azizgharbi/nodePackageCheck.nvim) ![](https://img.shields.io/github/stars/azizgharbi/nodePackageCheck.nvim) ![](https://img.shields.io/github/last-commit/azizgharbi/nodePackageCheck.nvim) ![](https://img.shields.io/github/commit-activity/y/azizgharbi/nodePackageCheck.nvim)
- [pipoprods/nvm.nvim](https://github.com/pipoprods/nvm.nvim) ![](https://img.shields.io/github/stars/pipoprods/nvm.nvim) ![](https://img.shields.io/github/last-commit/pipoprods/nvm.nvim) ![](https://img.shields.io/github/commit-activity/y/pipoprods/nvm.nvim)
- [ferrgo/telescope-npm-scripts.nvim](https://github.com/ferrgo/telescope-npm-scripts.nvim) ![](https://img.shields.io/github/stars/ferrgo/telescope-npm-scripts.nvim) ![](https://img.shields.io/github/last-commit/ferrgo/telescope-npm-scripts.nvim) ![](https://img.shields.io/github/commit-activity/y/ferrgo/telescope-npm-scripts.nvim)
- [roycrippen4/package-info.nvim](https://github.com/roycrippen4/package-info.nvim) ![](https://img.shields.io/github/stars/roycrippen4/package-info.nvim) ![](https://img.shields.io/github/last-commit/roycrippen4/package-info.nvim) ![](https://img.shields.io/github/commit-activity/y/roycrippen4/package-info.nvim)
- [diegofigs/npackages.nvim](https://github.com/diegofigs/npackages.nvim) ![](https://img.shields.io/github/stars/diegofigs/npackages.nvim) ![](https://img.shields.io/github/last-commit/diegofigs/npackages.nvim) ![](https://img.shields.io/github/commit-activity/y/diegofigs/npackages.nvim)
- [sajjathossain/nvim-npm](https://github.com/sajjathossain/nvim-npm) ![](https://img.shields.io/github/stars/sajjathossain/nvim-npm) ![](https://img.shields.io/github/last-commit/sajjathossain/nvim-npm) ![](https://img.shields.io/github/commit-activity/y/sajjathossain/nvim-npm)
- [maxolasersquad/npm-scripts.nvim](https://github.com/maxolasersquad/npm-scripts.nvim) ![](https://img.shields.io/github/stars/maxolasersquad/npm-scripts.nvim) ![](https://img.shields.io/github/last-commit/maxolasersquad/npm-scripts.nvim) ![](https://img.shields.io/github/commit-activity/y/maxolasersquad/npm-scripts.nvim)
- [antonk52/npm_scripts.nvim](https://github.com/antonk52/npm_scripts.nvim) ![](https://img.shields.io/github/stars/antonk52/npm_scripts.nvim) ![](https://img.shields.io/github/last-commit/antonk52/npm_scripts.nvim) ![](https://img.shields.io/github/commit-activity/y/antonk52/npm_scripts.nvim)
- [danitrap/version-lens.nvim](https://github.com/danitrap/version-lens.nvim) ![](https://img.shields.io/github/stars/danitrap/version-lens.nvim) ![](https://img.shields.io/github/last-commit/danitrap/version-lens.nvim) ![](https://img.shields.io/github/commit-activity/y/danitrap/version-lens.nvim)
- [MerryChaos/package-versions.nvim](https://github.com/MerryChaos/package-versions.nvim) ![](https://img.shields.io/github/stars/MerryChaos/package-versions.nvim) ![](https://img.shields.io/github/last-commit/MerryChaos/package-versions.nvim) ![](https://img.shields.io/github/commit-activity/y/MerryChaos/package-versions.nvim)
- [banjo/package-pilot.nvim](https://github.com/banjo/package-pilot.nvim) ![](https://img.shields.io/github/stars/banjo/package-pilot.nvim) ![](https://img.shields.io/github/last-commit/banjo/package-pilot.nvim) ![](https://img.shields.io/github/commit-activity/y/banjo/package-pilot.nvim)
- [pxnditxyr/npm-info.nvim](https://github.com/pxnditxyr/npm-info.nvim) ![](https://img.shields.io/github/stars/pxnditxyr/npm-info.nvim) ![](https://img.shields.io/github/last-commit/pxnditxyr/npm-info.nvim) ![](https://img.shields.io/github/commit-activity/y/pxnditxyr/npm-info.nvim)
- [alexandre-abrioux/blink-cmp-npm.nvim](https://github.com/alexandre-abrioux/blink-cmp-npm.nvim) ![](https://img.shields.io/github/stars/alexandre-abrioux/blink-cmp-npm.nvim) ![](https://img.shields.io/github/last-commit/alexandre-abrioux/blink-cmp-npm.nvim) ![](https://img.shields.io/github/commit-activity/y/alexandre-abrioux/blink-cmp-npm.nvim)
- [angelinuxx/npm-lens.nvim](https://github.com/angelinuxx/npm-lens.nvim) ![](https://img.shields.io/github/stars/angelinuxx/npm-lens.nvim) ![](https://img.shields.io/github/last-commit/angelinuxx/npm-lens.nvim) ![](https://img.shields.io/github/commit-activity/y/angelinuxx/npm-lens.nvim)
- [pojokcodeid/npm-runner.nvim](https://github.com/pojokcodeid/npm-runner.nvim) ![](https://img.shields.io/github/stars/pojokcodeid/npm-runner.nvim) ![](https://img.shields.io/github/last-commit/pojokcodeid/npm-runner.nvim) ![](https://img.shields.io/github/commit-activity/y/pojokcodeid/npm-runner.nvim)
- [anisthdev/npm-runner.nvim](https://github.com/anisthdev/npm-runner.nvim) ![](https://img.shields.io/github/stars/anisthdev/npm-runner.nvim) ![](https://img.shields.io/github/last-commit/anisthdev/npm-runner.nvim) ![](https://img.shields.io/github/commit-activity/y/anisthdev/npm-runner.nvim)
- [valVk/npm-latest.nvim](https://github.com/valVk/npm-latest.nvim) ![](https://img.shields.io/github/stars/valVk/npm-latest.nvim) ![](https://img.shields.io/github/last-commit/valVk/npm-latest.nvim) ![](https://img.shields.io/github/commit-activity/y/valVk/npm-latest.nvim)
- [Daydreamer-riri/catalog-lens.nvim](https://github.com/Daydreamer-riri/catalog-lens.nvim) ![](https://img.shields.io/github/stars/Daydreamer-riri/catalog-lens.nvim) ![](https://img.shields.io/github/last-commit/Daydreamer-riri/catalog-lens.nvim) ![](https://img.shields.io/github/commit-activity/y/Daydreamer-riri/catalog-lens.nvim)
- [datewu/packages.nvim](https://github.com/datewu/packages.nvim) ![](https://img.shields.io/github/stars/datewu/packages.nvim) ![](https://img.shields.io/github/last-commit/datewu/packages.nvim) ![](https://img.shields.io/github/commit-activity/y/datewu/packages.nvim)

#### pnpm

- [lukahartwig/pnpm.nvim](https://github.com/lukahartwig/pnpm.nvim) ![](https://img.shields.io/github/stars/lukahartwig/pnpm.nvim) ![](https://img.shields.io/github/last-commit/lukahartwig/pnpm.nvim) ![](https://img.shields.io/github/commit-activity/y/lukahartwig/pnpm.nvim)
- [m-jovan/telescope-pnpm-workspace.nvim](https://github.com/m-jovan/telescope-pnpm-workspace.nvim) ![](https://img.shields.io/github/stars/m-jovan/telescope-pnpm-workspace.nvim) ![](https://img.shields.io/github/last-commit/m-jovan/telescope-pnpm-workspace.nvim) ![](https://img.shields.io/github/commit-activity/y/m-jovan/telescope-pnpm-workspace.nvim)
- [ryoppippi/nvim-pnpm-catalog-lens](https://github.com/ryoppippi/nvim-pnpm-catalog-lens) ![](https://img.shields.io/github/stars/ryoppippi/nvim-pnpm-catalog-lens) ![](https://img.shields.io/github/last-commit/ryoppippi/nvim-pnpm-catalog-lens) ![](https://img.shields.io/github/commit-activity/y/ryoppippi/nvim-pnpm-catalog-lens)
- [CaseyMichael/telescope-pnpm-monorepo.nvim](https://github.com/CaseyMichael/telescope-pnpm-monorepo.nvim) ![](https://img.shields.io/github/stars/CaseyMichael/telescope-pnpm-monorepo.nvim) ![](https://img.shields.io/github/last-commit/CaseyMichael/telescope-pnpm-monorepo.nvim) ![](https://img.shields.io/github/commit-activity/y/CaseyMichael/telescope-pnpm-monorepo.nvim)
- [andromediano/pnpm-catalog-info.nvim](https://github.com/andromediano/pnpm-catalog-info.nvim) ![](https://img.shields.io/github/stars/andromediano/pnpm-catalog-info.nvim) ![](https://img.shields.io/github/last-commit/andromediano/pnpm-catalog-info.nvim) ![](https://img.shields.io/github/commit-activity/y/andromediano/pnpm-catalog-info.nvim)

#### Biome

- [AlexBeauchemin/biome-lint.nvim](https://github.com/AlexBeauchemin/biome-lint.nvim) ![](https://img.shields.io/github/stars/AlexBeauchemin/biome-lint.nvim) ![](https://img.shields.io/github/last-commit/AlexBeauchemin/biome-lint.nvim) ![](https://img.shields.io/github/commit-activity/y/AlexBeauchemin/biome-lint.nvim)

#### Vite

- [bassamsdata/vite.nvim](https://github.com/bassamsdata/vite.nvim) ![](https://img.shields.io/github/stars/bassamsdata/vite.nvim) ![](https://img.shields.io/github/last-commit/bassamsdata/vite.nvim) ![](https://img.shields.io/github/commit-activity/y/bassamsdata/vite.nvim)
- [MarcWeber/nvim-vite-launch-editor](https://github.com/MarcWeber/nvim-vite-launch-editor) ![](https://img.shields.io/github/stars/MarcWeber/nvim-vite-launch-editor) ![](https://img.shields.io/github/last-commit/MarcWeber/nvim-vite-launch-editor) ![](https://img.shields.io/github/commit-activity/y/MarcWeber/nvim-vite-launch-editor)

#### Playground

- [barspielberg/jsplayground.nvim](https://github.com/barspielberg/jsplayground.nvim) ![](https://img.shields.io/github/stars/barspielberg/jsplayground.nvim) ![](https://img.shields.io/github/last-commit/barspielberg/jsplayground.nvim) ![](https://img.shields.io/github/commit-activity/y/barspielberg/jsplayground.nvim)
- [try-to-fly/js-playground.nvim](https://github.com/try-to-fly/js-playground.nvim) ![](https://img.shields.io/github/stars/try-to-fly/js-playground.nvim) ![](https://img.shields.io/github/last-commit/try-to-fly/js-playground.nvim) ![](https://img.shields.io/github/commit-activity/y/try-to-fly/js-playground.nvim)
- [mgastonportillo/js-playground.nvim](https://github.com/mgastonportillo/js-playground.nvim) ![](https://img.shields.io/github/stars/mgastonportillo/js-playground.nvim) ![](https://img.shields.io/github/last-commit/mgastonportillo/js-playground.nvim) ![](https://img.shields.io/github/commit-activity/y/mgastonportillo/js-playground.nvim)
- [lematosdev/livejs.nvim](https://github.com/lematosdev/livejs.nvim) ![](https://img.shields.io/github/stars/lematosdev/livejs.nvim) ![](https://img.shields.io/github/last-commit/lematosdev/livejs.nvim) ![](https://img.shields.io/github/commit-activity/y/lematosdev/livejs.nvim)

### refactor

- [ianjkaplan/shrub.nvim](https://github.com/ianjkaplan/shrub.nvim) ![](https://img.shields.io/github/stars/ianjkaplan/shrub.nvim) ![](https://img.shields.io/github/last-commit/ianjkaplan/shrub.nvim) ![](https://img.shields.io/github/commit-activity/y/ianjkaplan/shrub.nvim)
- [kranners/ts-refactor.nvim](https://github.com/kranners/ts-refactor.nvim) ![](https://img.shields.io/github/stars/kranners/ts-refactor.nvim) ![](https://img.shields.io/github/last-commit/kranners/ts-refactor.nvim) ![](https://img.shields.io/github/commit-activity/y/kranners/ts-refactor.nvim)
- [ignorantic/nvim-ts-willrename](https://github.com/ignorantic/nvim-ts-willrename) ![](https://img.shields.io/github/stars/ignorantic/nvim-ts-willrename) ![](https://img.shields.io/github/last-commit/ignorantic/nvim-ts-willrename) ![](https://img.shields.io/github/commit-activity/y/ignorantic/nvim-ts-willrename)
- [aguraan/await_to_promise_all.nvim](https://github.com/aguraan/await_to_promise_all.nvim) ![](https://img.shields.io/github/stars/aguraan/await_to_promise_all.nvim) ![](https://img.shields.io/github/last-commit/aguraan/await_to_promise_all.nvim) ![](https://img.shields.io/github/commit-activity/y/aguraan/await_to_promise_all.nvim)

## HTML

- [manyids2/htmlgui.nvim](https://github.com/manyids2/htmlgui.nvim) ![](https://img.shields.io/github/stars/manyids2/htmlgui.nvim) ![](https://img.shields.io/github/last-commit/manyids2/htmlgui.nvim) ![](https://img.shields.io/github/commit-activity/y/manyids2/htmlgui.nvim)
- [windwp/nvim-ts-autotag](https://github.com/windwp/nvim-ts-autotag) ![](https://img.shields.io/github/stars/windwp/nvim-ts-autotag) ![](https://img.shields.io/github/last-commit/windwp/nvim-ts-autotag) ![](https://img.shields.io/github/commit-activity/y/windwp/nvim-ts-autotag)
- [jcha0713/classy.nvim](https://github.com/jcha0713/classy.nvim) ![](https://img.shields.io/github/stars/jcha0713/classy.nvim) ![](https://img.shields.io/github/last-commit/jcha0713/classy.nvim) ![](https://img.shields.io/github/commit-activity/y/jcha0713/classy.nvim)
- [buschco/nvim-cmp-ts-tag-close](https://github.com/buschco/nvim-cmp-ts-tag-close) ![](https://img.shields.io/github/stars/buschco/nvim-cmp-ts-tag-close) ![](https://img.shields.io/github/last-commit/buschco/nvim-cmp-ts-tag-close) ![](https://img.shields.io/github/commit-activity/y/buschco/nvim-cmp-ts-tag-close)
- [pigoz/nvim-ruby-css](https://github.com/pigoz/nvim-ruby-css) ![](https://img.shields.io/github/stars/pigoz/nvim-ruby-css) ![](https://img.shields.io/github/last-commit/pigoz/nvim-ruby-css) ![](https://img.shields.io/github/commit-activity/y/pigoz/nvim-ruby-css)
- [catgoose/eddie.nvim](https://github.com/catgoose/eddie.nvim) ![](https://img.shields.io/github/stars/catgoose/eddie.nvim) ![](https://img.shields.io/github/last-commit/catgoose/eddie.nvim) ![](https://img.shields.io/github/commit-activity/y/catgoose/eddie.nvim)js
- [double-tilde/treesitter-tag-hop.nvim](https://github.com/double-tilde/treesitter-tag-hop.nvim) ![](https://img.shields.io/github/stars/double-tilde/treesitter-tag-hop.nvim) ![](https://img.shields.io/github/last-commit/double-tilde/treesitter-tag-hop.nvim) ![](https://img.shields.io/github/commit-activity/y/double-tilde/treesitter-tag-hop.nvim)

### conceal

- [dzfrias/nvim-classy](https://github.com/dzfrias/nvim-classy) ![](https://img.shields.io/github/stars/dzfrias/nvim-classy) ![](https://img.shields.io/github/last-commit/dzfrias/nvim-classy) ![](https://img.shields.io/github/commit-activity/y/dzfrias/nvim-classy)
- [ronakpjain/render-html.nvim](https://github.com/ronakpjain/render-html.nvim) ![](https://img.shields.io/github/stars/ronakpjain/render-html.nvim) ![](https://img.shields.io/github/last-commit/ronakpjain/render-html.nvim) ![](https://img.shields.io/github/commit-activity/y/ronakpjain/render-html.nvim)

### live server

- [aurum77/live-server.nvim](https://github.com/aurum77/live-server.nvim) ![](https://img.shields.io/github/stars/aurum77/live-server.nvim) ![](https://img.shields.io/github/last-commit/aurum77/live-server.nvim) ![](https://img.shields.io/github/commit-activity/y/aurum77/live-server.nvim)
- [liaohui5/vite-server.nvim](https://github.com/liaohui5/vite-server.nvim) ![](https://img.shields.io/github/stars/liaohui5/vite-server.nvim) ![](https://img.shields.io/github/last-commit/liaohui5/vite-server.nvim) ![](https://img.shields.io/github/commit-activity/y/liaohui5/vite-server.nvim)
- [Rogerskelamen/live-server.nvim](https://github.com/Rogerskelamen/live-server.nvim) ![](https://img.shields.io/github/stars/Rogerskelamen/live-server.nvim) ![](https://img.shields.io/github/last-commit/Rogerskelamen/live-server.nvim) ![](https://img.shields.io/github/commit-activity/y/Rogerskelamen/live-server.nvim)
- [mouhamedsylla/live-server.nvim](https://github.com/mouhamedsylla/live-server.nvim) ![](https://img.shields.io/github/stars/mouhamedsylla/live-server.nvim) ![](https://img.shields.io/github/last-commit/mouhamedsylla/live-server.nvim) ![](https://img.shields.io/github/commit-activity/y/mouhamedsylla/live-server.nvim)
- [tiendat306/live-server.nvim](https://github.com/tiendat306/live-server.nvim) ![](https://img.shields.io/github/stars/tiendat306/live-server.nvim) ![](https://img.shields.io/github/last-commit/tiendat306/live-server.nvim) ![](https://img.shields.io/github/commit-activity/y/tiendat306/live-server.nvim)
- [hat0uma/prelive.nvim](https://github.com/hat0uma/prelive.nvim) ![](https://img.shields.io/github/stars/hat0uma/prelive.nvim) ![](https://img.shields.io/github/last-commit/hat0uma/prelive.nvim) ![](https://img.shields.io/github/commit-activity/y/hat0uma/prelive.nvim)
- [senchpimy/liverserver.nvim](https://github.com/senchpimy/liverserver.nvim) ![](https://img.shields.io/github/stars/senchpimy/liverserver.nvim) ![](https://img.shields.io/github/last-commit/senchpimy/liverserver.nvim) ![](https://img.shields.io/github/commit-activity/y/senchpimy/liverserver.nvim)
- [IllicitFrog/html-preview.nvim](https://github.com/IllicitFrog/html-preview.nvim) ![](https://img.shields.io/github/stars/IllicitFrog/html-preview.nvim) ![](https://img.shields.io/github/last-commit/IllicitFrog/html-preview.nvim) ![](https://img.shields.io/github/commit-activity/y/IllicitFrog/html-preview.nvim)
- [Ferchupessoadev/live-server.nvim](https://github.com/Ferchupessoadev/live-server.nvim) ![](https://img.shields.io/github/stars/Ferchupessoadev/live-server.nvim) ![](https://img.shields.io/github/last-commit/Ferchupessoadev/live-server.nvim) ![](https://img.shields.io/github/commit-activity/y/Ferchupessoadev/live-server.nvim)
- [G00380316/live-server.nvim](https://github.com/G00380316/live-server.nvim) ![](https://img.shields.io/github/stars/G00380316/live-server.nvim) ![](https://img.shields.io/github/last-commit/G00380316/live-server.nvim) ![](https://img.shields.io/github/commit-activity/y/G00380316/live-server.nvim)
- [gn0/nvim-web-server](https://github.com/gn0/nvim-web-server) ![](https://img.shields.io/github/stars/gn0/nvim-web-server) ![](https://img.shields.io/github/last-commit/gn0/nvim-web-server) ![](https://img.shields.io/github/commit-activity/y/gn0/nvim-web-server)
- [jbyuki/servethis.nvim](https://github.com/jbyuki/servethis.nvim) ![](https://img.shields.io/github/stars/jbyuki/servethis.nvim) ![](https://img.shields.io/github/last-commit/jbyuki/servethis.nvim) ![](https://img.shields.io/github/commit-activity/y/jbyuki/servethis.nvim)
- [hyperstown/nvim-live-server](https://github.com/hyperstown/nvim-live-server) ![](https://img.shields.io/github/stars/hyperstown/nvim-live-server) ![](https://img.shields.io/github/last-commit/hyperstown/nvim-live-server) ![](https://img.shields.io/github/commit-activity/y/hyperstown/nvim-live-server)
- [gustavomarchesim/live-server.nvim](https://github.com/gustavomarchesim/live-server.nvim) ![](https://img.shields.io/github/stars/gustavomarchesim/live-server.nvim) ![](https://img.shields.io/github/last-commit/gustavomarchesim/live-server.nvim) ![](https://img.shields.io/github/commit-activity/y/gustavomarchesim/live-server.nvim)
- [ankushbhagats/liveserver.nvim](https://github.com/ankushbhagats/liveserver.nvim) ![](https://img.shields.io/github/stars/ankushbhagats/liveserver.nvim) ![](https://img.shields.io/github/last-commit/ankushbhagats/liveserver.nvim) ![](https://img.shields.io/github/commit-activity/y/ankushbhagats/liveserver.nvim)
- [Hishantik/render.nvim](https://github.com/Hishantik/render.nvim) ![](https://img.shields.io/github/stars/Hishantik/render.nvim) ![](https://img.shields.io/github/last-commit/Hishantik/render.nvim) ![](https://img.shields.io/github/commit-activity/y/Hishantik/render.nvim)
- [a0x14D/bracy.nvim](https://github.com/a0x14D/bracy.nvim) ![](https://img.shields.io/github/stars/a0x14D/bracy.nvim) ![](https://img.shields.io/github/last-commit/a0x14D/bracy.nvim) ![](https://img.shields.io/github/commit-activity/y/a0x14D/bracy.nvim)

### Static site

- [mezbah488-ops/mysite.nvim](https://github.com/mezbah488-ops/mysite.nvim) ![](https://img.shields.io/github/stars/mezbah488-ops/mysite.nvim) ![](https://img.shields.io/github/last-commit/mezbah488-ops/mysite.nvim) ![](https://img.shields.io/github/commit-activity/y/mezbah488-ops/mysite.nvim)

## CSS

- [Jezda1337/nvim-html-css](https://github.com/Jezda1337/nvim-html-css) ![](https://img.shields.io/github/stars/Jezda1337/nvim-html-css) ![](https://img.shields.io/github/last-commit/Jezda1337/nvim-html-css) ![](https://img.shields.io/github/commit-activity/y/Jezda1337/nvim-html-css)
- [victoroliveirab/css-utils.nvim](https://github.com/victoroliveirab/css-utils.nvim) ![](https://img.shields.io/github/stars/victoroliveirab/css-utils.nvim) ![](https://img.shields.io/github/last-commit/victoroliveirab/css-utils.nvim) ![](https://img.shields.io/github/commit-activity/y/victoroliveirab/css-utils.nvim)
- [jdrupal-dev/css-vars.nvim](https://github.com/jdrupal-dev/css-vars.nvim) ![](https://img.shields.io/github/stars/jdrupal-dev/css-vars.nvim) ![](https://img.shields.io/github/last-commit/jdrupal-dev/css-vars.nvim) ![](https://img.shields.io/github/commit-activity/y/jdrupal-dev/css-vars.nvim)
- [farias-hecdin/CSSVarHighlight](https://github.com/farias-hecdin/CSSVarHighlight) ![](https://img.shields.io/github/stars/farias-hecdin/CSSVarHighlight) ![](https://img.shields.io/github/last-commit/farias-hecdin/CSSVarHighlight) ![](https://img.shields.io/github/commit-activity/y/farias-hecdin/CSSVarHighlight)
- [farias-hecdin/CSSVarViewer](https://github.com/farias-hecdin/CSSVarViewer) ![](https://img.shields.io/github/stars/farias-hecdin/CSSVarViewer) ![](https://img.shields.io/github/last-commit/farias-hecdin/CSSVarViewer) ![](https://img.shields.io/github/commit-activity/y/farias-hecdin/CSSVarViewer)
- [ergoproxy623/nvim-html-css](https://github.com/ergoproxy623/nvim-html-css) ![](https://img.shields.io/github/stars/ergoproxy623/nvim-html-css) ![](https://img.shields.io/github/last-commit/ergoproxy623/nvim-html-css) ![](https://img.shields.io/github/commit-activity/y/ergoproxy623/nvim-html-css)
- [aciiip/nvim-c-css](https://github.com/aciiip/nvim-c-css) ![](https://img.shields.io/github/stars/aciiip/nvim-c-css) ![](https://img.shields.io/github/last-commit/aciiip/nvim-c-css) ![](https://img.shields.io/github/commit-activity/y/aciiip/nvim-c-css)
- [levinlb/nvim-px-to-vmin](https://github.com/levinlb/nvim-px-to-vmin) ![](https://img.shields.io/github/stars/levinlb/nvim-px-to-vmin) ![](https://img.shields.io/github/last-commit/levinlb/nvim-px-to-vmin) ![](https://img.shields.io/github/commit-activity/y/levinlb/nvim-px-to-vmin)
- [crafts69guy/styled-components.nvim](https://github.com/crafts69guy/styled-components.nvim) ![](https://img.shields.io/github/stars/crafts69guy/styled-components.nvim) ![](https://img.shields.io/github/last-commit/crafts69guy/styled-components.nvim) ![](https://img.shields.io/github/commit-activity/y/crafts69guy/styled-components.nvim)
- [mcp1766/stylepeek.nvim](https://github.com/mcp1766/stylepeek.nvim) ![](https://img.shields.io/github/stars/mcp1766/stylepeek.nvim) ![](https://img.shields.io/github/last-commit/mcp1766/stylepeek.nvim) ![](https://img.shields.io/github/commit-activity/y/mcp1766/stylepeek.nvim)
- [aevre/blink-css-vars.nvim](https://github.com/aevre/blink-css-vars.nvim) ![](https://img.shields.io/github/stars/aevre/blink-css-vars.nvim) ![](https://img.shields.io/github/last-commit/aevre/blink-css-vars.nvim) ![](https://img.shields.io/github/commit-activity/y/aevre/blink-css-vars.nvim)

### tailwind

- [jcha0713/cmp-tw2css](https://github.com/jcha0713/cmp-tw2css) ![](https://img.shields.io/github/stars/jcha0713/cmp-tw2css) ![](https://img.shields.io/github/last-commit/jcha0713/cmp-tw2css) ![](https://img.shields.io/github/commit-activity/y/jcha0713/cmp-tw2css)
- [roobert/tailwindcss-colorizer-cmp.nvim](https://github.com/roobert/tailwindcss-colorizer-cmp.nvim) ![](https://img.shields.io/github/stars/roobert/tailwindcss-colorizer-cmp.nvim) ![](https://img.shields.io/github/last-commit/roobert/tailwindcss-colorizer-cmp.nvim) ![](https://img.shields.io/github/commit-activity/y/roobert/tailwindcss-colorizer-cmp.nvim)
- [sigmaSd/nvim-tailwind](https://github.com/sigmaSd/nvim-tailwind) ![](https://img.shields.io/github/stars/sigmaSd/nvim-tailwind) ![](https://img.shields.io/github/last-commit/sigmaSd/nvim-tailwind) ![](https://img.shields.io/github/commit-activity/y/sigmaSd/nvim-tailwind)
- [themaxmarchuk/tailwindcss-colors.nvim](https://github.com/themaxmarchuk/tailwindcss-colors.nvim) ![](https://img.shields.io/github/stars/themaxmarchuk/tailwindcss-colors.nvim) ![](https://img.shields.io/github/last-commit/themaxmarchuk/tailwindcss-colors.nvim) ![](https://img.shields.io/github/commit-activity/y/themaxmarchuk/tailwindcss-colors.nvim)
- [razak17/tailwind-fold.nvim](https://github.com/razak17/tailwind-fold.nvim) ![](https://img.shields.io/github/stars/razak17/tailwind-fold.nvim) ![](https://img.shields.io/github/last-commit/razak17/tailwind-fold.nvim) ![](https://img.shields.io/github/commit-activity/y/razak17/tailwind-fold.nvim)
- [princejoogie/tailwind-highlight.nvim](https://github.com/princejoogie/tailwind-highlight.nvim) ![](https://img.shields.io/github/stars/princejoogie/tailwind-highlight.nvim) ![](https://img.shields.io/github/last-commit/princejoogie/tailwind-highlight.nvim) ![](https://img.shields.io/github/commit-activity/y/princejoogie/tailwind-highlight.nvim)
- [MaximilianLloyd/tw-values.nvim](https://github.com/MaximilianLloyd/tw-values.nvim) ![](https://img.shields.io/github/stars/MaximilianLloyd/tw-values.nvim) ![](https://img.shields.io/github/last-commit/MaximilianLloyd/tw-values.nvim) ![](https://img.shields.io/github/commit-activity/y/MaximilianLloyd/tw-values.nvim)
- [nazo6/telescope-tailwind.nvim](https://github.com/nazo6/telescope-tailwind.nvim) ![](https://img.shields.io/github/stars/nazo6/telescope-tailwind.nvim) ![](https://img.shields.io/github/last-commit/nazo6/telescope-tailwind.nvim) ![](https://img.shields.io/github/commit-activity/y/nazo6/telescope-tailwind.nvim)
- [SushyDev/tailwind-linter.nvim](https://github.com/SushyDev/tailwind-linter.nvim) ![](https://img.shields.io/github/stars/SushyDev/tailwind-linter.nvim) ![](https://img.shields.io/github/last-commit/SushyDev/tailwind-linter.nvim) ![](https://img.shields.io/github/commit-activity/y/SushyDev/tailwind-linter.nvim)
- [mcvnh/tailwindcss-prefix.nvim](https://github.com/mcvnh/tailwindcss-prefix.nvim) ![](https://img.shields.io/github/stars/mcvnh/tailwindcss-prefix.nvim) ![](https://img.shields.io/github/last-commit/mcvnh/tailwindcss-prefix.nvim) ![](https://img.shields.io/github/commit-activity/y/mcvnh/tailwindcss-prefix.nvim)
- [y3owk1n/tailwind-autosort.nvim](https://github.com/y3owk1n/tailwind-autosort.nvim) ![](https://img.shields.io/github/stars/y3owk1n/tailwind-autosort.nvim) ![](https://img.shields.io/github/last-commit/y3owk1n/tailwind-autosort.nvim) ![](https://img.shields.io/github/commit-activity/y/y3owk1n/tailwind-autosort.nvim)
- [tjdevries/failwind.nvim](https://github.com/tjdevries/failwind.nvim) ![](https://img.shields.io/github/stars/tjdevries/failwind.nvim) ![](https://img.shields.io/github/last-commit/tjdevries/failwind.nvim) ![](https://img.shields.io/github/commit-activity/y/tjdevries/failwind.nvim)
- [jwbackhouse/tailwind-picker.nvim](https://github.com/jwbackhouse/tailwind-picker.nvim) ![](https://img.shields.io/github/stars/jwbackhouse/tailwind-picker.nvim) ![](https://img.shields.io/github/last-commit/jwbackhouse/tailwind-picker.nvim) ![](https://img.shields.io/github/commit-activity/y/jwbackhouse/tailwind-picker.nvim)
- [AalyTokombaev/tailwind-multiline.nvim](https://github.com/AalyTokombaev/tailwind-multiline.nvim) ![](https://img.shields.io/github/stars/AalyTokombaev/tailwind-multiline.nvim) ![](https://img.shields.io/github/last-commit/AalyTokombaev/tailwind-multiline.nvim) ![](https://img.shields.io/github/commit-activity/y/AalyTokombaev/tailwind-multiline.nvim)
- [ruicsh/tailwind-hover.nvim](https://github.com/ruicsh/tailwind-hover.nvim) ![](https://img.shields.io/github/stars/ruicsh/tailwind-hover.nvim) ![](https://img.shields.io/github/last-commit/ruicsh/tailwind-hover.nvim) ![](https://img.shields.io/github/commit-activity/y/ruicsh/tailwind-hover.nvim)
- [ruicsh/tailwindcss-shades.nvim](https://github.com/ruicsh/tailwindcss-shades.nvim) ![](https://img.shields.io/github/stars/ruicsh/tailwindcss-shades.nvim) ![](https://img.shields.io/github/last-commit/ruicsh/tailwindcss-shades.nvim) ![](https://img.shields.io/github/commit-activity/y/ruicsh/tailwindcss-shades.nvim)
- [ruicsh/tailwindcss-dial.nvim](https://github.com/ruicsh/tailwindcss-dial.nvim) ![](https://img.shields.io/github/stars/ruicsh/tailwindcss-dial.nvim) ![](https://img.shields.io/github/last-commit/ruicsh/tailwindcss-dial.nvim) ![](https://img.shields.io/github/commit-activity/y/ruicsh/tailwindcss-dial.nvim)
- [pavlokrykh/tailwind-highlight.nvim](https://github.com/pavlokrykh/tailwind-highlight.nvim) ![](https://img.shields.io/github/stars/pavlokrykh/tailwind-highlight.nvim) ![](https://img.shields.io/github/last-commit/pavlokrykh/tailwind-highlight.nvim) ![](https://img.shields.io/github/commit-activity/y/pavlokrykh/tailwind-highlight.nvim)
- [TheYoxy/tailwind-group-colors.nvim](https://github.com/TheYoxy/tailwind-group-colors.nvim) ![](https://img.shields.io/github/stars/TheYoxy/tailwind-group-colors.nvim) ![](https://img.shields.io/github/last-commit/TheYoxy/tailwind-group-colors.nvim) ![](https://img.shields.io/github/commit-activity/y/TheYoxy/tailwind-group-colors.nvim)

### SCSS

- [demindx/ecsstractor.nvim](https://github.com/demindx/ecsstractor.nvim) ![](https://img.shields.io/github/stars/demindx/ecsstractor.nvim) ![](https://img.shields.io/github/last-commit/demindx/ecsstractor.nvim) ![](https://img.shields.io/github/commit-activity/y/demindx/ecsstractor.nvim)
- [microph1/nvim-pde](https://github.com/microph1/nvim-pde) ![](https://img.shields.io/github/stars/microph1/nvim-pde) ![](https://img.shields.io/github/last-commit/microph1/nvim-pde) ![](https://img.shields.io/github/commit-activity/y/microph1/nvim-pde)
- [joshddunn/nvim-scss-variables](https://github.com/joshddunn/nvim-scss-variables) ![](https://img.shields.io/github/stars/joshddunn/nvim-scss-variables) ![](https://img.shields.io/github/last-commit/joshddunn/nvim-scss-variables) ![](https://img.shields.io/github/commit-activity/y/joshddunn/nvim-scss-variables)
- [mr-scrpt/html-to-scss-skelet.nvim](https://github.com/mr-scrpt/html-to-scss-skelet.nvim) ![](https://img.shields.io/github/stars/mr-scrpt/html-to-scss-skelet.nvim) ![](https://img.shields.io/github/last-commit/mr-scrpt/html-to-scss-skelet.nvim) ![](https://img.shields.io/github/commit-activity/y/mr-scrpt/html-to-scss-skelet.nvim)

### pixel size

- [Jsongerber/nvim-px-to-rem](https://github.com/Jsongerber/nvim-px-to-rem) ![](https://img.shields.io/github/stars/Jsongerber/nvim-px-to-rem) ![](https://img.shields.io/github/last-commit/Jsongerber/nvim-px-to-rem) ![](https://img.shields.io/github/commit-activity/y/Jsongerber/nvim-px-to-rem)

### Bulma

- [garyhurtz/cmp_bulma.nvim](https://github.com/garyhurtz/cmp_bulma.nvim) ![](https://img.shields.io/github/stars/garyhurtz/cmp_bulma.nvim) ![](https://img.shields.io/github/last-commit/garyhurtz/cmp_bulma.nvim) ![](https://img.shields.io/github/commit-activity/y/garyhurtz/cmp_bulma.nvim)

## Framework

### React

- [napmn/react-extract.nvim](https://github.com/napmn/react-extract.nvim) ![](https://img.shields.io/github/stars/napmn/react-extract.nvim) ![](https://img.shields.io/github/last-commit/napmn/react-extract.nvim) ![](https://img.shields.io/github/commit-activity/y/napmn/react-extract.nvim)
- [olrtg/nvim-rename-state](https://github.com/olrtg/nvim-rename-state) ![](https://img.shields.io/github/stars/olrtg/nvim-rename-state) ![](https://img.shields.io/github/last-commit/olrtg/nvim-rename-state) ![](https://img.shields.io/github/commit-activity/y/olrtg/nvim-rename-state)
- [s1n7ax/nvim-react](https://github.com/s1n7ax/nvim-react) ![](https://img.shields.io/github/stars/s1n7ax/nvim-react) ![](https://img.shields.io/github/last-commit/s1n7ax/nvim-react) ![](https://img.shields.io/github/commit-activity/y/s1n7ax/nvim-react)
- [Shobhit-Nagpal/nvim-rafce](https://github.com/Shobhit-Nagpal/nvim-rafce) ![](https://img.shields.io/github/stars/Shobhit-Nagpal/nvim-rafce) ![](https://img.shields.io/github/last-commit/Shobhit-Nagpal/nvim-rafce) ![](https://img.shields.io/github/commit-activity/y/Shobhit-Nagpal/nvim-rafce)
- [dromse/radon.nvim](https://github.com/dromse/radon.nvim) ![](https://img.shields.io/github/stars/dromse/radon.nvim) ![](https://img.shields.io/github/last-commit/dromse/radon.nvim) ![](https://img.shields.io/github/commit-activity/y/dromse/radon.nvim)
- [TiagoMDG/react-comp-gen.nvim](https://github.com/TiagoMDG/react-comp-gen.nvim) ![](https://img.shields.io/github/stars/TiagoMDG/react-comp-gen.nvim) ![](https://img.shields.io/github/last-commit/TiagoMDG/react-comp-gen.nvim) ![](https://img.shields.io/github/commit-activity/y/TiagoMDG/react-comp-gen.nvim)
- [harisb2012/tsnest.nvim](https://github.com/harisb2012/tsnest.nvim) ![](https://img.shields.io/github/stars/harisb2012/tsnest.nvim) ![](https://img.shields.io/github/last-commit/harisb2012/tsnest.nvim) ![](https://img.shields.io/github/commit-activity/y/harisb2012/tsnest.nvim)
- [Matt-Boeren/reactToolkit.nvim](https://github.com/Matt-Boeren/reactToolkit.nvim) ![](https://img.shields.io/github/stars/Matt-Boeren/reactToolkit.nvim) ![](https://img.shields.io/github/last-commit/Matt-Boeren/reactToolkit.nvim) ![](https://img.shields.io/github/commit-activity/y/Matt-Boeren/reactToolkit.nvim)
- [kenzo-pj/boundary.nvim](https://github.com/kenzo-pj/boundary.nvim) ![](https://img.shields.io/github/stars/kenzo-pj/boundary.nvim) ![](https://img.shields.io/github/last-commit/kenzo-pj/boundary.nvim) ![](https://img.shields.io/github/commit-activity/y/kenzo-pj/boundary.nvim)
- [ycycwx/react-compiler-badge.nvim](https://github.com/ycycwx/react-compiler-badge.nvim) ![](https://img.shields.io/github/stars/ycycwx/react-compiler-badge.nvim) ![](https://img.shields.io/github/last-commit/ycycwx/react-compiler-badge.nvim) ![](https://img.shields.io/github/commit-activity/y/ycycwx/react-compiler-badge.nvim)
- [billmakes/react_tree.nvim](https://github.com/billmakes/react_tree.nvim) ![](https://img.shields.io/github/stars/billmakes/react_tree.nvim) ![](https://img.shields.io/github/last-commit/billmakes/react_tree.nvim) ![](https://img.shields.io/github/commit-activity/y/billmakes/react_tree.nvim)
- [TmLev/react-suspense-lens.nvim](https://github.com/TmLev/react-suspense-lens.nvim) ![](https://img.shields.io/github/stars/TmLev/react-suspense-lens.nvim) ![](https://img.shields.io/github/last-commit/TmLev/react-suspense-lens.nvim) ![](https://img.shields.io/github/commit-activity/y/TmLev/react-suspense-lens.nvim)
- [SaptanshuWanjari/icon-picker.nvim](https://github.com/SaptanshuWanjari/icon-picker.nvim) ![](https://img.shields.io/github/stars/SaptanshuWanjari/icon-picker.nvim) ![](https://img.shields.io/github/last-commit/SaptanshuWanjari/icon-picker.nvim) ![](https://img.shields.io/github/commit-activity/y/SaptanshuWanjari/icon-picker.nvim)
- [dytra/expo-status.nvim](https://github.com/dytra/expo-status.nvim) ![](https://img.shields.io/github/stars/dytra/expo-status.nvim) ![](https://img.shields.io/github/last-commit/dytra/expo-status.nvim) ![](https://img.shields.io/github/commit-activity/y/dytra/expo-status.nvim)

#### Next.js

- [jacobsonryan/lualine-nextname.nvim](https://github.com/jacobsonryan/lualine-nextname.nvim) ![](https://img.shields.io/github/stars/jacobsonryan/lualine-nextname.nvim) ![](https://img.shields.io/github/last-commit/jacobsonryan/lualine-nextname.nvim) ![](https://img.shields.io/github/commit-activity/y/jacobsonryan/lualine-nextname.nvim)
- [SaptanshuWanjari/next-request.nvim](https://github.com/SaptanshuWanjari/next-request.nvim) ![](https://img.shields.io/github/stars/SaptanshuWanjari/next-request.nvim) ![](https://img.shields.io/github/last-commit/SaptanshuWanjari/next-request.nvim) ![](https://img.shields.io/github/commit-activity/y/SaptanshuWanjari/next-request.nvim)

### Vue

- [codymikol/mason-vue-language-server-lazy-shim.nvim](https://github.com/codymikol/mason-vue-language-server-lazy-shim.nvim) ![](https://img.shields.io/github/stars/codymikol/mason-vue-language-server-lazy-shim.nvim) ![](https://img.shields.io/github/last-commit/codymikol/mason-vue-language-server-lazy-shim.nvim) ![](https://img.shields.io/github/commit-activity/y/codymikol/mason-vue-language-server-lazy-shim.nvim)
- [catgoose/vue-goto-definition.nvim](https://github.com/catgoose/vue-goto-definition.nvim) ![](https://img.shields.io/github/stars/catgoose/vue-goto-definition.nvim) ![](https://img.shields.io/github/last-commit/catgoose/vue-goto-definition.nvim) ![](https://img.shields.io/github/commit-activity/y/catgoose/vue-goto-definition.nvim)
- [matiyas/vue2-lsp-pathfinder.nvim](https://github.com/matiyas/vue2-lsp-pathfinder.nvim) ![](https://img.shields.io/github/stars/matiyas/vue2-lsp-pathfinder.nvim) ![](https://img.shields.io/github/last-commit/matiyas/vue2-lsp-pathfinder.nvim) ![](https://img.shields.io/github/commit-activity/y/matiyas/vue2-lsp-pathfinder.nvim)
- [yimme/vue-marks.nvim](https://github.com/yimme/vue-marks.nvim) ![](https://img.shields.io/github/stars/yimme/vue-marks.nvim) ![](https://img.shields.io/github/last-commit/yimme/vue-marks.nvim) ![](https://img.shields.io/github/commit-activity/y/yimme/vue-marks.nvim)
- [MGouillardon/vue-component-creator.nvim](https://github.com/MGouillardon/vue-component-creator.nvim) ![](https://img.shields.io/github/stars/MGouillardon/vue-component-creator.nvim) ![](https://img.shields.io/github/last-commit/MGouillardon/vue-component-creator.nvim) ![](https://img.shields.io/github/commit-activity/y/MGouillardon/vue-component-creator.nvim)
- [nagashimam/vue-html-bridge.nvim](https://github.com/nagashimam/vue-html-bridge.nvim) ![](https://img.shields.io/github/stars/nagashimam/vue-html-bridge.nvim) ![](https://img.shields.io/github/last-commit/nagashimam/vue-html-bridge.nvim) ![](https://img.shields.io/github/commit-activity/y/nagashimam/vue-html-bridge.nvim)
- [nagashimam/vue-expand-markuplint.nvim](https://github.com/nagashimam/vue-expand-markuplint.nvim) ![](https://img.shields.io/github/stars/nagashimam/vue-expand-markuplint.nvim) ![](https://img.shields.io/github/last-commit/nagashimam/vue-expand-markuplint.nvim) ![](https://img.shields.io/github/commit-activity/y/nagashimam/vue-expand-markuplint.nvim)
- [gvcgo/uni-app.nvim](https://github.com/gvcgo/uni-app.nvim) ![](https://img.shields.io/github/stars/gvcgo/uni-app.nvim) ![](https://img.shields.io/github/last-commit/gvcgo/uni-app.nvim) ![](https://img.shields.io/github/commit-activity/y/gvcgo/uni-app.nvim)

#### Vleam

- [vleam/vleam.nvim](https://github.com/vleam/vleam.nvim) ![](https://img.shields.io/github/stars/vleam/vleam.nvim) ![](https://img.shields.io/github/last-commit/vleam/vleam.nvim) ![](https://img.shields.io/github/commit-activity/y/vleam/vleam.nvim)

#### Nuxt

- [rushjs1/nuxt-goto.nvim](https://github.com/rushjs1/nuxt-goto.nvim) ![](https://img.shields.io/github/stars/rushjs1/nuxt-goto.nvim) ![](https://img.shields.io/github/last-commit/rushjs1/nuxt-goto.nvim) ![](https://img.shields.io/github/commit-activity/y/rushjs1/nuxt-goto.nvim)
- [aaronred345/nuxt-dx-tools.nvim](https://github.com/aaronred345/nuxt-dx-tools.nvim) ![](https://img.shields.io/github/stars/aaronred345/nuxt-dx-tools.nvim) ![](https://img.shields.io/github/last-commit/aaronred345/nuxt-dx-tools.nvim) ![](https://img.shields.io/github/commit-activity/y/aaronred345/nuxt-dx-tools.nvim)
- [tomsour1s/nuxt-goto.nvim](https://github.com/tomsour1s/nuxt-goto.nvim) ![](https://img.shields.io/github/stars/tomsour1s/nuxt-goto.nvim) ![](https://img.shields.io/github/last-commit/tomsour1s/nuxt-goto.nvim) ![](https://img.shields.io/github/commit-activity/y/tomsour1s/nuxt-goto.nvim)

### Angular

- [abelfubu/nvim-treesitter-angular](https://github.com/abelfubu/nvim-treesitter-angular) ![](https://img.shields.io/github/stars/abelfubu/nvim-treesitter-angular) ![](https://img.shields.io/github/last-commit/abelfubu/nvim-treesitter-angular) ![](https://img.shields.io/github/commit-activity/y/abelfubu/nvim-treesitter-angular)
- [justinrassier/nvim-treesitter-ng](https://github.com/justinrassier/nvim-treesitter-ng) ![](https://img.shields.io/github/stars/justinrassier/nvim-treesitter-ng) ![](https://img.shields.io/github/last-commit/justinrassier/nvim-treesitter-ng) ![](https://img.shields.io/github/commit-activity/y/justinrassier/nvim-treesitter-ng)
- [matthiasweiss/angular-quickswitch.nvim](https://github.com/matthiasweiss/angular-quickswitch.nvim) ![](https://img.shields.io/github/stars/matthiasweiss/angular-quickswitch.nvim) ![](https://img.shields.io/github/last-commit/matthiasweiss/angular-quickswitch.nvim) ![](https://img.shields.io/github/commit-activity/y/matthiasweiss/angular-quickswitch.nvim)
- [ergoproxy623/nvim-angular-selectors](https://github.com/ergoproxy623/nvim-angular-selectors) ![](https://img.shields.io/github/stars/ergoproxy623/nvim-angular-selectors) ![](https://img.shields.io/github/last-commit/ergoproxy623/nvim-angular-selectors) ![](https://img.shields.io/github/commit-activity/y/ergoproxy623/nvim-angular-selectors)
- [Kyariban/angular-schematics.nvim](https://github.com/Kyariban/angular-schematics.nvim) ![](https://img.shields.io/github/stars/Kyariban/angular-schematics.nvim) ![](https://img.shields.io/github/last-commit/Kyariban/angular-schematics.nvim) ![](https://img.shields.io/github/commit-activity/y/Kyariban/angular-schematics.nvim)
- [ergoproxy623/nvim-css-angular](https://github.com/ergoproxy623/nvim-css-angular) ![](https://img.shields.io/github/stars/ergoproxy623/nvim-css-angular) ![](https://img.shields.io/github/last-commit/ergoproxy623/nvim-css-angular) ![](https://img.shields.io/github/commit-activity/y/ergoproxy623/nvim-css-angular)
- [konstantindenerz/ng-switch.nvim](https://github.com/konstantindenerz/ng-switch.nvim) ![](https://img.shields.io/github/stars/konstantindenerz/ng-switch.nvim) ![](https://img.shields.io/github/last-commit/konstantindenerz/ng-switch.nvim) ![](https://img.shields.io/github/commit-activity/y/konstantindenerz/ng-switch.nvim)
- [vijhhh2/angular-switch.nvim](https://github.com/vijhhh2/angular-switch.nvim) ![](https://img.shields.io/github/stars/vijhhh2/angular-switch.nvim) ![](https://img.shields.io/github/last-commit/vijhhh2/angular-switch.nvim) ![](https://img.shields.io/github/commit-activity/y/vijhhh2/angular-switch.nvim)
- [florianbx/ng-croissant](https://github.com/florianbx/ng-croissant) ![](https://img.shields.io/github/stars/florianbx/ng-croissant) ![](https://img.shields.io/github/last-commit/florianbx/ng-croissant) ![](https://img.shields.io/github/commit-activity/y/florianbx/ng-croissant)
- [asmolenic/angular-switcher.nvim](https://github.com/asmolenic/angular-switcher.nvim) ![](https://img.shields.io/github/stars/asmolenic/angular-switcher.nvim) ![](https://img.shields.io/github/last-commit/asmolenic/angular-switcher.nvim) ![](https://img.shields.io/github/commit-activity/y/asmolenic/angular-switcher.nvim)
- [harlamenko/ng-generate.nvim](https://github.com/harlamenko/ng-generate.nvim) ![](https://img.shields.io/github/stars/harlamenko/ng-generate.nvim) ![](https://img.shields.io/github/last-commit/harlamenko/ng-generate.nvim) ![](https://img.shields.io/github/commit-activity/y/harlamenko/ng-generate.nvim)
- [dfdezmonteiro/ionic-cmp.nvim](https://github.com/dfdezmonteiro/ionic-cmp.nvim) ![](https://img.shields.io/github/stars/dfdezmonteiro/ionic-cmp.nvim) ![](https://img.shields.io/github/last-commit/dfdezmonteiro/ionic-cmp.nvim) ![](https://img.shields.io/github/commit-activity/y/dfdezmonteiro/ionic-cmp.nvim)
- [mklinovsky/ng.nvim](https://github.com/mklinovsky/ng.nvim) ![](https://img.shields.io/github/stars/mklinovsky/ng.nvim) ![](https://img.shields.io/github/last-commit/mklinovsky/ng.nvim) ![](https://img.shields.io/github/commit-activity/y/mklinovsky/ng.nvim)
- [xdinterface/angular-refs.nvim](https://github.com/xdinterface/angular-refs.nvim) ![](https://img.shields.io/github/stars/xdinterface/angular-refs.nvim) ![](https://img.shields.io/github/last-commit/xdinterface/angular-refs.nvim) ![](https://img.shields.io/github/commit-activity/y/xdinterface/angular-refs.nvim)
- [yonchando/angular.nvim](https://github.com/yonchando/angular.nvim) ![](https://img.shields.io/github/stars/yonchando/angular.nvim) ![](https://img.shields.io/github/last-commit/yonchando/angular.nvim) ![](https://img.shields.io/github/commit-activity/y/yonchando/angular.nvim)

### Alpine.js

- [ConnorOnTheWeb/alpinejs.nvim](https://github.com/ConnorOnTheWeb/alpinejs.nvim) ![](https://img.shields.io/github/stars/ConnorOnTheWeb/alpinejs.nvim) ![](https://img.shields.io/github/last-commit/ConnorOnTheWeb/alpinejs.nvim) ![](https://img.shields.io/github/commit-activity/y/ConnorOnTheWeb/alpinejs.nvim)

### Svelte

- [weskeiser/svelte-hop.nvim](https://github.com/weskeiser/svelte-hop.nvim) ![](https://img.shields.io/github/stars/weskeiser/svelte-hop.nvim) ![](https://img.shields.io/github/last-commit/weskeiser/svelte-hop.nvim) ![](https://img.shields.io/github/commit-activity/y/weskeiser/svelte-hop.nvim)
- [nvim-svelte/nvim-svelte-check](https://github.com/nvim-svelte/nvim-svelte-check) ![](https://img.shields.io/github/stars/nvim-svelte/nvim-svelte-check) ![](https://img.shields.io/github/last-commit/nvim-svelte/nvim-svelte-check) ![](https://img.shields.io/github/commit-activity/y/nvim-svelte/nvim-svelte-check)
- [jamesblckwell/nvimkit.nvim](https://github.com/jamesblckwell/nvimkit.nvim) ![](https://img.shields.io/github/stars/jamesblckwell/nvimkit.nvim) ![](https://img.shields.io/github/last-commit/jamesblckwell/nvimkit.nvim) ![](https://img.shields.io/github/commit-activity/y/jamesblckwell/nvimkit.nvim)
- [ryoppippi/vim-svelte-inspector](https://github.com/ryoppippi/vim-svelte-inspector) ![](https://img.shields.io/github/stars/ryoppippi/vim-svelte-inspector) ![](https://img.shields.io/github/last-commit/ryoppippi/vim-svelte-inspector) ![](https://img.shields.io/github/commit-activity/y/ryoppippi/vim-svelte-inspector)
- [rossvold/sveltekit_motions.nvim](https://github.com/rossvold/sveltekit_motions.nvim) ![](https://img.shields.io/github/stars/rossvold/sveltekit_motions.nvim) ![](https://img.shields.io/github/last-commit/rossvold/sveltekit_motions.nvim) ![](https://img.shields.io/github/commit-activity/y/rossvold/sveltekit_motions.nvim)
- [nvim-svelte/nvim-svelte-snippets](https://github.com/nvim-svelte/nvim-svelte-snippets) ![](https://img.shields.io/github/stars/nvim-svelte/nvim-svelte-snippets) ![](https://img.shields.io/github/last-commit/nvim-svelte/nvim-svelte-snippets) ![](https://img.shields.io/github/commit-activity/y/nvim-svelte/nvim-svelte-snippets)
- [themixednuts/nvim-treesitter-svelte](https://github.com/themixednuts/nvim-treesitter-svelte) ![](https://img.shields.io/github/stars/themixednuts/nvim-treesitter-svelte) ![](https://img.shields.io/github/last-commit/themixednuts/nvim-treesitter-svelte) ![](https://img.shields.io/github/commit-activity/y/themixednuts/nvim-treesitter-svelte)
- [KaySum/svelte-postcss-treesitter.nvim](https://github.com/KaySum/svelte-postcss-treesitter.nvim) ![](https://img.shields.io/github/stars/KaySum/svelte-postcss-treesitter.nvim) ![](https://img.shields.io/github/last-commit/KaySum/svelte-postcss-treesitter.nvim) ![](https://img.shields.io/github/commit-activity/y/KaySum/svelte-postcss-treesitter.nvim)

### WebJS

- [webjsdev/webjs.nvim](https://github.com/webjsdev/webjs.nvim) ![](https://img.shields.io/github/stars/webjsdev/webjs.nvim) ![](https://img.shields.io/github/last-commit/webjsdev/webjs.nvim) ![](https://img.shields.io/github/commit-activity/y/webjsdev/webjs.nvim)

### Node.js

- [stoleruradu/nodejs.nvim](https://github.com/stoleruradu/nodejs.nvim) ![](https://img.shields.io/github/stars/stoleruradu/nodejs.nvim) ![](https://img.shields.io/github/last-commit/stoleruradu/nodejs.nvim) ![](https://img.shields.io/github/commit-activity/y/stoleruradu/nodejs.nvim)

### Deno

- [sigmaSd/deno-nvim](https://github.com/sigmaSd/deno-nvim) ![](https://img.shields.io/github/stars/sigmaSd/deno-nvim) ![](https://img.shields.io/github/last-commit/sigmaSd/deno-nvim) ![](https://img.shields.io/github/commit-activity/y/sigmaSd/deno-nvim)

### Bun

### NestJS

### AdonisJS

- [maiobarbero/ace.nvim](https://github.com/maiobarbero/ace.nvim) ![](https://img.shields.io/github/stars/maiobarbero/ace.nvim) ![](https://img.shields.io/github/last-commit/maiobarbero/ace.nvim) ![](https://img.shields.io/github/commit-activity/y/maiobarbero/ace.nvim)

### Electron

- [ChaldLive/electron-launch.nvim](https://github.com/ChaldLive/electron-launch.nvim) ![](https://img.shields.io/github/stars/ChaldLive/electron-launch.nvim) ![](https://img.shields.io/github/last-commit/ChaldLive/electron-launch.nvim) ![](https://img.shields.io/github/commit-activity/y/ChaldLive/electron-launch.nvim)

### Bootstrap

### mjml

### Hygen

- [Hdoc1509/hygen.nvim](https://github.com/Hdoc1509/hygen.nvim) ![](https://img.shields.io/github/stars/Hdoc1509/hygen.nvim) ![](https://img.shields.io/github/last-commit/Hdoc1509/hygen.nvim) ![](https://img.shields.io/github/commit-activity/y/Hdoc1509/hygen.nvim)

### Ember

- [justmejulian/ember.nvim](https://github.com/justmejulian/ember.nvim) ![](https://img.shields.io/github/stars/justmejulian/ember.nvim) ![](https://img.shields.io/github/last-commit/justmejulian/ember.nvim) ![](https://img.shields.io/github/commit-activity/y/justmejulian/ember.nvim)
- [NullVoxPopuli/ember.nvim](https://github.com/NullVoxPopuli/ember.nvim) ![](https://img.shields.io/github/stars/NullVoxPopuli/ember.nvim) ![](https://img.shields.io/github/last-commit/NullVoxPopuli/ember.nvim) ![](https://img.shields.io/github/commit-activity/y/NullVoxPopuli/ember.nvim)

#### p5.js

- [prjctimg/p5.nvim](https://github.com/prjctimg/p5.nvim) ![](https://img.shields.io/github/stars/prjctimg/p5.nvim) ![](https://img.shields.io/github/last-commit/prjctimg/p5.nvim) ![](https://img.shields.io/github/commit-activity/y/prjctimg/p5.nvim)
- [james-yap/p5render.nvim](https://github.com/james-yap/p5render.nvim) ![](https://img.shields.io/github/stars/james-yap/p5render.nvim) ![](https://img.shields.io/github/last-commit/james-yap/p5render.nvim) ![](https://img.shields.io/github/commit-activity/y/james-yap/p5render.nvim)

### Elemix

- [neuralfog/elemix.nvim](https://github.com/neuralfog/elemix.nvim) ![](https://img.shields.io/github/stars/neuralfog/elemix.nvim) ![](https://img.shields.io/github/last-commit/neuralfog/elemix.nvim) ![](https://img.shields.io/github/commit-activity/y/neuralfog/elemix.nvim)

### Datastar

- [MarcusL11/datastar.nvim](https://github.com/MarcusL11/datastar.nvim) ![](https://img.shields.io/github/stars/MarcusL11/datastar.nvim) ![](https://img.shields.io/github/last-commit/MarcusL11/datastar.nvim) ![](https://img.shields.io/github/commit-activity/y/MarcusL11/datastar.nvim)

### Megh

- [meghjs/megh.nvim](https://github.com/meghjs/megh.nvim) ![](https://img.shields.io/github/stars/meghjs/megh.nvim) ![](https://img.shields.io/github/last-commit/meghjs/megh.nvim) ![](https://img.shields.io/github/commit-activity/y/meghjs/megh.nvim)

## Template Engine

### Jinja

- [you-n-g/jinja-engine.nvim](https://github.com/you-n-g/jinja-engine.nvim) ![](https://img.shields.io/github/stars/you-n-g/jinja-engine.nvim) ![](https://img.shields.io/github/last-commit/you-n-g/jinja-engine.nvim) ![](https://img.shields.io/github/commit-activity/y/you-n-g/jinja-engine.nvim)

### Edge.js

- [markgarrigan/edge.nvim](https://github.com/markgarrigan/edge.nvim) ![](https://img.shields.io/github/stars/markgarrigan/edge.nvim) ![](https://img.shields.io/github/last-commit/markgarrigan/edge.nvim) ![](https://img.shields.io/github/commit-activity/y/markgarrigan/edge.nvim)
- [izzyjs/edge-volar.nvim](https://github.com/izzyjs/edge-volar.nvim) ![](https://img.shields.io/github/stars/izzyjs/edge-volar.nvim) ![](https://img.shields.io/github/last-commit/izzyjs/edge-volar.nvim) ![](https://img.shields.io/github/commit-activity/y/izzyjs/edge-volar.nvim)
- [gquittet/edgejs.nvim](https://github.com/gquittet/edgejs.nvim) ![](https://img.shields.io/github/stars/gquittet/edgejs.nvim) ![](https://img.shields.io/github/last-commit/gquittet/edgejs.nvim) ![](https://img.shields.io/github/commit-activity/y/gquittet/edgejs.nvim)

### EJS

- [ConnorOnTheWeb/ejs.nvim](https://github.com/ConnorOnTheWeb/ejs.nvim) ![](https://img.shields.io/github/stars/ConnorOnTheWeb/ejs.nvim) ![](https://img.shields.io/github/last-commit/ConnorOnTheWeb/ejs.nvim) ![](https://img.shields.io/github/commit-activity/y/ConnorOnTheWeb/ejs.nvim)
