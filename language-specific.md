# Table of Contents

<!-- toc -->

- [Language specific](#language-specific)
  - [Programing Language / Framework](#programing-language--framework)
    - [Zig](#zig)
    - [Nix](#nix)
    - [Noir](#noir)
    - [Nature](#nature)
    - [Lumos](#lumos)
    - [Alloy](#alloy)
    - [Allium](#allium)
    - [COSMOS](#cosmos)
    - [Oryn](#oryn)
    - [SudoLang](#sudolang)
    - [Solv](#solv)
    - [C](#c)
      - [Compile](#compile)
        - [Roslyn](#roslyn)
      - [disassembler](#disassembler)
      - [inspect](#inspect)
      - [.NET](#net)
      - [ASP.NET](#aspnet)
    - [Kotlin](#kotlin)
    - [Groovy](#groovy)
      - [detekt](#detekt)
      - [Grails](#grails)
    - [Galaxy](#galaxy)
    - [Grain](#grain)
    - [Swift](#swift)
      - [SwiftLint](#swiftlint)
    - [Scala](#scala)
      - [ZIO](#zio)
    - [Dart, Flutter](#dart-flutter)
    - [QML](#qml)
    - [MetaScript](#metascript)
    - [Clojure](#clojure)
      - [test](#test)
      - [format](#format)
    - [Crystal](#crystal)
    - [Erlang](#erlang)
    - [Gleam](#gleam)
      - [hex](#hex)
    - [Elixir](#elixir)
      - [Hex](#hex)
      - [REPL](#repl)
    - [Haskell](#haskell)
      - [GHCi](#ghci)
    - [Maple](#maple)
    - [Perl](#perl)
    - [Pic](#pic)
    - [Lisp](#lisp)
    - [Lingua Franca](#lingua-franca)
    - [OCaml](#ocaml)
      - [LCaml](#lcaml)
    - [Odin](#odin)
    - [Nim](#nim)
    - [NetLinx](#netlinx)
    - [Julia](#julia)
    - [R](#r)
    - [Shellscript(bash)](#shellscriptbash)
      - [ShellCheck](#shellcheck)
      - [format](#format-1)
      - [REPL](#repl-1)
    - [fish](#fish)
    - [Nushell](#nushell)
    - [PowerShell](#powershell)
    - [Koshka Shell](#koshka-shell)
    - [F](#f)
    - [D](#d)
    - [Dingo](#dingo)
    - [fortran](#fortran)
    - [Ghidra](#ghidra)
    - [Stan](#stan)
    - [GICEL](#gicel)
    - [Simple](#simple)
    - [Viper](#viper)
    - [Plank](#plank)
    - [Elm](#elm)
    - [Paradox Script](#paradox-script)
    - [Valen](#valen)
    - [Jac](#jac)
    - [M1](#m1)
    - [Uiua](#uiua)
    - [Conops](#conops)
    - [PyPlyne](#pyplyne)
    - [DSRV](#dsrv)
    - [Diesel](#diesel)
    - [Kriol](#kriol)
    - [Rux](#rux)
    - [Ballerina](#ballerina)
    - [WSL](#wsl)
    - [CQL](#cql)
      - [Quadrate](#quadrate)
      - [Confgen](#confgen)
      - [DAML](#daml)
    - [DLiteScript](#dlitescript)
    - [Essence](#essence)
    - [Eta](#eta)
    - [Juice](#juice)
    - [Wasm](#wasm)
    - [WebC](#webc)
    - [Cairo](#cairo)
    - [Cedar](#cedar)
    - [Processing](#processing)
    - [Spade](#spade)
    - [Radiant](#radiant)
    - [BAML](#baml)
    - [Racket](#racket)
      - [Test](#test)
    - [Robot Framework](#robot-framework)
    - [Promela](#promela)
    - [Move](#move)
    - [MQL](#mql)
    - [XVR](#xvr)
    - [Gno](#gno)
    - [Gox](#gox)
    - [Agda](#agda)
    - [Monkey](#monkey)
    - [GNU APL](#gnu-apl)
    - [GritQL](#gritql)
    - [ntangle](#ntangle)
    - [Ada](#ada)
      - [Alire](#alire)
      - [Snippet](#snippet)
    - [Moonscript](#moonscript)
    - [mLua](#mlua)
    - [Haxe](#haxe)
    - [Coralogix dataprime](#coralogix-dataprime)
    - [Kind](#kind)
    - [K](#k)
    - [K1](#k1)
    - [Scheme](#scheme)
    - [Coq](#coq)
    - [Mojo](#mojo)
    - [Fram](#fram)
    - [NWScript](#nwscript)
    - [Janet](#janet)
    - [IC10](#ic10)
    - [Idris2](#idris2)
    - [MatLab](#matlab)
    - [GNU Octave](#gnu-octave)
    - [Dice](#dice)
    - [Nox](#nox)
    - [Cell](#cell)
    - [Orca](#orca)
    - [Boxlang](#boxlang)
    - [CFML](#cfml)
    - [Zed](#zed)
    - [Lean](#lean)
    - [Lina](#lina)
    - [sylt](#sylt)
    - [Cyber](#cyber)
    - [Aeria](#aeria)
    - [Apple II](#apple-ii)
    - [C64](#c64)
    - [ZX Spectrum](#zx-spectrum)
    - [Templaty](#templaty)
    - [Timur](#timur)
    - [Umple](#umple)
    - [Storm](#storm)
    - [Genero](#genero)
    - [rested](#rested)
    - [Ripple](#ripple)
    - [ABC](#abc)
    - [Tcl/Tk](#tcltk)
    - [Moonbit](#moonbit)
    - [MCNP](#mcnp)
    - [LAMMPS](#lammps)
    - [Clingo](#clingo)
    - [Verse](#verse)
    - [OZ](#oz)
    - [Unison](#unison)
    - [LMNtal](#lmntal)
    - [Eno](#eno)
    - [GenAIScript](#genaiscript)
    - [Jule](#jule)
    - [Gren](#gren)
    - [GLSL](#glsl)
    - [Solidity](#solidity)
    - [Soluna](#soluna)
    - [Huff](#huff)
    - [Simplicity](#simplicity)
    - [Bril](#bril)
    - [Ty](#ty)
    - [D2](#d2)
    - [Polarity](#polarity)
    - [HolyC](#holyc)
    - [Fe](#fe)
    - [CoNLL-U](#conll-u)
    - [Koan](#koan)
    - [Prover9](#prover9)
    - [Prolog](#prolog)
    - [Beancount](#beancount)
    - [incc](#incc)
    - [Slang](#slang)
    - [NASM](#nasm)
    - [Aptos Move](#aptos-move)
    - [BIRD](#bird)
    - [Flix](#flix)
    - [WebIDL](#webidl)
    - [IPDL](#ipdl)
    - [CHIP-8](#chip-8)
    - [Enclave Definition Language (EDL)](#enclave-definition-language-edl)
    - [E2](#e2)
    - [Brainfuck](#brainfuck)
    - [stenography](#stenography)
    - [Pine Script](#pine-script)
    - [C3](#c3)
    - [Vela](#vela)
    - [Awsum](#awsum)
    - [Kaikai](#kaikai)
    - [Soyuz](#soyuz)
    - [Ink](#ink)
    - [\_hyperscript](#_hyperscript)
    - [Bmad](#bmad)
    - [Miden Assembly](#miden-assembly)
    - [Emet](#emet)
    - [STELF](#stelf)
    - [Hare](#hare)
    - [Quint](#quint)
    - [Uxntal](#uxntal)
    - [Nemo](#nemo)
    - [Agent Script](#agent-script)
    - [Wave](#wave)
    - [SourcePawn](#sourcepawn)
    - [Neos Fusion](#neos-fusion)
    - [Tpp](#tpp)
    - [ZZ](#zz)
    - [Novo](#novo)
    - [Quazi](#quazi)
    - [LambdaMOO](#lambdamoo)
    - [Hella](#hella)
    - [Rock](#rock)
    - [Bison and Flex](#bison-and-flex)
    - [COBOL](#cobol)
    - [Batch](#batch)
    - [Dafny](#dafny)
    - [Souther](#souther)
    - [Cangjie](#cangjie)
    - [Pawn](#pawn)
    - [Syrox](#syrox)
    - [Revo](#revo)
    - [Jai](#jai)
    - [T](#t)
    - [Dream](#dream)
    - [Alder](#alder)
    - [Jason](#jason)
    - [Ant](#ant)
    - [Symja](#symja)
    - [Hylian](#hylian)
    - [Midnight](#midnight)
    - [Kairo](#kairo)
    - [OpenPPL](#openppl)
    - [Nextflow](#nextflow)
    - [Rhai](#rhai)
    - [Omelette](#omelette)
    - [VerBose](#verbose)
    - [Mond](#mond)
    - [Ruka](#ruka)
    - [Wire](#wire)
    - [Dyno-IR](#dyno-ir)
    - [Lin](#lin)
    - [Crust](#crust)
    - [Tandem](#tandem)
    - [Stim](#stim)
    - [Blood](#blood)
    - [Shiki](#shiki)
    - [Kurz](#kurz)
    - [ViewSpec](#viewspec)
- [Competitive programming](#competitive-programming)
  - [ACMOJ](#acmoj)
  - [Codeforces](#codeforces)
  - [Project Euler](#project-euler)
  - [Template](#template)
- [Computer science](#computer-science)
  - [Machine learning](#machine-learning)
- [Technical interviews](#technical-interviews)
  - [LeetCode](#leetcode)
  - [AtCoder](#atcoder)
  - [Codeforces](#codeforces-1)
  - [Codewars](#codewars)
  - [exercism](#exercism)
  - [Advent of code](#advent-of-code)
- [Configuration](#configuration)
  - [School](#school)
  - [42](#42)
  - [Epitech](#epitech)

<!-- tocstop -->

## Language specific

### Programing Language / Framework

#### Zig

- [CadeMichael/zig.nvim](https://github.com/CadeMichael/zig.nvim) ![](https://img.shields.io/github/stars/CadeMichael/zig.nvim) ![](https://img.shields.io/github/last-commit/CadeMichael/zig.nvim) ![](https://img.shields.io/github/commit-activity/y/CadeMichael/zig.nvim)
- [bfredl/nvim-zigclient](https://github.com/bfredl/nvim-zigclient) ![](https://img.shields.io/github/stars/bfredl/nvim-zigclient) ![](https://img.shields.io/github/last-commit/bfredl/nvim-zigclient) ![](https://img.shields.io/github/commit-activity/y/bfredl/nvim-zigclient)
- [speed2exe/zig-comp-diag.nvim](https://github.com/speed2exe/zig-comp-diag.nvim) ![](https://img.shields.io/github/stars/speed2exe/zig-comp-diag.nvim) ![](https://img.shields.io/github/last-commit/speed2exe/zig-comp-diag.nvim) ![](https://img.shields.io/github/commit-activity/y/speed2exe/zig-comp-diag.nvim)
- [benomahony/ziglings.nvim](https://github.com/benomahony/ziglings.nvim) ![](https://img.shields.io/github/stars/benomahony/ziglings.nvim) ![](https://img.shields.io/github/last-commit/benomahony/ziglings.nvim) ![](https://img.shields.io/github/commit-activity/y/benomahony/ziglings.nvim)
- [CWood-sdf/zigthing.nvim](https://github.com/CWood-sdf/zigthing.nvim) ![](https://img.shields.io/github/stars/CWood-sdf/zigthing.nvim) ![](https://img.shields.io/github/last-commit/CWood-sdf/zigthing.nvim) ![](https://img.shields.io/github/commit-activity/y/CWood-sdf/zigthing.nvim)
- [jinzhongjia/zig-analyzer.nvim](https://github.com/jinzhongjia/zig-analyzer.nvim) ![](https://img.shields.io/github/stars/jinzhongjia/zig-analyzer.nvim) ![](https://img.shields.io/github/last-commit/jinzhongjia/zig-analyzer.nvim) ![](https://img.shields.io/github/commit-activity/y/jinzhongjia/zig-analyzer.nvim)
- [eddygarcas/zig-did-you-mean.nvim](https://github.com/eddygarcas/zig-did-you-mean.nvim) ![](https://img.shields.io/github/stars/eddygarcas/zig-did-you-mean.nvim) ![](https://img.shields.io/github/last-commit/eddygarcas/zig-did-you-mean.nvim) ![](https://img.shields.io/github/commit-activity/y/eddygarcas/zig-did-you-mean.nvim)

#### Nix

- [MrcJkb/telescope-manix](https://github.com/MrcJkb/telescope-manix) ![](https://img.shields.io/github/stars/MrcJkb/telescope-manix) ![](https://img.shields.io/github/last-commit/MrcJkb/telescope-manix) ![](https://img.shields.io/github/commit-activity/y/MrcJkb/telescope-manix)
- [figsoda/nix-develop.nvim](https://github.com/figsoda/nix-develop.nvim) ![](https://img.shields.io/github/stars/figsoda/nix-develop.nvim) ![](https://img.shields.io/github/last-commit/figsoda/nix-develop.nvim) ![](https://img.shields.io/github/commit-activity/y/figsoda/nix-develop.nvim)
- [willruggiano/nix-flake-prefetch.nvim](https://github.com/willruggiano/nix-flake-prefetch.nvim) ![](https://img.shields.io/github/stars/willruggiano/nix-flake-prefetch.nvim) ![](https://img.shields.io/github/last-commit/willruggiano/nix-flake-prefetch.nvim) ![](https://img.shields.io/github/commit-activity/y/willruggiano/nix-flake-prefetch.nvim)
- [reo101/nix-update.nvim](https://github.com/reo101/nix-update.nvim) ![](https://img.shields.io/github/stars/reo101/nix-update.nvim) ![](https://img.shields.io/github/last-commit/reo101/nix-update.nvim) ![](https://img.shields.io/github/commit-activity/y/reo101/nix-update.nvim)
- [irohn/nix.nvim](https://github.com/irohn/nix.nvim) ![](https://img.shields.io/github/stars/irohn/nix.nvim) ![](https://img.shields.io/github/last-commit/irohn/nix.nvim) ![](https://img.shields.io/github/commit-activity/y/irohn/nix.nvim)
- [skyethepinkcat/nvim-nixmodules](https://github.com/skyethepinkcat/nvim-nixmodules) ![](https://img.shields.io/github/stars/skyethepinkcat/nvim-nixmodules) ![](https://img.shields.io/github/last-commit/skyethepinkcat/nvim-nixmodules) ![](https://img.shields.io/github/commit-activity/y/skyethepinkcat/nvim-nixmodules)
- [JHolba/conform-nix.nvim](https://github.com/JHolba/conform-nix.nvim) ![](https://img.shields.io/github/stars/JHolba/conform-nix.nvim) ![](https://img.shields.io/github/last-commit/JHolba/conform-nix.nvim) ![](https://img.shields.io/github/commit-activity/y/JHolba/conform-nix.nvim)
- [sergioia-dev/nix-nvim](https://github.com/sergioia-dev/nix-nvim) ![](https://img.shields.io/github/stars/sergioia-dev/nix-nvim) ![](https://img.shields.io/github/last-commit/sergioia-dev/nix-nvim) ![](https://img.shields.io/github/commit-activity/y/sergioia-dev/nix-nvim)

#### Noir

- [0xteddybear/noir.nvim](https://github.com/0xteddybear/noir.nvim) ![](https://img.shields.io/github/stars/0xteddybear/noir.nvim) ![](https://img.shields.io/github/last-commit/0xteddybear/noir.nvim) ![](https://img.shields.io/github/commit-activity/y/0xteddybear/noir.nvim)

#### Nature

- [Araozu/nature.nvim](https://github.com/Araozu/nature.nvim) ![](https://img.shields.io/github/stars/Araozu/nature.nvim) ![](https://img.shields.io/github/last-commit/Araozu/nature.nvim) ![](https://img.shields.io/github/commit-activity/y/Araozu/nature.nvim)

#### Lumos

- [getlumos/nvim-lumos](https://github.com/getlumos/nvim-lumos) ![](https://img.shields.io/github/stars/getlumos/nvim-lumos) ![](https://img.shields.io/github/last-commit/getlumos/nvim-lumos) ![](https://img.shields.io/github/commit-activity/y/getlumos/nvim-lumos)

#### Alloy

- [vincentlu/alloy.nvim](https://github.com/vincentlu/alloy.nvim) ![](https://img.shields.io/github/stars/vincentlu/alloy.nvim) ![](https://img.shields.io/github/last-commit/vincentlu/alloy.nvim) ![](https://img.shields.io/github/commit-activity/y/vincentlu/alloy.nvim)

#### Allium

- [juxt/nvim-allium](https://github.com/juxt/nvim-allium) ![](https://img.shields.io/github/stars/juxt/nvim-allium) ![](https://img.shields.io/github/last-commit/juxt/nvim-allium) ![](https://img.shields.io/github/commit-activity/y/juxt/nvim-allium)

#### COSMOS

- [TheMikeste1/nvim-tree-sitter-cosmos](https://github.com/TheMikeste1/nvim-tree-sitter-cosmos) ![](https://img.shields.io/github/stars/TheMikeste1/nvim-tree-sitter-cosmos) ![](https://img.shields.io/github/last-commit/TheMikeste1/nvim-tree-sitter-cosmos) ![](https://img.shields.io/github/commit-activity/y/TheMikeste1/nvim-tree-sitter-cosmos)

#### Oryn

#### SudoLang

- [brunoti/sudolang.nvim](https://github.com/brunoti/sudolang.nvim) ![](https://img.shields.io/github/stars/brunoti/sudolang.nvim) ![](https://img.shields.io/github/last-commit/brunoti/sudolang.nvim) ![](https://img.shields.io/github/commit-activity/y/brunoti/sudolang.nvim)

#### Solv

- [Goutham-AR/solv.nvim](https://github.com/Goutham-AR/solv.nvim) ![](https://img.shields.io/github/stars/Goutham-AR/solv.nvim) ![](https://img.shields.io/github/last-commit/Goutham-AR/solv.nvim) ![](https://img.shields.io/github/commit-activity/y/Goutham-AR/solv.nvim)

#### C

- [Decodetalkers/csharpls-extended-lsp.nvim](https://github.com/Decodetalkers/csharpls-extended-lsp.nvim) ![](https://img.shields.io/github/stars/Decodetalkers/csharpls-extended-lsp.nvim) ![](https://img.shields.io/github/last-commit/Decodetalkers/csharpls-extended-lsp.nvim) ![](https://img.shields.io/github/commit-activity/y/Decodetalkers/csharpls-extended-lsp.nvim)
- [iabdelkareem/csharp.nvim](https://github.com/iabdelkareem/csharp.nvim) ![](https://img.shields.io/github/stars/iabdelkareem/csharp.nvim) ![](https://img.shields.io/github/last-commit/iabdelkareem/csharp.nvim) ![](https://img.shields.io/github/commit-activity/y/iabdelkareem/csharp.nvim)
- [angeljreyes/boilersharp.nvim](https://github.com/angeljreyes/boilersharp.nvim) ![](https://img.shields.io/github/stars/angeljreyes/boilersharp.nvim) ![](https://img.shields.io/github/last-commit/angeljreyes/boilersharp.nvim) ![](https://img.shields.io/github/commit-activity/y/angeljreyes/boilersharp.nvim)
- [seblyng/roslyn.nvim](https://github.com/seblyng/roslyn.nvim) ![](https://img.shields.io/github/stars/seblyng/roslyn.nvim) ![](https://img.shields.io/github/last-commit/seblyng/roslyn.nvim) ![](https://img.shields.io/github/commit-activity/y/seblyng/roslyn.nvim)
- [bosvik/roslyn-diagnostics.nvim](https://github.com/bosvik/roslyn-diagnostics.nvim) ![](https://img.shields.io/github/stars/bosvik/roslyn-diagnostics.nvim) ![](https://img.shields.io/github/last-commit/bosvik/roslyn-diagnostics.nvim) ![](https://img.shields.io/github/commit-activity/y/bosvik/roslyn-diagnostics.nvim)
- [leblocks/hopcsharp.nvim](https://github.com/leblocks/hopcsharp.nvim) ![](https://img.shields.io/github/stars/leblocks/hopcsharp.nvim) ![](https://img.shields.io/github/last-commit/leblocks/hopcsharp.nvim) ![](https://img.shields.io/github/commit-activity/y/leblocks/hopcsharp.nvim)
- [TheAjaykrishnanR/nvim-csharp-runner](https://github.com/TheAjaykrishnanR/nvim-csharp-runner) ![](https://img.shields.io/github/stars/TheAjaykrishnanR/nvim-csharp-runner) ![](https://img.shields.io/github/last-commit/TheAjaykrishnanR/nvim-csharp-runner) ![](https://img.shields.io/github/commit-activity/y/TheAjaykrishnanR/nvim-csharp-runner)
- [MertzAndreas/roslyn-kit.nvim](https://github.com/MertzAndreas/roslyn-kit.nvim) ![](https://img.shields.io/github/stars/MertzAndreas/roslyn-kit.nvim) ![](https://img.shields.io/github/last-commit/MertzAndreas/roslyn-kit.nvim) ![](https://img.shields.io/github/commit-activity/y/MertzAndreas/roslyn-kit.nvim)
- [adia-dev/csharp_template.nvim](https://github.com/adia-dev/csharp_template.nvim) ![](https://img.shields.io/github/stars/adia-dev/csharp_template.nvim) ![](https://img.shields.io/github/last-commit/adia-dev/csharp_template.nvim) ![](https://img.shields.io/github/commit-activity/y/adia-dev/csharp_template.nvim)

##### Compile

- [ADIX7/compiler.nvim](https://github.com/ADIX7/compiler.nvim) ![](https://img.shields.io/github/stars/ADIX7/compiler.nvim) ![](https://img.shields.io/github/last-commit/ADIX7/compiler.nvim) ![](https://img.shields.io/github/commit-activity/y/ADIX7/compiler.nvim)

###### Roslyn

- [justinlazarus/roslyn.nvim](https://github.com/justinlazarus/roslyn.nvim) ![](https://img.shields.io/github/stars/justinlazarus/roslyn.nvim) ![](https://img.shields.io/github/last-commit/justinlazarus/roslyn.nvim) ![](https://img.shields.io/github/commit-activity/y/justinlazarus/roslyn.nvim)
- [khoido2003/roslyn-filewatch.nvim](https://github.com/khoido2003/roslyn-filewatch.nvim) ![](https://img.shields.io/github/stars/khoido2003/roslyn-filewatch.nvim) ![](https://img.shields.io/github/last-commit/khoido2003/roslyn-filewatch.nvim) ![](https://img.shields.io/github/commit-activity/y/khoido2003/roslyn-filewatch.nvim)

##### disassembler

- [ArnauPrat/nvim-csharp-dasm](https://github.com/ArnauPrat/nvim-csharp-dasm) ![](https://img.shields.io/github/stars/ArnauPrat/nvim-csharp-dasm) ![](https://img.shields.io/github/last-commit/ArnauPrat/nvim-csharp-dasm) ![](https://img.shields.io/github/commit-activity/y/ArnauPrat/nvim-csharp-dasm)
- [caverav/ilspy.nvim](https://github.com/caverav/ilspy.nvim) ![](https://img.shields.io/github/stars/caverav/ilspy.nvim) ![](https://img.shields.io/github/last-commit/caverav/ilspy.nvim) ![](https://img.shields.io/github/commit-activity/y/caverav/ilspy.nvim)

##### inspect

- [pakhv/jb-inspect.nvim](https://github.com/pakhv/jb-inspect.nvim) ![](https://img.shields.io/github/stars/pakhv/jb-inspect.nvim) ![](https://img.shields.io/github/last-commit/pakhv/jb-inspect.nvim) ![](https://img.shields.io/github/commit-activity/y/pakhv/jb-inspect.nvim)

##### .NET

- [adamkali/dotnvim](https://github.com/adamkali/dotnvim) ![](https://img.shields.io/github/stars/adamkali/dotnvim) ![](https://img.shields.io/github/last-commit/adamkali/dotnvim) ![](https://img.shields.io/github/commit-activity/y/adamkali/dotnvim)
- [jmkelly/dbt.nvim](https://github.com/jmkelly/dbt.nvim) ![](https://img.shields.io/github/stars/jmkelly/dbt.nvim) ![](https://img.shields.io/github/last-commit/jmkelly/dbt.nvim) ![](https://img.shields.io/github/commit-activity/y/jmkelly/dbt.nvim)
- [cantti/dotnet-helper.nvim](https://github.com/cantti/dotnet-helper.nvim) ![](https://img.shields.io/github/stars/cantti/dotnet-helper.nvim) ![](https://img.shields.io/github/last-commit/cantti/dotnet-helper.nvim) ![](https://img.shields.io/github/commit-activity/y/cantti/dotnet-helper.nvim)
- [austincrft/dotnet-secrets.nvim](https://github.com/austincrft/dotnet-secrets.nvim) ![](https://img.shields.io/github/stars/austincrft/dotnet-secrets.nvim) ![](https://img.shields.io/github/last-commit/austincrft/dotnet-secrets.nvim) ![](https://img.shields.io/github/commit-activity/y/austincrft/dotnet-secrets.nvim)
- [austincrft/dotnet-test.nvim](https://github.com/austincrft/dotnet-test.nvim) ![](https://img.shields.io/github/stars/austincrft/dotnet-test.nvim) ![](https://img.shields.io/github/last-commit/austincrft/dotnet-test.nvim) ![](https://img.shields.io/github/commit-activity/y/austincrft/dotnet-test.nvim)
- [tuliopaim/dotnet-tools.nvim](https://github.com/tuliopaim/dotnet-tools.nvim) ![](https://img.shields.io/github/stars/tuliopaim/dotnet-tools.nvim) ![](https://img.shields.io/github/last-commit/tuliopaim/dotnet-tools.nvim) ![](https://img.shields.io/github/commit-activity/y/tuliopaim/dotnet-tools.nvim)
- [7akimz/neodev-dotnet.nvim](https://github.com/7akimz/neodev-dotnet.nvim) ![](https://img.shields.io/github/stars/7akimz/neodev-dotnet.nvim) ![](https://img.shields.io/github/last-commit/7akimz/neodev-dotnet.nvim) ![](https://img.shields.io/github/commit-activity/y/7akimz/neodev-dotnet.nvim)
- [dtrh95/csharp-explorer.nvim](https://github.com/dtrh95/csharp-explorer.nvim) ![](https://img.shields.io/github/stars/dtrh95/csharp-explorer.nvim) ![](https://img.shields.io/github/last-commit/dtrh95/csharp-explorer.nvim) ![](https://img.shields.io/github/commit-activity/y/dtrh95/csharp-explorer.nvim)
- [KaBooMa/dotnet.nvim](https://github.com/KaBooMa/dotnet.nvim) ![](https://img.shields.io/github/stars/KaBooMa/dotnet.nvim) ![](https://img.shields.io/github/last-commit/KaBooMa/dotnet.nvim) ![](https://img.shields.io/github/commit-activity/y/KaBooMa/dotnet.nvim)
- [lukaszmoskwa/dottest.nvim](https://github.com/lukaszmoskwa/dottest.nvim) ![](https://img.shields.io/github/stars/lukaszmoskwa/dottest.nvim) ![](https://img.shields.io/github/last-commit/lukaszmoskwa/dottest.nvim) ![](https://img.shields.io/github/commit-activity/y/lukaszmoskwa/dottest.nvim)
- [xunafay/dotnet-cartographer.nvim](https://github.com/xunafay/dotnet-cartographer.nvim) ![](https://img.shields.io/github/stars/xunafay/dotnet-cartographer.nvim) ![](https://img.shields.io/github/last-commit/xunafay/dotnet-cartographer.nvim) ![](https://img.shields.io/github/commit-activity/y/xunafay/dotnet-cartographer.nvim)
- [Orbit-Lua/dotnet-cli.nvim](https://github.com/Orbit-Lua/dotnet-cli.nvim) ![](https://img.shields.io/github/stars/Orbit-Lua/dotnet-cli.nvim) ![](https://img.shields.io/github/last-commit/Orbit-Lua/dotnet-cli.nvim) ![](https://img.shields.io/github/commit-activity/y/Orbit-Lua/dotnet-cli.nvim)
- [Sauric/nvim-dotnet-refactoring](https://github.com/Sauric/nvim-dotnet-refactoring) ![](https://img.shields.io/github/stars/Sauric/nvim-dotnet-refactoring) ![](https://img.shields.io/github/last-commit/Sauric/nvim-dotnet-refactoring) ![](https://img.shields.io/github/commit-activity/y/Sauric/nvim-dotnet-refactoring)
- [ckob/lazydotnet.nvim](https://github.com/ckob/lazydotnet.nvim) ![](https://img.shields.io/github/stars/ckob/lazydotnet.nvim) ![](https://img.shields.io/github/last-commit/ckob/lazydotnet.nvim) ![](https://img.shields.io/github/commit-activity/y/ckob/lazydotnet.nvim)
- [mbwilding/dotnet.nvim](https://github.com/mbwilding/dotnet.nvim) ![](https://img.shields.io/github/stars/mbwilding/dotnet.nvim) ![](https://img.shields.io/github/last-commit/mbwilding/dotnet.nvim) ![](https://img.shields.io/github/commit-activity/y/mbwilding/dotnet.nvim)
- [danielfoord/nvim-aspire](https://github.com/danielfoord/nvim-aspire) ![](https://img.shields.io/github/stars/danielfoord/nvim-aspire) ![](https://img.shields.io/github/last-commit/danielfoord/nvim-aspire) ![](https://img.shields.io/github/commit-activity/y/danielfoord/nvim-aspire)
- [alsi-lawr/dotnet-workspace-explorer.nvim](https://github.com/alsi-lawr/dotnet-workspace-explorer.nvim) ![](https://img.shields.io/github/stars/alsi-lawr/dotnet-workspace-explorer.nvim) ![](https://img.shields.io/github/last-commit/alsi-lawr/dotnet-workspace-explorer.nvim) ![](https://img.shields.io/github/commit-activity/y/alsi-lawr/dotnet-workspace-explorer.nvim)
- [blyscop/csharp-signature.nvim](https://github.com/blyscop/csharp-signature.nvim) ![](https://img.shields.io/github/stars/blyscop/csharp-signature.nvim) ![](https://img.shields.io/github/last-commit/blyscop/csharp-signature.nvim) ![](https://img.shields.io/github/commit-activity/y/blyscop/csharp-signature.nvim)
- [Bottoniel/dotnetkit.nvim](https://github.com/Bottoniel/dotnetkit.nvim) ![](https://img.shields.io/github/stars/Bottoniel/dotnetkit.nvim) ![](https://img.shields.io/github/last-commit/Bottoniel/dotnetkit.nvim) ![](https://img.shields.io/github/commit-activity/y/Bottoniel/dotnetkit.nvim)
- [ClementLegros/dotnet-menu.nvim](https://github.com/ClementLegros/dotnet-menu.nvim) ![](https://img.shields.io/github/stars/ClementLegros/dotnet-menu.nvim) ![](https://img.shields.io/github/last-commit/ClementLegros/dotnet-menu.nvim) ![](https://img.shields.io/github/commit-activity/y/ClementLegros/dotnet-menu.nvim)
- [emelent/dtest.nvim](https://github.com/emelent/dtest.nvim) ![](https://img.shields.io/github/stars/emelent/dtest.nvim) ![](https://img.shields.io/github/last-commit/emelent/dtest.nvim) ![](https://img.shields.io/github/commit-activity/y/emelent/dtest.nvim)
- [2774326573/wpf-assistant.nvim](https://github.com/2774326573/wpf-assistant.nvim) ![](https://img.shields.io/github/stars/2774326573/wpf-assistant.nvim) ![](https://img.shields.io/github/last-commit/2774326573/wpf-assistant.nvim) ![](https://img.shields.io/github/commit-activity/y/2774326573/wpf-assistant.nvim)
- [csmhowitzer/csharp-test-runner.nvim](https://github.com/csmhowitzer/csharp-test-runner.nvim) ![](https://img.shields.io/github/stars/csmhowitzer/csharp-test-runner.nvim) ![](https://img.shields.io/github/last-commit/csmhowitzer/csharp-test-runner.nvim) ![](https://img.shields.io/github/commit-activity/y/csmhowitzer/csharp-test-runner.nvim)
- [alessandropietrobelli/dotnet-counters.nvim](https://github.com/alessandropietrobelli/dotnet-counters.nvim) ![](https://img.shields.io/github/stars/alessandropietrobelli/dotnet-counters.nvim) ![](https://img.shields.io/github/last-commit/alessandropietrobelli/dotnet-counters.nvim) ![](https://img.shields.io/github/commit-activity/y/alessandropietrobelli/dotnet-counters.nvim)
- [alessandropietrobelli/nuget.nvim](https://github.com/alessandropietrobelli/nuget.nvim) ![](https://img.shields.io/github/stars/alessandropietrobelli/nuget.nvim) ![](https://img.shields.io/github/last-commit/alessandropietrobelli/nuget.nvim) ![](https://img.shields.io/github/commit-activity/y/alessandropietrobelli/nuget.nvim)
- [alessandropietrobelli/dotnet-tree.nvim](https://github.com/alessandropietrobelli/dotnet-tree.nvim) ![](https://img.shields.io/github/stars/alessandropietrobelli/dotnet-tree.nvim) ![](https://img.shields.io/github/last-commit/alessandropietrobelli/dotnet-tree.nvim) ![](https://img.shields.io/github/commit-activity/y/alessandropietrobelli/dotnet-tree.nvim)
- [JustBarnt/slnview.nvim](https://github.com/JustBarnt/slnview.nvim) ![](https://img.shields.io/github/stars/JustBarnt/slnview.nvim) ![](https://img.shields.io/github/last-commit/JustBarnt/slnview.nvim) ![](https://img.shields.io/github/commit-activity/y/JustBarnt/slnview.nvim)

##### ASP.NET

- [TheNoeTrevino/legacy-razor.nvim](https://github.com/TheNoeTrevino/legacy-razor.nvim) ![](https://img.shields.io/github/stars/TheNoeTrevino/legacy-razor.nvim) ![](https://img.shields.io/github/last-commit/TheNoeTrevino/legacy-razor.nvim) ![](https://img.shields.io/github/commit-activity/y/TheNoeTrevino/legacy-razor.nvim)

#### Kotlin

- [Mgenuit/nvim-dap-kotlin](https://github.com/Mgenuit/nvim-dap-kotlin) ![](https://img.shields.io/github/stars/Mgenuit/nvim-dap-kotlin) ![](https://img.shields.io/github/last-commit/Mgenuit/nvim-dap-kotlin) ![](https://img.shields.io/github/commit-activity/y/Mgenuit/nvim-dap-kotlin)
- [franckrasolo/luasnip4k.nvim](https://github.com/franckrasolo/luasnip4k.nvim) ![](https://img.shields.io/github/stars/franckrasolo/luasnip4k.nvim) ![](https://img.shields.io/github/last-commit/franckrasolo/luasnip4k.nvim) ![](https://img.shields.io/github/commit-activity/y/franckrasolo/luasnip4k.nvim)
- [y9san9/kotlin-toolchain.nvim](https://github.com/y9san9/kotlin-toolchain.nvim) ![](https://img.shields.io/github/stars/y9san9/kotlin-toolchain.nvim) ![](https://img.shields.io/github/last-commit/y9san9/kotlin-toolchain.nvim) ![](https://img.shields.io/github/commit-activity/y/y9san9/kotlin-toolchain.nvim)
- [AlexandrosAlexiou/kotlin.nvim](https://github.com/AlexandrosAlexiou/kotlin.nvim) ![](https://img.shields.io/github/stars/AlexandrosAlexiou/kotlin.nvim) ![](https://img.shields.io/github/last-commit/AlexandrosAlexiou/kotlin.nvim) ![](https://img.shields.io/github/commit-activity/y/AlexandrosAlexiou/kotlin.nvim)
- [ryugen04/kotlin-extended-lsp.nvim](https://github.com/ryugen04/kotlin-extended-lsp.nvim) ![](https://img.shields.io/github/stars/ryugen04/kotlin-extended-lsp.nvim) ![](https://img.shields.io/github/last-commit/ryugen04/kotlin-extended-lsp.nvim) ![](https://img.shields.io/github/commit-activity/y/ryugen04/kotlin-extended-lsp.nvim)
- [camfung/kotlin-goto.nvim](https://github.com/camfung/kotlin-goto.nvim) ![](https://img.shields.io/github/stars/camfung/kotlin-goto.nvim) ![](https://img.shields.io/github/last-commit/camfung/kotlin-goto.nvim) ![](https://img.shields.io/github/commit-activity/y/camfung/kotlin-goto.nvim)
- [Albul/kotlin-lite.nvim](https://github.com/Albul/kotlin-lite.nvim) ![](https://img.shields.io/github/stars/Albul/kotlin-lite.nvim) ![](https://img.shields.io/github/last-commit/Albul/kotlin-lite.nvim) ![](https://img.shields.io/github/commit-activity/y/Albul/kotlin-lite.nvim)
- [Kratosgado/ktor.nvim](https://github.com/Kratosgado/ktor.nvim) ![](https://img.shields.io/github/stars/Kratosgado/ktor.nvim) ![](https://img.shields.io/github/last-commit/Kratosgado/ktor.nvim) ![](https://img.shields.io/github/commit-activity/y/Kratosgado/ktor.nvim)
- [archinautio/refactoring-kotlin.nvim](https://github.com/archinautio/refactoring-kotlin.nvim) ![](https://img.shields.io/github/stars/archinautio/refactoring-kotlin.nvim) ![](https://img.shields.io/github/last-commit/archinautio/refactoring-kotlin.nvim) ![](https://img.shields.io/github/commit-activity/y/archinautio/refactoring-kotlin.nvim)

#### Groovy

##### detekt

##### Grails

- [vdassios/grails.nvim](https://github.com/vdassios/grails.nvim) ![](https://img.shields.io/github/stars/vdassios/grails.nvim) ![](https://img.shields.io/github/last-commit/vdassios/grails.nvim) ![](https://img.shields.io/github/commit-activity/y/vdassios/grails.nvim)

#### Galaxy

- [withgalaxy/gxc.nvim](https://github.com/withgalaxy/gxc.nvim) ![](https://img.shields.io/github/stars/withgalaxy/gxc.nvim) ![](https://img.shields.io/github/last-commit/withgalaxy/gxc.nvim) ![](https://img.shields.io/github/commit-activity/y/withgalaxy/gxc.nvim)

#### Grain

- [Kara-Zor-El/grain.nvim](https://github.com/Kara-Zor-El/grain.nvim) ![](https://img.shields.io/github/stars/Kara-Zor-El/grain.nvim) ![](https://img.shields.io/github/last-commit/Kara-Zor-El/grain.nvim) ![](https://img.shields.io/github/commit-activity/y/Kara-Zor-El/grain.nvim)

#### Swift

- [m-housh/swift.nvim](https://github.com/m-housh/swift.nvim) ![](https://img.shields.io/github/stars/m-housh/swift.nvim) ![](https://img.shields.io/github/last-commit/m-housh/swift.nvim) ![](https://img.shields.io/github/commit-activity/y/m-housh/swift.nvim)
- [ha100/thor.nvim](https://github.com/ha100/thor.nvim) ![](https://img.shields.io/github/stars/ha100/thor.nvim) ![](https://img.shields.io/github/last-commit/ha100/thor.nvim) ![](https://img.shields.io/github/commit-activity/y/ha100/thor.nvim)
- [tornikegomareli/swiftbuild.nvim](https://github.com/tornikegomareli/swiftbuild.nvim) ![](https://img.shields.io/github/stars/tornikegomareli/swiftbuild.nvim) ![](https://img.shields.io/github/last-commit/tornikegomareli/swiftbuild.nvim) ![](https://img.shields.io/github/commit-activity/y/tornikegomareli/swiftbuild.nvim)
- [okwasniewski/xcode-build-server.nvim](https://github.com/okwasniewski/xcode-build-server.nvim) ![](https://img.shields.io/github/stars/okwasniewski/xcode-build-server.nvim) ![](https://img.shields.io/github/last-commit/okwasniewski/xcode-build-server.nvim) ![](https://img.shields.io/github/commit-activity/y/okwasniewski/xcode-build-server.nvim)
- [devswiftzone/swift.nvim](https://github.com/devswiftzone/swift.nvim) ![](https://img.shields.io/github/stars/devswiftzone/swift.nvim) ![](https://img.shields.io/github/last-commit/devswiftzone/swift.nvim) ![](https://img.shields.io/github/commit-activity/y/devswiftzone/swift.nvim)
- [reevn/xcode-colors.nvim](https://github.com/reevn/xcode-colors.nvim) ![](https://img.shields.io/github/stars/reevn/xcode-colors.nvim) ![](https://img.shields.io/github/last-commit/reevn/xcode-colors.nvim) ![](https://img.shields.io/github/commit-activity/y/reevn/xcode-colors.nvim)
- [guitaripod/swiftnav.nvim](https://github.com/guitaripod/swiftnav.nvim) ![](https://img.shields.io/github/stars/guitaripod/swiftnav.nvim) ![](https://img.shields.io/github/last-commit/guitaripod/swiftnav.nvim) ![](https://img.shields.io/github/commit-activity/y/guitaripod/swiftnav.nvim)

##### SwiftLint

- [Vespen/swiftlint.nvim](https://github.com/Vespen/swiftlint.nvim) ![](https://img.shields.io/github/stars/Vespen/swiftlint.nvim) ![](https://img.shields.io/github/last-commit/Vespen/swiftlint.nvim) ![](https://img.shields.io/github/commit-activity/y/Vespen/swiftlint.nvim)

#### Scala

- [softinio/scaladex.nvim](https://github.com/softinio/scaladex.nvim) ![](https://img.shields.io/github/stars/softinio/scaladex.nvim) ![](https://img.shields.io/github/last-commit/softinio/scaladex.nvim) ![](https://img.shields.io/github/commit-activity/y/softinio/scaladex.nvim)
- [scalameta/nvim-metals](https://github.com/scalameta/nvim-metals) ![](https://img.shields.io/github/stars/scalameta/nvim-metals) ![](https://img.shields.io/github/last-commit/scalameta/nvim-metals) ![](https://img.shields.io/github/commit-activity/y/scalameta/nvim-metals)

##### ZIO

- [olisikh/scala-hints.nvim](https://github.com/olisikh/scala-hints.nvim) ![](https://img.shields.io/github/stars/olisikh/scala-hints.nvim) ![](https://img.shields.io/github/last-commit/olisikh/scala-hints.nvim) ![](https://img.shields.io/github/commit-activity/y/olisikh/scala-hints.nvim)

#### Dart, Flutter

- [nvim-flutter/pubspec-assist.nvim](https://github.com/nvim-flutter/pubspec-assist.nvim) ![](https://img.shields.io/github/stars/nvim-flutter/pubspec-assist.nvim) ![](https://img.shields.io/github/last-commit/nvim-flutter/pubspec-assist.nvim) ![](https://img.shields.io/github/commit-activity/y/nvim-flutter/pubspec-assist.nvim)
- [nvim-flutter/flutter-tools.nvim](https://github.com/nvim-flutter/flutter-tools.nvim) ![](https://img.shields.io/github/stars/nvim-flutter/flutter-tools.nvim) ![](https://img.shields.io/github/last-commit/nvim-flutter/flutter-tools.nvim) ![](https://img.shields.io/github/commit-activity/y/nvim-flutter/flutter-tools.nvim)
- [f-person/pubspec-assist-nvim](https://github.com/f-person/pubspec-assist-nvim) ![](https://img.shields.io/github/stars/f-person/pubspec-assist-nvim) ![](https://img.shields.io/github/last-commit/f-person/pubspec-assist-nvim) ![](https://img.shields.io/github/commit-activity/y/f-person/pubspec-assist-nvim)
- [sidlatau/dart-lsp-refactorings.nvim](https://github.com/sidlatau/dart-lsp-refactorings.nvim) ![](https://img.shields.io/github/stars/sidlatau/dart-lsp-refactorings.nvim) ![](https://img.shields.io/github/last-commit/sidlatau/dart-lsp-refactorings.nvim) ![](https://img.shields.io/github/commit-activity/y/sidlatau/dart-lsp-refactorings.nvim)
- [rafaelcolladojr/dart-boiler.nvim](https://github.com/rafaelcolladojr/dart-boiler.nvim) ![](https://img.shields.io/github/stars/rafaelcolladojr/dart-boiler.nvim) ![](https://img.shields.io/github/last-commit/rafaelcolladojr/dart-boiler.nvim) ![](https://img.shields.io/github/commit-activity/y/rafaelcolladojr/dart-boiler.nvim)
- [mskelton/flutter.nvim](https://github.com/mskelton/flutter.nvim) ![](https://img.shields.io/github/stars/mskelton/flutter.nvim) ![](https://img.shields.io/github/last-commit/mskelton/flutter.nvim) ![](https://img.shields.io/github/commit-activity/y/mskelton/flutter.nvim)
- [RobertPietraru/bloc.nvim](https://github.com/RobertPietraru/bloc.nvim) ![](https://img.shields.io/github/stars/RobertPietraru/bloc.nvim) ![](https://img.shields.io/github/last-commit/RobertPietraru/bloc.nvim) ![](https://img.shields.io/github/commit-activity/y/RobertPietraru/bloc.nvim)
- [RobertBrunhage/dart-tools.nvim](https://github.com/RobertBrunhage/dart-tools.nvim) ![](https://img.shields.io/github/stars/RobertBrunhage/dart-tools.nvim) ![](https://img.shields.io/github/last-commit/RobertBrunhage/dart-tools.nvim) ![](https://img.shields.io/github/commit-activity/y/RobertBrunhage/dart-tools.nvim)
- [wa11breaker/flutter-bloc.nvim](https://github.com/wa11breaker/flutter-bloc.nvim) ![](https://img.shields.io/github/stars/wa11breaker/flutter-bloc.nvim) ![](https://img.shields.io/github/last-commit/wa11breaker/flutter-bloc.nvim) ![](https://img.shields.io/github/commit-activity/y/wa11breaker/flutter-bloc.nvim)
- [mayorbyrne/dart-checkForSdkUpdates.nvim](https://github.com/mayorbyrne/dart-checkForSdkUpdates.nvim) ![](https://img.shields.io/github/stars/mayorbyrne/dart-checkForSdkUpdates.nvim) ![](https://img.shields.io/github/last-commit/mayorbyrne/dart-checkForSdkUpdates.nvim) ![](https://img.shields.io/github/commit-activity/y/mayorbyrne/dart-checkForSdkUpdates.nvim)
- [Coosis/flutterhelp.nvim](https://github.com/Coosis/flutterhelp.nvim) ![](https://img.shields.io/github/stars/Coosis/flutterhelp.nvim) ![](https://img.shields.io/github/last-commit/Coosis/flutterhelp.nvim) ![](https://img.shields.io/github/commit-activity/y/Coosis/flutterhelp.nvim)
- [The-Sirius-Black/dart-spells.nvim](https://github.com/The-Sirius-Black/dart-spells.nvim) ![](https://img.shields.io/github/stars/The-Sirius-Black/dart-spells.nvim) ![](https://img.shields.io/github/last-commit/The-Sirius-Black/dart-spells.nvim) ![](https://img.shields.io/github/commit-activity/y/The-Sirius-Black/dart-spells.nvim)
- [IniyanKanmani/dart-snippets.nvim](https://github.com/IniyanKanmani/dart-snippets.nvim) ![](https://img.shields.io/github/stars/IniyanKanmani/dart-snippets.nvim) ![](https://img.shields.io/github/last-commit/IniyanKanmani/dart-snippets.nvim) ![](https://img.shields.io/github/commit-activity/y/IniyanKanmani/dart-snippets.nvim)
- [rithikjain/flutter-launch.nvim](https://github.com/rithikjain/flutter-launch.nvim) ![](https://img.shields.io/github/stars/rithikjain/flutter-launch.nvim) ![](https://img.shields.io/github/last-commit/rithikjain/flutter-launch.nvim) ![](https://img.shields.io/github/commit-activity/y/rithikjain/flutter-launch.nvim)
- [Uniyo-Ltd/nvim-flutter-tdd](https://github.com/Uniyo-Ltd/nvim-flutter-tdd) ![](https://img.shields.io/github/stars/Uniyo-Ltd/nvim-flutter-tdd) ![](https://img.shields.io/github/last-commit/Uniyo-Ltd/nvim-flutter-tdd) ![](https://img.shields.io/github/commit-activity/y/Uniyo-Ltd/nvim-flutter-tdd)
- [rithikjain/flutter-freezed.nvim](https://github.com/rithikjain/flutter-freezed.nvim) ![](https://img.shields.io/github/stars/rithikjain/flutter-freezed.nvim) ![](https://img.shields.io/github/last-commit/rithikjain/flutter-freezed.nvim) ![](https://img.shields.io/github/commit-activity/y/rithikjain/flutter-freezed.nvim)
- [wasabeef/melos.nvim](https://github.com/wasabeef/melos.nvim) ![](https://img.shields.io/github/stars/wasabeef/melos.nvim) ![](https://img.shields.io/github/last-commit/wasabeef/melos.nvim) ![](https://img.shields.io/github/commit-activity/y/wasabeef/melos.nvim)
- [pretodev/dart-class-tools.nvim](https://github.com/pretodev/dart-class-tools.nvim) ![](https://img.shields.io/github/stars/pretodev/dart-class-tools.nvim) ![](https://img.shields.io/github/last-commit/pretodev/dart-class-tools.nvim) ![](https://img.shields.io/github/commit-activity/y/pretodev/dart-class-tools.nvim)
- [urazmaxambetovserik/flutter-hot.nvim](https://github.com/urazmaxambetovserik/flutter-hot.nvim) ![](https://img.shields.io/github/stars/urazmaxambetovserik/flutter-hot.nvim) ![](https://img.shields.io/github/last-commit/urazmaxambetovserik/flutter-hot.nvim) ![](https://img.shields.io/github/commit-activity/y/urazmaxambetovserik/flutter-hot.nvim)
- [Redooyyy/flutter-deps.nvim](https://github.com/Redooyyy/flutter-deps.nvim) ![](https://img.shields.io/github/stars/Redooyyy/flutter-deps.nvim) ![](https://img.shields.io/github/last-commit/Redooyyy/flutter-deps.nvim) ![](https://img.shields.io/github/commit-activity/y/Redooyyy/flutter-deps.nvim)
- [djade007/nvim-pub-version](https://github.com/djade007/nvim-pub-version) ![](https://img.shields.io/github/stars/djade007/nvim-pub-version) ![](https://img.shields.io/github/last-commit/djade007/nvim-pub-version) ![](https://img.shields.io/github/commit-activity/y/djade007/nvim-pub-version)
- [pretodev/bloc.nvim](https://github.com/pretodev/bloc.nvim) ![](https://img.shields.io/github/stars/pretodev/bloc.nvim) ![](https://img.shields.io/github/last-commit/pretodev/bloc.nvim) ![](https://img.shields.io/github/commit-activity/y/pretodev/bloc.nvim)
- [pretodev/copy-widget.nvim](https://github.com/pretodev/copy-widget.nvim) ![](https://img.shields.io/github/stars/pretodev/copy-widget.nvim) ![](https://img.shields.io/github/last-commit/pretodev/copy-widget.nvim) ![](https://img.shields.io/github/commit-activity/y/pretodev/copy-widget.nvim)
- [Nabilnaufal/pubspec-assist.nvim](https://github.com/Nabilnaufal/pubspec-assist.nvim) ![](https://img.shields.io/github/stars/Nabilnaufal/pubspec-assist.nvim) ![](https://img.shields.io/github/last-commit/Nabilnaufal/pubspec-assist.nvim) ![](https://img.shields.io/github/commit-activity/y/Nabilnaufal/pubspec-assist.nvim)
- [sidlatau/flutter-icons.nvim](https://github.com/sidlatau/flutter-icons.nvim) ![](https://img.shields.io/github/stars/sidlatau/flutter-icons.nvim) ![](https://img.shields.io/github/last-commit/sidlatau/flutter-icons.nvim) ![](https://img.shields.io/github/commit-activity/y/sidlatau/flutter-icons.nvim)

#### QML

- [cushycush/quickshell-completions.nvim](https://github.com/cushycush/quickshell-completions.nvim) ![](https://img.shields.io/github/stars/cushycush/quickshell-completions.nvim) ![](https://img.shields.io/github/last-commit/cushycush/quickshell-completions.nvim) ![](https://img.shields.io/github/commit-activity/y/cushycush/quickshell-completions.nvim)

#### MetaScript

- [metascriptlang/metascript.nvim](https://github.com/metascriptlang/metascript.nvim) ![](https://img.shields.io/github/stars/metascriptlang/metascript.nvim) ![](https://img.shields.io/github/last-commit/metascriptlang/metascript.nvim) ![](https://img.shields.io/github/commit-activity/y/metascriptlang/metascript.nvim)

#### Clojure

- [clojure-vim/jazz.nvim](https://github.com/clojure-vim/jazz.nvim) ![](https://img.shields.io/github/stars/clojure-vim/jazz.nvim) ![](https://img.shields.io/github/last-commit/clojure-vim/jazz.nvim) ![](https://img.shields.io/github/commit-activity/y/clojure-vim/jazz.nvim)
- [kkharji/lispdocs.nvim](https://github.com/kkharji/lispdocs.nvim) ![](https://img.shields.io/github/stars/kkharji/lispdocs.nvim) ![](https://img.shields.io/github/last-commit/kkharji/lispdocs.nvim) ![](https://img.shields.io/github/commit-activity/y/kkharji/lispdocs.nvim)
- [PaterJason/cmp-conjure](https://github.com/PaterJason/cmp-conjure) ![](https://img.shields.io/github/stars/PaterJason/cmp-conjure) ![](https://img.shields.io/github/last-commit/PaterJason/cmp-conjure) ![](https://img.shields.io/github/commit-activity/y/PaterJason/cmp-conjure)
- [mikepjb/replica.nvim](https://github.com/mikepjb/replica.nvim) ![](https://img.shields.io/github/stars/mikepjb/replica.nvim) ![](https://img.shields.io/github/last-commit/mikepjb/replica.nvim) ![](https://img.shields.io/github/commit-activity/y/mikepjb/replica.nvim)
- [AdeAttwood/nrepl.nvim](https://github.com/AdeAttwood/nrepl.nvim) ![](https://img.shields.io/github/stars/AdeAttwood/nrepl.nvim) ![](https://img.shields.io/github/last-commit/AdeAttwood/nrepl.nvim) ![](https://img.shields.io/github/commit-activity/y/AdeAttwood/nrepl.nvim)
- [PaterJason/nvim-nrepl](https://github.com/PaterJason/nvim-nrepl) ![](https://img.shields.io/github/stars/PaterJason/nvim-nrepl) ![](https://img.shields.io/github/last-commit/PaterJason/nvim-nrepl) ![](https://img.shields.io/github/commit-activity/y/PaterJason/nvim-nrepl)
- [dkarvik/campfire.nvim](https://github.com/dkarvik/campfire.nvim) ![](https://img.shields.io/github/stars/dkarvik/campfire.nvim) ![](https://img.shields.io/github/last-commit/dkarvik/campfire.nvim) ![](https://img.shields.io/github/commit-activity/y/dkarvik/campfire.nvim)
- [bbatsov/cider.nvim](https://github.com/bbatsov/cider.nvim) ![](https://img.shields.io/github/stars/bbatsov/cider.nvim) ![](https://img.shields.io/github/last-commit/bbatsov/cider.nvim) ![](https://img.shields.io/github/commit-activity/y/bbatsov/cider.nvim)

##### test

- [julienvincent/clojure-test.nvim](https://github.com/julienvincent/clojure-test.nvim) ![](https://img.shields.io/github/stars/julienvincent/clojure-test.nvim) ![](https://img.shields.io/github/last-commit/julienvincent/clojure-test.nvim) ![](https://img.shields.io/github/commit-activity/y/julienvincent/clojure-test.nvim)
- [jozura/clojure-test-tree.nvim](https://github.com/jozura/clojure-test-tree.nvim) ![](https://img.shields.io/github/stars/jozura/clojure-test-tree.nvim) ![](https://img.shields.io/github/last-commit/jozura/clojure-test-tree.nvim) ![](https://img.shields.io/github/commit-activity/y/jozura/clojure-test-tree.nvim)

##### format

- [raystubbs/nvim-cljfmt-indents](https://github.com/raystubbs/nvim-cljfmt-indents) ![](https://img.shields.io/github/stars/raystubbs/nvim-cljfmt-indents) ![](https://img.shields.io/github/last-commit/raystubbs/nvim-cljfmt-indents) ![](https://img.shields.io/github/commit-activity/y/raystubbs/nvim-cljfmt-indents)

#### Crystal

- [lost22git/crystal.nvim](https://github.com/lost22git/crystal.nvim) ![](https://img.shields.io/github/stars/lost22git/crystal.nvim) ![](https://img.shields.io/github/last-commit/lost22git/crystal.nvim) ![](https://img.shields.io/github/commit-activity/y/lost22git/crystal.nvim)
- [LolsonX/crystal.nvim](https://github.com/LolsonX/crystal.nvim) ![](https://img.shields.io/github/stars/LolsonX/crystal.nvim) ![](https://img.shields.io/github/last-commit/LolsonX/crystal.nvim) ![](https://img.shields.io/github/commit-activity/y/LolsonX/crystal.nvim)
- [andrius/crystal.nvim](https://github.com/andrius/crystal.nvim) ![](https://img.shields.io/github/stars/andrius/crystal.nvim) ![](https://img.shields.io/github/last-commit/andrius/crystal.nvim) ![](https://img.shields.io/github/commit-activity/y/andrius/crystal.nvim)

#### Gleam

- [RudolfVonKrugstein/gleam-lookup.nvim](https://github.com/RudolfVonKrugstein/gleam-lookup.nvim) ![](https://img.shields.io/github/stars/RudolfVonKrugstein/gleam-lookup.nvim) ![](https://img.shields.io/github/last-commit/RudolfVonKrugstein/gleam-lookup.nvim) ![](https://img.shields.io/github/commit-activity/y/RudolfVonKrugstein/gleam-lookup.nvim)

#### Erlang

##### hex

- [steven-mathew/gleam-cmp.nvim](https://github.com/steven-mathew/gleam-cmp.nvim) ![](https://img.shields.io/github/stars/steven-mathew/gleam-cmp.nvim) ![](https://img.shields.io/github/last-commit/steven-mathew/gleam-cmp.nvim) ![](https://img.shields.io/github/commit-activity/y/steven-mathew/gleam-cmp.nvim)

#### Elixir

- [elixir-tools/elixir-tools.nvim](https://github.com/elixir-tools/elixir-tools.nvim) ![](https://img.shields.io/github/stars/elixir-tools/elixir-tools.nvim) ![](https://img.shields.io/github/last-commit/elixir-tools/elixir-tools.nvim) ![](https://img.shields.io/github/commit-activity/y/elixir-tools/elixir-tools.nvim)
- [brendalf/mix.nvim](https://github.com/brendalf/mix.nvim) ![](https://img.shields.io/github/stars/brendalf/mix.nvim) ![](https://img.shields.io/github/last-commit/brendalf/mix.nvim) ![](https://img.shields.io/github/commit-activity/y/brendalf/mix.nvim)
- [chujDK/bootlin.nvim](https://github.com/chujDK/bootlin.nvim) ![](https://img.shields.io/github/stars/chujDK/bootlin.nvim) ![](https://img.shields.io/github/last-commit/chujDK/bootlin.nvim) ![](https://img.shields.io/github/commit-activity/y/chujDK/bootlin.nvim)
- [wesleimp/elixir-keys.nvim](https://github.com/wesleimp/elixir-keys.nvim) ![](https://img.shields.io/github/stars/wesleimp/elixir-keys.nvim) ![](https://img.shields.io/github/last-commit/wesleimp/elixir-keys.nvim) ![](https://img.shields.io/github/commit-activity/y/wesleimp/elixir-keys.nvim)
- [emmanueltouzery/elixir-extras.nvim](https://github.com/emmanueltouzery/elixir-extras.nvim) ![](https://img.shields.io/github/stars/emmanueltouzery/elixir-extras.nvim) ![](https://img.shields.io/github/last-commit/emmanueltouzery/elixir-extras.nvim) ![](https://img.shields.io/github/commit-activity/y/emmanueltouzery/elixir-extras.nvim)
- [Danielwsx64/elixir-dev.nvim](https://github.com/Danielwsx64/elixir-dev.nvim) ![](https://img.shields.io/github/stars/Danielwsx64/elixir-dev.nvim) ![](https://img.shields.io/github/last-commit/Danielwsx64/elixir-dev.nvim) ![](https://img.shields.io/github/commit-activity/y/Danielwsx64/elixir-dev.nvim)
- [smpallen99/elixir-projectionist.nvim](https://github.com/smpallen99/elixir-projectionist.nvim) ![](https://img.shields.io/github/stars/smpallen99/elixir-projectionist.nvim) ![](https://img.shields.io/github/last-commit/smpallen99/elixir-projectionist.nvim) ![](https://img.shields.io/github/commit-activity/y/smpallen99/elixir-projectionist.nvim)
- [apayu/nvim-elixir-inspect](https://github.com/apayu/nvim-elixir-inspect) ![](https://img.shields.io/github/stars/apayu/nvim-elixir-inspect) ![](https://img.shields.io/github/last-commit/apayu/nvim-elixir-inspect) ![](https://img.shields.io/github/commit-activity/y/apayu/nvim-elixir-inspect)
- [synic/refactorex.nvim](https://github.com/synic/refactorex.nvim) ![](https://img.shields.io/github/stars/synic/refactorex.nvim) ![](https://img.shields.io/github/last-commit/synic/refactorex.nvim) ![](https://img.shields.io/github/commit-activity/y/synic/refactorex.nvim)
- [jowi-dev/nvim-context-panel](https://github.com/jowi-dev/nvim-context-panel) ![](https://img.shields.io/github/stars/jowi-dev/nvim-context-panel) ![](https://img.shields.io/github/last-commit/jowi-dev/nvim-context-panel) ![](https://img.shields.io/github/commit-activity/y/jowi-dev/nvim-context-panel)
- [aerosol/nvim-exunit](https://github.com/aerosol/nvim-exunit) ![](https://img.shields.io/github/stars/aerosol/nvim-exunit) ![](https://img.shields.io/github/last-commit/aerosol/nvim-exunit) ![](https://img.shields.io/github/commit-activity/y/aerosol/nvim-exunit)
- [JustSomeContent/elixir-gaps.nvim](https://github.com/JustSomeContent/elixir-gaps.nvim) ![](https://img.shields.io/github/stars/JustSomeContent/elixir-gaps.nvim) ![](https://img.shields.io/github/last-commit/JustSomeContent/elixir-gaps.nvim) ![](https://img.shields.io/github/commit-activity/y/JustSomeContent/elixir-gaps.nvim)
- [jacobat/exjmp.nvim](https://github.com/jacobat/exjmp.nvim) ![](https://img.shields.io/github/stars/jacobat/exjmp.nvim) ![](https://img.shields.io/github/last-commit/jacobat/exjmp.nvim) ![](https://img.shields.io/github/commit-activity/y/jacobat/exjmp.nvim)
- [kartacze/livebook.nvim](https://github.com/kartacze/livebook.nvim) ![](https://img.shields.io/github/stars/kartacze/livebook.nvim) ![](https://img.shields.io/github/last-commit/kartacze/livebook.nvim) ![](https://img.shields.io/github/commit-activity/y/kartacze/livebook.nvim)

##### Hex

- [renews/hexcheck.nvim](https://github.com/renews/hexcheck.nvim) ![](https://img.shields.io/github/stars/renews/hexcheck.nvim) ![](https://img.shields.io/github/last-commit/renews/hexcheck.nvim) ![](https://img.shields.io/github/commit-activity/y/renews/hexcheck.nvim)
- [jpease/hex-outdated.nvim](https://github.com/jpease/hex-outdated.nvim) ![](https://img.shields.io/github/stars/jpease/hex-outdated.nvim) ![](https://img.shields.io/github/last-commit/jpease/hex-outdated.nvim) ![](https://img.shields.io/github/commit-activity/y/jpease/hex-outdated.nvim)

##### REPL

- [carlinigraphy/elixir-repl.nvim](https://github.com/carlinigraphy/elixir-repl.nvim) ![](https://img.shields.io/github/stars/carlinigraphy/elixir-repl.nvim) ![](https://img.shields.io/github/last-commit/carlinigraphy/elixir-repl.nvim) ![](https://img.shields.io/github/commit-activity/y/carlinigraphy/elixir-repl.nvim)
- [victor23k/iex.nvim](https://github.com/victor23k/iex.nvim) ![](https://img.shields.io/github/stars/victor23k/iex.nvim) ![](https://img.shields.io/github/last-commit/victor23k/iex.nvim) ![](https://img.shields.io/github/commit-activity/y/victor23k/iex.nvim)
- [jesseleite/iex.nvim](https://github.com/jesseleite/iex.nvim) ![](https://img.shields.io/github/stars/jesseleite/iex.nvim) ![](https://img.shields.io/github/last-commit/jesseleite/iex.nvim) ![](https://img.shields.io/github/commit-activity/y/jesseleite/iex.nvim)
- [kennethito/kube-iex.nvim](https://github.com/kennethito/kube-iex.nvim) ![](https://img.shields.io/github/stars/kennethito/kube-iex.nvim) ![](https://img.shields.io/github/last-commit/kennethito/kube-iex.nvim) ![](https://img.shields.io/github/commit-activity/y/kennethito/kube-iex.nvim)

#### Haskell

- [MrcJkb/haskell-tools.nvim](https://github.com/MrcJkb/haskell-tools.nvim) ![](https://img.shields.io/github/stars/MrcJkb/haskell-tools.nvim) ![](https://img.shields.io/github/last-commit/MrcJkb/haskell-tools.nvim) ![](https://img.shields.io/github/commit-activity/y/MrcJkb/haskell-tools.nvim)
- [kiyoon/haskell-scope-highlighting.nvim](https://github.com/kiyoon/haskell-scope-highlighting.nvim) ![](https://img.shields.io/github/stars/kiyoon/haskell-scope-highlighting.nvim) ![](https://img.shields.io/github/last-commit/kiyoon/haskell-scope-highlighting.nvim) ![](https://img.shields.io/github/commit-activity/y/kiyoon/haskell-scope-highlighting.nvim)
- [mrcjkb/haskell-snippets.nvim](https://github.com/mrcjkb/haskell-snippets.nvim) ![](https://img.shields.io/github/stars/mrcjkb/haskell-snippets.nvim) ![](https://img.shields.io/github/last-commit/mrcjkb/haskell-snippets.nvim) ![](https://img.shields.io/github/commit-activity/y/mrcjkb/haskell-snippets.nvim)
- [haq0/haskello.nvim](https://github.com/haq0/haskello.nvim) ![](https://img.shields.io/github/stars/haq0/haskello.nvim) ![](https://img.shields.io/github/last-commit/haq0/haskello.nvim) ![](https://img.shields.io/github/commit-activity/y/haq0/haskello.nvim)
- [mincomk/haskell-mod.nvim](https://github.com/mincomk/haskell-mod.nvim) ![](https://img.shields.io/github/stars/mincomk/haskell-mod.nvim) ![](https://img.shields.io/github/last-commit/mincomk/haskell-mod.nvim) ![](https://img.shields.io/github/commit-activity/y/mincomk/haskell-mod.nvim)
- [Arthi-chaud/hoogle.nvim](https://github.com/Arthi-chaud/hoogle.nvim) ![](https://img.shields.io/github/stars/Arthi-chaud/hoogle.nvim) ![](https://img.shields.io/github/last-commit/Arthi-chaud/hoogle.nvim) ![](https://img.shields.io/github/commit-activity/y/Arthi-chaud/hoogle.nvim)

##### GHCi

- [Futarimiti/ghci.nvim](https://github.com/Futarimiti/ghci.nvim) ![](https://img.shields.io/github/stars/Futarimiti/ghci.nvim) ![](https://img.shields.io/github/last-commit/Futarimiti/ghci.nvim) ![](https://img.shields.io/github/commit-activity/y/Futarimiti/ghci.nvim)

#### Maple

- [shubh688/maple.nvim](https://github.com/shubh688/maple.nvim) ![](https://img.shields.io/github/stars/shubh688/maple.nvim) ![](https://img.shields.io/github/last-commit/shubh688/maple.nvim) ![](https://img.shields.io/github/commit-activity/y/shubh688/maple.nvim)

#### Perl

- [zKurisu/perldoc.nvim](https://github.com/zKurisu/perldoc.nvim) ![](https://img.shields.io/github/stars/zKurisu/perldoc.nvim) ![](https://img.shields.io/github/last-commit/zKurisu/perldoc.nvim) ![](https://img.shields.io/github/commit-activity/y/zKurisu/perldoc.nvim)
- [dnebauer/dn-perl.nvim](https://github.com/dnebauer/dn-perl.nvim) ![](https://img.shields.io/github/stars/dnebauer/dn-perl.nvim) ![](https://img.shields.io/github/last-commit/dnebauer/dn-perl.nvim) ![](https://img.shields.io/github/commit-activity/y/dnebauer/dn-perl.nvim)

#### Pic

- [jdearmas/pic.nvim](https://github.com/jdearmas/pic.nvim) ![](https://img.shields.io/github/stars/jdearmas/pic.nvim) ![](https://img.shields.io/github/last-commit/jdearmas/pic.nvim) ![](https://img.shields.io/github/commit-activity/y/jdearmas/pic.nvim)

#### Lisp

- [HiPhish/nvim-cmp-vlime](https://github.com/HiPhish/nvim-cmp-vlime) ![](https://img.shields.io/github/stars/HiPhish/nvim-cmp-vlime) ![](https://img.shields.io/github/last-commit/HiPhish/nvim-cmp-vlime) ![](https://img.shields.io/github/commit-activity/y/HiPhish/nvim-cmp-vlime)
- [sundbp/lispy-helpers.nvim](https://github.com/sundbp/lispy-helpers.nvim) ![](https://img.shields.io/github/stars/sundbp/lispy-helpers.nvim) ![](https://img.shields.io/github/last-commit/sundbp/lispy-helpers.nvim) ![](https://img.shields.io/github/commit-activity/y/sundbp/lispy-helpers.nvim)
- [joaobzrr/ooze.nvim](https://github.com/joaobzrr/ooze.nvim) ![](https://img.shields.io/github/stars/joaobzrr/ooze.nvim) ![](https://img.shields.io/github/last-commit/joaobzrr/ooze.nvim) ![](https://img.shields.io/github/commit-activity/y/joaobzrr/ooze.nvim)
- [parenworks/sextant.nvim](https://github.com/parenworks/sextant.nvim) ![](https://img.shields.io/github/stars/parenworks/sextant.nvim) ![](https://img.shields.io/github/last-commit/parenworks/sextant.nvim) ![](https://img.shields.io/github/commit-activity/y/parenworks/sextant.nvim)
- [corigne/swank.nvim](https://github.com/corigne/swank.nvim) ![](https://img.shields.io/github/stars/corigne/swank.nvim) ![](https://img.shields.io/github/last-commit/corigne/swank.nvim) ![](https://img.shields.io/github/commit-activity/y/corigne/swank.nvim)
- [Cs-0002/lism.nvim](https://github.com/Cs-0002/lism.nvim) ![](https://img.shields.io/github/stars/Cs-0002/lism.nvim) ![](https://img.shields.io/github/last-commit/Cs-0002/lism.nvim) ![](https://img.shields.io/github/commit-activity/y/Cs-0002/lism.nvim)
- [sema-lisp/sema.nvim](https://github.com/sema-lisp/sema.nvim) ![](https://img.shields.io/github/stars/sema-lisp/sema.nvim) ![](https://img.shields.io/github/last-commit/sema-lisp/sema.nvim) ![](https://img.shields.io/github/commit-activity/y/sema-lisp/sema.nvim)
- [yiranlus/nvim-lispindent](https://github.com/yiranlus/nvim-lispindent) ![](https://img.shields.io/github/stars/yiranlus/nvim-lispindent) ![](https://img.shields.io/github/last-commit/yiranlus/nvim-lispindent) ![](https://img.shields.io/github/commit-activity/y/yiranlus/nvim-lispindent)
- [fork-svg/nvim-treesitter-elisp](https://github.com/fork-svg/nvim-treesitter-elisp) ![](https://img.shields.io/github/stars/fork-svg/nvim-treesitter-elisp) ![](https://img.shields.io/github/last-commit/fork-svg/nvim-treesitter-elisp) ![](https://img.shields.io/github/commit-activity/y/fork-svg/nvim-treesitter-elisp)

#### Lingua Franca

- [remifan/lf.nvim](https://github.com/remifan/lf.nvim) ![](https://img.shields.io/github/stars/remifan/lf.nvim) ![](https://img.shields.io/github/last-commit/remifan/lf.nvim) ![](https://img.shields.io/github/commit-activity/y/remifan/lf.nvim)

#### OCaml

- [tjdevries/ocaml.nvim](https://github.com/tjdevries/ocaml.nvim) ![](https://img.shields.io/github/stars/tjdevries/ocaml.nvim) ![](https://img.shields.io/github/last-commit/tjdevries/ocaml.nvim) ![](https://img.shields.io/github/commit-activity/y/tjdevries/ocaml.nvim)
- [Halbaroth/ocp-indent.nvim](https://github.com/Halbaroth/ocp-indent.nvim) ![](https://img.shields.io/github/stars/Halbaroth/ocp-indent.nvim) ![](https://img.shields.io/github/last-commit/Halbaroth/ocp-indent.nvim) ![](https://img.shields.io/github/commit-activity/y/Halbaroth/ocp-indent.nvim)
- [theoboldalex/praise.nvim](https://github.com/theoboldalex/praise.nvim) ![](https://img.shields.io/github/stars/theoboldalex/praise.nvim) ![](https://img.shields.io/github/last-commit/theoboldalex/praise.nvim) ![](https://img.shields.io/github/commit-activity/y/theoboldalex/praise.nvim)
- [ocaml-mlx/ocaml_mlx.nvim](https://github.com/ocaml-mlx/ocaml_mlx.nvim) ![](https://img.shields.io/github/stars/ocaml-mlx/ocaml_mlx.nvim) ![](https://img.shields.io/github/last-commit/ocaml-mlx/ocaml_mlx.nvim) ![](https://img.shields.io/github/commit-activity/y/ocaml-mlx/ocaml_mlx.nvim)
- [Syudagye/utop.nvim](https://github.com/Syudagye/utop.nvim) ![](https://img.shields.io/github/stars/Syudagye/utop.nvim) ![](https://img.shields.io/github/last-commit/Syudagye/utop.nvim) ![](https://img.shields.io/github/commit-activity/y/Syudagye/utop.nvim)
- [syaiful6/ocaml.nvim](https://github.com/syaiful6/ocaml.nvim) ![](https://img.shields.io/github/stars/syaiful6/ocaml.nvim) ![](https://img.shields.io/github/last-commit/syaiful6/ocaml.nvim) ![](https://img.shields.io/github/commit-activity/y/syaiful6/ocaml.nvim)

##### LCaml

- [barnii77/lcaml.nvim](https://github.com/barnii77/lcaml.nvim) ![](https://img.shields.io/github/stars/barnii77/lcaml.nvim) ![](https://img.shields.io/github/last-commit/barnii77/lcaml.nvim) ![](https://img.shields.io/github/commit-activity/y/barnii77/lcaml.nvim)

#### Odin

#### Nim

- [aMOPel/nvim-treesitter-nim](https://github.com/aMOPel/nvim-treesitter-nim) ![](https://img.shields.io/github/stars/aMOPel/nvim-treesitter-nim) ![](https://img.shields.io/github/last-commit/aMOPel/nvim-treesitter-nim) ![](https://img.shields.io/github/commit-activity/y/aMOPel/nvim-treesitter-nim)

#### NetLinx

- [Norgate-AV/netlinx.nvim](https://github.com/Norgate-AV/netlinx.nvim) ![](https://img.shields.io/github/stars/Norgate-AV/netlinx.nvim) ![](https://img.shields.io/github/last-commit/Norgate-AV/netlinx.nvim) ![](https://img.shields.io/github/commit-activity/y/Norgate-AV/netlinx.nvim)

#### Julia

- [Klafyvel/nvim-smuggler](https://github.com/Klafyvel/nvim-smuggler) ![](https://img.shields.io/github/stars/Klafyvel/nvim-smuggler) ![](https://img.shields.io/github/last-commit/Klafyvel/nvim-smuggler) ![](https://img.shields.io/github/commit-activity/y/Klafyvel/nvim-smuggler)
- [ArbitRandomUser/projectsearchjl.nvim](https://github.com/ArbitRandomUser/projectsearchjl.nvim) ![](https://img.shields.io/github/stars/ArbitRandomUser/projectsearchjl.nvim) ![](https://img.shields.io/github/last-commit/ArbitRandomUser/projectsearchjl.nvim) ![](https://img.shields.io/github/commit-activity/y/ArbitRandomUser/projectsearchjl.nvim)
- [MarcWeber/nvim-julia-addon](https://github.com/MarcWeber/nvim-julia-addon) ![](https://img.shields.io/github/stars/MarcWeber/nvim-julia-addon) ![](https://img.shields.io/github/last-commit/MarcWeber/nvim-julia-addon) ![](https://img.shields.io/github/commit-activity/y/MarcWeber/nvim-julia-addon)
- [arnold-c/REPLConnect.jl](https://github.com/arnold-c/REPLConnect.jl) ![](https://img.shields.io/github/stars/arnold-c/REPLConnect.jl) ![](https://img.shields.io/github/last-commit/arnold-c/REPLConnect.jl) ![](https://img.shields.io/github/commit-activity/y/arnold-c/REPLConnect.jl)
- [arnold-c/jet.julia](https://github.com/arnold-c/jet.julia) ![](https://img.shields.io/github/stars/arnold-c/jet.julia) ![](https://img.shields.io/github/last-commit/arnold-c/jet.julia) ![](https://img.shields.io/github/commit-activity/y/arnold-c/jet.julia)

#### R

- [jumanbar/tocnavigator.nvim](https://github.com/jumanbar/tocnavigator.nvim) ![](https://img.shields.io/github/stars/jumanbar/tocnavigator.nvim) ![](https://img.shields.io/github/last-commit/jumanbar/tocnavigator.nvim) ![](https://img.shields.io/github/commit-activity/y/jumanbar/tocnavigator.nvim)
- [dreanod/rtests.nvim](https://github.com/dreanod/rtests.nvim) ![](https://img.shields.io/github/stars/dreanod/rtests.nvim) ![](https://img.shields.io/github/last-commit/dreanod/rtests.nvim) ![](https://img.shields.io/github/commit-activity/y/dreanod/rtests.nvim)
- [conig/nvim-target-target](https://github.com/conig/nvim-target-target) ![](https://img.shields.io/github/stars/conig/nvim-target-target) ![](https://img.shields.io/github/last-commit/conig/nvim-target-target) ![](https://img.shields.io/github/commit-activity/y/conig/nvim-target-target)
- [wurli/jet.ark](https://github.com/wurli/jet.ark) ![](https://img.shields.io/github/stars/wurli/jet.ark) ![](https://img.shields.io/github/last-commit/wurli/jet.ark) ![](https://img.shields.io/github/commit-activity/y/wurli/jet.ark)
- [FernandoFailla/r-background-jobs.nvim](https://github.com/FernandoFailla/r-background-jobs.nvim) ![](https://img.shields.io/github/stars/FernandoFailla/r-background-jobs.nvim) ![](https://img.shields.io/github/last-commit/FernandoFailla/r-background-jobs.nvim) ![](https://img.shields.io/github/commit-activity/y/FernandoFailla/r-background-jobs.nvim)
- [mschmidty/rtargets.nvim](https://github.com/mschmidty/rtargets.nvim) ![](https://img.shields.io/github/stars/mschmidty/rtargets.nvim) ![](https://img.shields.io/github/last-commit/mschmidty/rtargets.nvim) ![](https://img.shields.io/github/commit-activity/y/mschmidty/rtargets.nvim)
- [arnold-c/REPLConnect.R](https://github.com/arnold-c/REPLConnect.R) ![](https://img.shields.io/github/stars/arnold-c/REPLConnect.R) ![](https://img.shields.io/github/last-commit/arnold-c/REPLConnect.R) ![](https://img.shields.io/github/commit-activity/y/arnold-c/REPLConnect.R)
- [topazape/arf.nvim](https://github.com/topazape/arf.nvim) ![](https://img.shields.io/github/stars/topazape/arf.nvim) ![](https://img.shields.io/github/last-commit/topazape/arf.nvim) ![](https://img.shields.io/github/commit-activity/y/topazape/arf.nvim)

#### Shellscript(bash)

- [Susensio/magic-bang.nvim](https://github.com/Susensio/magic-bang.nvim) ![](https://img.shields.io/github/stars/Susensio/magic-bang.nvim) ![](https://img.shields.io/github/last-commit/Susensio/magic-bang.nvim) ![](https://img.shields.io/github/commit-activity/y/Susensio/magic-bang.nvim)
- [elentok/scriptify.nvim](https://github.com/elentok/scriptify.nvim) ![](https://img.shields.io/github/stars/elentok/scriptify.nvim) ![](https://img.shields.io/github/last-commit/elentok/scriptify.nvim) ![](https://img.shields.io/github/commit-activity/y/elentok/scriptify.nvim)
- [incus-skills/nvim-heredoc](https://github.com/incus-skills/nvim-heredoc) ![](https://img.shields.io/github/stars/incus-skills/nvim-heredoc) ![](https://img.shields.io/github/last-commit/incus-skills/nvim-heredoc) ![](https://img.shields.io/github/commit-activity/y/incus-skills/nvim-heredoc)

##### ShellCheck

- [pablos123/shellcheck.nvim](https://github.com/pablos123/shellcheck.nvim) ![](https://img.shields.io/github/stars/pablos123/shellcheck.nvim) ![](https://img.shields.io/github/last-commit/pablos123/shellcheck.nvim) ![](https://img.shields.io/github/commit-activity/y/pablos123/shellcheck.nvim)

##### format

- [cenkalti/format-command-line.nvim](https://github.com/cenkalti/format-command-line.nvim) ![](https://img.shields.io/github/stars/cenkalti/format-command-line.nvim) ![](https://img.shields.io/github/last-commit/cenkalti/format-command-line.nvim) ![](https://img.shields.io/github/commit-activity/y/cenkalti/format-command-line.nvim)

##### REPL

- [Lingnik/shrepl.nvim](https://github.com/Lingnik/shrepl.nvim) ![](https://img.shields.io/github/stars/Lingnik/shrepl.nvim) ![](https://img.shields.io/github/last-commit/Lingnik/shrepl.nvim) ![](https://img.shields.io/github/commit-activity/y/Lingnik/shrepl.nvim)
- [se-neax/shrepl.nvim](https://github.com/se-neax/shrepl.nvim) ![](https://img.shields.io/github/stars/se-neax/shrepl.nvim) ![](https://img.shields.io/github/last-commit/se-neax/shrepl.nvim) ![](https://img.shields.io/github/commit-activity/y/se-neax/shrepl.nvim)

#### fish

#### Nushell

- [LhKipp/nvim-nu](https://github.com/LhKipp/nvim-nu) ![](https://img.shields.io/github/stars/LhKipp/nvim-nu) ![](https://img.shields.io/github/last-commit/LhKipp/nvim-nu) ![](https://img.shields.io/github/commit-activity/y/LhKipp/nvim-nu)

#### PowerShell

- [TheLeoP/powershell.nvim](https://github.com/TheLeoP/powershell.nvim) ![](https://img.shields.io/github/stars/TheLeoP/powershell.nvim) ![](https://img.shields.io/github/last-commit/TheLeoP/powershell.nvim) ![](https://img.shields.io/github/commit-activity/y/TheLeoP/powershell.nvim)

#### Koshka Shell

- [fennec-support/kosh.nvim](https://github.com/fennec-support/kosh.nvim) ![](https://img.shields.io/github/stars/fennec-support/kosh.nvim) ![](https://img.shields.io/github/last-commit/fennec-support/kosh.nvim) ![](https://img.shields.io/github/commit-activity/y/fennec-support/kosh.nvim)

#### F

- [noralambda/fsproj-edit.nvim](https://github.com/noralambda/fsproj-edit.nvim) ![](https://img.shields.io/github/stars/noralambda/fsproj-edit.nvim) ![](https://img.shields.io/github/last-commit/noralambda/fsproj-edit.nvim) ![](https://img.shields.io/github/commit-activity/y/noralambda/fsproj-edit.nvim)
- [WillEhrendreich/sagefs.nvim](https://github.com/WillEhrendreich/sagefs.nvim) ![](https://img.shields.io/github/stars/WillEhrendreich/sagefs.nvim) ![](https://img.shields.io/github/last-commit/WillEhrendreich/sagefs.nvim) ![](https://img.shields.io/github/commit-activity/y/WillEhrendreich/sagefs.nvim)

#### D

- [vito/dang.nvim](https://github.com/vito/dang.nvim) ![](https://img.shields.io/github/stars/vito/dang.nvim) ![](https://img.shields.io/github/last-commit/vito/dang.nvim) ![](https://img.shields.io/github/commit-activity/y/vito/dang.nvim)

#### Dingo

- [MadAppGang/dingo.nvim](https://github.com/MadAppGang/dingo.nvim) ![](https://img.shields.io/github/stars/MadAppGang/dingo.nvim) ![](https://img.shields.io/github/last-commit/MadAppGang/dingo.nvim) ![](https://img.shields.io/github/commit-activity/y/MadAppGang/dingo.nvim)

#### fortran

- [gustav-jansen/nvim-fortran-snippets](https://github.com/gustav-jansen/nvim-fortran-snippets) ![](https://img.shields.io/github/stars/gustav-jansen/nvim-fortran-snippets) ![](https://img.shields.io/github/last-commit/gustav-jansen/nvim-fortran-snippets) ![](https://img.shields.io/github/commit-activity/y/gustav-jansen/nvim-fortran-snippets)
- [wassup05/fortran.nvim](https://github.com/wassup05/fortran.nvim) ![](https://img.shields.io/github/stars/wassup05/fortran.nvim) ![](https://img.shields.io/github/last-commit/wassup05/fortran.nvim) ![](https://img.shields.io/github/commit-activity/y/wassup05/fortran.nvim)

#### Ghidra

- [jdearmas/ghidra.nvim](https://github.com/jdearmas/ghidra.nvim) ![](https://img.shields.io/github/stars/jdearmas/ghidra.nvim) ![](https://img.shields.io/github/last-commit/jdearmas/ghidra.nvim) ![](https://img.shields.io/github/commit-activity/y/jdearmas/ghidra.nvim)

#### Stan

- [amas0/stan.nvim](https://github.com/amas0/stan.nvim) ![](https://img.shields.io/github/stars/amas0/stan.nvim) ![](https://img.shields.io/github/last-commit/amas0/stan.nvim) ![](https://img.shields.io/github/commit-activity/y/amas0/stan.nvim)

#### GICEL

- [cwd-k2/nvim-gicel](https://github.com/cwd-k2/nvim-gicel) ![](https://img.shields.io/github/stars/cwd-k2/nvim-gicel) ![](https://img.shields.io/github/last-commit/cwd-k2/nvim-gicel) ![](https://img.shields.io/github/commit-activity/y/cwd-k2/nvim-gicel)

#### Simple

- [ormastes/simple.nvim](https://github.com/ormastes/simple.nvim) ![](https://img.shields.io/github/stars/ormastes/simple.nvim) ![](https://img.shields.io/github/last-commit/ormastes/simple.nvim) ![](https://img.shields.io/github/commit-activity/y/ormastes/simple.nvim)

#### Viper

- [tiyn/viper.nvim](https://github.com/tiyn/viper.nvim) ![](https://img.shields.io/github/stars/tiyn/viper.nvim) ![](https://img.shields.io/github/last-commit/tiyn/viper.nvim) ![](https://img.shields.io/github/commit-activity/y/tiyn/viper.nvim)
- [HSMF/viper.nvim](https://github.com/HSMF/viper.nvim) ![](https://img.shields.io/github/stars/HSMF/viper.nvim) ![](https://img.shields.io/github/last-commit/HSMF/viper.nvim) ![](https://img.shields.io/github/commit-activity/y/HSMF/viper.nvim)
- [tifrueh/nvim-viper-ide](https://github.com/tifrueh/nvim-viper-ide) ![](https://img.shields.io/github/stars/tifrueh/nvim-viper-ide) ![](https://img.shields.io/github/last-commit/tifrueh/nvim-viper-ide) ![](https://img.shields.io/github/commit-activity/y/tifrueh/nvim-viper-ide)

#### Plank

- [plankevm/plank.nvim](https://github.com/plankevm/plank.nvim) ![](https://img.shields.io/github/stars/plankevm/plank.nvim) ![](https://img.shields.io/github/last-commit/plankevm/plank.nvim) ![](https://img.shields.io/github/commit-activity/y/plankevm/plank.nvim)

#### Elm

- [teppix/elm-toolbox.nvim](https://github.com/teppix/elm-toolbox.nvim) ![](https://img.shields.io/github/stars/teppix/elm-toolbox.nvim) ![](https://img.shields.io/github/last-commit/teppix/elm-toolbox.nvim) ![](https://img.shields.io/github/commit-activity/y/teppix/elm-toolbox.nvim)

#### Paradox Script

- [gatlinnewhouse/pdxscript.nvim](https://github.com/gatlinnewhouse/pdxscript.nvim) ![](https://img.shields.io/github/stars/gatlinnewhouse/pdxscript.nvim) ![](https://img.shields.io/github/last-commit/gatlinnewhouse/pdxscript.nvim) ![](https://img.shields.io/github/commit-activity/y/gatlinnewhouse/pdxscript.nvim)

#### Valen

- [NaruseNia/valen.nvim](https://github.com/NaruseNia/valen.nvim) ![](https://img.shields.io/github/stars/NaruseNia/valen.nvim) ![](https://img.shields.io/github/last-commit/NaruseNia/valen.nvim) ![](https://img.shields.io/github/commit-activity/y/NaruseNia/valen.nvim)

#### Jac

- [chess10kp/jac.nvim](https://github.com/chess10kp/jac.nvim) ![](https://img.shields.io/github/stars/chess10kp/jac.nvim) ![](https://img.shields.io/github/last-commit/chess10kp/jac.nvim) ![](https://img.shields.io/github/commit-activity/y/chess10kp/jac.nvim)

#### M1

- [C-Nucifora/nvim-m1](https://github.com/C-Nucifora/nvim-m1) ![](https://img.shields.io/github/stars/C-Nucifora/nvim-m1) ![](https://img.shields.io/github/last-commit/C-Nucifora/nvim-m1) ![](https://img.shields.io/github/commit-activity/y/C-Nucifora/nvim-m1)
- [C-Nucifora/telescope-m1.nvim](https://github.com/C-Nucifora/telescope-m1.nvim) ![](https://img.shields.io/github/stars/C-Nucifora/telescope-m1.nvim) ![](https://img.shields.io/github/last-commit/C-Nucifora/telescope-m1.nvim) ![](https://img.shields.io/github/commit-activity/y/C-Nucifora/telescope-m1.nvim)

#### Uiua

- [TomMurray/uiua.nvim](https://github.com/TomMurray/uiua.nvim) ![](https://img.shields.io/github/stars/TomMurray/uiua.nvim) ![](https://img.shields.io/github/last-commit/TomMurray/uiua.nvim) ![](https://img.shields.io/github/commit-activity/y/TomMurray/uiua.nvim)

#### Conops

#### PyPlyne

- [pyplyne-org/pyplyne.nvim](https://github.com/pyplyne-org/pyplyne.nvim) ![](https://img.shields.io/github/stars/pyplyne-org/pyplyne.nvim) ![](https://img.shields.io/github/last-commit/pyplyne-org/pyplyne.nvim) ![](https://img.shields.io/github/commit-activity/y/pyplyne-org/pyplyne.nvim)

#### DSRV

- [INTO-CPS-Association/dsrv.nvim](https://github.com/INTO-CPS-Association/dsrv.nvim) ![](https://img.shields.io/github/stars/INTO-CPS-Association/dsrv.nvim) ![](https://img.shields.io/github/last-commit/INTO-CPS-Association/dsrv.nvim) ![](https://img.shields.io/github/commit-activity/y/INTO-CPS-Association/dsrv.nvim)

#### Diesel

- [graphicmismatch-tools/diesel.nvim](https://github.com/graphicmismatch-tools/diesel.nvim) ![](https://img.shields.io/github/stars/graphicmismatch-tools/diesel.nvim) ![](https://img.shields.io/github/last-commit/graphicmismatch-tools/diesel.nvim) ![](https://img.shields.io/github/commit-activity/y/graphicmismatch-tools/diesel.nvim)

#### Kriol

- [kriol-lang/kriol.nvim](https://github.com/kriol-lang/kriol.nvim) ![](https://img.shields.io/github/stars/kriol-lang/kriol.nvim) ![](https://img.shields.io/github/last-commit/kriol-lang/kriol.nvim) ![](https://img.shields.io/github/commit-activity/y/kriol-lang/kriol.nvim)

#### Rux

#### Ballerina

- [redpierrot/ballerina.nvim](https://github.com/redpierrot/ballerina.nvim) ![](https://img.shields.io/github/stars/redpierrot/ballerina.nvim) ![](https://img.shields.io/github/last-commit/redpierrot/ballerina.nvim) ![](https://img.shields.io/github/commit-activity/y/redpierrot/ballerina.nvim)

#### WSL

- [stjude-rust-labs/sprocket.nvim](https://github.com/stjude-rust-labs/sprocket.nvim) ![](https://img.shields.io/github/stars/stjude-rust-labs/sprocket.nvim) ![](https://img.shields.io/github/last-commit/stjude-rust-labs/sprocket.nvim) ![](https://img.shields.io/github/commit-activity/y/stjude-rust-labs/sprocket.nvim)
- [lmgraf/wsl-clipboard.nvim](https://github.com/lmgraf/wsl-clipboard.nvim) ![](https://img.shields.io/github/stars/lmgraf/wsl-clipboard.nvim) ![](https://img.shields.io/github/last-commit/lmgraf/wsl-clipboard.nvim) ![](https://img.shields.io/github/commit-activity/y/lmgraf/wsl-clipboard.nvim)

#### CQL

- [Akzestia/nvim-cql-v2](https://github.com/Akzestia/nvim-cql-v2) ![](https://img.shields.io/github/stars/Akzestia/nvim-cql-v2) ![](https://img.shields.io/github/last-commit/Akzestia/nvim-cql-v2) ![](https://img.shields.io/github/commit-activity/y/Akzestia/nvim-cql-v2)

##### Quadrate

- [quadrate-language/quadrate.nvim](https://github.com/quadrate-language/quadrate.nvim) ![](https://img.shields.io/github/stars/quadrate-language/quadrate.nvim) ![](https://img.shields.io/github/last-commit/quadrate-language/quadrate.nvim) ![](https://img.shields.io/github/commit-activity/y/quadrate-language/quadrate.nvim)

##### Confgen

- [LordMZTE/confgen.nvim](https://github.com/LordMZTE/confgen.nvim) ![](https://img.shields.io/github/stars/LordMZTE/confgen.nvim) ![](https://img.shields.io/github/last-commit/LordMZTE/confgen.nvim) ![](https://img.shields.io/github/commit-activity/y/LordMZTE/confgen.nvim)

##### DAML

- [Sengoku11/daml.nvim](https://github.com/Sengoku11/daml.nvim) ![](https://img.shields.io/github/stars/Sengoku11/daml.nvim) ![](https://img.shields.io/github/last-commit/Sengoku11/daml.nvim) ![](https://img.shields.io/github/commit-activity/y/Sengoku11/daml.nvim)
- [hallazzang/daml.nvim](https://github.com/hallazzang/daml.nvim) ![](https://img.shields.io/github/stars/hallazzang/daml.nvim) ![](https://img.shields.io/github/last-commit/hallazzang/daml.nvim) ![](https://img.shields.io/github/commit-activity/y/hallazzang/daml.nvim)

#### DLiteScript

- [Dobefu/nvim-dlitescript](https://github.com/Dobefu/nvim-dlitescript) ![](https://img.shields.io/github/stars/Dobefu/nvim-dlitescript) ![](https://img.shields.io/github/last-commit/Dobefu/nvim-dlitescript) ![](https://img.shields.io/github/commit-activity/y/Dobefu/nvim-dlitescript)

#### Essence

- [jswent/essence.nvim](https://github.com/jswent/essence.nvim) ![](https://img.shields.io/github/stars/jswent/essence.nvim) ![](https://img.shields.io/github/last-commit/jswent/essence.nvim) ![](https://img.shields.io/github/commit-activity/y/jswent/essence.nvim)

#### Eta

- [timseriakov/nvim-eta](https://github.com/timseriakov/nvim-eta) ![](https://img.shields.io/github/stars/timseriakov/nvim-eta) ![](https://img.shields.io/github/last-commit/timseriakov/nvim-eta) ![](https://img.shields.io/github/commit-activity/y/timseriakov/nvim-eta)

#### Juice

- [juicelang/juice.nvim](https://github.com/juicelang/juice.nvim) ![](https://img.shields.io/github/stars/juicelang/juice.nvim) ![](https://img.shields.io/github/last-commit/juicelang/juice.nvim) ![](https://img.shields.io/github/commit-activity/y/juicelang/juice.nvim)

#### Wasm

- [jakobgetz/wat-the-wasm.nvim](https://github.com/jakobgetz/wat-the-wasm.nvim) ![](https://img.shields.io/github/stars/jakobgetz/wat-the-wasm.nvim) ![](https://img.shields.io/github/last-commit/jakobgetz/wat-the-wasm.nvim) ![](https://img.shields.io/github/commit-activity/y/jakobgetz/wat-the-wasm.nvim)

#### WebC

- [bennypowers/webc.nvim](https://github.com/bennypowers/webc.nvim) ![](https://img.shields.io/github/stars/bennypowers/webc.nvim) ![](https://img.shields.io/github/last-commit/bennypowers/webc.nvim) ![](https://img.shields.io/github/commit-activity/y/bennypowers/webc.nvim)

#### Cairo

- [racso2609/cairo-support-nvim](https://github.com/racso2609/cairo-support-nvim) ![](https://img.shields.io/github/stars/racso2609/cairo-support-nvim) ![](https://img.shields.io/github/last-commit/racso2609/cairo-support-nvim) ![](https://img.shields.io/github/commit-activity/y/racso2609/cairo-support-nvim)
- [Abstrucked/cairo.nvim](https://github.com/Abstrucked/cairo.nvim) ![](https://img.shields.io/github/stars/Abstrucked/cairo.nvim) ![](https://img.shields.io/github/last-commit/Abstrucked/cairo.nvim) ![](https://img.shields.io/github/commit-activity/y/Abstrucked/cairo.nvim)

#### Cedar

- [edmondop/cedar.nvim](https://github.com/edmondop/cedar.nvim) ![](https://img.shields.io/github/stars/edmondop/cedar.nvim) ![](https://img.shields.io/github/last-commit/edmondop/cedar.nvim) ![](https://img.shields.io/github/commit-activity/y/edmondop/cedar.nvim)
- [micahhausler/cedar.nvim](https://github.com/micahhausler/cedar.nvim) ![](https://img.shields.io/github/stars/micahhausler/cedar.nvim) ![](https://img.shields.io/github/last-commit/micahhausler/cedar.nvim) ![](https://img.shields.io/github/commit-activity/y/micahhausler/cedar.nvim)

#### Processing

- [ovalnine/processing.nvim](https://github.com/ovalnine/processing.nvim) ![](https://img.shields.io/github/stars/ovalnine/processing.nvim) ![](https://img.shields.io/github/last-commit/ovalnine/processing.nvim) ![](https://img.shields.io/github/commit-activity/y/ovalnine/processing.nvim)
- [sophieforrest/processing.nvim](https://github.com/sophieforrest/processing.nvim) ![](https://img.shields.io/github/stars/sophieforrest/processing.nvim) ![](https://img.shields.io/github/last-commit/sophieforrest/processing.nvim) ![](https://img.shields.io/github/commit-activity/y/sophieforrest/processing.nvim)

#### Spade

#### Radiant

- [mahgoh/radiant.nvim](https://github.com/mahgoh/radiant.nvim) ![](https://img.shields.io/github/stars/mahgoh/radiant.nvim) ![](https://img.shields.io/github/last-commit/mahgoh/radiant.nvim) ![](https://img.shields.io/github/commit-activity/y/mahgoh/radiant.nvim)

#### BAML

- [klepp0/nvim-baml-syntax](https://github.com/klepp0/nvim-baml-syntax) ![](https://img.shields.io/github/stars/klepp0/nvim-baml-syntax) ![](https://img.shields.io/github/last-commit/klepp0/nvim-baml-syntax) ![](https://img.shields.io/github/commit-activity/y/klepp0/nvim-baml-syntax)

#### Racket

- [gordoncyu/racket-cover.nvim](https://github.com/gordoncyu/racket-cover.nvim) ![](https://img.shields.io/github/stars/gordoncyu/racket-cover.nvim) ![](https://img.shields.io/github/last-commit/gordoncyu/racket-cover.nvim) ![](https://img.shields.io/github/commit-activity/y/gordoncyu/racket-cover.nvim)
- [aidil-sekandar/racket-lang.nvim](https://github.com/aidil-sekandar/racket-lang.nvim) ![](https://img.shields.io/github/stars/aidil-sekandar/racket-lang.nvim) ![](https://img.shields.io/github/last-commit/aidil-sekandar/racket-lang.nvim) ![](https://img.shields.io/github/commit-activity/y/aidil-sekandar/racket-lang.nvim)
- [aidil-sekandar/racket-repl.nvim](https://github.com/aidil-sekandar/racket-repl.nvim) ![](https://img.shields.io/github/stars/aidil-sekandar/racket-repl.nvim) ![](https://img.shields.io/github/last-commit/aidil-sekandar/racket-repl.nvim) ![](https://img.shields.io/github/commit-activity/y/aidil-sekandar/racket-repl.nvim)

##### Test

- [maxandron/neotest-cairo](https://github.com/maxandron/neotest-cairo) ![](https://img.shields.io/github/stars/maxandron/neotest-cairo) ![](https://img.shields.io/github/last-commit/maxandron/neotest-cairo) ![](https://img.shields.io/github/commit-activity/y/maxandron/neotest-cairo)

#### Robot Framework

- [totu/robot-test-index.nvim](https://github.com/totu/robot-test-index.nvim) ![](https://img.shields.io/github/stars/totu/robot-test-index.nvim) ![](https://img.shields.io/github/last-commit/totu/robot-test-index.nvim) ![](https://img.shields.io/github/commit-activity/y/totu/robot-test-index.nvim)
- [Samma3ll/nvim-robotcode](https://github.com/Samma3ll/nvim-robotcode) ![](https://img.shields.io/github/stars/Samma3ll/nvim-robotcode) ![](https://img.shields.io/github/last-commit/Samma3ll/nvim-robotcode) ![](https://img.shields.io/github/commit-activity/y/Samma3ll/nvim-robotcode)

#### Promela

- [sebostien/spin.nvim](https://github.com/sebostien/spin.nvim) ![](https://img.shields.io/github/stars/sebostien/spin.nvim) ![](https://img.shields.io/github/last-commit/sebostien/spin.nvim) ![](https://img.shields.io/github/commit-activity/y/sebostien/spin.nvim)

#### Move

- [fishman/movelang.nvim](https://github.com/fishman/movelang.nvim) ![](https://img.shields.io/github/stars/fishman/movelang.nvim) ![](https://img.shields.io/github/last-commit/fishman/movelang.nvim) ![](https://img.shields.io/github/commit-activity/y/fishman/movelang.nvim)

#### MQL

- [riodelphino/mql-compile.nvim](https://github.com/riodelphino/mql-compile.nvim) ![](https://img.shields.io/github/stars/riodelphino/mql-compile.nvim) ![](https://img.shields.io/github/last-commit/riodelphino/mql-compile.nvim) ![](https://img.shields.io/github/commit-activity/y/riodelphino/mql-compile.nvim)
- [riodelphino/mql-filetype.nvim](https://github.com/riodelphino/mql-filetype.nvim) ![](https://img.shields.io/github/stars/riodelphino/mql-filetype.nvim) ![](https://img.shields.io/github/last-commit/riodelphino/mql-filetype.nvim) ![](https://img.shields.io/github/commit-activity/y/riodelphino/mql-filetype.nvim)
- [seokgukim/mlua-debugger.nvim](https://github.com/seokgukim/mlua-debugger.nvim) ![](https://img.shields.io/github/stars/seokgukim/mlua-debugger.nvim) ![](https://img.shields.io/github/last-commit/seokgukim/mlua-debugger.nvim) ![](https://img.shields.io/github/commit-activity/y/seokgukim/mlua-debugger.nvim)
- [foolofafitz/mql.nvim](https://github.com/foolofafitz/mql.nvim) ![](https://img.shields.io/github/stars/foolofafitz/mql.nvim) ![](https://img.shields.io/github/last-commit/foolofafitz/mql.nvim) ![](https://img.shields.io/github/commit-activity/y/foolofafitz/mql.nvim)

#### XVR

- [xvrlang/xvr.nvim](https://github.com/xvrlang/xvr.nvim) ![](https://img.shields.io/github/stars/xvrlang/xvr.nvim) ![](https://img.shields.io/github/last-commit/xvrlang/xvr.nvim) ![](https://img.shields.io/github/commit-activity/y/xvrlang/xvr.nvim)

#### Gno

#### Gox

- [doors-dev/nvim-gox](https://github.com/doors-dev/nvim-gox) ![](https://img.shields.io/github/stars/doors-dev/nvim-gox) ![](https://img.shields.io/github/last-commit/doors-dev/nvim-gox) ![](https://img.shields.io/github/commit-activity/y/doors-dev/nvim-gox)

#### Agda

- [ashinkarov/nvim-agda](https://github.com/ashinkarov/nvim-agda) ![](https://img.shields.io/github/stars/ashinkarov/nvim-agda) ![](https://img.shields.io/github/last-commit/ashinkarov/nvim-agda) ![](https://img.shields.io/github/commit-activity/y/ashinkarov/nvim-agda)

#### Monkey

- [mhanberg/monkey.nvim](https://github.com/mhanberg/monkey.nvim) ![](https://img.shields.io/github/stars/mhanberg/monkey.nvim) ![](https://img.shields.io/github/last-commit/mhanberg/monkey.nvim) ![](https://img.shields.io/github/commit-activity/y/mhanberg/monkey.nvim)
- [bombsimon/garmin-monkeyc.nvim](https://github.com/bombsimon/garmin-monkeyc.nvim) ![](https://img.shields.io/github/stars/bombsimon/garmin-monkeyc.nvim) ![](https://img.shields.io/github/last-commit/bombsimon/garmin-monkeyc.nvim) ![](https://img.shields.io/github/commit-activity/y/bombsimon/garmin-monkeyc.nvim)
- [bombsimon/monkeyc-optimizer.nvim](https://github.com/bombsimon/monkeyc-optimizer.nvim) ![](https://img.shields.io/github/stars/bombsimon/monkeyc-optimizer.nvim) ![](https://img.shields.io/github/last-commit/bombsimon/monkeyc-optimizer.nvim) ![](https://img.shields.io/github/commit-activity/y/bombsimon/monkeyc-optimizer.nvim)

#### GNU APL

- [salkin-mada/apl.nvim](https://github.com/salkin-mada/apl.nvim) ![](https://img.shields.io/github/stars/salkin-mada/apl.nvim) ![](https://img.shields.io/github/last-commit/salkin-mada/apl.nvim) ![](https://img.shields.io/github/commit-activity/y/salkin-mada/apl.nvim)

#### GritQL

- [noahbald/grit-telescope.nvim](https://github.com/noahbald/grit-telescope.nvim) ![](https://img.shields.io/github/stars/noahbald/grit-telescope.nvim) ![](https://img.shields.io/github/last-commit/noahbald/grit-telescope.nvim) ![](https://img.shields.io/github/commit-activity/y/noahbald/grit-telescope.nvim)

#### ntangle

- [jbyuki/ntangle.nvim](https://github.com/jbyuki/ntangle.nvim) ![](https://img.shields.io/github/stars/jbyuki/ntangle.nvim) ![](https://img.shields.io/github/last-commit/jbyuki/ntangle.nvim) ![](https://img.shields.io/github/commit-activity/y/jbyuki/ntangle.nvim)
  - [jbyuki/ntangle-inc.nvim](https://github.com/jbyuki/ntangle-inc.nvim) ![](https://img.shields.io/github/stars/jbyuki/ntangle-inc.nvim) ![](https://img.shields.io/github/last-commit/jbyuki/ntangle-inc.nvim) ![](https://img.shields.io/github/commit-activity/y/jbyuki/ntangle-inc.nvim)
- [jbyuki/ntangle-ts.nvim](https://github.com/jbyuki/ntangle-ts.nvim) ![](https://img.shields.io/github/stars/jbyuki/ntangle-ts.nvim) ![](https://img.shields.io/github/last-commit/jbyuki/ntangle-ts.nvim) ![](https://img.shields.io/github/commit-activity/y/jbyuki/ntangle-ts.nvim)

#### Ada

- [stevenbias/ada_ls.nvim](https://github.com/stevenbias/ada_ls.nvim) ![](https://img.shields.io/github/stars/stevenbias/ada_ls.nvim) ![](https://img.shields.io/github/last-commit/stevenbias/ada_ls.nvim) ![](https://img.shields.io/github/commit-activity/y/stevenbias/ada_ls.nvim)

##### Alire

- [TamaMcGlinn/nvim-alire-tools](https://github.com/TamaMcGlinn/nvim-alire-tools) ![](https://img.shields.io/github/stars/TamaMcGlinn/nvim-alire-tools) ![](https://img.shields.io/github/last-commit/TamaMcGlinn/nvim-alire-tools) ![](https://img.shields.io/github/commit-activity/y/TamaMcGlinn/nvim-alire-tools)

##### Snippet

- [jorlly-collado-castro/ada-snippets.nvim](https://github.com/jorlly-collado-castro/ada-snippets.nvim) ![](https://img.shields.io/github/stars/jorlly-collado-castro/ada-snippets.nvim) ![](https://img.shields.io/github/last-commit/jorlly-collado-castro/ada-snippets.nvim) ![](https://img.shields.io/github/commit-activity/y/jorlly-collado-castro/ada-snippets.nvim)

#### Moonscript

- [svermeulen/nvim-moonmaker](https://github.com/svermeulen/nvim-moonmaker) ![](https://img.shields.io/github/stars/svermeulen/nvim-moonmaker) ![](https://img.shields.io/github/last-commit/svermeulen/nvim-moonmaker) ![](https://img.shields.io/github/commit-activity/y/svermeulen/nvim-moonmaker)

#### mLua

- [seokgukim/mlua.nvim](https://github.com/seokgukim/mlua.nvim) ![](https://img.shields.io/github/stars/seokgukim/mlua.nvim) ![](https://img.shields.io/github/last-commit/seokgukim/mlua.nvim) ![](https://img.shields.io/github/commit-activity/y/seokgukim/mlua.nvim)

#### Haxe

- [noriapi/select-hxml.nvim](https://github.com/noriapi/select-hxml.nvim) ![](https://img.shields.io/github/stars/noriapi/select-hxml.nvim) ![](https://img.shields.io/github/last-commit/noriapi/select-hxml.nvim) ![](https://img.shields.io/github/commit-activity/y/noriapi/select-hxml.nvim)

#### Coralogix dataprime

- [smrtrfszm/dataprime.nvim](https://github.com/smrtrfszm/dataprime.nvim) ![](https://img.shields.io/github/stars/smrtrfszm/dataprime.nvim) ![](https://img.shields.io/github/last-commit/smrtrfszm/dataprime.nvim) ![](https://img.shields.io/github/commit-activity/y/smrtrfszm/dataprime.nvim)

#### Kind

#### K

- [RKBethke/k.nvim](https://github.com/RKBethke/k.nvim) ![](https://img.shields.io/github/stars/RKBethke/k.nvim) ![](https://img.shields.io/github/last-commit/RKBethke/k.nvim) ![](https://img.shields.io/github/commit-activity/y/RKBethke/k.nvim)

#### K1

- [kolemannix/k1.nvim](https://github.com/kolemannix/k1.nvim) ![](https://img.shields.io/github/stars/kolemannix/k1.nvim) ![](https://img.shields.io/github/last-commit/kolemannix/k1.nvim) ![](https://img.shields.io/github/commit-activity/y/kolemannix/k1.nvim)

#### Scheme

- [bsssssss/scheme2max.nvim](https://github.com/bsssssss/scheme2max.nvim) ![](https://img.shields.io/github/stars/bsssssss/scheme2max.nvim) ![](https://img.shields.io/github/last-commit/bsssssss/scheme2max.nvim) ![](https://img.shields.io/github/commit-activity/y/bsssssss/scheme2max.nvim)
- [Acomage/chez.nvim](https://github.com/Acomage/chez.nvim) ![](https://img.shields.io/github/stars/Acomage/chez.nvim) ![](https://img.shields.io/github/last-commit/Acomage/chez.nvim) ![](https://img.shields.io/github/commit-activity/y/Acomage/chez.nvim)

#### Coq

- [tomtomjhj/vsrocq.nvim](https://github.com/tomtomjhj/vsrocq.nvim) ![](https://img.shields.io/github/stars/tomtomjhj/vsrocq.nvim) ![](https://img.shields.io/github/last-commit/tomtomjhj/vsrocq.nvim) ![](https://img.shields.io/github/commit-activity/y/tomtomjhj/vsrocq.nvim)
- [Thaumy/coq-goals.nvim](https://github.com/Thaumy/coq-goals.nvim) ![](https://img.shields.io/github/stars/Thaumy/coq-goals.nvim) ![](https://img.shields.io/github/last-commit/Thaumy/coq-goals.nvim) ![](https://img.shields.io/github/commit-activity/y/Thaumy/coq-goals.nvim)
- [gonzaloUr/nvim-vsrocq](https://github.com/gonzaloUr/nvim-vsrocq) ![](https://img.shields.io/github/stars/gonzaloUr/nvim-vsrocq) ![](https://img.shields.io/github/last-commit/gonzaloUr/nvim-vsrocq) ![](https://img.shields.io/github/commit-activity/y/gonzaloUr/nvim-vsrocq)
- [Daniel-Brai/rocq-tools.nvim](https://github.com/Daniel-Brai/rocq-tools.nvim) ![](https://img.shields.io/github/stars/Daniel-Brai/rocq-tools.nvim) ![](https://img.shields.io/github/last-commit/Daniel-Brai/rocq-tools.nvim) ![](https://img.shields.io/github/commit-activity/y/Daniel-Brai/rocq-tools.nvim)

#### Mojo

- [qompassai/blaze.nvim](https://github.com/qompassai/blaze.nvim) ![](https://img.shields.io/github/stars/qompassai/blaze.nvim) ![](https://img.shields.io/github/last-commit/qompassai/blaze.nvim) ![](https://img.shields.io/github/commit-activity/y/qompassai/blaze.nvim)
- [Sarctiann/mojo.nvim](https://github.com/Sarctiann/mojo.nvim) ![](https://img.shields.io/github/stars/Sarctiann/mojo.nvim) ![](https://img.shields.io/github/last-commit/Sarctiann/mojo.nvim) ![](https://img.shields.io/github/commit-activity/y/Sarctiann/mojo.nvim)
- [ScreamingPigeon/mojo.nvim](https://github.com/ScreamingPigeon/mojo.nvim) ![](https://img.shields.io/github/stars/ScreamingPigeon/mojo.nvim) ![](https://img.shields.io/github/last-commit/ScreamingPigeon/mojo.nvim) ![](https://img.shields.io/github/commit-activity/y/ScreamingPigeon/mojo.nvim)

#### Fram

- [fram-lang/fram.nvim](https://github.com/fram-lang/fram.nvim) ![](https://img.shields.io/github/stars/fram-lang/fram.nvim) ![](https://img.shields.io/github/last-commit/fram-lang/fram.nvim) ![](https://img.shields.io/github/commit-activity/y/fram-lang/fram.nvim)

#### NWScript

#### Janet

- [alexalemi/judge.nvim](https://github.com/alexalemi/judge.nvim) ![](https://img.shields.io/github/stars/alexalemi/judge.nvim) ![](https://img.shields.io/github/last-commit/alexalemi/judge.nvim) ![](https://img.shields.io/github/commit-activity/y/alexalemi/judge.nvim)

#### IC10

- [Pesterenan/ic10.nvim](https://github.com/Pesterenan/ic10.nvim) ![](https://img.shields.io/github/stars/Pesterenan/ic10.nvim) ![](https://img.shields.io/github/last-commit/Pesterenan/ic10.nvim) ![](https://img.shields.io/github/commit-activity/y/Pesterenan/ic10.nvim)

#### Idris2

- [crumbtoo/idris2-snippets.nvim](https://github.com/crumbtoo/idris2-snippets.nvim) ![](https://img.shields.io/github/stars/crumbtoo/idris2-snippets.nvim) ![](https://img.shields.io/github/last-commit/crumbtoo/idris2-snippets.nvim) ![](https://img.shields.io/github/commit-activity/y/crumbtoo/idris2-snippets.nvim)

#### MatLab

- [BalderHolst/matlab.nvim](https://github.com/BalderHolst/matlab.nvim) ![](https://img.shields.io/github/stars/BalderHolst/matlab.nvim) ![](https://img.shields.io/github/last-commit/BalderHolst/matlab.nvim) ![](https://img.shields.io/github/commit-activity/y/BalderHolst/matlab.nvim)
- [idossha/matlab.nvim](https://github.com/idossha/matlab.nvim) ![](https://img.shields.io/github/stars/idossha/matlab.nvim) ![](https://img.shields.io/github/last-commit/idossha/matlab.nvim) ![](https://img.shields.io/github/commit-activity/y/idossha/matlab.nvim)
- [quanmeta/matlab.nvim](https://github.com/quanmeta/matlab.nvim) ![](https://img.shields.io/github/stars/quanmeta/matlab.nvim) ![](https://img.shields.io/github/last-commit/quanmeta/matlab.nvim) ![](https://img.shields.io/github/commit-activity/y/quanmeta/matlab.nvim)

#### GNU Octave

- [todorovski-m/octave-dbg.nvim](https://github.com/todorovski-m/octave-dbg.nvim) ![](https://img.shields.io/github/stars/todorovski-m/octave-dbg.nvim) ![](https://img.shields.io/github/last-commit/todorovski-m/octave-dbg.nvim) ![](https://img.shields.io/github/commit-activity/y/todorovski-m/octave-dbg.nvim)

#### Dice

- [YetAnotherMechanicusEnjoyer/dice-lsp.nvim](https://github.com/YetAnotherMechanicusEnjoyer/dice-lsp.nvim) ![](https://img.shields.io/github/stars/YetAnotherMechanicusEnjoyer/dice-lsp.nvim) ![](https://img.shields.io/github/last-commit/YetAnotherMechanicusEnjoyer/dice-lsp.nvim) ![](https://img.shields.io/github/commit-activity/y/YetAnotherMechanicusEnjoyer/dice-lsp.nvim)

#### Nox

- [noxylang/noxy.nvim](https://github.com/noxylang/noxy.nvim) ![](https://img.shields.io/github/stars/noxylang/noxy.nvim) ![](https://img.shields.io/github/last-commit/noxylang/noxy.nvim) ![](https://img.shields.io/github/commit-activity/y/noxylang/noxy.nvim)

#### Cell

#### Orca

- [neo451/nvim-orca](https://github.com/neo451/nvim-orca) ![](https://img.shields.io/github/stars/neo451/nvim-orca) ![](https://img.shields.io/github/last-commit/neo451/nvim-orca) ![](https://img.shields.io/github/commit-activity/y/neo451/nvim-orca)

#### Boxlang

#### CFML

#### Zed

- [hens0n/runzq.nvim](https://github.com/hens0n/runzq.nvim) ![](https://img.shields.io/github/stars/hens0n/runzq.nvim) ![](https://img.shields.io/github/last-commit/hens0n/runzq.nvim) ![](https://img.shields.io/github/commit-activity/y/hens0n/runzq.nvim)

#### Lean

- [Julian/lean.nvim](https://github.com/Julian/lean.nvim) ![](https://img.shields.io/github/stars/Julian/lean.nvim) ![](https://img.shields.io/github/last-commit/Julian/lean.nvim) ![](https://img.shields.io/github/commit-activity/y/Julian/lean.nvim)
- [PatrickMassot/lean-lsp-experiments.nvim](https://github.com/PatrickMassot/lean-lsp-experiments.nvim) ![](https://img.shields.io/github/stars/PatrickMassot/lean-lsp-experiments.nvim) ![](https://img.shields.io/github/last-commit/PatrickMassot/lean-lsp-experiments.nvim) ![](https://img.shields.io/github/commit-activity/y/PatrickMassot/lean-lsp-experiments.nvim)
- [tlehman/lean-tex.nvim](https://github.com/tlehman/lean-tex.nvim) ![](https://img.shields.io/github/stars/tlehman/lean-tex.nvim) ![](https://img.shields.io/github/last-commit/tlehman/lean-tex.nvim) ![](https://img.shields.io/github/commit-activity/y/tlehman/lean-tex.nvim)
- [riccardo-enr/lean2md.nvim](https://github.com/riccardo-enr/lean2md.nvim) ![](https://img.shields.io/github/stars/riccardo-enr/lean2md.nvim) ![](https://img.shields.io/github/last-commit/riccardo-enr/lean2md.nvim) ![](https://img.shields.io/github/commit-activity/y/riccardo-enr/lean2md.nvim)
- [ricfulop/gigalean.nvim](https://github.com/ricfulop/gigalean.nvim) ![](https://img.shields.io/github/stars/ricfulop/gigalean.nvim) ![](https://img.shields.io/github/last-commit/ricfulop/gigalean.nvim) ![](https://img.shields.io/github/commit-activity/y/ricfulop/gigalean.nvim)

#### Lina

#### sylt

- [Quaqqer/sylt.nvim](https://github.com/Quaqqer/sylt.nvim) ![](https://img.shields.io/github/stars/Quaqqer/sylt.nvim) ![](https://img.shields.io/github/last-commit/Quaqqer/sylt.nvim) ![](https://img.shields.io/github/commit-activity/y/Quaqqer/sylt.nvim)

#### Cyber

- [instance-id/nvim-cyber](https://github.com/instance-id/nvim-cyber) ![](https://img.shields.io/github/stars/instance-id/nvim-cyber) ![](https://img.shields.io/github/last-commit/instance-id/nvim-cyber) ![](https://img.shields.io/github/commit-activity/y/instance-id/nvim-cyber)
- [soomtong/cyber.nvim](https://github.com/soomtong/cyber.nvim) ![](https://img.shields.io/github/stars/soomtong/cyber.nvim) ![](https://img.shields.io/github/last-commit/soomtong/cyber.nvim) ![](https://img.shields.io/github/commit-activity/y/soomtong/cyber.nvim)

#### Aeria

- [aeria-org/aeria.nvim](https://github.com/aeria-org/aeria.nvim) ![](https://img.shields.io/github/stars/aeria-org/aeria.nvim) ![](https://img.shields.io/github/last-commit/aeria-org/aeria.nvim) ![](https://img.shields.io/github/commit-activity/y/aeria-org/aeria.nvim)

#### Apple II

- [dfgordon/nvim-a2-pack](https://github.com/dfgordon/nvim-a2-pack) ![](https://img.shields.io/github/stars/dfgordon/nvim-a2-pack) ![](https://img.shields.io/github/last-commit/dfgordon/nvim-a2-pack) ![](https://img.shields.io/github/commit-activity/y/dfgordon/nvim-a2-pack)

#### C64

- [cybersorcerer/c64.nvim](https://github.com/cybersorcerer/c64.nvim) ![](https://img.shields.io/github/stars/cybersorcerer/c64.nvim) ![](https://img.shields.io/github/last-commit/cybersorcerer/c64.nvim) ![](https://img.shields.io/github/commit-activity/y/cybersorcerer/c64.nvim)

#### ZX Spectrum

- [dknight/zx.nvim](https://github.com/dknight/zx.nvim) ![](https://img.shields.io/github/stars/dknight/zx.nvim) ![](https://img.shields.io/github/last-commit/dknight/zx.nvim) ![](https://img.shields.io/github/commit-activity/y/dknight/zx.nvim)

#### Templaty

- [samvv/templaty.nvim](https://github.com/samvv/templaty.nvim) ![](https://img.shields.io/github/stars/samvv/templaty.nvim) ![](https://img.shields.io/github/last-commit/samvv/templaty.nvim) ![](https://img.shields.io/github/commit-activity/y/samvv/templaty.nvim)

#### Timur

- [kibertod/nvim-treesitter-timur](https://github.com/kibertod/nvim-treesitter-timur) ![](https://img.shields.io/github/stars/kibertod/nvim-treesitter-timur) ![](https://img.shields.io/github/last-commit/kibertod/nvim-treesitter-timur) ![](https://img.shields.io/github/commit-activity/y/kibertod/nvim-treesitter-timur)

#### Umple

- [umple/umple.nvim](https://github.com/umple/umple.nvim) ![](https://img.shields.io/github/stars/umple/umple.nvim) ![](https://img.shields.io/github/last-commit/umple/umple.nvim) ![](https://img.shields.io/github/commit-activity/y/umple/umple.nvim)

#### Storm

- [HoppenR/storm-mode.nvim](https://github.com/HoppenR/storm-mode.nvim) ![](https://img.shields.io/github/stars/HoppenR/storm-mode.nvim) ![](https://img.shields.io/github/last-commit/HoppenR/storm-mode.nvim) ![](https://img.shields.io/github/commit-activity/y/HoppenR/storm-mode.nvim)

#### Genero

- [harrison-dean/genero-tools.nvim](https://github.com/harrison-dean/genero-tools.nvim) ![](https://img.shields.io/github/stars/harrison-dean/genero-tools.nvim) ![](https://img.shields.io/github/last-commit/harrison-dean/genero-tools.nvim) ![](https://img.shields.io/github/commit-activity/y/harrison-dean/genero-tools.nvim)

#### rested

- [Gnarus-G/restedlang.nvim](https://github.com/Gnarus-G/restedlang.nvim) ![](https://img.shields.io/github/stars/Gnarus-G/restedlang.nvim) ![](https://img.shields.io/github/last-commit/Gnarus-G/restedlang.nvim) ![](https://img.shields.io/github/commit-activity/y/Gnarus-G/restedlang.nvim)

#### Ripple

- [Cliffback/ripple-vscode-plugin.nvim](https://github.com/Cliffback/ripple-vscode-plugin.nvim) ![](https://img.shields.io/github/stars/Cliffback/ripple-vscode-plugin.nvim) ![](https://img.shields.io/github/last-commit/Cliffback/ripple-vscode-plugin.nvim) ![](https://img.shields.io/github/commit-activity/y/Cliffback/ripple-vscode-plugin.nvim)

#### ABC

- [jisensee/abc.nvim](https://github.com/jisensee/abc.nvim) ![](https://img.shields.io/github/stars/jisensee/abc.nvim) ![](https://img.shields.io/github/last-commit/jisensee/abc.nvim) ![](https://img.shields.io/github/commit-activity/y/jisensee/abc.nvim)

#### Tcl/Tk

- [nat-418/tcl.nvim](https://github.com/nat-418/tcl.nvim) ![](https://img.shields.io/github/stars/nat-418/tcl.nvim) ![](https://img.shields.io/github/last-commit/nat-418/tcl.nvim) ![](https://img.shields.io/github/commit-activity/y/nat-418/tcl.nvim)
- [unknownbreaker/tcl-lsp](https://github.com/unknownbreaker/tcl-lsp) ![](https://img.shields.io/github/stars/unknownbreaker/tcl-lsp) ![](https://img.shields.io/github/last-commit/unknownbreaker/tcl-lsp) ![](https://img.shields.io/github/commit-activity/y/unknownbreaker/tcl-lsp)

#### Moonbit

- [tonyfettes/moonbit.nvim](https://github.com/tonyfettes/moonbit.nvim) ![](https://img.shields.io/github/stars/tonyfettes/moonbit.nvim) ![](https://img.shields.io/github/last-commit/tonyfettes/moonbit.nvim) ![](https://img.shields.io/github/commit-activity/y/tonyfettes/moonbit.nvim)
- [aitne-dev/mbx.nvim](https://github.com/aitne-dev/mbx.nvim) ![](https://img.shields.io/github/stars/aitne-dev/mbx.nvim) ![](https://img.shields.io/github/last-commit/aitne-dev/mbx.nvim) ![](https://img.shields.io/github/commit-activity/y/aitne-dev/mbx.nvim)

#### MCNP

- [sodium-hydroxide/nvim-mcnp](https://github.com/sodium-hydroxide/nvim-mcnp) ![](https://img.shields.io/github/stars/sodium-hydroxide/nvim-mcnp) ![](https://img.shields.io/github/last-commit/sodium-hydroxide/nvim-mcnp) ![](https://img.shields.io/github/commit-activity/y/sodium-hydroxide/nvim-mcnp)

#### LAMMPS

- [c7im/nvim-lammps-syntax](https://github.com/c7im/nvim-lammps-syntax) ![](https://img.shields.io/github/stars/c7im/nvim-lammps-syntax) ![](https://img.shields.io/github/last-commit/c7im/nvim-lammps-syntax) ![](https://img.shields.io/github/commit-activity/y/c7im/nvim-lammps-syntax)

#### Clingo

- [rkaminsk/clingo-syntax.nvim](https://github.com/rkaminsk/clingo-syntax.nvim) ![](https://img.shields.io/github/stars/rkaminsk/clingo-syntax.nvim) ![](https://img.shields.io/github/last-commit/rkaminsk/clingo-syntax.nvim) ![](https://img.shields.io/github/commit-activity/y/rkaminsk/clingo-syntax.nvim)
- [atomic-235/clingo.nvim](https://github.com/atomic-235/clingo.nvim) ![](https://img.shields.io/github/stars/atomic-235/clingo.nvim) ![](https://img.shields.io/github/last-commit/atomic-235/clingo.nvim) ![](https://img.shields.io/github/commit-activity/y/atomic-235/clingo.nvim)

#### Verse

- [Unoqwy/verse.nvim](https://github.com/Unoqwy/verse.nvim) ![](https://img.shields.io/github/stars/Unoqwy/verse.nvim) ![](https://img.shields.io/github/last-commit/Unoqwy/verse.nvim) ![](https://img.shields.io/github/commit-activity/y/Unoqwy/verse.nvim)

#### OZ

- [luxluth/oz.nvim](https://github.com/luxluth/oz.nvim) ![](https://img.shields.io/github/stars/luxluth/oz.nvim) ![](https://img.shields.io/github/last-commit/luxluth/oz.nvim) ![](https://img.shields.io/github/commit-activity/y/luxluth/oz.nvim)

#### Unison

- [chuwy/ucm.nvim](https://github.com/chuwy/ucm.nvim) ![](https://img.shields.io/github/stars/chuwy/ucm.nvim) ![](https://img.shields.io/github/last-commit/chuwy/ucm.nvim) ![](https://img.shields.io/github/commit-activity/y/chuwy/ucm.nvim)

#### LMNtal

- [kyawaway/lmntal.nvim](https://github.com/kyawaway/lmntal.nvim) ![](https://img.shields.io/github/stars/kyawaway/lmntal.nvim) ![](https://img.shields.io/github/last-commit/kyawaway/lmntal.nvim) ![](https://img.shields.io/github/commit-activity/y/kyawaway/lmntal.nvim)

#### Eno

- [fawni/eno.nvim](https://github.com/fawni/eno.nvim) ![](https://img.shields.io/github/stars/fawni/eno.nvim) ![](https://img.shields.io/github/last-commit/fawni/eno.nvim) ![](https://img.shields.io/github/commit-activity/y/fawni/eno.nvim)

#### GenAIScript

- [ryanramage/genaiscript-runner.nvim](https://github.com/ryanramage/genaiscript-runner.nvim) ![](https://img.shields.io/github/stars/ryanramage/genaiscript-runner.nvim) ![](https://img.shields.io/github/last-commit/ryanramage/genaiscript-runner.nvim) ![](https://img.shields.io/github/commit-activity/y/ryanramage/genaiscript-runner.nvim)

#### Jule

- [julelang/jule.nvim](https://github.com/julelang/jule.nvim) ![](https://img.shields.io/github/stars/julelang/jule.nvim) ![](https://img.shields.io/github/last-commit/julelang/jule.nvim) ![](https://img.shields.io/github/commit-activity/y/julelang/jule.nvim)

#### Gren

- [MaeBrooks/nvim-gren](https://github.com/MaeBrooks/nvim-gren) ![](https://img.shields.io/github/stars/MaeBrooks/nvim-gren) ![](https://img.shields.io/github/last-commit/MaeBrooks/nvim-gren) ![](https://img.shields.io/github/commit-activity/y/MaeBrooks/nvim-gren)

#### GLSL

- [NBT22/nvim-glsl](https://github.com/NBT22/nvim-glsl) ![](https://img.shields.io/github/stars/NBT22/nvim-glsl) ![](https://img.shields.io/github/last-commit/NBT22/nvim-glsl) ![](https://img.shields.io/github/commit-activity/y/NBT22/nvim-glsl)

#### Solidity

- [dmpierre/natspec.nvim](https://github.com/dmpierre/natspec.nvim) ![](https://img.shields.io/github/stars/dmpierre/natspec.nvim) ![](https://img.shields.io/github/last-commit/dmpierre/natspec.nvim) ![](https://img.shields.io/github/commit-activity/y/dmpierre/natspec.nvim)
- [calltrace/traverse-lsp.nvim](https://github.com/calltrace/traverse-lsp.nvim) ![](https://img.shields.io/github/stars/calltrace/traverse-lsp.nvim) ![](https://img.shields.io/github/last-commit/calltrace/traverse-lsp.nvim) ![](https://img.shields.io/github/commit-activity/y/calltrace/traverse-lsp.nvim)
- [mmsaki/forge.nvim](https://github.com/mmsaki/forge.nvim) ![](https://img.shields.io/github/stars/mmsaki/forge.nvim) ![](https://img.shields.io/github/last-commit/mmsaki/forge.nvim) ![](https://img.shields.io/github/commit-activity/y/mmsaki/forge.nvim)
- [dragmakex/solidity-metrics.nvim](https://github.com/dragmakex/solidity-metrics.nvim) ![](https://img.shields.io/github/stars/dragmakex/solidity-metrics.nvim) ![](https://img.shields.io/github/last-commit/dragmakex/solidity-metrics.nvim) ![](https://img.shields.io/github/commit-activity/y/dragmakex/solidity-metrics.nvim)

#### Soluna

- [l0wigh/soluna.nvim](https://github.com/l0wigh/soluna.nvim) ![](https://img.shields.io/github/stars/l0wigh/soluna.nvim) ![](https://img.shields.io/github/last-commit/l0wigh/soluna.nvim) ![](https://img.shields.io/github/commit-activity/y/l0wigh/soluna.nvim)

#### Huff

- [mmsaki/huff.nvim](https://github.com/mmsaki/huff.nvim) ![](https://img.shields.io/github/stars/mmsaki/huff.nvim) ![](https://img.shields.io/github/last-commit/mmsaki/huff.nvim) ![](https://img.shields.io/github/commit-activity/y/mmsaki/huff.nvim)

#### Simplicity

- [krutt/oxeye.nvim](https://github.com/krutt/oxeye.nvim) ![](https://img.shields.io/github/stars/krutt/oxeye.nvim) ![](https://img.shields.io/github/last-commit/krutt/oxeye.nvim) ![](https://img.shields.io/github/commit-activity/y/krutt/oxeye.nvim)

#### Bril

- [ethanuppal/bril.nvim](https://github.com/ethanuppal/bril.nvim) ![](https://img.shields.io/github/stars/ethanuppal/bril.nvim) ![](https://img.shields.io/github/last-commit/ethanuppal/bril.nvim) ![](https://img.shields.io/github/commit-activity/y/ethanuppal/bril.nvim)

#### Ty

- [aekasitt/tylsp.nvim](https://github.com/aekasitt/tylsp.nvim) ![](https://img.shields.io/github/stars/aekasitt/tylsp.nvim) ![](https://img.shields.io/github/last-commit/aekasitt/tylsp.nvim) ![](https://img.shields.io/github/commit-activity/y/aekasitt/tylsp.nvim)

#### D2

- [linw1995/nvim-treesitter-d2](https://github.com/linw1995/nvim-treesitter-d2) ![](https://img.shields.io/github/stars/linw1995/nvim-treesitter-d2) ![](https://img.shields.io/github/last-commit/linw1995/nvim-treesitter-d2) ![](https://img.shields.io/github/commit-activity/y/linw1995/nvim-treesitter-d2)
- [JohanSaf/nvim-d2](https://github.com/JohanSaf/nvim-d2) ![](https://img.shields.io/github/stars/JohanSaf/nvim-d2) ![](https://img.shields.io/github/last-commit/JohanSaf/nvim-d2) ![](https://img.shields.io/github/commit-activity/y/JohanSaf/nvim-d2)

#### Polarity

- [polarity-lang/neovim](https://github.com/polarity-lang/neovim) ![](https://img.shields.io/github/stars/polarity-lang/neovim) ![](https://img.shields.io/github/last-commit/polarity-lang/neovim) ![](https://img.shields.io/github/commit-activity/y/polarity-lang/neovim)

#### HolyC

- [adevdoingdevthings/holyc-formatter.nvim](https://github.com/adevdoingdevthings/holyc-formatter.nvim) ![](https://img.shields.io/github/stars/adevdoingdevthings/holyc-formatter.nvim) ![](https://img.shields.io/github/last-commit/adevdoingdevthings/holyc-formatter.nvim) ![](https://img.shields.io/github/commit-activity/y/adevdoingdevthings/holyc-formatter.nvim)
- [Zuhaitz-dev/holyc.nvim](https://github.com/Zuhaitz-dev/holyc.nvim) ![](https://img.shields.io/github/stars/Zuhaitz-dev/holyc.nvim) ![](https://img.shields.io/github/last-commit/Zuhaitz-dev/holyc.nvim) ![](https://img.shields.io/github/commit-activity/y/Zuhaitz-dev/holyc.nvim)
- [OverLessski/holyc.nvim](https://github.com/OverLessski/holyc.nvim) ![](https://img.shields.io/github/stars/OverLessski/holyc.nvim) ![](https://img.shields.io/github/last-commit/OverLessski/holyc.nvim) ![](https://img.shields.io/github/commit-activity/y/OverLessski/holyc.nvim)

#### Fe

- [fe-lang/nvim-fe](https://github.com/fe-lang/nvim-fe) ![](https://img.shields.io/github/stars/fe-lang/nvim-fe) ![](https://img.shields.io/github/last-commit/fe-lang/nvim-fe) ![](https://img.shields.io/github/commit-activity/y/fe-lang/nvim-fe)

#### CoNLL-U

- [pmagistry/conllu.nvim](https://github.com/pmagistry/conllu.nvim) ![](https://img.shields.io/github/stars/pmagistry/conllu.nvim) ![](https://img.shields.io/github/last-commit/pmagistry/conllu.nvim) ![](https://img.shields.io/github/commit-activity/y/pmagistry/conllu.nvim)

#### Koan

- [TogarashiPepper/koan.nvim](https://github.com/TogarashiPepper/koan.nvim) ![](https://img.shields.io/github/stars/TogarashiPepper/koan.nvim) ![](https://img.shields.io/github/last-commit/TogarashiPepper/koan.nvim) ![](https://img.shields.io/github/commit-activity/y/TogarashiPepper/koan.nvim)

#### Prover9

- [jkorb/prover9.nvim](https://github.com/jkorb/prover9.nvim) ![](https://img.shields.io/github/stars/jkorb/prover9.nvim) ![](https://img.shields.io/github/last-commit/jkorb/prover9.nvim) ![](https://img.shields.io/github/commit-activity/y/jkorb/prover9.nvim)

#### Prolog

- [dimchee/ediprolog.nvim](https://github.com/dimchee/ediprolog.nvim) ![](https://img.shields.io/github/stars/dimchee/ediprolog.nvim) ![](https://img.shields.io/github/last-commit/dimchee/ediprolog.nvim) ![](https://img.shields.io/github/commit-activity/y/dimchee/ediprolog.nvim)
- [gleachkr/swine.nvim](https://github.com/gleachkr/swine.nvim) ![](https://img.shields.io/github/stars/gleachkr/swine.nvim) ![](https://img.shields.io/github/last-commit/gleachkr/swine.nvim) ![](https://img.shields.io/github/commit-activity/y/gleachkr/swine.nvim)

#### Beancount

- [crispgm/cmp-beancount](https://github.com/crispgm/cmp-beancount) ![](https://img.shields.io/github/stars/crispgm/cmp-beancount) ![](https://img.shields.io/github/last-commit/crispgm/cmp-beancount) ![](https://img.shields.io/github/commit-activity/y/crispgm/cmp-beancount)
- [hxueh/beancount.nvim](https://github.com/hxueh/beancount.nvim) ![](https://img.shields.io/github/stars/hxueh/beancount.nvim) ![](https://img.shields.io/github/last-commit/hxueh/beancount.nvim) ![](https://img.shields.io/github/commit-activity/y/hxueh/beancount.nvim)

#### incc

- [DominikOcsofszki/lsp-incc.nvim](https://github.com/DominikOcsofszki/lsp-incc.nvim) ![](https://img.shields.io/github/stars/DominikOcsofszki/lsp-incc.nvim) ![](https://img.shields.io/github/last-commit/DominikOcsofszki/lsp-incc.nvim) ![](https://img.shields.io/github/commit-activity/y/DominikOcsofszki/lsp-incc.nvim)

#### Slang

- [sgaulter/slang-server.nvim](https://github.com/sgaulter/slang-server.nvim) ![](https://img.shields.io/github/stars/sgaulter/slang-server.nvim) ![](https://img.shields.io/github/last-commit/sgaulter/slang-server.nvim) ![](https://img.shields.io/github/commit-activity/y/sgaulter/slang-server.nvim)
- [pixelsandpointers/slang.nvim](https://github.com/pixelsandpointers/slang.nvim) ![](https://img.shields.io/github/stars/pixelsandpointers/slang.nvim) ![](https://img.shields.io/github/last-commit/pixelsandpointers/slang.nvim) ![](https://img.shields.io/github/commit-activity/y/pixelsandpointers/slang.nvim)

#### NASM

- [Who5673/who5673-nasm](https://github.com/Who5673/who5673-nasm) ![](https://img.shields.io/github/stars/Who5673/who5673-nasm) ![](https://img.shields.io/github/last-commit/Who5673/who5673-nasm) ![](https://img.shields.io/github/commit-activity/y/Who5673/who5673-nasm)

#### Aptos Move

- [gregnazario/nvim-aptos](https://github.com/gregnazario/nvim-aptos) ![](https://img.shields.io/github/stars/gregnazario/nvim-aptos) ![](https://img.shields.io/github/last-commit/gregnazario/nvim-aptos) ![](https://img.shields.io/github/commit-activity/y/gregnazario/nvim-aptos)

#### BIRD

- [bird-chinese-community/BIRD.nvim](https://github.com/bird-chinese-community/BIRD.nvim) ![](https://img.shields.io/github/stars/bird-chinese-community/BIRD.nvim) ![](https://img.shields.io/github/last-commit/bird-chinese-community/BIRD.nvim) ![](https://img.shields.io/github/commit-activity/y/bird-chinese-community/BIRD.nvim)

#### Flix

- [CadeMichael/flix.nvim](https://github.com/CadeMichael/flix.nvim) ![](https://img.shields.io/github/stars/CadeMichael/flix.nvim) ![](https://img.shields.io/github/last-commit/CadeMichael/flix.nvim) ![](https://img.shields.io/github/commit-activity/y/CadeMichael/flix.nvim)

#### WebIDL

- [padenot/webidl.nvim](https://github.com/padenot/webidl.nvim) ![](https://img.shields.io/github/stars/padenot/webidl.nvim) ![](https://img.shields.io/github/last-commit/padenot/webidl.nvim) ![](https://img.shields.io/github/commit-activity/y/padenot/webidl.nvim)

#### IPDL

- [padenot/ipdl.nvim](https://github.com/padenot/ipdl.nvim) ![](https://img.shields.io/github/stars/padenot/ipdl.nvim) ![](https://img.shields.io/github/last-commit/padenot/ipdl.nvim) ![](https://img.shields.io/github/commit-activity/y/padenot/ipdl.nvim)

#### CHIP-8

- [rktjmp/chip-8.nvim](https://github.com/rktjmp/chip-8.nvim) ![](https://img.shields.io/github/stars/rktjmp/chip-8.nvim) ![](https://img.shields.io/github/last-commit/rktjmp/chip-8.nvim) ![](https://img.shields.io/github/commit-activity/y/rktjmp/chip-8.nvim)

#### Enclave Definition Language (EDL)

- [mrdgo/edl.nvim](https://github.com/mrdgo/edl.nvim) ![](https://img.shields.io/github/stars/mrdgo/edl.nvim) ![](https://img.shields.io/github/last-commit/mrdgo/edl.nvim) ![](https://img.shields.io/github/commit-activity/y/mrdgo/edl.nvim)

#### E2

- [mrdgo/e2.nvim](https://github.com/mrdgo/e2.nvim) ![](https://img.shields.io/github/stars/mrdgo/e2.nvim) ![](https://img.shields.io/github/last-commit/mrdgo/e2.nvim) ![](https://img.shields.io/github/commit-activity/y/mrdgo/e2.nvim)

#### Brainfuck

- [seandewar/brainfuck.nvim](https://github.com/seandewar/brainfuck.nvim) ![](https://img.shields.io/github/stars/seandewar/brainfuck.nvim) ![](https://img.shields.io/github/last-commit/seandewar/brainfuck.nvim) ![](https://img.shields.io/github/commit-activity/y/seandewar/brainfuck.nvim)

#### stenography

- [carlinigraphy/steno.nvim](https://github.com/carlinigraphy/steno.nvim) ![](https://img.shields.io/github/stars/carlinigraphy/steno.nvim) ![](https://img.shields.io/github/last-commit/carlinigraphy/steno.nvim) ![](https://img.shields.io/github/commit-activity/y/carlinigraphy/steno.nvim)

#### Pine Script

- [kaiiserni/pinescript.nvim](https://github.com/kaiiserni/pinescript.nvim) ![](https://img.shields.io/github/stars/kaiiserni/pinescript.nvim) ![](https://img.shields.io/github/last-commit/kaiiserni/pinescript.nvim) ![](https://img.shields.io/github/commit-activity/y/kaiiserni/pinescript.nvim)

#### C3

- [ManuLinares/nvim-c3](https://github.com/ManuLinares/nvim-c3) ![](https://img.shields.io/github/stars/ManuLinares/nvim-c3) ![](https://img.shields.io/github/last-commit/ManuLinares/nvim-c3) ![](https://img.shields.io/github/commit-activity/y/ManuLinares/nvim-c3)

#### Vela

- [elauven/nvim-vela](https://github.com/elauven/nvim-vela) ![](https://img.shields.io/github/stars/elauven/nvim-vela) ![](https://img.shields.io/github/last-commit/elauven/nvim-vela) ![](https://img.shields.io/github/commit-activity/y/elauven/nvim-vela)

#### Awsum

- [awsum-lang/awsum-nvim](https://github.com/awsum-lang/awsum-nvim) ![](https://img.shields.io/github/stars/awsum-lang/awsum-nvim) ![](https://img.shields.io/github/last-commit/awsum-lang/awsum-nvim) ![](https://img.shields.io/github/commit-activity/y/awsum-lang/awsum-nvim)

#### Kaikai

- [kaikailang-org/kaikai.nvim](https://github.com/kaikailang-org/kaikai.nvim) ![](https://img.shields.io/github/stars/kaikailang-org/kaikai.nvim) ![](https://img.shields.io/github/last-commit/kaikailang-org/kaikai.nvim) ![](https://img.shields.io/github/commit-activity/y/kaikailang-org/kaikai.nvim)

#### Soyuz

- [VandeJr/nvim-soyuz](https://github.com/VandeJr/nvim-soyuz) ![](https://img.shields.io/github/stars/VandeJr/nvim-soyuz) ![](https://img.shields.io/github/last-commit/VandeJr/nvim-soyuz) ![](https://img.shields.io/github/commit-activity/y/VandeJr/nvim-soyuz)

#### Ink

- [FluxKraken/ink.nvim](https://github.com/FluxKraken/ink.nvim) ![](https://img.shields.io/github/stars/FluxKraken/ink.nvim) ![](https://img.shields.io/github/last-commit/FluxKraken/ink.nvim) ![](https://img.shields.io/github/commit-activity/y/FluxKraken/ink.nvim)

#### \_hyperscript

- [ignamartinoli/\_hyperscript.nvim](https://github.com/ignamartinoli/_hyperscript.nvim) ![](https://img.shields.io/github/stars/ignamartinoli/_hyperscript.nvim) ![](https://img.shields.io/github/last-commit/ignamartinoli/_hyperscript.nvim) ![](https://img.shields.io/github/commit-activity/y/ignamartinoli/_hyperscript.nvim)

#### Bmad

- [ken-lauer/latform-lsp.nvim](https://github.com/ken-lauer/latform-lsp.nvim) ![](https://img.shields.io/github/stars/ken-lauer/latform-lsp.nvim) ![](https://img.shields.io/github/last-commit/ken-lauer/latform-lsp.nvim) ![](https://img.shields.io/github/commit-activity/y/ken-lauer/latform-lsp.nvim)

#### Miden Assembly

- [nicolasgarcia214/miden-masm.nvim](https://github.com/nicolasgarcia214/miden-masm.nvim) ![](https://img.shields.io/github/stars/nicolasgarcia214/miden-masm.nvim) ![](https://img.shields.io/github/last-commit/nicolasgarcia214/miden-masm.nvim) ![](https://img.shields.io/github/commit-activity/y/nicolasgarcia214/miden-masm.nvim)

#### Emet

- [dull-ca/emet.nvim](https://github.com/dull-ca/emet.nvim) ![](https://img.shields.io/github/stars/dull-ca/emet.nvim) ![](https://img.shields.io/github/last-commit/dull-ca/emet.nvim) ![](https://img.shields.io/github/commit-activity/y/dull-ca/emet.nvim)

#### STELF

- [standardocaml/stelf.nvim](https://github.com/standardocaml/stelf.nvim) ![](https://img.shields.io/github/stars/standardocaml/stelf.nvim) ![](https://img.shields.io/github/last-commit/standardocaml/stelf.nvim) ![](https://img.shields.io/github/commit-activity/y/standardocaml/stelf.nvim)

#### Hare

- [ramzacc/haredoc.nvim](https://github.com/ramzacc/haredoc.nvim) ![](https://img.shields.io/github/stars/ramzacc/haredoc.nvim) ![](https://img.shields.io/github/last-commit/ramzacc/haredoc.nvim) ![](https://img.shields.io/github/commit-activity/y/ramzacc/haredoc.nvim)

#### Quint

- [xixa/quint.nvim](https://github.com/xixa/quint.nvim) ![](https://img.shields.io/github/stars/xixa/quint.nvim) ![](https://img.shields.io/github/last-commit/xixa/quint.nvim) ![](https://img.shields.io/github/commit-activity/y/xixa/quint.nvim)
- [kajisha/quint.nvim](https://github.com/kajisha/quint.nvim) ![](https://img.shields.io/github/stars/kajisha/quint.nvim) ![](https://img.shields.io/github/last-commit/kajisha/quint.nvim) ![](https://img.shields.io/github/commit-activity/y/kajisha/quint.nvim)
- [micha/nvim-quint-viewer](https://github.com/micha/nvim-quint-viewer) ![](https://img.shields.io/github/stars/micha/nvim-quint-viewer) ![](https://img.shields.io/github/last-commit/micha/nvim-quint-viewer) ![](https://img.shields.io/github/commit-activity/y/micha/nvim-quint-viewer)
- [g15ecb/quint-infoview.nvim](https://github.com/g15ecb/quint-infoview.nvim) ![](https://img.shields.io/github/stars/g15ecb/quint-infoview.nvim) ![](https://img.shields.io/github/last-commit/g15ecb/quint-infoview.nvim) ![](https://img.shields.io/github/commit-activity/y/g15ecb/quint-infoview.nvim)

#### Uxntal

- [edmondburnett/uxntal.nvim](https://github.com/edmondburnett/uxntal.nvim) ![](https://img.shields.io/github/stars/edmondburnett/uxntal.nvim) ![](https://img.shields.io/github/last-commit/edmondburnett/uxntal.nvim) ![](https://img.shields.io/github/commit-activity/y/edmondburnett/uxntal.nvim)

#### Nemo

- [geoffjay/nemo.nvim](https://github.com/geoffjay/nemo.nvim) ![](https://img.shields.io/github/stars/geoffjay/nemo.nvim) ![](https://img.shields.io/github/last-commit/geoffjay/nemo.nvim) ![](https://img.shields.io/github/commit-activity/y/geoffjay/nemo.nvim)

#### Agent Script

- [Booyaka101/agentscript-nvim](https://github.com/Booyaka101/agentscript-nvim) ![](https://img.shields.io/github/stars/Booyaka101/agentscript-nvim) ![](https://img.shields.io/github/last-commit/Booyaka101/agentscript-nvim) ![](https://img.shields.io/github/commit-activity/y/Booyaka101/agentscript-nvim)

#### Wave

- [wavefnd-labs/nvim-wave](https://github.com/wavefnd-labs/nvim-wave) ![](https://img.shields.io/github/stars/wavefnd-labs/nvim-wave) ![](https://img.shields.io/github/last-commit/wavefnd-labs/nvim-wave) ![](https://img.shields.io/github/commit-activity/y/wavefnd-labs/nvim-wave)

#### SourcePawn

- [SparkyCloudy/sourcepawn-tools.nvim](https://github.com/SparkyCloudy/sourcepawn-tools.nvim) ![](https://img.shields.io/github/stars/SparkyCloudy/sourcepawn-tools.nvim) ![](https://img.shields.io/github/last-commit/SparkyCloudy/sourcepawn-tools.nvim) ![](https://img.shields.io/github/commit-activity/y/SparkyCloudy/sourcepawn-tools.nvim)
- [misscatmint/sourcepawn.nvim](https://github.com/misscatmint/sourcepawn.nvim) ![](https://img.shields.io/github/stars/misscatmint/sourcepawn.nvim) ![](https://img.shields.io/github/last-commit/misscatmint/sourcepawn.nvim) ![](https://img.shields.io/github/commit-activity/y/misscatmint/sourcepawn.nvim)

#### Neos Fusion

- [lauchgott/neos-fusion.nvim](https://github.com/lauchgott/neos-fusion.nvim) ![](https://img.shields.io/github/stars/lauchgott/neos-fusion.nvim) ![](https://img.shields.io/github/last-commit/lauchgott/neos-fusion.nvim) ![](https://img.shields.io/github/commit-activity/y/lauchgott/neos-fusion.nvim)

#### Tpp

- [Itiro-P/nvim-tree-sitter-tpp](https://github.com/Itiro-P/nvim-tree-sitter-tpp) ![](https://img.shields.io/github/stars/Itiro-P/nvim-tree-sitter-tpp) ![](https://img.shields.io/github/last-commit/Itiro-P/nvim-tree-sitter-tpp) ![](https://img.shields.io/github/commit-activity/y/Itiro-P/nvim-tree-sitter-tpp)

#### ZZ

- [zz-language/nvim-zz](https://github.com/zz-language/nvim-zz) ![](https://img.shields.io/github/stars/zz-language/nvim-zz) ![](https://img.shields.io/github/last-commit/zz-language/nvim-zz) ![](https://img.shields.io/github/commit-activity/y/zz-language/nvim-zz)

#### Novo

- [novolang/novo.nvim](https://github.com/novolang/novo.nvim) ![](https://img.shields.io/github/stars/novolang/novo.nvim) ![](https://img.shields.io/github/last-commit/novolang/novo.nvim) ![](https://img.shields.io/github/commit-activity/y/novolang/novo.nvim)

#### Quazi

- [quazilang/vim-quazi](https://github.com/quazilang/vim-quazi) ![](https://img.shields.io/github/stars/quazilang/vim-quazi) ![](https://img.shields.io/github/last-commit/quazilang/vim-quazi) ![](https://img.shields.io/github/commit-activity/y/quazilang/vim-quazi)

#### LambdaMOO

- [kruton/nvim-lambdamoo](https://github.com/kruton/nvim-lambdamoo) ![](https://img.shields.io/github/stars/kruton/nvim-lambdamoo) ![](https://img.shields.io/github/last-commit/kruton/nvim-lambdamoo) ![](https://img.shields.io/github/commit-activity/y/kruton/nvim-lambdamoo)

#### Hella

#### Rock

- [Rock-lang-org/rock.nvim](https://github.com/Rock-lang-org/rock.nvim) ![](https://img.shields.io/github/stars/Rock-lang-org/rock.nvim) ![](https://img.shields.io/github/last-commit/Rock-lang-org/rock.nvim) ![](https://img.shields.io/github/commit-activity/y/Rock-lang-org/rock.nvim)

#### Bison and Flex

- [adhi-thirumala/bison-flex.nvim](https://github.com/adhi-thirumala/bison-flex.nvim) ![](https://img.shields.io/github/stars/adhi-thirumala/bison-flex.nvim) ![](https://img.shields.io/github/last-commit/adhi-thirumala/bison-flex.nvim) ![](https://img.shields.io/github/commit-activity/y/adhi-thirumala/bison-flex.nvim)

#### COBOL

- [iamcheyan/cobol.nvim](https://github.com/iamcheyan/cobol.nvim) ![](https://img.shields.io/github/stars/iamcheyan/cobol.nvim) ![](https://img.shields.io/github/last-commit/iamcheyan/cobol.nvim) ![](https://img.shields.io/github/commit-activity/y/iamcheyan/cobol.nvim)

#### Batch

- [iamcheyan/batch.nvim](https://github.com/iamcheyan/batch.nvim) ![](https://img.shields.io/github/stars/iamcheyan/batch.nvim) ![](https://img.shields.io/github/last-commit/iamcheyan/batch.nvim) ![](https://img.shields.io/github/commit-activity/y/iamcheyan/batch.nvim)

#### Dafny

- [kevincal1226/dafny-verify.nvim](https://github.com/kevincal1226/dafny-verify.nvim) ![](https://img.shields.io/github/stars/kevincal1226/dafny-verify.nvim) ![](https://img.shields.io/github/last-commit/kevincal1226/dafny-verify.nvim) ![](https://img.shields.io/github/commit-activity/y/kevincal1226/dafny-verify.nvim)
- [tttendo14/dafny-gutter.nvim](https://github.com/tttendo14/dafny-gutter.nvim) ![](https://img.shields.io/github/stars/tttendo14/dafny-gutter.nvim) ![](https://img.shields.io/github/last-commit/tttendo14/dafny-gutter.nvim) ![](https://img.shields.io/github/commit-activity/y/tttendo14/dafny-gutter.nvim)

#### Souther

- [dskst/souther.nvim](https://github.com/dskst/souther.nvim) ![](https://img.shields.io/github/stars/dskst/souther.nvim) ![](https://img.shields.io/github/last-commit/dskst/souther.nvim) ![](https://img.shields.io/github/commit-activity/y/dskst/souther.nvim)

#### Cangjie

- [ide4cj/cangjie.nvim](https://github.com/ide4cj/cangjie.nvim) ![](https://img.shields.io/github/stars/ide4cj/cangjie.nvim) ![](https://img.shields.io/github/last-commit/ide4cj/cangjie.nvim) ![](https://img.shields.io/github/commit-activity/y/ide4cj/cangjie.nvim)
- [CJPLUK/cangjie.nvim](https://github.com/CJPLUK/cangjie.nvim) ![](https://img.shields.io/github/stars/CJPLUK/cangjie.nvim) ![](https://img.shields.io/github/last-commit/CJPLUK/cangjie.nvim) ![](https://img.shields.io/github/commit-activity/y/CJPLUK/cangjie.nvim)

#### Pawn

#### Syrox

- [ryro-hq/srx.nvim](https://github.com/ryro-hq/srx.nvim) ![](https://img.shields.io/github/stars/ryro-hq/srx.nvim) ![](https://img.shields.io/github/last-commit/ryro-hq/srx.nvim) ![](https://img.shields.io/github/commit-activity/y/ryro-hq/srx.nvim)

#### Revo

#### Jai

- [matteopolak/jacket.nvim](https://github.com/matteopolak/jacket.nvim) ![](https://img.shields.io/github/stars/matteopolak/jacket.nvim) ![](https://img.shields.io/github/last-commit/matteopolak/jacket.nvim) ![](https://img.shields.io/github/commit-activity/y/matteopolak/jacket.nvim)

#### T

- [lkurcak/t-lang.nvim](https://github.com/lkurcak/t-lang.nvim) ![](https://img.shields.io/github/stars/lkurcak/t-lang.nvim) ![](https://img.shields.io/github/last-commit/lkurcak/t-lang.nvim) ![](https://img.shields.io/github/commit-activity/y/lkurcak/t-lang.nvim)

#### Dream

- [dream-mindv2/dream.nvim](https://github.com/dream-mindv2/dream.nvim) ![](https://img.shields.io/github/stars/dream-mindv2/dream.nvim) ![](https://img.shields.io/github/last-commit/dream-mindv2/dream.nvim) ![](https://img.shields.io/github/commit-activity/y/dream-mindv2/dream.nvim)

#### Alder

- [tapegram/alder.nvim](https://github.com/tapegram/alder.nvim) ![](https://img.shields.io/github/stars/tapegram/alder.nvim) ![](https://img.shields.io/github/last-commit/tapegram/alder.nvim) ![](https://img.shields.io/github/commit-activity/y/tapegram/alder.nvim)

#### Jason

- [RayIci/jason.nvim](https://github.com/RayIci/jason.nvim) ![](https://img.shields.io/github/stars/RayIci/jason.nvim) ![](https://img.shields.io/github/last-commit/RayIci/jason.nvim) ![](https://img.shields.io/github/commit-activity/y/RayIci/jason.nvim)

#### Ant

- [ant-src/nvim-ant](https://github.com/ant-src/nvim-ant) ![](https://img.shields.io/github/stars/ant-src/nvim-ant) ![](https://img.shields.io/github/last-commit/ant-src/nvim-ant) ![](https://img.shields.io/github/commit-activity/y/ant-src/nvim-ant)

#### Symja

- [Nazar0360/symja.nvim](https://github.com/Nazar0360/symja.nvim) ![](https://img.shields.io/github/stars/Nazar0360/symja.nvim) ![](https://img.shields.io/github/last-commit/Nazar0360/symja.nvim) ![](https://img.shields.io/github/commit-activity/y/Nazar0360/symja.nvim)

#### Hylian

- [LinkNavi/hylian.nvim](https://github.com/LinkNavi/hylian.nvim) ![](https://img.shields.io/github/stars/LinkNavi/hylian.nvim) ![](https://img.shields.io/github/last-commit/LinkNavi/hylian.nvim) ![](https://img.shields.io/github/commit-activity/y/LinkNavi/hylian.nvim)

#### Midnight

- [taybart/midnight.nvim](https://github.com/taybart/midnight.nvim) ![](https://img.shields.io/github/stars/taybart/midnight.nvim) ![](https://img.shields.io/github/last-commit/taybart/midnight.nvim) ![](https://img.shields.io/github/commit-activity/y/taybart/midnight.nvim)

#### Kairo

#### OpenPPL

- [MrPoloGit/nvim-openppl](https://github.com/MrPoloGit/nvim-openppl) ![](https://img.shields.io/github/stars/MrPoloGit/nvim-openppl) ![](https://img.shields.io/github/last-commit/MrPoloGit/nvim-openppl) ![](https://img.shields.io/github/commit-activity/y/MrPoloGit/nvim-openppl)

#### Nextflow

- [godkin1211/nextflow.nvim](https://github.com/godkin1211/nextflow.nvim) ![](https://img.shields.io/github/stars/godkin1211/nextflow.nvim) ![](https://img.shields.io/github/last-commit/godkin1211/nextflow.nvim) ![](https://img.shields.io/github/commit-activity/y/godkin1211/nextflow.nvim)

#### Rhai

- [dexxiez/rhai.nvim](https://github.com/dexxiez/rhai.nvim) ![](https://img.shields.io/github/stars/dexxiez/rhai.nvim) ![](https://img.shields.io/github/last-commit/dexxiez/rhai.nvim) ![](https://img.shields.io/github/commit-activity/y/dexxiez/rhai.nvim)

#### Omelette

- [dennyabraham/omelette.nvim](https://github.com/dennyabraham/omelette.nvim) ![](https://img.shields.io/github/stars/dennyabraham/omelette.nvim) ![](https://img.shields.io/github/last-commit/dennyabraham/omelette.nvim) ![](https://img.shields.io/github/commit-activity/y/dennyabraham/omelette.nvim)

#### VerBose

- [thetrung/verbose.nvim](https://github.com/thetrung/verbose.nvim) ![](https://img.shields.io/github/stars/thetrung/verbose.nvim) ![](https://img.shields.io/github/last-commit/thetrung/verbose.nvim) ![](https://img.shields.io/github/commit-activity/y/thetrung/verbose.nvim)

#### Mond

- [benjaminjellis/mond.nvim](https://github.com/benjaminjellis/mond.nvim) ![](https://img.shields.io/github/stars/benjaminjellis/mond.nvim) ![](https://img.shields.io/github/last-commit/benjaminjellis/mond.nvim) ![](https://img.shields.io/github/commit-activity/y/benjaminjellis/mond.nvim)

#### Ruka

#### Wire

- [wire-lang/wire.nvim](https://github.com/wire-lang/wire.nvim) ![](https://img.shields.io/github/stars/wire-lang/wire.nvim) ![](https://img.shields.io/github/last-commit/wire-lang/wire.nvim) ![](https://img.shields.io/github/commit-activity/y/wire-lang/wire.nvim)

#### Dyno-IR

- [dyno-ir/dyno.nvim](https://github.com/dyno-ir/dyno.nvim) ![](https://img.shields.io/github/stars/dyno-ir/dyno.nvim) ![](https://img.shields.io/github/last-commit/dyno-ir/dyno.nvim) ![](https://img.shields.io/github/commit-activity/y/dyno-ir/dyno.nvim)

#### Lin

- [lin-community/lin.nvim](https://github.com/lin-community/lin.nvim) ![](https://img.shields.io/github/stars/lin-community/lin.nvim) ![](https://img.shields.io/github/last-commit/lin-community/lin.nvim) ![](https://img.shields.io/github/commit-activity/y/lin-community/lin.nvim)

#### Crust

#### Tandem

- [Unanimous-Inc/tandem.nvim](https://github.com/Unanimous-Inc/tandem.nvim) ![](https://img.shields.io/github/stars/Unanimous-Inc/tandem.nvim) ![](https://img.shields.io/github/last-commit/Unanimous-Inc/tandem.nvim) ![](https://img.shields.io/github/commit-activity/y/Unanimous-Inc/tandem.nvim)

#### Stim

- [kostaaaaaa/stim-preview.nvim](https://github.com/kostaaaaaa/stim-preview.nvim) ![](https://img.shields.io/github/stars/kostaaaaaa/stim-preview.nvim) ![](https://img.shields.io/github/last-commit/kostaaaaaa/stim-preview.nvim) ![](https://img.shields.io/github/commit-activity/y/kostaaaaaa/stim-preview.nvim)

#### Blood

- [shime/blood.nvim](https://github.com/shime/blood.nvim) ![](https://img.shields.io/github/stars/shime/blood.nvim) ![](https://img.shields.io/github/last-commit/shime/blood.nvim) ![](https://img.shields.io/github/commit-activity/y/shime/blood.nvim)
- [bteixeira691/blood.nvim](https://github.com/bteixeira691/blood.nvim) ![](https://img.shields.io/github/stars/bteixeira691/blood.nvim) ![](https://img.shields.io/github/last-commit/bteixeira691/blood.nvim) ![](https://img.shields.io/github/commit-activity/y/bteixeira691/blood.nvim)

#### Shiki

- [ks250206/shiki.nvim](https://github.com/ks250206/shiki.nvim) ![](https://img.shields.io/github/stars/ks250206/shiki.nvim) ![](https://img.shields.io/github/last-commit/ks250206/shiki.nvim) ![](https://img.shields.io/github/commit-activity/y/ks250206/shiki.nvim)

#### Kurz

- [kurz-lang/kurz.nvim](https://github.com/kurz-lang/kurz.nvim) ![](https://img.shields.io/github/stars/kurz-lang/kurz.nvim) ![](https://img.shields.io/github/last-commit/kurz-lang/kurz.nvim) ![](https://img.shields.io/github/commit-activity/y/kurz-lang/kurz.nvim)

#### ViewSpec

- [viewspec/viewspec.nvim](https://github.com/viewspec/viewspec.nvim) ![](https://img.shields.io/github/stars/viewspec/viewspec.nvim) ![](https://img.shields.io/github/last-commit/viewspec/viewspec.nvim) ![](https://img.shields.io/github/commit-activity/y/viewspec/viewspec.nvim)

## Competitive programming

- [dchinmay2/cphelper.nvim](https://github.com/dchinmay2/cphelper.nvim) ![](https://img.shields.io/github/stars/dchinmay2/cphelper.nvim) ![](https://img.shields.io/github/last-commit/dchinmay2/cphelper.nvim) ![](https://img.shields.io/github/commit-activity/y/dchinmay2/cphelper.nvim)
- [bogusdeck/codemap.nvim](https://github.com/bogusdeck/codemap.nvim) ![](https://img.shields.io/github/stars/bogusdeck/codemap.nvim) ![](https://img.shields.io/github/last-commit/bogusdeck/codemap.nvim) ![](https://img.shields.io/github/commit-activity/y/bogusdeck/codemap.nvim)
- [xeluxee/competitest.nvim](https://github.com/xeluxee/competitest.nvim) ![](https://img.shields.io/github/stars/xeluxee/competitest.nvim) ![](https://img.shields.io/github/last-commit/xeluxee/competitest.nvim) ![](https://img.shields.io/github/commit-activity/y/xeluxee/competitest.nvim)
- [xerbalind/dodona.nvim](https://github.com/xerbalind/dodona.nvim) ![](https://img.shields.io/github/stars/xerbalind/dodona.nvim) ![](https://img.shields.io/github/last-commit/xerbalind/dodona.nvim) ![](https://img.shields.io/github/commit-activity/y/xerbalind/dodona.nvim)
- [eash-d/CPHelper.nvim](https://github.com/eash-d/CPHelper.nvim) ![](https://img.shields.io/github/stars/eash-d/CPHelper.nvim) ![](https://img.shields.io/github/last-commit/eash-d/CPHelper.nvim) ![](https://img.shields.io/github/commit-activity/y/eash-d/CPHelper.nvim)
- [A7Lavinraj/assistant.nvim](https://github.com/A7Lavinraj/assistant.nvim) ![](https://img.shields.io/github/stars/A7Lavinraj/assistant.nvim) ![](https://img.shields.io/github/last-commit/A7Lavinraj/assistant.nvim) ![](https://img.shields.io/github/commit-activity/y/A7Lavinraj/assistant.nvim)
- [XXiaoA/cp.nvim](https://github.com/XXiaoA/cp.nvim) ![](https://img.shields.io/github/stars/XXiaoA/cp.nvim) ![](https://img.shields.io/github/last-commit/XXiaoA/cp.nvim) ![](https://img.shields.io/github/commit-activity/y/XXiaoA/cp.nvim)
- [DedsecKnight/dactl.nvim](https://github.com/DedsecKnight/dactl.nvim) ![](https://img.shields.io/github/stars/DedsecKnight/dactl.nvim) ![](https://img.shields.io/github/last-commit/DedsecKnight/dactl.nvim) ![](https://img.shields.io/github/commit-activity/y/DedsecKnight/dactl.nvim)
- [Z-xus/dsa_io.nvim](https://github.com/Z-xus/dsa_io.nvim) ![](https://img.shields.io/github/stars/Z-xus/dsa_io.nvim) ![](https://img.shields.io/github/last-commit/Z-xus/dsa_io.nvim) ![](https://img.shields.io/github/commit-activity/y/Z-xus/dsa_io.nvim)
- [regarager/cheesepizza.nvim](https://github.com/regarager/cheesepizza.nvim) ![](https://img.shields.io/github/stars/regarager/cheesepizza.nvim) ![](https://img.shields.io/github/last-commit/regarager/cheesepizza.nvim) ![](https://img.shields.io/github/commit-activity/y/regarager/cheesepizza.nvim)
- [simta1/cptools.nvim](https://github.com/simta1/cptools.nvim) ![](https://img.shields.io/github/stars/simta1/cptools.nvim) ![](https://img.shields.io/github/last-commit/simta1/cptools.nvim) ![](https://img.shields.io/github/commit-activity/y/simta1/cptools.nvim)
- [prerit714/cp.nvim](https://github.com/prerit714/cp.nvim) ![](https://img.shields.io/github/stars/prerit714/cp.nvim) ![](https://img.shields.io/github/last-commit/prerit714/cp.nvim) ![](https://img.shields.io/github/commit-activity/y/prerit714/cp.nvim)
- [ddl0620/cpmode.nvim](https://github.com/ddl0620/cpmode.nvim) ![](https://img.shields.io/github/stars/ddl0620/cpmode.nvim) ![](https://img.shields.io/github/last-commit/ddl0620/cpmode.nvim) ![](https://img.shields.io/github/commit-activity/y/ddl0620/cpmode.nvim)
- [shouryadixitisverycool/dmoj.nvim](https://github.com/shouryadixitisverycool/dmoj.nvim) ![](https://img.shields.io/github/stars/shouryadixitisverycool/dmoj.nvim) ![](https://img.shields.io/github/last-commit/shouryadixitisverycool/dmoj.nvim) ![](https://img.shields.io/github/commit-activity/y/shouryadixitisverycool/dmoj.nvim)
- [0xK4rim/FCPT.nvim](https://github.com/0xK4rim/FCPT.nvim) ![](https://img.shields.io/github/stars/0xK4rim/FCPT.nvim) ![](https://img.shields.io/github/last-commit/0xK4rim/FCPT.nvim) ![](https://img.shields.io/github/commit-activity/y/0xK4rim/FCPT.nvim)
- [FrancescoDerme/tuna.nvim](https://github.com/FrancescoDerme/tuna.nvim) ![](https://img.shields.io/github/stars/FrancescoDerme/tuna.nvim) ![](https://img.shields.io/github/last-commit/FrancescoDerme/tuna.nvim) ![](https://img.shields.io/github/commit-activity/y/FrancescoDerme/tuna.nvim)
- [brendonwang/cph.nvim](https://github.com/brendonwang/cph.nvim) ![](https://img.shields.io/github/stars/brendonwang/cph.nvim) ![](https://img.shields.io/github/last-commit/brendonwang/cph.nvim) ![](https://img.shields.io/github/commit-activity/y/brendonwang/cph.nvim)
- [3p5ilon/cprun.nvim](https://github.com/3p5ilon/cprun.nvim) ![](https://img.shields.io/github/stars/3p5ilon/cprun.nvim) ![](https://img.shields.io/github/last-commit/3p5ilon/cprun.nvim) ![](https://img.shields.io/github/commit-activity/y/3p5ilon/cprun.nvim)
- [mohaoz/fastolympiccoding-hook.nvim](https://github.com/mohaoz/fastolympiccoding-hook.nvim) ![](https://img.shields.io/github/stars/mohaoz/fastolympiccoding-hook.nvim) ![](https://img.shields.io/github/last-commit/mohaoz/fastolympiccoding-hook.nvim) ![](https://img.shields.io/github/commit-activity/y/mohaoz/fastolympiccoding-hook.nvim)
- [mohaoz/fastolympiccoding.nvim](https://github.com/mohaoz/fastolympiccoding.nvim) ![](https://img.shields.io/github/stars/mohaoz/fastolympiccoding.nvim) ![](https://img.shields.io/github/last-commit/mohaoz/fastolympiccoding.nvim) ![](https://img.shields.io/github/commit-activity/y/mohaoz/fastolympiccoding.nvim)
- [skrewbar/pretest.nvim](https://github.com/skrewbar/pretest.nvim) ![](https://img.shields.io/github/stars/skrewbar/pretest.nvim) ![](https://img.shields.io/github/last-commit/skrewbar/pretest.nvim) ![](https://img.shields.io/github/commit-activity/y/skrewbar/pretest.nvim)
- [brendonwang/parse.nvim](https://github.com/brendonwang/parse.nvim) ![](https://img.shields.io/github/stars/brendonwang/parse.nvim) ![](https://img.shields.io/github/last-commit/brendonwang/parse.nvim) ![](https://img.shields.io/github/commit-activity/y/brendonwang/parse.nvim)
- [hardikxk/cxp.nvim](https://github.com/hardikxk/cxp.nvim) ![](https://img.shields.io/github/stars/hardikxk/cxp.nvim) ![](https://img.shields.io/github/last-commit/hardikxk/cxp.nvim) ![](https://img.shields.io/github/commit-activity/y/hardikxk/cxp.nvim)
- [MihneaTeodorStoica/cph-ng.nvim](https://github.com/MihneaTeodorStoica/cph-ng.nvim) ![](https://img.shields.io/github/stars/MihneaTeodorStoica/cph-ng.nvim) ![](https://img.shields.io/github/last-commit/MihneaTeodorStoica/cph-ng.nvim) ![](https://img.shields.io/github/commit-activity/y/MihneaTeodorStoica/cph-ng.nvim)
- [glacerous/upsolve.nvim](https://github.com/glacerous/upsolve.nvim) ![](https://img.shields.io/github/stars/glacerous/upsolve.nvim) ![](https://img.shields.io/github/last-commit/glacerous/upsolve.nvim) ![](https://img.shields.io/github/commit-activity/y/glacerous/upsolve.nvim)
- [aditya-nv-06/nvim-cpp](https://github.com/aditya-nv-06/nvim-cpp) ![](https://img.shields.io/github/stars/aditya-nv-06/nvim-cpp) ![](https://img.shields.io/github/last-commit/aditya-nv-06/nvim-cpp) ![](https://img.shields.io/github/commit-activity/y/aditya-nv-06/nvim-cpp)
- [AlexanderTemp/ronin-code.nvim](https://github.com/AlexanderTemp/ronin-code.nvim) ![](https://img.shields.io/github/stars/AlexanderTemp/ronin-code.nvim) ![](https://img.shields.io/github/last-commit/AlexanderTemp/ronin-code.nvim) ![](https://img.shields.io/github/commit-activity/y/AlexanderTemp/ronin-code.nvim)
- [ZBXAPCY/ojtest.nvim](https://github.com/ZBXAPCY/ojtest.nvim) ![](https://img.shields.io/github/stars/ZBXAPCY/ojtest.nvim) ![](https://img.shields.io/github/last-commit/ZBXAPCY/ojtest.nvim) ![](https://img.shields.io/github/commit-activity/y/ZBXAPCY/ojtest.nvim)

### ACMOJ

- [Young-Lord/acmoj.nvim](https://github.com/Young-Lord/acmoj.nvim) ![](https://img.shields.io/github/stars/Young-Lord/acmoj.nvim) ![](https://img.shields.io/github/last-commit/Young-Lord/acmoj.nvim) ![](https://img.shields.io/github/commit-activity/y/Young-Lord/acmoj.nvim)

### Codeforces

- [khushimitr/lazycf.nvim](https://github.com/khushimitr/lazycf.nvim) ![](https://img.shields.io/github/stars/khushimitr/lazycf.nvim) ![](https://img.shields.io/github/last-commit/khushimitr/lazycf.nvim) ![](https://img.shields.io/github/commit-activity/y/khushimitr/lazycf.nvim)
- [didenamine/codeforcesparser.nvim](https://github.com/didenamine/codeforcesparser.nvim) ![](https://img.shields.io/github/stars/didenamine/codeforcesparser.nvim) ![](https://img.shields.io/github/last-commit/didenamine/codeforcesparser.nvim) ![](https://img.shields.io/github/commit-activity/y/didenamine/codeforcesparser.nvim)

### Project Euler

- [noahlias/projecteuler.nvim](https://github.com/noahlias/projecteuler.nvim) ![](https://img.shields.io/github/stars/noahlias/projecteuler.nvim) ![](https://img.shields.io/github/last-commit/noahlias/projecteuler.nvim) ![](https://img.shields.io/github/commit-activity/y/noahlias/projecteuler.nvim)

### Template

- [RChiangjif/nvim-template-center](https://github.com/RChiangjif/nvim-template-center) ![](https://img.shields.io/github/stars/RChiangjif/nvim-template-center) ![](https://img.shields.io/github/last-commit/RChiangjif/nvim-template-center) ![](https://img.shields.io/github/commit-activity/y/RChiangjif/nvim-template-center)
- [leezhengjing/template-practice.nvim](https://github.com/leezhengjing/template-practice.nvim) ![](https://img.shields.io/github/stars/leezhengjing/template-practice.nvim) ![](https://img.shields.io/github/last-commit/leezhengjing/template-practice.nvim) ![](https://img.shields.io/github/commit-activity/y/leezhengjing/template-practice.nvim)

## Computer science

- [sportshead/cie.nvim](https://github.com/sportshead/cie.nvim) ![](https://img.shields.io/github/stars/sportshead/cie.nvim) ![](https://img.shields.io/github/last-commit/sportshead/cie.nvim) ![](https://img.shields.io/github/commit-activity/y/sportshead/cie.nvim)
- [den-tanui/kata.nvim](https://github.com/den-tanui/kata.nvim) ![](https://img.shields.io/github/stars/den-tanui/kata.nvim) ![](https://img.shields.io/github/last-commit/den-tanui/kata.nvim) ![](https://img.shields.io/github/commit-activity/y/den-tanui/kata.nvim)
- [bemulima/codechuman.nvim](https://github.com/bemulima/codechuman.nvim) ![](https://img.shields.io/github/stars/bemulima/codechuman.nvim) ![](https://img.shields.io/github/last-commit/bemulima/codechuman.nvim) ![](https://img.shields.io/github/commit-activity/y/bemulima/codechuman.nvim)

### Machine learning

- [nabii-nguyenn213/deepml.nvim](https://github.com/nabii-nguyenn213/deepml.nvim) ![](https://img.shields.io/github/stars/nabii-nguyenn213/deepml.nvim) ![](https://img.shields.io/github/last-commit/nabii-nguyenn213/deepml.nvim) ![](https://img.shields.io/github/commit-activity/y/nabii-nguyenn213/deepml.nvim)

## Technical interviews

### LeetCode

- [dragfire/leetup.nvim](https://github.com/dragfire/leetup.nvim) ![](https://img.shields.io/github/stars/dragfire/leetup.nvim) ![](https://img.shields.io/github/last-commit/dragfire/leetup.nvim) ![](https://img.shields.io/github/commit-activity/y/dragfire/leetup.nvim)
- [kawre/leetcode.nvim](https://github.com/kawre/leetcode.nvim) ![](https://img.shields.io/github/stars/kawre/leetcode.nvim) ![](https://img.shields.io/github/last-commit/kawre/leetcode.nvim) ![](https://img.shields.io/github/commit-activity/y/kawre/leetcode.nvim)
- [cjon256/dsa.nvim](https://github.com/cjon256/dsa.nvim) ![](https://img.shields.io/github/stars/cjon256/dsa.nvim) ![](https://img.shields.io/github/last-commit/cjon256/dsa.nvim) ![](https://img.shields.io/github/commit-activity/y/cjon256/dsa.nvim)
- [ZicorXXIX/leetcode.nvim](https://github.com/ZicorXXIX/leetcode.nvim) ![](https://img.shields.io/github/stars/ZicorXXIX/leetcode.nvim) ![](https://img.shields.io/github/last-commit/ZicorXXIX/leetcode.nvim) ![](https://img.shields.io/github/commit-activity/y/ZicorXXIX/leetcode.nvim)
- [ludbarzs/leetcoder.nvim](https://github.com/ludbarzs/leetcoder.nvim) ![](https://img.shields.io/github/stars/ludbarzs/leetcoder.nvim) ![](https://img.shields.io/github/last-commit/ludbarzs/leetcoder.nvim) ![](https://img.shields.io/github/commit-activity/y/ludbarzs/leetcoder.nvim)
- [MuazTPM-YT/leetvim.nvim](https://github.com/MuazTPM-YT/leetvim.nvim) ![](https://img.shields.io/github/stars/MuazTPM-YT/leetvim.nvim) ![](https://img.shields.io/github/last-commit/MuazTPM-YT/leetvim.nvim) ![](https://img.shields.io/github/commit-activity/y/MuazTPM-YT/leetvim.nvim)
- [sh1zer/leet.nvim](https://github.com/sh1zer/leet.nvim) ![](https://img.shields.io/github/stars/sh1zer/leet.nvim) ![](https://img.shields.io/github/last-commit/sh1zer/leet.nvim) ![](https://img.shields.io/github/commit-activity/y/sh1zer/leet.nvim)
- [SCUTBrothers/leetcode-compat.nvim](https://github.com/SCUTBrothers/leetcode-compat.nvim) ![](https://img.shields.io/github/stars/SCUTBrothers/leetcode-compat.nvim) ![](https://img.shields.io/github/last-commit/SCUTBrothers/leetcode-compat.nvim) ![](https://img.shields.io/github/commit-activity/y/SCUTBrothers/leetcode-compat.nvim)
- [sidntrivedi/leetcode.nvim](https://github.com/sidntrivedi/leetcode.nvim) ![](https://img.shields.io/github/stars/sidntrivedi/leetcode.nvim) ![](https://img.shields.io/github/last-commit/sidntrivedi/leetcode.nvim) ![](https://img.shields.io/github/commit-activity/y/sidntrivedi/leetcode.nvim)
- [the-mayankjha/fkleet.nvim](https://github.com/the-mayankjha/fkleet.nvim) ![](https://img.shields.io/github/stars/the-mayankjha/fkleet.nvim) ![](https://img.shields.io/github/last-commit/the-mayankjha/fkleet.nvim) ![](https://img.shields.io/github/commit-activity/y/the-mayankjha/fkleet.nvim)
- [JoNelson98/godojo.nvim](https://github.com/JoNelson98/godojo.nvim) ![](https://img.shields.io/github/stars/JoNelson98/godojo.nvim) ![](https://img.shields.io/github/last-commit/JoNelson98/godojo.nvim) ![](https://img.shields.io/github/commit-activity/y/JoNelson98/godojo.nvim)
- [urwrstkn8mare/meatcode.nvim](https://github.com/urwrstkn8mare/meatcode.nvim) ![](https://img.shields.io/github/stars/urwrstkn8mare/meatcode.nvim) ![](https://img.shields.io/github/last-commit/urwrstkn8mare/meatcode.nvim) ![](https://img.shields.io/github/commit-activity/y/urwrstkn8mare/meatcode.nvim)
- [ku7nal/unemployment.nvim](https://github.com/ku7nal/unemployment.nvim) ![](https://img.shields.io/github/stars/ku7nal/unemployment.nvim) ![](https://img.shields.io/github/last-commit/ku7nal/unemployment.nvim) ![](https://img.shields.io/github/commit-activity/y/ku7nal/unemployment.nvim)
- [wissamsu/SqlLeet.nvim](https://github.com/wissamsu/SqlLeet.nvim) ![](https://img.shields.io/github/stars/wissamsu/SqlLeet.nvim) ![](https://img.shields.io/github/last-commit/wissamsu/SqlLeet.nvim) ![](https://img.shields.io/github/commit-activity/y/wissamsu/SqlLeet.nvim)

### AtCoder

- [goropikari/online-judge.nvim](https://github.com/goropikari/online-judge.nvim) ![](https://img.shields.io/github/stars/goropikari/online-judge.nvim) ![](https://img.shields.io/github/last-commit/goropikari/online-judge.nvim) ![](https://img.shields.io/github/commit-activity/y/goropikari/online-judge.nvim)

### Codeforces

### Codewars

- [prosk-sudo/codewars.nvim](https://github.com/prosk-sudo/codewars.nvim) ![](https://img.shields.io/github/stars/prosk-sudo/codewars.nvim) ![](https://img.shields.io/github/last-commit/prosk-sudo/codewars.nvim) ![](https://img.shields.io/github/commit-activity/y/prosk-sudo/codewars.nvim)

### exercism

- [2KAbhishek/exercism.nvim](https://github.com/2KAbhishek/exercism.nvim) ![](https://img.shields.io/github/stars/2KAbhishek/exercism.nvim) ![](https://img.shields.io/github/last-commit/2KAbhishek/exercism.nvim) ![](https://img.shields.io/github/commit-activity/y/2KAbhishek/exercism.nvim)

### Advent of code

- [csessh/aoc.nvim](https://github.com/csessh/aoc.nvim) ![](https://img.shields.io/github/stars/csessh/aoc.nvim) ![](https://img.shields.io/github/last-commit/csessh/aoc.nvim) ![](https://img.shields.io/github/commit-activity/y/csessh/aoc.nvim)
- [migmoog/aoc.nvim](https://github.com/migmoog/aoc.nvim) ![](https://img.shields.io/github/stars/migmoog/aoc.nvim) ![](https://img.shields.io/github/last-commit/migmoog/aoc.nvim) ![](https://img.shields.io/github/commit-activity/y/migmoog/aoc.nvim)

## Configuration

- [Dronakurl/injectme.nvim](https://github.com/Dronakurl/injectme.nvim) ![](https://img.shields.io/github/stars/Dronakurl/injectme.nvim) ![](https://img.shields.io/github/last-commit/Dronakurl/injectme.nvim) ![](https://img.shields.io/github/commit-activity/y/Dronakurl/injectme.nvim)

### School

### 42

- [Diogo-ss/42-C-Formatter.nvim](https://github.com/Diogo-ss/42-C-Formatter.nvim) ![](https://img.shields.io/github/stars/Diogo-ss/42-C-Formatter.nvim) ![](https://img.shields.io/github/last-commit/Diogo-ss/42-C-Formatter.nvim) ![](https://img.shields.io/github/commit-activity/y/Diogo-ss/42-C-Formatter.nvim)
- [gabref/cformat42.nvim](https://github.com/gabref/cformat42.nvim) ![](https://img.shields.io/github/stars/gabref/cformat42.nvim) ![](https://img.shields.io/github/last-commit/gabref/cformat42.nvim) ![](https://img.shields.io/github/commit-activity/y/gabref/cformat42.nvim)
- [tigran-sargsyan-w/nvim-42-format](https://github.com/tigran-sargsyan-w/nvim-42-format) ![](https://img.shields.io/github/stars/tigran-sargsyan-w/nvim-42-format) ![](https://img.shields.io/github/last-commit/tigran-sargsyan-w/nvim-42-format) ![](https://img.shields.io/github/commit-activity/y/tigran-sargsyan-w/nvim-42-format)
- [tigran-sargsyan-w/42-header.nvim](https://github.com/tigran-sargsyan-w/42-header.nvim) ![](https://img.shields.io/github/stars/tigran-sargsyan-w/42-header.nvim) ![](https://img.shields.io/github/last-commit/tigran-sargsyan-w/42-header.nvim) ![](https://img.shields.io/github/commit-activity/y/tigran-sargsyan-w/42-header.nvim)
- [hardyrafael17/norminette42.nvim](https://github.com/hardyrafael17/norminette42.nvim) ![](https://img.shields.io/github/stars/hardyrafael17/norminette42.nvim) ![](https://img.shields.io/github/last-commit/hardyrafael17/norminette42.nvim) ![](https://img.shields.io/github/commit-activity/y/hardyrafael17/norminette42.nvim)

### Epitech

- [YetAnotherMechanicusEnjoyer/epitechlsp.nvim](https://github.com/YetAnotherMechanicusEnjoyer/epitechlsp.nvim) ![](https://img.shields.io/github/stars/YetAnotherMechanicusEnjoyer/epitechlsp.nvim) ![](https://img.shields.io/github/last-commit/YetAnotherMechanicusEnjoyer/epitechlsp.nvim) ![](https://img.shields.io/github/commit-activity/y/YetAnotherMechanicusEnjoyer/epitechlsp.nvim)
- [cempack/epitech.nvim](https://github.com/cempack/epitech.nvim) ![](https://img.shields.io/github/stars/cempack/epitech.nvim) ![](https://img.shields.io/github/last-commit/cempack/epitech.nvim) ![](https://img.shields.io/github/commit-activity/y/cempack/epitech.nvim)
