# Table of Contents

<!-- toc -->

- [C/C++](#cc)
  - [Snippet](#snippet)
  - [Struct layout](#struct-layout)
  - [Syntax](#syntax)
  - [Macro](#macro)
  - [function](#function)
  - [Compile](#compile)
    - [insight](#insight)
    - [elf](#elf)
    - [MSVC](#msvc)
  - [Implement](#implement)
    - [Clang](#clang)
    - [GCC](#gcc)
  - [LSP](#lsp)
  - [Formatter](#formatter)
  - [Linter](#linter)
  - [Comment](#comment)
  - [Makefile](#makefile)
  - [Test](#test)
    - [GoogleTest](#googletest)
  - [Stress test](#stress-test)
  - [Line count](#line-count)
  - [CMake](#cmake)
  - [Library Manager](#library-manager)
  - [CTest](#ctest)
  - [Debug](#debug)
  - [REPL](#repl)
  - [Completion](#completion)
  - [LLDB](#lldb)
  - [LLVM](#llvm)
  - [LLM](#llm)
  - [Disassemble](#disassemble)
  - [Cscope](#cscope)
  - [Doxygen](#doxygen)
  - [Valgrind](#valgrind)
  - [OpenMP](#openmp)
  - [Header](#header)
    - [include](#include)
  - [Qt](#qt)
- [Arduino](#arduino)
- [PlatformIO](#platformio)
- [ASM](#asm)
- [Linux kernel development](#linux-kernel-development)
- [Norminette](#norminette)

<!-- tocstop -->

## C/C++

- [Badhi/nvim-treesitter-cpp-tools](https://github.com/Badhi/nvim-treesitter-cpp-tools) ![](https://img.shields.io/github/stars/Badhi/nvim-treesitter-cpp-tools) ![](https://img.shields.io/github/last-commit/Badhi/nvim-treesitter-cpp-tools) ![](https://img.shields.io/github/commit-activity/y/Badhi/nvim-treesitter-cpp-tools)
- [jakemason/ouroboros.nvim](https://github.com/jakemason/ouroboros.nvim) ![](https://img.shields.io/github/stars/jakemason/ouroboros.nvim) ![](https://img.shields.io/github/last-commit/jakemason/ouroboros.nvim) ![](https://img.shields.io/github/commit-activity/y/jakemason/ouroboros.nvim)
- [dchinmay2/clangd_extensions.nvim](https://github.com/dchinmay2/clangd_extensions.nvim) ![](https://img.shields.io/github/stars/dchinmay2/clangd_extensions.nvim) ![](https://img.shields.io/github/last-commit/dchinmay2/clangd_extensions.nvim) ![](https://img.shields.io/github/commit-activity/y/dchinmay2/clangd_extensions.nvim)
- [ranjithshegde/ccls.nvim](https://github.com/ranjithshegde/ccls.nvim) ![](https://img.shields.io/github/stars/ranjithshegde/ccls.nvim) ![](https://img.shields.io/github/last-commit/ranjithshegde/ccls.nvim) ![](https://img.shields.io/github/commit-activity/y/ranjithshegde/ccls.nvim)
- [strptrk/clangwarningparser.nvim](https://github.com/strptrk/clangwarningparser.nvim) ![](https://img.shields.io/github/stars/strptrk/clangwarningparser.nvim) ![](https://img.shields.io/github/last-commit/strptrk/clangwarningparser.nvim) ![](https://img.shields.io/github/commit-activity/y/strptrk/clangwarningparser.nvim)
- [Kohirus/cppassist.nvim](https://github.com/Kohirus/cppassist.nvim) ![](https://img.shields.io/github/stars/Kohirus/cppassist.nvim) ![](https://img.shields.io/github/last-commit/Kohirus/cppassist.nvim) ![](https://img.shields.io/github/commit-activity/y/Kohirus/cppassist.nvim)
- [madskjeldgaard/cppman.nvim](https://github.com/madskjeldgaard/cppman.nvim) ![](https://img.shields.io/github/stars/madskjeldgaard/cppman.nvim) ![](https://img.shields.io/github/last-commit/madskjeldgaard/cppman.nvim) ![](https://img.shields.io/github/commit-activity/y/madskjeldgaard/cppman.nvim)
- [Cartogy/cproj.nvim](https://github.com/Cartogy/cproj.nvim) ![](https://img.shields.io/github/stars/Cartogy/cproj.nvim) ![](https://img.shields.io/github/last-commit/Cartogy/cproj.nvim) ![](https://img.shields.io/github/commit-activity/y/Cartogy/cproj.nvim)
- [segoon/telescope-cc.nvim](https://github.com/segoon/telescope-cc.nvim) ![](https://img.shields.io/github/stars/segoon/telescope-cc.nvim) ![](https://img.shields.io/github/last-commit/segoon/telescope-cc.nvim) ![](https://img.shields.io/github/commit-activity/y/segoon/telescope-cc.nvim)
- [ii14/nvim-ts-docgen](https://github.com/ii14/nvim-ts-docgen) ![](https://img.shields.io/github/stars/ii14/nvim-ts-docgen) ![](https://img.shields.io/github/last-commit/ii14/nvim-ts-docgen) ![](https://img.shields.io/github/commit-activity/y/ii14/nvim-ts-docgen)
- [amikai/cscope.nvim](https://github.com/amikai/cscope.nvim) ![](https://img.shields.io/github/stars/amikai/cscope.nvim) ![](https://img.shields.io/github/last-commit/amikai/cscope.nvim) ![](https://img.shields.io/github/commit-activity/y/amikai/cscope.nvim)
- [PatWie/include-guard.nvim](https://github.com/PatWie/include-guard.nvim) ![](https://img.shields.io/github/stars/PatWie/include-guard.nvim) ![](https://img.shields.io/github/last-commit/PatWie/include-guard.nvim) ![](https://img.shields.io/github/commit-activity/y/PatWie/include-guard.nvim)
- [paddywz/doxycpp.nvim](https://github.com/paddywz/doxycpp.nvim) ![](https://img.shields.io/github/stars/paddywz/doxycpp.nvim) ![](https://img.shields.io/github/last-commit/paddywz/doxycpp.nvim) ![](https://img.shields.io/github/commit-activity/y/paddywz/doxycpp.nvim)
- [liaozixin/nvim-cpptools](https://github.com/liaozixin/nvim-cpptools) ![](https://img.shields.io/github/stars/liaozixin/nvim-cpptools) ![](https://img.shields.io/github/last-commit/liaozixin/nvim-cpptools) ![](https://img.shields.io/github/commit-activity/y/liaozixin/nvim-cpptools)
- [Xertes0/cppdoc.nvim](https://github.com/Xertes0/cppdoc.nvim) ![](https://img.shields.io/github/stars/Xertes0/cppdoc.nvim) ![](https://img.shields.io/github/last-commit/Xertes0/cppdoc.nvim) ![](https://img.shields.io/github/commit-activity/y/Xertes0/cppdoc.nvim)
- [Hoffs/omnisharp-extended-lsp.nvim](https://github.com/Hoffs/omnisharp-extended-lsp.nvim) ![](https://img.shields.io/github/stars/Hoffs/omnisharp-extended-lsp.nvim) ![](https://img.shields.io/github/last-commit/Hoffs/omnisharp-extended-lsp.nvim) ![](https://img.shields.io/github/commit-activity/y/Hoffs/omnisharp-extended-lsp.nvim)
- [rossjaywill/insights.nvim](https://github.com/rossjaywill/insights.nvim) ![](https://img.shields.io/github/stars/rossjaywill/insights.nvim) ![](https://img.shields.io/github/last-commit/rossjaywill/insights.nvim) ![](https://img.shields.io/github/commit-activity/y/rossjaywill/insights.nvim)
- [Dr-42/builder_cpp.nvim](https://github.com/Dr-42/builder_cpp.nvim) ![](https://img.shields.io/github/stars/Dr-42/builder_cpp.nvim) ![](https://img.shields.io/github/last-commit/Dr-42/builder_cpp.nvim) ![](https://img.shields.io/github/commit-activity/y/Dr-42/builder_cpp.nvim)
- [skuzniar/cppgen.nvim](https://github.com/skuzniar/cppgen.nvim) ![](https://img.shields.io/github/stars/skuzniar/cppgen.nvim) ![](https://img.shields.io/github/last-commit/skuzniar/cppgen.nvim) ![](https://img.shields.io/github/commit-activity/y/skuzniar/cppgen.nvim)
- [ankit02327/nvim-cpp-setup](https://github.com/ankit02327/nvim-cpp-setup) ![](https://img.shields.io/github/stars/ankit02327/nvim-cpp-setup) ![](https://img.shields.io/github/last-commit/ankit02327/nvim-cpp-setup) ![](https://img.shields.io/github/commit-activity/y/ankit02327/nvim-cpp-setup)
- [prerit714/suno.nvim](https://github.com/prerit714/suno.nvim) ![](https://img.shields.io/github/stars/prerit714/suno.nvim) ![](https://img.shields.io/github/last-commit/prerit714/suno.nvim) ![](https://img.shields.io/github/commit-activity/y/prerit714/suno.nvim)
- [simonwinther/cppman.nvim](https://github.com/simonwinther/cppman.nvim) ![](https://img.shields.io/github/stars/simonwinther/cppman.nvim) ![](https://img.shields.io/github/last-commit/simonwinther/cppman.nvim) ![](https://img.shields.io/github/commit-activity/y/simonwinther/cppman.nvim)
- [K5087/cfcc.nvim](https://github.com/K5087/cfcc.nvim) ![](https://img.shields.io/github/stars/K5087/cfcc.nvim) ![](https://img.shields.io/github/last-commit/K5087/cfcc.nvim) ![](https://img.shields.io/github/commit-activity/y/K5087/cfcc.nvim)
- [1KoT1/cpp-tools.nvim](https://github.com/1KoT1/cpp-tools.nvim) ![](https://img.shields.io/github/stars/1KoT1/cpp-tools.nvim) ![](https://img.shields.io/github/last-commit/1KoT1/cpp-tools.nvim) ![](https://img.shields.io/github/commit-activity/y/1KoT1/cpp-tools.nvim)
- [AlexAlexBabarika/learncpp.nvim](https://github.com/AlexAlexBabarika/learncpp.nvim) ![](https://img.shields.io/github/stars/AlexAlexBabarika/learncpp.nvim) ![](https://img.shields.io/github/last-commit/AlexAlexBabarika/learncpp.nvim) ![](https://img.shields.io/github/commit-activity/y/AlexAlexBabarika/learncpp.nvim)

### Project Scaffolding

- [martuscellifaria/ahoic.nvim](https://github.com/martuscellifaria/ahoic.nvim) ![](https://img.shields.io/github/stars/martuscellifaria/ahoic.nvim) ![](https://img.shields.io/github/last-commit/martuscellifaria/ahoic.nvim) ![](https://img.shields.io/github/commit-activity/y/martuscellifaria/ahoic.nvim)

### Snippet

- [goldstac/loadstringfile.nvim](https://github.com/goldstac/loadstringfile.nvim) ![](https://img.shields.io/github/stars/goldstac/loadstringfile.nvim) ![](https://img.shields.io/github/last-commit/goldstac/loadstringfile.nvim) ![](https://img.shields.io/github/commit-activity/y/goldstac/loadstringfile.nvim)
- [goldstac/writestringfile.nvim](https://github.com/goldstac/writestringfile.nvim) ![](https://img.shields.io/github/stars/goldstac/writestringfile.nvim) ![](https://img.shields.io/github/last-commit/goldstac/writestringfile.nvim) ![](https://img.shields.io/github/commit-activity/y/goldstac/writestringfile.nvim)
- [goldstac/createstringfile.nvim](https://github.com/goldstac/createstringfile.nvim) ![](https://img.shields.io/github/stars/goldstac/createstringfile.nvim) ![](https://img.shields.io/github/last-commit/goldstac/createstringfile.nvim) ![](https://img.shields.io/github/commit-activity/y/goldstac/createstringfile.nvim)
- [brendonwang/yoink.nvim](https://github.com/brendonwang/yoink.nvim) ![](https://img.shields.io/github/stars/brendonwang/yoink.nvim) ![](https://img.shields.io/github/last-commit/brendonwang/yoink.nvim) ![](https://img.shields.io/github/commit-activity/y/brendonwang/yoink.nvim)

### Struct layout

- [moosch/structlens.nvim](https://github.com/moosch/structlens.nvim) ![](https://img.shields.io/github/stars/moosch/structlens.nvim) ![](https://img.shields.io/github/last-commit/moosch/structlens.nvim) ![](https://img.shields.io/github/commit-activity/y/moosch/structlens.nvim)

### Syntax

- [RyanBlaney/syntax-tract.nvim](https://github.com/RyanBlaney/syntax-tract.nvim) ![](https://img.shields.io/github/stars/RyanBlaney/syntax-tract.nvim) ![](https://img.shields.io/github/last-commit/RyanBlaney/syntax-tract.nvim) ![](https://img.shields.io/github/commit-activity/y/RyanBlaney/syntax-tract.nvim)

### Macro

- [sciccolella/cmacro.nvim](https://github.com/sciccolella/cmacro.nvim) ![](https://img.shields.io/github/stars/sciccolella/cmacro.nvim) ![](https://img.shields.io/github/last-commit/sciccolella/cmacro.nvim) ![](https://img.shields.io/github/commit-activity/y/sciccolella/cmacro.nvim)
- [karnull/ifdef.nvim](https://github.com/karnull/ifdef.nvim) ![](https://img.shields.io/github/stars/karnull/ifdef.nvim) ![](https://img.shields.io/github/last-commit/karnull/ifdef.nvim) ![](https://img.shields.io/github/commit-activity/y/karnull/ifdef.nvim)

### function

- [willtrojniak/flipp.nvim](https://github.com/willtrojniak/flipp.nvim) ![](https://img.shields.io/github/stars/willtrojniak/flipp.nvim) ![](https://img.shields.io/github/last-commit/willtrojniak/flipp.nvim) ![](https://img.shields.io/github/commit-activity/y/willtrojniak/flipp.nvim)

### Compile

- [lliuaotian/compile.nvim](https://github.com/lliuaotian/compile.nvim) ![](https://img.shields.io/github/stars/lliuaotian/compile.nvim) ![](https://img.shields.io/github/last-commit/lliuaotian/compile.nvim) ![](https://img.shields.io/github/commit-activity/y/lliuaotian/compile.nvim)
- [voldemort401/cmpile.nvim](https://github.com/voldemort401/cmpile.nvim) ![](https://img.shields.io/github/stars/voldemort401/cmpile.nvim) ![](https://img.shields.io/github/last-commit/voldemort401/cmpile.nvim) ![](https://img.shields.io/github/commit-activity/y/voldemort401/cmpile.nvim)
- [vinay360/cprunner.nvim](https://github.com/vinay360/cprunner.nvim) ![](https://img.shields.io/github/stars/vinay360/cprunner.nvim) ![](https://img.shields.io/github/last-commit/vinay360/cprunner.nvim) ![](https://img.shields.io/github/commit-activity/y/vinay360/cprunner.nvim)
- [michael-duren/neo-c.nvim](https://github.com/michael-duren/neo-c.nvim) ![](https://img.shields.io/github/stars/michael-duren/neo-c.nvim) ![](https://img.shields.io/github/last-commit/michael-duren/neo-c.nvim) ![](https://img.shields.io/github/commit-activity/y/michael-duren/neo-c.nvim)
- [chupacker/cpprunner.nvim](https://github.com/chupacker/cpprunner.nvim) ![](https://img.shields.io/github/stars/chupacker/cpprunner.nvim) ![](https://img.shields.io/github/last-commit/chupacker/cpprunner.nvim) ![](https://img.shields.io/github/commit-activity/y/chupacker/cpprunner.nvim)
- [urtzienriquez/build.nvim](https://github.com/urtzienriquez/build.nvim) ![](https://img.shields.io/github/stars/urtzienriquez/build.nvim) ![](https://img.shields.io/github/last-commit/urtzienriquez/build.nvim) ![](https://img.shields.io/github/commit-activity/y/urtzienriquez/build.nvim)
- [soulz3r/yap.nvim](https://github.com/soulz3r/yap.nvim) ![](https://img.shields.io/github/stars/soulz3r/yap.nvim) ![](https://img.shields.io/github/last-commit/soulz3r/yap.nvim) ![](https://img.shields.io/github/commit-activity/y/soulz3r/yap.nvim)

#### insight

- [Freed-Wu/cppinsights.nvim](https://github.com/Freed-Wu/cppinsights.nvim) ![](https://img.shields.io/github/stars/Freed-Wu/cppinsights.nvim) ![](https://img.shields.io/github/last-commit/Freed-Wu/cppinsights.nvim) ![](https://img.shields.io/github/commit-activity/y/Freed-Wu/cppinsights.nvim)
- [J-Cowsert/classlayout.nvim](https://github.com/J-Cowsert/classlayout.nvim) ![](https://img.shields.io/github/stars/J-Cowsert/classlayout.nvim) ![](https://img.shields.io/github/last-commit/J-Cowsert/classlayout.nvim) ![](https://img.shields.io/github/commit-activity/y/J-Cowsert/classlayout.nvim)
  - [phpvoid/memlay.nvim](https://github.com/phpvoid/memlay.nvim) ![](https://img.shields.io/github/stars/phpvoid/memlay.nvim) ![](https://img.shields.io/github/last-commit/phpvoid/memlay.nvim) ![](https://img.shields.io/github/commit-activity/y/phpvoid/memlay.nvim)
- [evancodes10/bitfield.nvim](https://github.com/evancodes10/bitfield.nvim) ![](https://img.shields.io/github/stars/evancodes10/bitfield.nvim) ![](https://img.shields.io/github/last-commit/evancodes10/bitfield.nvim) ![](https://img.shields.io/github/commit-activity/y/evancodes10/bitfield.nvim)

#### elf

- [JonTheBurger/nvim-elf-file](https://github.com/JonTheBurger/nvim-elf-file) ![](https://img.shields.io/github/stars/JonTheBurger/nvim-elf-file) ![](https://img.shields.io/github/last-commit/JonTheBurger/nvim-elf-file) ![](https://img.shields.io/github/commit-activity/y/JonTheBurger/nvim-elf-file)
- [aubrax/bin.nvim](https://github.com/aubrax/bin.nvim) ![](https://img.shields.io/github/stars/aubrax/bin.nvim) ![](https://img.shields.io/github/last-commit/aubrax/bin.nvim) ![](https://img.shields.io/github/commit-activity/y/aubrax/bin.nvim)

#### MSVC

- [ptquang2000/nvim-msvc](https://github.com/ptquang2000/nvim-msvc) ![](https://img.shields.io/github/stars/ptquang2000/nvim-msvc) ![](https://img.shields.io/github/last-commit/ptquang2000/nvim-msvc) ![](https://img.shields.io/github/commit-activity/y/ptquang2000/nvim-msvc)
- [max-wolf-cpp/neo-build.nvim](https://github.com/max-wolf-cpp/neo-build.nvim) ![](https://img.shields.io/github/stars/max-wolf-cpp/neo-build.nvim) ![](https://img.shields.io/github/last-commit/max-wolf-cpp/neo-build.nvim) ![](https://img.shields.io/github/commit-activity/y/max-wolf-cpp/neo-build.nvim)
- [Ov3rCl0ckd/race-convertor.nvim](https://github.com/Ov3rCl0ckd/race-convertor.nvim) ![](https://img.shields.io/github/stars/Ov3rCl0ckd/race-convertor.nvim) ![](https://img.shields.io/github/last-commit/Ov3rCl0ckd/race-convertor.nvim) ![](https://img.shields.io/github/commit-activity/y/Ov3rCl0ckd/race-convertor.nvim)

### Implement

- [DanielMSussman/simpleCppTreesitterTools.nvim](https://github.com/DanielMSussman/simpleCppTreesitterTools.nvim) ![](https://img.shields.io/github/stars/DanielMSussman/simpleCppTreesitterTools.nvim) ![](https://img.shields.io/github/last-commit/DanielMSussman/simpleCppTreesitterTools.nvim) ![](https://img.shields.io/github/commit-activity/y/DanielMSussman/simpleCppTreesitterTools.nvim)
- [sektant1/clanger.nvim](https://github.com/sektant1/clanger.nvim) ![](https://img.shields.io/github/stars/sektant1/clanger.nvim) ![](https://img.shields.io/github/last-commit/sektant1/clanger.nvim) ![](https://img.shields.io/github/commit-activity/y/sektant1/clanger.nvim)
- [mrakotos/cpp_stub.nvim](https://github.com/mrakotos/cpp_stub.nvim) ![](https://img.shields.io/github/stars/mrakotos/cpp_stub.nvim) ![](https://img.shields.io/github/last-commit/mrakotos/cpp_stub.nvim) ![](https://img.shields.io/github/commit-activity/y/mrakotos/cpp_stub.nvim)
- [aahuinink/effen.nvim](https://github.com/aahuinink/effen.nvim) ![](https://img.shields.io/github/stars/aahuinink/effen.nvim) ![](https://img.shields.io/github/last-commit/aahuinink/effen.nvim) ![](https://img.shields.io/github/commit-activity/y/aahuinink/effen.nvim)

#### Clang

- [leosmaia21/gcompilecommands.nvim](https://github.com/leosmaia21/gcompilecommands.nvim) ![](https://img.shields.io/github/stars/leosmaia21/gcompilecommands.nvim) ![](https://img.shields.io/github/last-commit/leosmaia21/gcompilecommands.nvim) ![](https://img.shields.io/github/commit-activity/y/leosmaia21/gcompilecommands.nvim)
- [Fildo7525/reloader.nvim](https://github.com/Fildo7525/reloader.nvim) ![](https://img.shields.io/github/stars/Fildo7525/reloader.nvim) ![](https://img.shields.io/github/last-commit/Fildo7525/reloader.nvim) ![](https://img.shields.io/github/commit-activity/y/Fildo7525/reloader.nvim)
- [shadowchiki/nvim-cpp-tools](https://github.com/shadowchiki/nvim-cpp-tools) ![](https://img.shields.io/github/stars/shadowchiki/nvim-cpp-tools) ![](https://img.shields.io/github/last-commit/shadowchiki/nvim-cpp-tools) ![](https://img.shields.io/github/commit-activity/y/shadowchiki/nvim-cpp-tools)
- [troyliu0105/cmantc.nvim](https://github.com/troyliu0105/cmantc.nvim) ![](https://img.shields.io/github/stars/troyliu0105/cmantc.nvim) ![](https://img.shields.io/github/last-commit/troyliu0105/cmantc.nvim) ![](https://img.shields.io/github/commit-activity/y/troyliu0105/cmantc.nvim)

#### GCC

- [eoBattisti/proj-autocrun.nvim](https://github.com/eoBattisti/proj-autocrun.nvim) ![](https://img.shields.io/github/stars/eoBattisti/proj-autocrun.nvim) ![](https://img.shields.io/github/last-commit/eoBattisti/proj-autocrun.nvim) ![](https://img.shields.io/github/commit-activity/y/eoBattisti/proj-autocrun.nvim)

### LSP

- [jamespeilunli/nvim-flatbuffers](https://github.com/jamespeilunli/nvim-flatbuffers) ![](https://img.shields.io/github/stars/jamespeilunli/nvim-flatbuffers) ![](https://img.shields.io/github/last-commit/jamespeilunli/nvim-flatbuffers) ![](https://img.shields.io/github/commit-activity/y/jamespeilunli/nvim-flatbuffers)
- [adamatom/clangd-db-picker.nvim](https://github.com/adamatom/clangd-db-picker.nvim) ![](https://img.shields.io/github/stars/adamatom/clangd-db-picker.nvim) ![](https://img.shields.io/github/last-commit/adamatom/clangd-db-picker.nvim) ![](https://img.shields.io/github/commit-activity/y/adamatom/clangd-db-picker.nvim)
- [sr-tream/clangd-preamble.nvim](https://github.com/sr-tream/clangd-preamble.nvim) ![](https://img.shields.io/github/stars/sr-tream/clangd-preamble.nvim) ![](https://img.shields.io/github/last-commit/sr-tream/clangd-preamble.nvim) ![](https://img.shields.io/github/commit-activity/y/sr-tream/clangd-preamble.nvim)
- [modulomedito/rookie_c.nvim](https://github.com/modulomedito/rookie_c.nvim) ![](https://img.shields.io/github/stars/modulomedito/rookie_c.nvim) ![](https://img.shields.io/github/last-commit/modulomedito/rookie_c.nvim) ![](https://img.shields.io/github/commit-activity/y/modulomedito/rookie_c.nvim)
- [chodak166/clangd-container.nvim](https://github.com/chodak166/clangd-container.nvim) ![](https://img.shields.io/github/stars/chodak166/clangd-container.nvim) ![](https://img.shields.io/github/last-commit/chodak166/clangd-container.nvim) ![](https://img.shields.io/github/commit-activity/y/chodak166/clangd-container.nvim)
- [daopctn/CcGen.nvim](https://github.com/daopctn/CcGen.nvim) ![](https://img.shields.io/github/stars/daopctn/CcGen.nvim) ![](https://img.shields.io/github/last-commit/daopctn/CcGen.nvim) ![](https://img.shields.io/github/commit-activity/y/daopctn/CcGen.nvim)
- [IstiCusi/Clective.nvim](https://github.com/IstiCusi/Clective.nvim) ![](https://img.shields.io/github/stars/IstiCusi/Clective.nvim) ![](https://img.shields.io/github/last-commit/IstiCusi/Clective.nvim) ![](https://img.shields.io/github/commit-activity/y/IstiCusi/Clective.nvim)
- [croquemadame/openfoam.nvim](https://github.com/croquemadame/openfoam.nvim) ![](https://img.shields.io/github/stars/croquemadame/openfoam.nvim) ![](https://img.shields.io/github/last-commit/croquemadame/openfoam.nvim) ![](https://img.shields.io/github/commit-activity/y/croquemadame/openfoam.nvim)

### Formatter

- [marcosantos98/clang-format.nvim](https://github.com/marcosantos98/clang-format.nvim) ![](https://img.shields.io/github/stars/marcosantos98/clang-format.nvim) ![](https://img.shields.io/github/last-commit/marcosantos98/clang-format.nvim) ![](https://img.shields.io/github/commit-activity/y/marcosantos98/clang-format.nvim)
- [segfault-survivor/nvim-cpp-live](https://github.com/segfault-survivor/nvim-cpp-live) ![](https://img.shields.io/github/stars/segfault-survivor/nvim-cpp-live) ![](https://img.shields.io/github/last-commit/segfault-survivor/nvim-cpp-live) ![](https://img.shields.io/github/commit-activity/y/segfault-survivor/nvim-cpp-live)

### Linter

- [TuTaRdrgZ/norminette-lint.nvim](https://github.com/TuTaRdrgZ/norminette-lint.nvim) ![](https://img.shields.io/github/stars/TuTaRdrgZ/norminette-lint.nvim) ![](https://img.shields.io/github/last-commit/TuTaRdrgZ/norminette-lint.nvim) ![](https://img.shields.io/github/commit-activity/y/TuTaRdrgZ/norminette-lint.nvim)
- [jesusmb1995/nvim-clang-tidy-analysis](https://github.com/jesusmb1995/nvim-clang-tidy-analysis) ![](https://img.shields.io/github/stars/jesusmb1995/nvim-clang-tidy-analysis) ![](https://img.shields.io/github/last-commit/jesusmb1995/nvim-clang-tidy-analysis) ![](https://img.shields.io/github/commit-activity/y/jesusmb1995/nvim-clang-tidy-analysis)

### Comment

- [rmccord7/c-format-comment.nvim](https://github.com/rmccord7/c-format-comment.nvim) ![](https://img.shields.io/github/stars/rmccord7/c-format-comment.nvim) ![](https://img.shields.io/github/last-commit/rmccord7/c-format-comment.nvim) ![](https://img.shields.io/github/commit-activity/y/rmccord7/c-format-comment.nvim)

### Makefile

- [Feferoni/build-system.nvim](https://github.com/Feferoni/build-system.nvim) ![](https://img.shields.io/github/stars/Feferoni/build-system.nvim) ![](https://img.shields.io/github/last-commit/Feferoni/build-system.nvim) ![](https://img.shields.io/github/commit-activity/y/Feferoni/build-system.nvim)
- [PJMessi/maked.nvim](https://github.com/PJMessi/maked.nvim) ![](https://img.shields.io/github/stars/PJMessi/maked.nvim) ![](https://img.shields.io/github/last-commit/PJMessi/maked.nvim) ![](https://img.shields.io/github/commit-activity/y/PJMessi/maked.nvim)

### Test

- [MuazTPM-YT/testcasevim.nvim](https://github.com/MuazTPM-YT/testcasevim.nvim) ![](https://img.shields.io/github/stars/MuazTPM-YT/testcasevim.nvim) ![](https://img.shields.io/github/last-commit/MuazTPM-YT/testcasevim.nvim) ![](https://img.shields.io/github/commit-activity/y/MuazTPM-YT/testcasevim.nvim)

#### GoogleTest

- [ofwinterpassed/gtestrunner.nvim](https://github.com/ofwinterpassed/gtestrunner.nvim) ![](https://img.shields.io/github/stars/ofwinterpassed/gtestrunner.nvim) ![](https://img.shields.io/github/last-commit/ofwinterpassed/gtestrunner.nvim) ![](https://img.shields.io/github/commit-activity/y/ofwinterpassed/gtestrunner.nvim)

### Stress test

### Line count

- [kporceil/ftcountline.nvim](https://github.com/kporceil/ftcountline.nvim) ![](https://img.shields.io/github/stars/kporceil/ftcountline.nvim) ![](https://img.shields.io/github/last-commit/kporceil/ftcountline.nvim) ![](https://img.shields.io/github/commit-activity/y/kporceil/ftcountline.nvim)
- [EyzeCOLD/nvim-function-linecount](https://github.com/EyzeCOLD/nvim-function-linecount) ![](https://img.shields.io/github/stars/EyzeCOLD/nvim-function-linecount) ![](https://img.shields.io/github/last-commit/EyzeCOLD/nvim-function-linecount) ![](https://img.shields.io/github/commit-activity/y/EyzeCOLD/nvim-function-linecount)

### CMake

- [Civitasv/cmake-tools.nvim](https://github.com/Civitasv/cmake-tools.nvim) ![](https://img.shields.io/github/stars/Civitasv/cmake-tools.nvim) ![](https://img.shields.io/github/last-commit/Civitasv/cmake-tools.nvim) ![](https://img.shields.io/github/commit-activity/y/Civitasv/cmake-tools.nvim)
- [Cartogy/nvim-cdbg](https://github.com/Cartogy/nvim-cdbg) ![](https://img.shields.io/github/stars/Cartogy/nvim-cdbg) ![](https://img.shields.io/github/last-commit/Cartogy/nvim-cdbg) ![](https://img.shields.io/github/commit-activity/y/Cartogy/nvim-cdbg)
- [hfn92/cmake-gtest.nvim](https://github.com/hfn92/cmake-gtest.nvim) ![](https://img.shields.io/github/stars/hfn92/cmake-gtest.nvim) ![](https://img.shields.io/github/last-commit/hfn92/cmake-gtest.nvim) ![](https://img.shields.io/github/commit-activity/y/hfn92/cmake-gtest.nvim)
- [lmichaudel/runner.nvim](https://github.com/lmichaudel/runner.nvim) ![](https://img.shields.io/github/stars/lmichaudel/runner.nvim) ![](https://img.shields.io/github/last-commit/lmichaudel/runner.nvim) ![](https://img.shields.io/github/commit-activity/y/lmichaudel/runner.nvim)
- [AbaoFromCUG/cmake-tools.nvim](https://github.com/AbaoFromCUG/cmake-tools.nvim) ![](https://img.shields.io/github/stars/AbaoFromCUG/cmake-tools.nvim) ![](https://img.shields.io/github/last-commit/AbaoFromCUG/cmake-tools.nvim) ![](https://img.shields.io/github/commit-activity/y/AbaoFromCUG/cmake-tools.nvim)
- [XDeme1/cmake-kits.nvim](https://github.com/XDeme1/cmake-kits.nvim) ![](https://img.shields.io/github/stars/XDeme1/cmake-kits.nvim) ![](https://img.shields.io/github/last-commit/XDeme1/cmake-kits.nvim) ![](https://img.shields.io/github/commit-activity/y/XDeme1/cmake-kits.nvim)
- [gergol/cmake-debugger.nvim](https://github.com/gergol/cmake-debugger.nvim) ![](https://img.shields.io/github/stars/gergol/cmake-debugger.nvim) ![](https://img.shields.io/github/last-commit/gergol/cmake-debugger.nvim) ![](https://img.shields.io/github/commit-activity/y/gergol/cmake-debugger.nvim)
- [cyuria/build.nvim](https://github.com/cyuria/build.nvim) ![](https://img.shields.io/github/stars/cyuria/build.nvim) ![](https://img.shields.io/github/last-commit/cyuria/build.nvim) ![](https://img.shields.io/github/commit-activity/y/cyuria/build.nvim)
- [daniilrozanov/cmake.nvim](https://github.com/daniilrozanov/cmake.nvim) ![](https://img.shields.io/github/stars/daniilrozanov/cmake.nvim) ![](https://img.shields.io/github/last-commit/daniilrozanov/cmake.nvim) ![](https://img.shields.io/github/commit-activity/y/daniilrozanov/cmake.nvim)
- [marc0x71/cmake-simple.nvim](https://github.com/marc0x71/cmake-simple.nvim) ![](https://img.shields.io/github/stars/marc0x71/cmake-simple.nvim) ![](https://img.shields.io/github/last-commit/marc0x71/cmake-simple.nvim) ![](https://img.shields.io/github/commit-activity/y/marc0x71/cmake-simple.nvim)
- [avkudr/cmake-mate.nvim](https://github.com/avkudr/cmake-mate.nvim) ![](https://img.shields.io/github/stars/avkudr/cmake-mate.nvim) ![](https://img.shields.io/github/last-commit/avkudr/cmake-mate.nvim) ![](https://img.shields.io/github/commit-activity/y/avkudr/cmake-mate.nvim)
- [gabrielkryss/klocwork.nvim](https://github.com/gabrielkryss/klocwork.nvim) ![](https://img.shields.io/github/stars/gabrielkryss/klocwork.nvim) ![](https://img.shields.io/github/last-commit/gabrielkryss/klocwork.nvim) ![](https://img.shields.io/github/commit-activity/y/gabrielkryss/klocwork.nvim)
- [aburak621/cmake-tools.nvim](https://github.com/aburak621/cmake-tools.nvim) ![](https://img.shields.io/github/stars/aburak621/cmake-tools.nvim) ![](https://img.shields.io/github/last-commit/aburak621/cmake-tools.nvim) ![](https://img.shields.io/github/commit-activity/y/aburak621/cmake-tools.nvim)
- [DivAgarwal1/easy-cmake.nvim](https://github.com/DivAgarwal1/easy-cmake.nvim) ![](https://img.shields.io/github/stars/DivAgarwal1/easy-cmake.nvim) ![](https://img.shields.io/github/last-commit/DivAgarwal1/easy-cmake.nvim) ![](https://img.shields.io/github/commit-activity/y/DivAgarwal1/easy-cmake.nvim)
- [thefoxery/cmake.nvim](https://github.com/thefoxery/cmake.nvim) ![](https://img.shields.io/github/stars/thefoxery/cmake.nvim) ![](https://img.shields.io/github/last-commit/thefoxery/cmake.nvim) ![](https://img.shields.io/github/commit-activity/y/thefoxery/cmake.nvim)
- [thefoxery/telescope-build.nvim](https://github.com/thefoxery/telescope-build.nvim) ![](https://img.shields.io/github/stars/thefoxery/telescope-build.nvim) ![](https://img.shields.io/github/last-commit/thefoxery/telescope-build.nvim) ![](https://img.shields.io/github/commit-activity/y/thefoxery/telescope-build.nvim)
- [martuscellifaria/ahoicpp.nvim](https://github.com/martuscellifaria/ahoicpp.nvim) ![](https://img.shields.io/github/stars/martuscellifaria/ahoicpp.nvim) ![](https://img.shields.io/github/last-commit/martuscellifaria/ahoicpp.nvim) ![](https://img.shields.io/github/commit-activity/y/martuscellifaria/ahoicpp.nvim)
- [thefoxery/lualine-build.nvim](https://github.com/thefoxery/lualine-build.nvim) ![](https://img.shields.io/github/stars/thefoxery/lualine-build.nvim) ![](https://img.shields.io/github/last-commit/thefoxery/lualine-build.nvim) ![](https://img.shields.io/github/commit-activity/y/thefoxery/lualine-build.nvim)
- [nocis/cmakebuild.nvim](https://github.com/nocis/cmakebuild.nvim) ![](https://img.shields.io/github/stars/nocis/cmakebuild.nvim) ![](https://img.shields.io/github/last-commit/nocis/cmakebuild.nvim) ![](https://img.shields.io/github/commit-activity/y/nocis/cmakebuild.nvim)
- [qiekn/code-runner.nvim](https://github.com/qiekn/code-runner.nvim) ![](https://img.shields.io/github/stars/qiekn/code-runner.nvim) ![](https://img.shields.io/github/last-commit/qiekn/code-runner.nvim) ![](https://img.shields.io/github/commit-activity/y/qiekn/code-runner.nvim)
- [zischl/BuildSentry.nvim](https://github.com/zischl/BuildSentry.nvim) ![](https://img.shields.io/github/stars/zischl/BuildSentry.nvim) ![](https://img.shields.io/github/last-commit/zischl/BuildSentry.nvim) ![](https://img.shields.io/github/commit-activity/y/zischl/BuildSentry.nvim)
- [Nordic-Barn-Owl/simple-cmake.nvim](https://github.com/Nordic-Barn-Owl/simple-cmake.nvim) ![](https://img.shields.io/github/stars/Nordic-Barn-Owl/simple-cmake.nvim) ![](https://img.shields.io/github/last-commit/Nordic-Barn-Owl/simple-cmake.nvim) ![](https://img.shields.io/github/commit-activity/y/Nordic-Barn-Owl/simple-cmake.nvim)

### Library Manager

- [mm4cN/nvim-conan](https://github.com/mm4cN/nvim-conan) ![](https://img.shields.io/github/stars/mm4cN/nvim-conan) ![](https://img.shields.io/github/last-commit/mm4cN/nvim-conan) ![](https://img.shields.io/github/commit-activity/y/mm4cN/nvim-conan)

### CTest

- [SGauvin/ctest-telescope.nvim](https://github.com/SGauvin/ctest-telescope.nvim) ![](https://img.shields.io/github/stars/SGauvin/ctest-telescope.nvim) ![](https://img.shields.io/github/last-commit/SGauvin/ctest-telescope.nvim) ![](https://img.shields.io/github/commit-activity/y/SGauvin/ctest-telescope.nvim)
- [mjrogozinski/cmake-tests.nvim](https://github.com/mjrogozinski/cmake-tests.nvim) ![](https://img.shields.io/github/stars/mjrogozinski/cmake-tests.nvim) ![](https://img.shields.io/github/last-commit/mjrogozinski/cmake-tests.nvim) ![](https://img.shields.io/github/commit-activity/y/mjrogozinski/cmake-tests.nvim)

### Debug

- [oyvindaakre/dtools.nvim](https://github.com/oyvindaakre/dtools.nvim) ![](https://img.shields.io/github/stars/oyvindaakre/dtools.nvim) ![](https://img.shields.io/github/last-commit/oyvindaakre/dtools.nvim) ![](https://img.shields.io/github/commit-activity/y/oyvindaakre/dtools.nvim)
- [SGauvin/buck2-dap.nvim](https://github.com/SGauvin/buck2-dap.nvim) ![](https://img.shields.io/github/stars/SGauvin/buck2-dap.nvim) ![](https://img.shields.io/github/last-commit/SGauvin/buck2-dap.nvim) ![](https://img.shields.io/github/commit-activity/y/SGauvin/buck2-dap.nvim)
- [drook207/remote-deploy.nvim](https://github.com/drook207/remote-deploy.nvim) ![](https://img.shields.io/github/stars/drook207/remote-deploy.nvim) ![](https://img.shields.io/github/last-commit/drook207/remote-deploy.nvim) ![](https://img.shields.io/github/commit-activity/y/drook207/remote-deploy.nvim)

### REPL

- [MayaFlux/lila.nvim](https://github.com/MayaFlux/lila.nvim) ![](https://img.shields.io/github/stars/MayaFlux/lila.nvim) ![](https://img.shields.io/github/last-commit/MayaFlux/lila.nvim) ![](https://img.shields.io/github/commit-activity/y/MayaFlux/lila.nvim)
- [cxwx/rslime.nvim](https://github.com/cxwx/rslime.nvim) ![](https://img.shields.io/github/stars/cxwx/rslime.nvim) ![](https://img.shields.io/github/last-commit/cxwx/rslime.nvim) ![](https://img.shields.io/github/commit-activity/y/cxwx/rslime.nvim)

### Completion

- [maikel-479/smart-suggest.nvim](https://github.com/maikel-479/smart-suggest.nvim) ![](https://img.shields.io/github/stars/maikel-479/smart-suggest.nvim) ![](https://img.shields.io/github/last-commit/maikel-479/smart-suggest.nvim) ![](https://img.shields.io/github/commit-activity/y/maikel-479/smart-suggest.nvim)

### LLDB

- [julianolf/nvim-dap-lldb](https://github.com/julianolf/nvim-dap-lldb) ![](https://img.shields.io/github/stars/julianolf/nvim-dap-lldb) ![](https://img.shields.io/github/last-commit/julianolf/nvim-dap-lldb) ![](https://img.shields.io/github/commit-activity/y/julianolf/nvim-dap-lldb)

### LLVM

- [aelobdog/macan.nvim](https://github.com/aelobdog/macan.nvim) ![](https://img.shields.io/github/stars/aelobdog/macan.nvim) ![](https://img.shields.io/github/last-commit/aelobdog/macan.nvim) ![](https://img.shields.io/github/commit-activity/y/aelobdog/macan.nvim)
- [ConvolutedDog/mlir-inc-previewer.nvim](https://github.com/ConvolutedDog/mlir-inc-previewer.nvim) ![](https://img.shields.io/github/stars/ConvolutedDog/mlir-inc-previewer.nvim) ![](https://img.shields.io/github/last-commit/ConvolutedDog/mlir-inc-previewer.nvim) ![](https://img.shields.io/github/commit-activity/y/ConvolutedDog/mlir-inc-previewer.nvim)
- [ConvolutedDog/llvm-lit.nvim](https://github.com/ConvolutedDog/llvm-lit.nvim) ![](https://img.shields.io/github/stars/ConvolutedDog/llvm-lit.nvim) ![](https://img.shields.io/github/last-commit/ConvolutedDog/llvm-lit.nvim) ![](https://img.shields.io/github/commit-activity/y/ConvolutedDog/llvm-lit.nvim)
- [Xtscat/mlir-lens.nvim](https://github.com/Xtscat/mlir-lens.nvim) ![](https://img.shields.io/github/stars/Xtscat/mlir-lens.nvim) ![](https://img.shields.io/github/last-commit/Xtscat/mlir-lens.nvim) ![](https://img.shields.io/github/commit-activity/y/Xtscat/mlir-lens.nvim)

### LLM

- [MHD-GDev/LlamaGen.nvim](https://github.com/MHD-GDev/LlamaGen.nvim) ![](https://img.shields.io/github/stars/MHD-GDev/LlamaGen.nvim) ![](https://img.shields.io/github/last-commit/MHD-GDev/LlamaGen.nvim) ![](https://img.shields.io/github/commit-activity/y/MHD-GDev/LlamaGen.nvim)

### Disassemble

- [hfn92/disassembly.nvim](https://github.com/hfn92/disassembly.nvim) ![](https://img.shields.io/github/stars/hfn92/disassembly.nvim) ![](https://img.shields.io/github/last-commit/hfn92/disassembly.nvim) ![](https://img.shields.io/github/commit-activity/y/hfn92/disassembly.nvim)
- [IIIBreakeRIII/ReCursion.nvim](https://github.com/IIIBreakeRIII/ReCursion.nvim) ![](https://img.shields.io/github/stars/IIIBreakeRIII/ReCursion.nvim) ![](https://img.shields.io/github/last-commit/IIIBreakeRIII/ReCursion.nvim) ![](https://img.shields.io/github/commit-activity/y/IIIBreakeRIII/ReCursion.nvim)
- [liamvdvyver/disasm.nvim](https://github.com/liamvdvyver/disasm.nvim) ![](https://img.shields.io/github/stars/liamvdvyver/disasm.nvim) ![](https://img.shields.io/github/last-commit/liamvdvyver/disasm.nvim) ![](https://img.shields.io/github/commit-activity/y/liamvdvyver/disasm.nvim)
- [NuggetOfficial/c4x.nvim](https://github.com/NuggetOfficial/c4x.nvim) ![](https://img.shields.io/github/stars/NuggetOfficial/c4x.nvim) ![](https://img.shields.io/github/last-commit/NuggetOfficial/c4x.nvim) ![](https://img.shields.io/github/commit-activity/y/NuggetOfficial/c4x.nvim)
- [neurapy/asmview.nvim](https://github.com/neurapy/asmview.nvim) ![](https://img.shields.io/github/stars/neurapy/asmview.nvim) ![](https://img.shields.io/github/last-commit/neurapy/asmview.nvim) ![](https://img.shields.io/github/commit-activity/y/neurapy/asmview.nvim)
- [NickTsaizer/splitasm.nvim](https://github.com/NickTsaizer/splitasm.nvim) ![](https://img.shields.io/github/stars/NickTsaizer/splitasm.nvim) ![](https://img.shields.io/github/last-commit/NickTsaizer/splitasm.nvim) ![](https://img.shields.io/github/commit-activity/y/NickTsaizer/splitasm.nvim)
- [Antares007/vsplit_asm.nvim](https://github.com/Antares007/vsplit_asm.nvim) ![](https://img.shields.io/github/stars/Antares007/vsplit_asm.nvim) ![](https://img.shields.io/github/last-commit/Antares007/vsplit_asm.nvim) ![](https://img.shields.io/github/commit-activity/y/Antares007/vsplit_asm.nvim)
- [Emkai/asmview.nvim](https://github.com/Emkai/asmview.nvim) ![](https://img.shields.io/github/stars/Emkai/asmview.nvim) ![](https://img.shields.io/github/last-commit/Emkai/asmview.nvim) ![](https://img.shields.io/github/commit-activity/y/Emkai/asmview.nvim)
- [Raaikken/asmview.nvim](https://github.com/Raaikken/asmview.nvim) ![](https://img.shields.io/github/stars/Raaikken/asmview.nvim) ![](https://img.shields.io/github/last-commit/Raaikken/asmview.nvim) ![](https://img.shields.io/github/commit-activity/y/Raaikken/asmview.nvim)

### Cscope

- [daishengdong/calltree.nvim](https://github.com/daishengdong/calltree.nvim) ![](https://img.shields.io/github/stars/daishengdong/calltree.nvim) ![](https://img.shields.io/github/last-commit/daishengdong/calltree.nvim) ![](https://img.shields.io/github/commit-activity/y/daishengdong/calltree.nvim)
- [rbmarliere/telescope-cscope.nvim](https://github.com/rbmarliere/telescope-cscope.nvim) ![](https://img.shields.io/github/stars/rbmarliere/telescope-cscope.nvim) ![](https://img.shields.io/github/last-commit/rbmarliere/telescope-cscope.nvim) ![](https://img.shields.io/github/commit-activity/y/rbmarliere/telescope-cscope.nvim)
- [cristy-the-one/cscope_dynamic.nvim](https://github.com/cristy-the-one/cscope_dynamic.nvim) ![](https://img.shields.io/github/stars/cristy-the-one/cscope_dynamic.nvim) ![](https://img.shields.io/github/last-commit/cristy-the-one/cscope_dynamic.nvim) ![](https://img.shields.io/github/commit-activity/y/cristy-the-one/cscope_dynamic.nvim)
- [andy12241025/cscope-preview.nvim](https://github.com/andy12241025/cscope-preview.nvim) ![](https://img.shields.io/github/stars/andy12241025/cscope-preview.nvim) ![](https://img.shields.io/github/last-commit/andy12241025/cscope-preview.nvim) ![](https://img.shields.io/github/commit-activity/y/andy12241025/cscope-preview.nvim)

### Doxygen

- [jla2000/lazydocs.nvim](https://github.com/jla2000/lazydocs.nvim) ![](https://img.shields.io/github/stars/jla2000/lazydocs.nvim) ![](https://img.shields.io/github/last-commit/jla2000/lazydocs.nvim) ![](https://img.shields.io/github/commit-activity/y/jla2000/lazydocs.nvim)

### Valgrind

- [dlyongemallo/sanity.nvim](https://github.com/dlyongemallo/sanity.nvim) ![](https://img.shields.io/github/stars/dlyongemallo/sanity.nvim) ![](https://img.shields.io/github/last-commit/dlyongemallo/sanity.nvim) ![](https://img.shields.io/github/commit-activity/y/dlyongemallo/sanity.nvim)

### OpenMP

- [abhinavgaba/omp-maptype-info.nvim](https://github.com/abhinavgaba/omp-maptype-info.nvim) ![](https://img.shields.io/github/stars/abhinavgaba/omp-maptype-info.nvim) ![](https://img.shields.io/github/last-commit/abhinavgaba/omp-maptype-info.nvim) ![](https://img.shields.io/github/commit-activity/y/abhinavgaba/omp-maptype-info.nvim)

### Header

- [Maduki-tech/header.nvim](https://github.com/Maduki-tech/header.nvim) ![](https://img.shields.io/github/stars/Maduki-tech/header.nvim) ![](https://img.shields.io/github/last-commit/Maduki-tech/header.nvim) ![](https://img.shields.io/github/commit-activity/y/Maduki-tech/header.nvim)
- [Frayzen/cpp-tools.nvim](https://github.com/Frayzen/cpp-tools.nvim) ![](https://img.shields.io/github/stars/Frayzen/cpp-tools.nvim) ![](https://img.shields.io/github/last-commit/Frayzen/cpp-tools.nvim) ![](https://img.shields.io/github/commit-activity/y/Frayzen/cpp-tools.nvim)
- [spalter/nvim-cpp-header-source-pair](https://github.com/spalter/nvim-cpp-header-source-pair) ![](https://img.shields.io/github/stars/spalter/nvim-cpp-header-source-pair) ![](https://img.shields.io/github/last-commit/spalter/nvim-cpp-header-source-pair) ![](https://img.shields.io/github/commit-activity/y/spalter/nvim-cpp-header-source-pair)
- [OikoumE/headtoggle.nvim](https://github.com/OikoumE/headtoggle.nvim) ![](https://img.shields.io/github/stars/OikoumE/headtoggle.nvim) ![](https://img.shields.io/github/last-commit/OikoumE/headtoggle.nvim) ![](https://img.shields.io/github/commit-activity/y/OikoumE/headtoggle.nvim)
- [Lukas-Fohl/wobble.nvim](https://github.com/Lukas-Fohl/wobble.nvim) ![](https://img.shields.io/github/stars/Lukas-Fohl/wobble.nvim) ![](https://img.shields.io/github/last-commit/Lukas-Fohl/wobble.nvim) ![](https://img.shields.io/github/commit-activity/y/Lukas-Fohl/wobble.nvim)
- [HollowNumber/lockstep.nvim](https://github.com/HollowNumber/lockstep.nvim) ![](https://img.shields.io/github/stars/HollowNumber/lockstep.nvim) ![](https://img.shields.io/github/last-commit/HollowNumber/lockstep.nvim) ![](https://img.shields.io/github/commit-activity/y/HollowNumber/lockstep.nvim)
- [CatlordReal/cpp-types.nvim](https://github.com/CatlordReal/cpp-types.nvim) ![](https://img.shields.io/github/stars/CatlordReal/cpp-types.nvim) ![](https://img.shields.io/github/last-commit/CatlordReal/cpp-types.nvim) ![](https://img.shields.io/github/commit-activity/y/CatlordReal/cpp-types.nvim)

#### include

- [pogyomo/cppguard.nvim](https://github.com/pogyomo/cppguard.nvim) ![](https://img.shields.io/github/stars/pogyomo/cppguard.nvim) ![](https://img.shields.io/github/last-commit/pogyomo/cppguard.nvim) ![](https://img.shields.io/github/commit-activity/y/pogyomo/cppguard.nvim)
- [kesor/clangd-unfurl.nvim](https://github.com/kesor/clangd-unfurl.nvim) ![](https://img.shields.io/github/stars/kesor/clangd-unfurl.nvim) ![](https://img.shields.io/github/last-commit/kesor/clangd-unfurl.nvim) ![](https://img.shields.io/github/commit-activity/y/kesor/clangd-unfurl.nvim)
- [d-manuel/includeguards.nvim](https://github.com/d-manuel/includeguards.nvim) ![](https://img.shields.io/github/stars/d-manuel/includeguards.nvim) ![](https://img.shields.io/github/last-commit/d-manuel/includeguards.nvim) ![](https://img.shields.io/github/commit-activity/y/d-manuel/includeguards.nvim)
- [MoulatiMehdi/HeaderGuard.nvim](https://github.com/MoulatiMehdi/HeaderGuard.nvim) ![](https://img.shields.io/github/stars/MoulatiMehdi/HeaderGuard.nvim) ![](https://img.shields.io/github/last-commit/MoulatiMehdi/HeaderGuard.nvim) ![](https://img.shields.io/github/commit-activity/y/MoulatiMehdi/HeaderGuard.nvim)
- [PanasMoti/headerguard.nvim](https://github.com/PanasMoti/headerguard.nvim) ![](https://img.shields.io/github/stars/PanasMoti/headerguard.nvim) ![](https://img.shields.io/github/last-commit/PanasMoti/headerguard.nvim) ![](https://img.shields.io/github/commit-activity/y/PanasMoti/headerguard.nvim)
- [bobon4uto/cheader.nvim](https://github.com/bobon4uto/cheader.nvim) ![](https://img.shields.io/github/stars/bobon4uto/cheader.nvim) ![](https://img.shields.io/github/last-commit/bobon4uto/cheader.nvim) ![](https://img.shields.io/github/commit-activity/y/bobon4uto/cheader.nvim)
- [a-k-2/headerguard.nvim](https://github.com/a-k-2/headerguard.nvim) ![](https://img.shields.io/github/stars/a-k-2/headerguard.nvim) ![](https://img.shields.io/github/last-commit/a-k-2/headerguard.nvim) ![](https://img.shields.io/github/commit-activity/y/a-k-2/headerguard.nvim)

### Qt

- [drook207/qmake-tools.nvim](https://github.com/drook207/qmake-tools.nvim) ![](https://img.shields.io/github/stars/drook207/qmake-tools.nvim) ![](https://img.shields.io/github/last-commit/drook207/qmake-tools.nvim) ![](https://img.shields.io/github/commit-activity/y/drook207/qmake-tools.nvim)
- [drook207/qt-assist.nvim](https://github.com/drook207/qt-assist.nvim) ![](https://img.shields.io/github/stars/drook207/qt-assist.nvim) ![](https://img.shields.io/github/last-commit/drook207/qt-assist.nvim) ![](https://img.shields.io/github/commit-activity/y/drook207/qt-assist.nvim)
- [drook207/qt-docs.nvim](https://github.com/drook207/qt-docs.nvim) ![](https://img.shields.io/github/stars/drook207/qt-docs.nvim) ![](https://img.shields.io/github/last-commit/drook207/qt-docs.nvim) ![](https://img.shields.io/github/commit-activity/y/drook207/qt-docs.nvim)

## Arduino

- [AsclepiosDeus/arduino.nvim](https://github.com/AsclepiosDeus/arduino.nvim) ![](https://img.shields.io/github/stars/AsclepiosDeus/arduino.nvim) ![](https://img.shields.io/github/last-commit/AsclepiosDeus/arduino.nvim) ![](https://img.shields.io/github/commit-activity/y/AsclepiosDeus/arduino.nvim)

## PlatformIO

- [anurag3301/nvim-platformio.lua](https://github.com/anurag3301/nvim-platformio.lua) ![](https://img.shields.io/github/stars/anurag3301/nvim-platformio.lua) ![](https://img.shields.io/github/last-commit/anurag3301/nvim-platformio.lua) ![](https://img.shields.io/github/commit-activity/y/anurag3301/nvim-platformio.lua)
- [beckboan/platformio.nvim](https://github.com/beckboan/platformio.nvim) ![](https://img.shields.io/github/stars/beckboan/platformio.nvim) ![](https://img.shields.io/github/last-commit/beckboan/platformio.nvim) ![](https://img.shields.io/github/commit-activity/y/beckboan/platformio.nvim)
- [sbatin/platformio.nvim](https://github.com/sbatin/platformio.nvim) ![](https://img.shields.io/github/stars/sbatin/platformio.nvim) ![](https://img.shields.io/github/last-commit/sbatin/platformio.nvim) ![](https://img.shields.io/github/commit-activity/y/sbatin/platformio.nvim)
- [446564/pio.nvim](https://github.com/446564/pio.nvim) ![](https://img.shields.io/github/stars/446564/pio.nvim) ![](https://img.shields.io/github/last-commit/446564/pio.nvim) ![](https://img.shields.io/github/commit-activity/y/446564/pio.nvim)

## ASM

- [kamoshi/disasm.nvim](https://github.com/kamoshi/disasm.nvim) ![](https://img.shields.io/github/stars/kamoshi/disasm.nvim) ![](https://img.shields.io/github/last-commit/kamoshi/disasm.nvim) ![](https://img.shields.io/github/commit-activity/y/kamoshi/disasm.nvim)
- [ii14/neobolt.nvim](https://github.com/ii14/neobolt.nvim) ![](https://img.shields.io/github/stars/ii14/neobolt.nvim) ![](https://img.shields.io/github/last-commit/ii14/neobolt.nvim) ![](https://img.shields.io/github/commit-activity/y/ii14/neobolt.nvim)
- [tcvdh/asm-context.nvim](https://github.com/tcvdh/asm-context.nvim) ![](https://img.shields.io/github/stars/tcvdh/asm-context.nvim) ![](https://img.shields.io/github/last-commit/tcvdh/asm-context.nvim) ![](https://img.shields.io/github/commit-activity/y/tcvdh/asm-context.nvim)
- [dknight/nes.nvim](https://github.com/dknight/nes.nvim) ![](https://img.shields.io/github/stars/dknight/nes.nvim) ![](https://img.shields.io/github/last-commit/dknight/nes.nvim) ![](https://img.shields.io/github/commit-activity/y/dknight/nes.nvim)
- [twhlynch/elk.nvim](https://github.com/twhlynch/elk.nvim) ![](https://img.shields.io/github/stars/twhlynch/elk.nvim) ![](https://img.shields.io/github/last-commit/twhlynch/elk.nvim) ![](https://img.shields.io/github/commit-activity/y/twhlynch/elk.nvim)
- [dommcdev/s16.nvim](https://github.com/dommcdev/s16.nvim) ![](https://img.shields.io/github/stars/dommcdev/s16.nvim) ![](https://img.shields.io/github/last-commit/dommcdev/s16.nvim) ![](https://img.shields.io/github/commit-activity/y/dommcdev/s16.nvim)
- [simd-labs/nvim-simdref](https://github.com/simd-labs/nvim-simdref) ![](https://img.shields.io/github/stars/simd-labs/nvim-simdref) ![](https://img.shields.io/github/last-commit/simd-labs/nvim-simdref) ![](https://img.shields.io/github/commit-activity/y/simd-labs/nvim-simdref)
- [antob/c64.nvim](https://github.com/antob/c64.nvim) ![](https://img.shields.io/github/stars/antob/c64.nvim) ![](https://img.shields.io/github/last-commit/antob/c64.nvim) ![](https://img.shields.io/github/commit-activity/y/antob/c64.nvim)
- [mladicstefan/uops.nvim](https://github.com/mladicstefan/uops.nvim) ![](https://img.shields.io/github/stars/mladicstefan/uops.nvim) ![](https://img.shields.io/github/last-commit/mladicstefan/uops.nvim) ![](https://img.shields.io/github/commit-activity/y/mladicstefan/uops.nvim)

## Linux kernel development

- [Daparrag/Linux-sty-pluging.nvim](https://github.com/Daparrag/Linux-sty-pluging.nvim) ![](https://img.shields.io/github/stars/Daparrag/Linux-sty-pluging.nvim) ![](https://img.shields.io/github/last-commit/Daparrag/Linux-sty-pluging.nvim) ![](https://img.shields.io/github/commit-activity/y/Daparrag/Linux-sty-pluging.nvim)
- [ldelossa/kbrowse.nvim](https://github.com/ldelossa/kbrowse.nvim) ![](https://img.shields.io/github/stars/ldelossa/kbrowse.nvim) ![](https://img.shields.io/github/last-commit/ldelossa/kbrowse.nvim) ![](https://img.shields.io/github/commit-activity/y/ldelossa/kbrowse.nvim)
- [buxtonpaul/checkpatch.nvim](https://github.com/buxtonpaul/checkpatch.nvim) ![](https://img.shields.io/github/stars/buxtonpaul/checkpatch.nvim) ![](https://img.shields.io/github/last-commit/buxtonpaul/checkpatch.nvim) ![](https://img.shields.io/github/commit-activity/y/buxtonpaul/checkpatch.nvim)
- [andy12241025/kapi.nvim](https://github.com/andy12241025/kapi.nvim) ![](https://img.shields.io/github/stars/andy12241025/kapi.nvim) ![](https://img.shields.io/github/last-commit/andy12241025/kapi.nvim) ![](https://img.shields.io/github/commit-activity/y/andy12241025/kapi.nvim)

## Norminette

- [FtVim/norminette-lint.nvim](https://github.com/FtVim/norminette-lint.nvim) ![](https://img.shields.io/github/stars/FtVim/norminette-lint.nvim) ![](https://img.shields.io/github/last-commit/FtVim/norminette-lint.nvim) ![](https://img.shields.io/github/commit-activity/y/FtVim/norminette-lint.nvim)
- [FtVim/ft_count_lines.nvim](https://github.com/FtVim/ft_count_lines.nvim) ![](https://img.shields.io/github/stars/FtVim/ft_count_lines.nvim) ![](https://img.shields.io/github/last-commit/FtVim/ft_count_lines.nvim) ![](https://img.shields.io/github/commit-activity/y/FtVim/ft_count_lines.nvim)
- [0xveya/dogshitnorm.nvim](https://github.com/0xveya/dogshitnorm.nvim) ![](https://img.shields.io/github/stars/0xveya/dogshitnorm.nvim) ![](https://img.shields.io/github/last-commit/0xveya/dogshitnorm.nvim) ![](https://img.shields.io/github/commit-activity/y/0xveya/dogshitnorm.nvim)
- [Chayanon-Ninyawee/norminette42.nvim](https://github.com/Chayanon-Ninyawee/norminette42.nvim) ![](https://img.shields.io/github/stars/Chayanon-Ninyawee/norminette42.nvim) ![](https://img.shields.io/github/last-commit/Chayanon-Ninyawee/norminette42.nvim) ![](https://img.shields.io/github/commit-activity/y/Chayanon-Ninyawee/norminette42.nvim)
