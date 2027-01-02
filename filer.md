# Table of Contents

<!-- toc -->

- [Filer](#filer)
  - [gx](#gx)
  - [netrw](#netrw)
  - [built-in directory buffer](#built-in-directory-buffer)
  - [Simple](#simple)
  - [Floating Style](#floating-style)
  - [FuzzyFinder Style](#fuzzyfinder-style)
  - [Emacs style](#emacs-style)
  - [nnn wrapper](#nnn-wrapper)
  - [ranger](#ranger)
    - [Joshuto](#joshuto)
    - [yazi](#yazi)
  - [fm](#fm)
  - [superfile](#superfile)
  - [lf wrapper](#lf-wrapper)
  - [Network File Manager](#network-file-manager)
  - [Open directory](#open-directory)
  - [Find specific file](#find-specific-file)
  - [Filer switcher](#filer-switcher)
  - [broot](#broot)
  - [Create directory](#create-directory)
  - [Create file](#create-file)
  - [Tree View](#tree-view)
  - [File rename](#file-rename)
  - [Trash](#trash)
  - [Elio](#elio)
  - [Tuzi](#tuzi)
  - [nnnyaz](#nnnyaz)

<!-- tocstop -->

## Filer

- [nvim-neo-tree/neo-tree.nvim](https://github.com/nvim-neo-tree/neo-tree.nvim) ![](https://img.shields.io/github/stars/nvim-neo-tree/neo-tree.nvim) ![](https://img.shields.io/github/last-commit/nvim-neo-tree/neo-tree.nvim) ![](https://img.shields.io/github/commit-activity/y/nvim-neo-tree/neo-tree.nvim)
  - [prncss-xyz/neo-tree-zk.nvim](https://github.com/prncss-xyz/neo-tree-zk.nvim) ![](https://img.shields.io/github/stars/prncss-xyz/neo-tree-zk.nvim) ![](https://img.shields.io/github/last-commit/prncss-xyz/neo-tree-zk.nvim) ![](https://img.shields.io/github/commit-activity/y/prncss-xyz/neo-tree-zk.nvim)
  - [mrbjarksen/neo-tree-diagnostics.nvim](https://github.com/mrbjarksen/neo-tree-diagnostics.nvim) ![](https://img.shields.io/github/stars/mrbjarksen/neo-tree-diagnostics.nvim) ![](https://img.shields.io/github/last-commit/mrbjarksen/neo-tree-diagnostics.nvim) ![](https://img.shields.io/github/commit-activity/y/mrbjarksen/neo-tree-diagnostics.nvim)
  - [ghostbuster91/nvim-metals-tvp-neotree](https://github.com/ghostbuster91/nvim-metals-tvp-neotree) ![](https://img.shields.io/github/stars/ghostbuster91/nvim-metals-tvp-neotree) ![](https://img.shields.io/github/last-commit/ghostbuster91/nvim-metals-tvp-neotree) ![](https://img.shields.io/github/commit-activity/y/ghostbuster91/nvim-metals-tvp-neotree)
  - [jackielii/neo-tree-bufferline.nvim](https://github.com/jackielii/neo-tree-bufferline.nvim) ![](https://img.shields.io/github/stars/jackielii/neo-tree-bufferline.nvim) ![](https://img.shields.io/github/last-commit/jackielii/neo-tree-bufferline.nvim) ![](https://img.shields.io/github/commit-activity/y/jackielii/neo-tree-bufferline.nvim)
  - [d00h/neo-tree-harpoon2.nvim](https://github.com/d00h/neo-tree-harpoon2.nvim) ![](https://img.shields.io/github/stars/d00h/neo-tree-harpoon2.nvim) ![](https://img.shields.io/github/last-commit/d00h/neo-tree-harpoon2.nvim) ![](https://img.shields.io/github/commit-activity/y/d00h/neo-tree-harpoon2.nvim)
  - [jackielii/neo-tree-harpoon.nvim](https://github.com/jackielii/neo-tree-harpoon.nvim) ![](https://img.shields.io/github/stars/jackielii/neo-tree-harpoon.nvim) ![](https://img.shields.io/github/last-commit/jackielii/neo-tree-harpoon.nvim) ![](https://img.shields.io/github/commit-activity/y/jackielii/neo-tree-harpoon.nvim)
  - [NickStafford2/harpoon-sidebar.nvim](https://github.com/NickStafford2/harpoon-sidebar.nvim) ![](https://img.shields.io/github/stars/NickStafford2/harpoon-sidebar.nvim) ![](https://img.shields.io/github/last-commit/NickStafford2/harpoon-sidebar.nvim) ![](https://img.shields.io/github/commit-activity/y/NickStafford2/harpoon-sidebar.nvim)
  - [saifulapm/neotree-file-nesting-config](https://github.com/saifulapm/neotree-file-nesting-config) ![](https://img.shields.io/github/stars/saifulapm/neotree-file-nesting-config) ![](https://img.shields.io/github/last-commit/saifulapm/neotree-file-nesting-config) ![](https://img.shields.io/github/commit-activity/y/saifulapm/neotree-file-nesting-config)
  - [nicochatzi/neo-tree-dependencies.nvim](https://github.com/nicochatzi/neo-tree-dependencies.nvim) ![](https://img.shields.io/github/stars/nicochatzi/neo-tree-dependencies.nvim) ![](https://img.shields.io/github/last-commit/nicochatzi/neo-tree-dependencies.nvim) ![](https://img.shields.io/github/commit-activity/y/nicochatzi/neo-tree-dependencies.nvim)
  - [ZachVec/fruits.nvim](https://github.com/ZachVec/fruits.nvim) ![](https://img.shields.io/github/stars/ZachVec/fruits.nvim) ![](https://img.shields.io/github/last-commit/ZachVec/fruits.nvim) ![](https://img.shields.io/github/commit-activity/y/ZachVec/fruits.nvim)
  - [mr-scrpt/neotree-favorites.nvim](https://github.com/mr-scrpt/neotree-favorites.nvim) ![](https://img.shields.io/github/stars/mr-scrpt/neotree-favorites.nvim) ![](https://img.shields.io/github/last-commit/mr-scrpt/neotree-favorites.nvim) ![](https://img.shields.io/github/commit-activity/y/mr-scrpt/neotree-favorites.nvim)
  - [rogovski/neotree-whitelist.nvim](https://github.com/rogovski/neotree-whitelist.nvim) ![](https://img.shields.io/github/stars/rogovski/neotree-whitelist.nvim) ![](https://img.shields.io/github/last-commit/rogovski/neotree-whitelist.nvim) ![](https://img.shields.io/github/commit-activity/y/rogovski/neotree-whitelist.nvim)
  - [dfdezmonteiro/tree-zip.nvim](https://github.com/dfdezmonteiro/tree-zip.nvim) ![](https://img.shields.io/github/stars/dfdezmonteiro/tree-zip.nvim) ![](https://img.shields.io/github/last-commit/dfdezmonteiro/tree-zip.nvim) ![](https://img.shields.io/github/commit-activity/y/dfdezmonteiro/tree-zip.nvim)
  - [yongjohnlee80/auto-finder.nvim](https://github.com/yongjohnlee80/auto-finder.nvim) ![](https://img.shields.io/github/stars/yongjohnlee80/auto-finder.nvim) ![](https://img.shields.io/github/last-commit/yongjohnlee80/auto-finder.nvim) ![](https://img.shields.io/github/commit-activity/y/yongjohnlee80/auto-finder.nvim)
- [nvim-tree/nvim-tree.lua](https://github.com/nvim-tree/nvim-tree.lua) ![](https://img.shields.io/github/stars/nvim-tree/nvim-tree.lua) ![](https://img.shields.io/github/last-commit/nvim-tree/nvim-tree.lua) ![](https://img.shields.io/github/commit-activity/y/nvim-tree/nvim-tree.lua)
  - [kiyoon/nvim-tree-remote.nvim](https://github.com/kiyoon/nvim-tree-remote.nvim) ![](https://img.shields.io/github/stars/kiyoon/nvim-tree-remote.nvim) ![](https://img.shields.io/github/last-commit/kiyoon/nvim-tree-remote.nvim) ![](https://img.shields.io/github/commit-activity/y/kiyoon/nvim-tree-remote.nvim)
  - [antosha417/nvim-lsp-file-operations](https://github.com/antosha417/nvim-lsp-file-operations) ![](https://img.shields.io/github/stars/antosha417/nvim-lsp-file-operations) ![](https://img.shields.io/github/last-commit/antosha417/nvim-lsp-file-operations) ![](https://img.shields.io/github/commit-activity/y/antosha417/nvim-lsp-file-operations)
  - [Crysthamus/nvim-file-operations](https://github.com/Crysthamus/nvim-file-operations) ![](https://img.shields.io/github/stars/Crysthamus/nvim-file-operations) ![](https://img.shields.io/github/last-commit/Crysthamus/nvim-file-operations) ![](https://img.shields.io/github/commit-activity/y/Crysthamus/nvim-file-operations)
  - [JMarkin/nvim-tree.lua-float-preview](https://github.com/JMarkin/nvim-tree.lua-float-preview) ![](https://img.shields.io/github/stars/JMarkin/nvim-tree.lua-float-preview) ![](https://img.shields.io/github/last-commit/JMarkin/nvim-tree.lua-float-preview) ![](https://img.shields.io/github/commit-activity/y/JMarkin/nvim-tree.lua-float-preview)
  - [b0o/nvim-tree-preview.lua](https://github.com/b0o/nvim-tree-preview.lua) ![](https://img.shields.io/github/stars/b0o/nvim-tree-preview.lua) ![](https://img.shields.io/github/last-commit/b0o/nvim-tree-preview.lua) ![](https://img.shields.io/github/commit-activity/y/b0o/nvim-tree-preview.lua)
  - [Cretezy/neo-tree-jj.nvim](https://github.com/Cretezy/neo-tree-jj.nvim) ![](https://img.shields.io/github/stars/Cretezy/neo-tree-jj.nvim) ![](https://img.shields.io/github/last-commit/Cretezy/neo-tree-jj.nvim) ![](https://img.shields.io/github/commit-activity/y/Cretezy/neo-tree-jj.nvim)
  - [leonardcser/nvim-tree-crossclip.nvim](https://github.com/leonardcser/nvim-tree-crossclip.nvim) ![](https://img.shields.io/github/stars/leonardcser/nvim-tree-crossclip.nvim) ![](https://img.shields.io/github/last-commit/leonardcser/nvim-tree-crossclip.nvim) ![](https://img.shields.io/github/commit-activity/y/leonardcser/nvim-tree-crossclip.nvim)
  - [oliverseal/nvim-tree-rg.lua](https://github.com/oliverseal/nvim-tree-rg.lua) ![](https://img.shields.io/github/stars/oliverseal/nvim-tree-rg.lua) ![](https://img.shields.io/github/last-commit/oliverseal/nvim-tree-rg.lua) ![](https://img.shields.io/github/commit-activity/y/oliverseal/nvim-tree-rg.lua)
  - [rosasrias/nvim-tree-material-folders](https://github.com/rosasrias/nvim-tree-material-folders) ![](https://img.shields.io/github/stars/rosasrias/nvim-tree-material-folders) ![](https://img.shields.io/github/last-commit/rosasrias/nvim-tree-material-folders) ![](https://img.shields.io/github/commit-activity/y/rosasrias/nvim-tree-material-folders)
  - [sogimu/nvim-tree-search](https://github.com/sogimu/nvim-tree-search) ![](https://img.shields.io/github/stars/sogimu/nvim-tree-search) ![](https://img.shields.io/github/last-commit/sogimu/nvim-tree-search) ![](https://img.shields.io/github/commit-activity/y/sogimu/nvim-tree-search)
  - [modulomedito/rookie_enhance_nvimtree.nvim](https://github.com/modulomedito/rookie_enhance_nvimtree.nvim) ![](https://img.shields.io/github/stars/modulomedito/rookie_enhance_nvimtree.nvim) ![](https://img.shields.io/github/last-commit/modulomedito/rookie_enhance_nvimtree.nvim) ![](https://img.shields.io/github/commit-activity/y/modulomedito/rookie_enhance_nvimtree.nvim)
- [stevearc/oil.nvim](https://github.com/stevearc/oil.nvim) ![](https://img.shields.io/github/stars/stevearc/oil.nvim) ![](https://img.shields.io/github/last-commit/stevearc/oil.nvim) ![](https://img.shields.io/github/commit-activity/y/stevearc/oil.nvim)
  - [refractalize/oil-git-status.nvim](https://github.com/refractalize/oil-git-status.nvim) ![](https://img.shields.io/github/stars/refractalize/oil-git-status.nvim) ![](https://img.shields.io/github/last-commit/refractalize/oil-git-status.nvim) ![](https://img.shields.io/github/commit-activity/y/refractalize/oil-git-status.nvim)
  - [p10/fuzzy-oil.nvim](https://github.com/p10/fuzzy-oil.nvim) ![](https://img.shields.io/github/stars/p10/fuzzy-oil.nvim) ![](https://img.shields.io/github/last-commit/p10/fuzzy-oil.nvim) ![](https://img.shields.io/github/commit-activity/y/p10/fuzzy-oil.nvim)
  - [FerretDetective/oil-git-signs.nvim](https://github.com/FerretDetective/oil-git-signs.nvim) ![](https://img.shields.io/github/stars/FerretDetective/oil-git-signs.nvim) ![](https://img.shields.io/github/last-commit/FerretDetective/oil-git-signs.nvim) ![](https://img.shields.io/github/commit-activity/y/FerretDetective/oil-git-signs.nvim)
  - [JezerM/oil-lsp-diagnostics.nvim](https://github.com/JezerM/oil-lsp-diagnostics.nvim) ![](https://img.shields.io/github/stars/JezerM/oil-lsp-diagnostics.nvim) ![](https://img.shields.io/github/last-commit/JezerM/oil-lsp-diagnostics.nvim) ![](https://img.shields.io/github/commit-activity/y/JezerM/oil-lsp-diagnostics.nvim)
  - [Eutrius/Otree.nvim](https://github.com/Eutrius/Otree.nvim) ![](https://img.shields.io/github/stars/Eutrius/Otree.nvim) ![](https://img.shields.io/github/last-commit/Eutrius/Otree.nvim) ![](https://img.shields.io/github/commit-activity/y/Eutrius/Otree.nvim)
  - [benomahony/oil-git.nvim](https://github.com/benomahony/oil-git.nvim) ![](https://img.shields.io/github/stars/benomahony/oil-git.nvim) ![](https://img.shields.io/github/last-commit/benomahony/oil-git.nvim) ![](https://img.shields.io/github/commit-activity/y/benomahony/oil-git.nvim)
  - [maraloon/buffoil.nvim](https://github.com/maraloon/buffoil.nvim) ![](https://img.shields.io/github/stars/maraloon/buffoil.nvim) ![](https://img.shields.io/github/last-commit/maraloon/buffoil.nvim) ![](https://img.shields.io/github/commit-activity/y/maraloon/buffoil.nvim)
  - [simaxme/oil-angular-schematics.nvim](https://github.com/simaxme/oil-angular-schematics.nvim) ![](https://img.shields.io/github/stars/simaxme/oil-angular-schematics.nvim) ![](https://img.shields.io/github/last-commit/simaxme/oil-angular-schematics.nvim) ![](https://img.shields.io/github/commit-activity/y/simaxme/oil-angular-schematics.nvim)
  - [spacewulf/oil-addon.nvim](https://github.com/spacewulf/oil-addon.nvim) ![](https://img.shields.io/github/stars/spacewulf/oil-addon.nvim) ![](https://img.shields.io/github/last-commit/spacewulf/oil-addon.nvim) ![](https://img.shields.io/github/commit-activity/y/spacewulf/oil-addon.nvim)
  - [Maelwalser/oil-copy.nvim](https://github.com/Maelwalser/oil-copy.nvim) ![](https://img.shields.io/github/stars/Maelwalser/oil-copy.nvim) ![](https://img.shields.io/github/last-commit/Maelwalser/oil-copy.nvim) ![](https://img.shields.io/github/commit-activity/y/Maelwalser/oil-copy.nvim)
  - [Maelwalser/oil-bar.nvim](https://github.com/Maelwalser/oil-bar.nvim) ![](https://img.shields.io/github/stars/Maelwalser/oil-bar.nvim) ![](https://img.shields.io/github/last-commit/Maelwalser/oil-bar.nvim) ![](https://img.shields.io/github/commit-activity/y/Maelwalser/oil-bar.nvim)
  - [malewicz1337/oil-git.nvim](https://github.com/malewicz1337/oil-git.nvim) ![](https://img.shields.io/github/stars/malewicz1337/oil-git.nvim) ![](https://img.shields.io/github/last-commit/malewicz1337/oil-git.nvim) ![](https://img.shields.io/github/commit-activity/y/malewicz1337/oil-git.nvim)
  - [lukaszmoskwa/oil-command.nvim](https://github.com/lukaszmoskwa/oil-command.nvim) ![](https://img.shields.io/github/stars/lukaszmoskwa/oil-command.nvim) ![](https://img.shields.io/github/last-commit/lukaszmoskwa/oil-command.nvim) ![](https://img.shields.io/github/commit-activity/y/lukaszmoskwa/oil-command.nvim)
  - [0x0003/oil-grapple.nvim](https://github.com/0x0003/oil-grapple.nvim) ![](https://img.shields.io/github/stars/0x0003/oil-grapple.nvim) ![](https://img.shields.io/github/last-commit/0x0003/oil-grapple.nvim) ![](https://img.shields.io/github/commit-activity/y/0x0003/oil-grapple.nvim)
  - [Aethar01/oil-columns.nvim](https://github.com/Aethar01/oil-columns.nvim) ![](https://img.shields.io/github/stars/Aethar01/oil-columns.nvim) ![](https://img.shields.io/github/last-commit/Aethar01/oil-columns.nvim) ![](https://img.shields.io/github/commit-activity/y/Aethar01/oil-columns.nvim)
- [ms-jpq/chadtree](https://github.com/ms-jpq/chadtree) ![](https://img.shields.io/github/stars/ms-jpq/chadtree) ![](https://img.shields.io/github/last-commit/ms-jpq/chadtree) ![](https://img.shields.io/github/commit-activity/y/ms-jpq/chadtree)
- [tamago324/lir.nvim](https://github.com/tamago324/lir.nvim) ![](https://img.shields.io/github/stars/tamago324/lir.nvim) ![](https://img.shields.io/github/last-commit/tamago324/lir.nvim) ![](https://img.shields.io/github/commit-activity/y/tamago324/lir.nvim)
- [Xuyuanp/yanil](https://github.com/Xuyuanp/yanil) ![](https://img.shields.io/github/stars/Xuyuanp/yanil) ![](https://img.shields.io/github/last-commit/Xuyuanp/yanil) ![](https://img.shields.io/github/commit-activity/y/Xuyuanp/yanil)
- [TheBlob42/drex.nvim](https://github.com/TheBlob42/drex.nvim) ![](https://img.shields.io/github/stars/TheBlob42/drex.nvim) ![](https://img.shields.io/github/last-commit/TheBlob42/drex.nvim) ![](https://img.shields.io/github/commit-activity/y/TheBlob42/drex.nvim)
- [lambda-larry/vim-vinegar.nvim](https://github.com/lambda-larry/vim-vinegar.nvim) ![](https://img.shields.io/github/stars/lambda-larry/vim-vinegar.nvim) ![](https://img.shields.io/github/last-commit/lambda-larry/vim-vinegar.nvim) ![](https://img.shields.io/github/commit-activity/y/lambda-larry/vim-vinegar.nvim)
- [dinhhuy258/sfm.nvim](https://github.com/dinhhuy258/sfm.nvim) ![](https://img.shields.io/github/stars/dinhhuy258/sfm.nvim) ![](https://img.shields.io/github/last-commit/dinhhuy258/sfm.nvim) ![](https://img.shields.io/github/commit-activity/y/dinhhuy258/sfm.nvim)
  - [dinhhuy258/sfm-filter.nvim](https://github.com/dinhhuy258/sfm-filter.nvim) ![](https://img.shields.io/github/stars/dinhhuy258/sfm-filter.nvim) ![](https://img.shields.io/github/last-commit/dinhhuy258/sfm-filter.nvim) ![](https://img.shields.io/github/commit-activity/y/dinhhuy258/sfm-filter.nvim)
  - [dinhhuy258/sfm-git.nvim](https://github.com/dinhhuy258/sfm-git.nvim) ![](https://img.shields.io/github/stars/dinhhuy258/sfm-git.nvim) ![](https://img.shields.io/github/last-commit/dinhhuy258/sfm-git.nvim) ![](https://img.shields.io/github/commit-activity/y/dinhhuy258/sfm-git.nvim)
  - [dinhhuy258/sfm-telescope.nvim](https://github.com/dinhhuy258/sfm-telescope.nvim) ![](https://img.shields.io/github/stars/dinhhuy258/sfm-telescope.nvim) ![](https://img.shields.io/github/last-commit/dinhhuy258/sfm-telescope.nvim) ![](https://img.shields.io/github/commit-activity/y/dinhhuy258/sfm-telescope.nvim)
  - [dinhhuy258/sfm-paste.nvim](https://github.com/dinhhuy258/sfm-paste.nvim) ![](https://img.shields.io/github/stars/dinhhuy258/sfm-paste.nvim) ![](https://img.shields.io/github/last-commit/dinhhuy258/sfm-paste.nvim) ![](https://img.shields.io/github/commit-activity/y/dinhhuy258/sfm-paste.nvim)
- [nvim-mini/mini.files](https://github.com/nvim-mini/mini.files) ![](https://img.shields.io/github/stars/nvim-mini/mini.files) ![](https://img.shields.io/github/last-commit/nvim-mini/mini.files) ![](https://img.shields.io/github/commit-activity/y/nvim-mini/mini.files)
  - [v1nh1shungry/mini-files-status.nvim](https://github.com/v1nh1shungry/mini-files-status.nvim) ![](https://img.shields.io/github/stars/v1nh1shungry/mini-files-status.nvim) ![](https://img.shields.io/github/last-commit/v1nh1shungry/mini-files-status.nvim) ![](https://img.shields.io/github/commit-activity/y/v1nh1shungry/mini-files-status.nvim)
- [Norlock/nvim-traveller](https://github.com/Norlock/nvim-traveller) ![](https://img.shields.io/github/stars/Norlock/nvim-traveller) ![](https://img.shields.io/github/last-commit/Norlock/nvim-traveller) ![](https://img.shields.io/github/commit-activity/y/Norlock/nvim-traveller)
- [nvim-jo/fm.nvim](https://github.com/nvim-jo/fm.nvim) ![](https://img.shields.io/github/stars/nvim-jo/fm.nvim) ![](https://img.shields.io/github/last-commit/nvim-jo/fm.nvim) ![](https://img.shields.io/github/commit-activity/y/nvim-jo/fm.nvim)
- [TheBallsUp/lube.nvim](https://github.com/TheBallsUp/lube.nvim) ![](https://img.shields.io/github/stars/TheBallsUp/lube.nvim) ![](https://img.shields.io/github/last-commit/TheBallsUp/lube.nvim) ![](https://img.shields.io/github/commit-activity/y/TheBallsUp/lube.nvim)
- [simonmclean/triptych.nvim](https://github.com/simonmclean/triptych.nvim) ![](https://img.shields.io/github/stars/simonmclean/triptych.nvim) ![](https://img.shields.io/github/last-commit/simonmclean/triptych.nvim) ![](https://img.shields.io/github/commit-activity/y/simonmclean/triptych.nvim)
- [Rolv-Apneseth/tfm.nvim](https://github.com/Rolv-Apneseth/tfm.nvim) ![](https://img.shields.io/github/stars/Rolv-Apneseth/tfm.nvim) ![](https://img.shields.io/github/last-commit/Rolv-Apneseth/tfm.nvim) ![](https://img.shields.io/github/commit-activity/y/Rolv-Apneseth/tfm.nvim)
- [wllfaria/grove.nvim](https://github.com/wllfaria/grove.nvim) ![](https://img.shields.io/github/stars/wllfaria/grove.nvim) ![](https://img.shields.io/github/last-commit/wllfaria/grove.nvim) ![](https://img.shields.io/github/commit-activity/y/wllfaria/grove.nvim)
- [behzade/lf.nvim](https://github.com/behzade/lf.nvim) ![](https://img.shields.io/github/stars/behzade/lf.nvim) ![](https://img.shields.io/github/last-commit/behzade/lf.nvim) ![](https://img.shields.io/github/commit-activity/y/behzade/lf.nvim)
- [sys9kdr/dsfe.nvim](https://github.com/sys9kdr/dsfe.nvim) ![](https://img.shields.io/github/stars/sys9kdr/dsfe.nvim) ![](https://img.shields.io/github/last-commit/sys9kdr/dsfe.nvim) ![](https://img.shields.io/github/commit-activity/y/sys9kdr/dsfe.nvim)
- [Tronikelis/xylene.nvim](https://github.com/Tronikelis/xylene.nvim) ![](https://img.shields.io/github/stars/Tronikelis/xylene.nvim) ![](https://img.shields.io/github/last-commit/Tronikelis/xylene.nvim) ![](https://img.shields.io/github/commit-activity/y/Tronikelis/xylene.nvim)
- [stefanwatt/trek.nvim](https://github.com/stefanwatt/trek.nvim) ![](https://img.shields.io/github/stars/stefanwatt/trek.nvim) ![](https://img.shields.io/github/last-commit/stefanwatt/trek.nvim) ![](https://img.shields.io/github/commit-activity/y/stefanwatt/trek.nvim)
- [kivattt/fen.nvim](https://github.com/kivattt/fen.nvim) ![](https://img.shields.io/github/stars/kivattt/fen.nvim) ![](https://img.shields.io/github/last-commit/kivattt/fen.nvim) ![](https://img.shields.io/github/commit-activity/y/kivattt/fen.nvim)
- [hoaian412003/nvim-ducky](https://github.com/hoaian412003/nvim-ducky) ![](https://img.shields.io/github/stars/hoaian412003/nvim-ducky) ![](https://img.shields.io/github/last-commit/hoaian412003/nvim-ducky) ![](https://img.shields.io/github/commit-activity/y/hoaian412003/nvim-ducky)
- [kkkkkhuang/simple-tree.nvim](https://github.com/kkkkkhuang/simple-tree.nvim) ![](https://img.shields.io/github/stars/kkkkkhuang/simple-tree.nvim) ![](https://img.shields.io/github/last-commit/kkkkkhuang/simple-tree.nvim) ![](https://img.shields.io/github/commit-activity/y/kkkkkhuang/simple-tree.nvim)
- [jannesaranpaa/olive.nvim](https://github.com/jannesaranpaa/olive.nvim) ![](https://img.shields.io/github/stars/jannesaranpaa/olive.nvim) ![](https://img.shields.io/github/last-commit/jannesaranpaa/olive.nvim) ![](https://img.shields.io/github/commit-activity/y/jannesaranpaa/olive.nvim)
- [brianhuster/direx.nvim](https://github.com/brianhuster/direx.nvim) ![](https://img.shields.io/github/stars/brianhuster/direx.nvim) ![](https://img.shields.io/github/last-commit/brianhuster/direx.nvim) ![](https://img.shields.io/github/commit-activity/y/brianhuster/direx.nvim)
- [FylerOrg/fyler.nvim](https://github.com/FylerOrg/fyler.nvim) ![](https://img.shields.io/github/stars/FylerOrg/fyler.nvim) ![](https://img.shields.io/github/last-commit/FylerOrg/fyler.nvim) ![](https://img.shields.io/github/commit-activity/y/FylerOrg/fyler.nvim)
- [typegaro/treedivers.nvim](https://github.com/typegaro/treedivers.nvim) ![](https://img.shields.io/github/stars/typegaro/treedivers.nvim) ![](https://img.shields.io/github/last-commit/typegaro/treedivers.nvim) ![](https://img.shields.io/github/commit-activity/y/typegaro/treedivers.nvim)
- [g0at1/pypath.nvim](https://github.com/g0at1/pypath.nvim) ![](https://img.shields.io/github/stars/g0at1/pypath.nvim) ![](https://img.shields.io/github/last-commit/g0at1/pypath.nvim) ![](https://img.shields.io/github/commit-activity/y/g0at1/pypath.nvim)
- [otavioschwanck/fzf-lua-explorer.nvim](https://github.com/otavioschwanck/fzf-lua-explorer.nvim) ![](https://img.shields.io/github/stars/otavioschwanck/fzf-lua-explorer.nvim) ![](https://img.shields.io/github/last-commit/otavioschwanck/fzf-lua-explorer.nvim) ![](https://img.shields.io/github/commit-activity/y/otavioschwanck/fzf-lua-explorer.nvim)
- [alucherdi/hand-of-god](https://github.com/alucherdi/hand-of-god) ![](https://img.shields.io/github/stars/alucherdi/hand-of-god) ![](https://img.shields.io/github/last-commit/alucherdi/hand-of-god) ![](https://img.shields.io/github/commit-activity/y/alucherdi/hand-of-god)
- [TrsNium/feather.nvim](https://github.com/TrsNium/feather.nvim) ![](https://img.shields.io/github/stars/TrsNium/feather.nvim) ![](https://img.shields.io/github/last-commit/TrsNium/feather.nvim) ![](https://img.shields.io/github/commit-activity/y/TrsNium/feather.nvim)
- [dghuuloc/fexptr.nvim](https://github.com/dghuuloc/fexptr.nvim) ![](https://img.shields.io/github/stars/dghuuloc/fexptr.nvim) ![](https://img.shields.io/github/last-commit/dghuuloc/fexptr.nvim) ![](https://img.shields.io/github/commit-activity/y/dghuuloc/fexptr.nvim)
- [JuaniRaggio/vired.nvim](https://github.com/JuaniRaggio/vired.nvim) ![](https://img.shields.io/github/stars/JuaniRaggio/vired.nvim) ![](https://img.shields.io/github/last-commit/JuaniRaggio/vired.nvim) ![](https://img.shields.io/github/commit-activity/y/JuaniRaggio/vired.nvim)
- [CypDasHuhn/vdir.nvim](https://github.com/CypDasHuhn/vdir.nvim) ![](https://img.shields.io/github/stars/CypDasHuhn/vdir.nvim) ![](https://img.shields.io/github/last-commit/CypDasHuhn/vdir.nvim) ![](https://img.shields.io/github/commit-activity/y/CypDasHuhn/vdir.nvim)
- [wadackel/eda.nvim](https://github.com/wadackel/eda.nvim) ![](https://img.shields.io/github/stars/wadackel/eda.nvim) ![](https://img.shields.io/github/last-commit/wadackel/eda.nvim) ![](https://img.shields.io/github/commit-activity/y/wadackel/eda.nvim)
- [HuntFeng/filebuf.nvim](https://github.com/HuntFeng/filebuf.nvim) ![](https://img.shields.io/github/stars/HuntFeng/filebuf.nvim) ![](https://img.shields.io/github/last-commit/HuntFeng/filebuf.nvim) ![](https://img.shields.io/github/commit-activity/y/HuntFeng/filebuf.nvim)
- [ambit418/pour.nvim](https://github.com/ambit418/pour.nvim) ![](https://img.shields.io/github/stars/ambit418/pour.nvim) ![](https://img.shields.io/github/last-commit/ambit418/pour.nvim) ![](https://img.shields.io/github/commit-activity/y/ambit418/pour.nvim)
- [kikefdezl/ripdrag.nvim](https://github.com/kikefdezl/ripdrag.nvim) ![](https://img.shields.io/github/stars/kikefdezl/ripdrag.nvim) ![](https://img.shields.io/github/last-commit/kikefdezl/ripdrag.nvim) ![](https://img.shields.io/github/commit-activity/y/kikefdezl/ripdrag.nvim)
- [Chiarandini/oil-extras.nvim](https://github.com/Chiarandini/oil-extras.nvim) ![](https://img.shields.io/github/stars/Chiarandini/oil-extras.nvim) ![](https://img.shields.io/github/last-commit/Chiarandini/oil-extras.nvim) ![](https://img.shields.io/github/commit-activity/y/Chiarandini/oil-extras.nvim)
- [Stromdahl/oil-download.nvim](https://github.com/Stromdahl/oil-download.nvim) ![](https://img.shields.io/github/stars/Stromdahl/oil-download.nvim) ![](https://img.shields.io/github/last-commit/Stromdahl/oil-download.nvim) ![](https://img.shields.io/github/commit-activity/y/Stromdahl/oil-download.nvim)
- [allen-liaoo/coil.nvim](https://github.com/allen-liaoo/coil.nvim) ![](https://img.shields.io/github/stars/allen-liaoo/coil.nvim) ![](https://img.shields.io/github/last-commit/allen-liaoo/coil.nvim) ![](https://img.shields.io/github/commit-activity/y/allen-liaoo/coil.nvim)
- [987poiuytrewq/direct.nvim](https://github.com/987poiuytrewq/direct.nvim) ![](https://img.shields.io/github/stars/987poiuytrewq/direct.nvim) ![](https://img.shields.io/github/last-commit/987poiuytrewq/direct.nvim) ![](https://img.shields.io/github/commit-activity/y/987poiuytrewq/direct.nvim)
- [yoyocharlie/snacks-size.nvim](https://github.com/yoyocharlie/snacks-size.nvim) ![](https://img.shields.io/github/stars/yoyocharlie/snacks-size.nvim) ![](https://img.shields.io/github/last-commit/yoyocharlie/snacks-size.nvim) ![](https://img.shields.io/github/commit-activity/y/yoyocharlie/snacks-size.nvim)

### gx

- [josa42/nvim-gx](https://github.com/josa42/nvim-gx) ![](https://img.shields.io/github/stars/josa42/nvim-gx) ![](https://img.shields.io/github/last-commit/josa42/nvim-gx) ![](https://img.shields.io/github/commit-activity/y/josa42/nvim-gx)
- [chrishrb/gx.nvim](https://github.com/chrishrb/gx.nvim) ![](https://img.shields.io/github/stars/chrishrb/gx.nvim) ![](https://img.shields.io/github/last-commit/chrishrb/gx.nvim) ![](https://img.shields.io/github/commit-activity/y/chrishrb/gx.nvim)
- [rmagatti/gx-extended.nvim](https://github.com/rmagatti/gx-extended.nvim) ![](https://img.shields.io/github/stars/rmagatti/gx-extended.nvim) ![](https://img.shields.io/github/last-commit/rmagatti/gx-extended.nvim) ![](https://img.shields.io/github/commit-activity/y/rmagatti/gx-extended.nvim)
- [mrjones2014/lua-gf.nvim](https://github.com/mrjones2014/lua-gf.nvim) ![](https://img.shields.io/github/stars/mrjones2014/lua-gf.nvim) ![](https://img.shields.io/github/last-commit/mrjones2014/lua-gf.nvim) ![](https://img.shields.io/github/commit-activity/y/mrjones2014/lua-gf.nvim)
- [TobinPalmer/BetterGx.nvim](https://github.com/TobinPalmer/BetterGx.nvim) ![](https://img.shields.io/github/stars/TobinPalmer/BetterGx.nvim) ![](https://img.shields.io/github/last-commit/TobinPalmer/BetterGx.nvim) ![](https://img.shields.io/github/commit-activity/y/TobinPalmer/BetterGx.nvim)
- [xuanan92/gx.nvim](https://github.com/xuanan92/gx.nvim) ![](https://img.shields.io/github/stars/xuanan92/gx.nvim) ![](https://img.shields.io/github/last-commit/xuanan92/gx.nvim) ![](https://img.shields.io/github/commit-activity/y/xuanan92/gx.nvim)
- [tylerbrazier/nvim-gx](https://github.com/tylerbrazier/nvim-gx) ![](https://img.shields.io/github/stars/tylerbrazier/nvim-gx) ![](https://img.shields.io/github/last-commit/tylerbrazier/nvim-gx) ![](https://img.shields.io/github/commit-activity/y/tylerbrazier/nvim-gx)
- [recelsus/connexin.nvim](https://github.com/recelsus/connexin.nvim) ![](https://img.shields.io/github/stars/recelsus/connexin.nvim) ![](https://img.shields.io/github/last-commit/recelsus/connexin.nvim) ![](https://img.shields.io/github/commit-activity/y/recelsus/connexin.nvim)
- [gabrielgydu/nvim-open-link](https://github.com/gabrielgydu/nvim-open-link) ![](https://img.shields.io/github/stars/gabrielgydu/nvim-open-link) ![](https://img.shields.io/github/last-commit/gabrielgydu/nvim-open-link) ![](https://img.shields.io/github/commit-activity/y/gabrielgydu/nvim-open-link)

### netrw

- [prichrd/netrw.nvim](https://github.com/prichrd/netrw.nvim) ![](https://img.shields.io/github/stars/prichrd/netrw.nvim) ![](https://img.shields.io/github/last-commit/prichrd/netrw.nvim) ![](https://img.shields.io/github/commit-activity/y/prichrd/netrw.nvim)
- [cvknage/netrw-tree.nvim](https://github.com/cvknage/netrw-tree.nvim) ![](https://img.shields.io/github/stars/cvknage/netrw-tree.nvim) ![](https://img.shields.io/github/last-commit/cvknage/netrw-tree.nvim) ![](https://img.shields.io/github/commit-activity/y/cvknage/netrw-tree.nvim)
- [idr4n/netrw-preview.nvim](https://github.com/idr4n/netrw-preview.nvim) ![](https://img.shields.io/github/stars/idr4n/netrw-preview.nvim) ![](https://img.shields.io/github/last-commit/idr4n/netrw-preview.nvim) ![](https://img.shields.io/github/commit-activity/y/idr4n/netrw-preview.nvim)
- [its-wasabi/netrw-icons.nvim](https://github.com/its-wasabi/netrw-icons.nvim) ![](https://img.shields.io/github/stars/its-wasabi/netrw-icons.nvim) ![](https://img.shields.io/github/last-commit/its-wasabi/netrw-icons.nvim) ![](https://img.shields.io/github/commit-activity/y/its-wasabi/netrw-icons.nvim)

### built-in directory buffer

- [comfysage/adorn.nvim](https://github.com/comfysage/adorn.nvim) ![](https://img.shields.io/github/stars/comfysage/adorn.nvim) ![](https://img.shields.io/github/last-commit/comfysage/adorn.nvim) ![](https://img.shields.io/github/commit-activity/y/comfysage/adorn.nvim)
- [3p5ilon/oil-status.nvim](https://github.com/3p5ilon/oil-status.nvim) ![](https://img.shields.io/github/stars/3p5ilon/oil-status.nvim) ![](https://img.shields.io/github/last-commit/3p5ilon/oil-status.nvim) ![](https://img.shields.io/github/commit-activity/y/3p5ilon/oil-status.nvim)
- [tox2ik/genja-oily.nvim](https://github.com/tox2ik/genja-oily.nvim) ![](https://img.shields.io/github/stars/tox2ik/genja-oily.nvim) ![](https://img.shields.io/github/last-commit/tox2ik/genja-oily.nvim) ![](https://img.shields.io/github/commit-activity/y/tox2ik/genja-oily.nvim)
- [jceb/directory-mappings.nvim](https://github.com/jceb/directory-mappings.nvim) ![](https://img.shields.io/github/stars/jceb/directory-mappings.nvim) ![](https://img.shields.io/github/last-commit/jceb/directory-mappings.nvim) ![](https://img.shields.io/github/commit-activity/y/jceb/directory-mappings.nvim)
- [lewis262626/dirtree.nvim](https://github.com/lewis262626/dirtree.nvim) ![](https://img.shields.io/github/stars/lewis262626/dirtree.nvim) ![](https://img.shields.io/github/last-commit/lewis262626/dirtree.nvim) ![](https://img.shields.io/github/commit-activity/y/lewis262626/dirtree.nvim)
- [dalmurii/RdSh5.nvim](https://github.com/dalmurii/RdSh5.nvim) ![](https://img.shields.io/github/stars/dalmurii/RdSh5.nvim) ![](https://img.shields.io/github/last-commit/dalmurii/RdSh5.nvim) ![](https://img.shields.io/github/commit-activity/y/dalmurii/RdSh5.nvim)

### Simple

- [sidofc/carbon.nvim](https://github.com/sidofc/carbon.nvim) ![](https://img.shields.io/github/stars/sidofc/carbon.nvim) ![](https://img.shields.io/github/last-commit/sidofc/carbon.nvim) ![](https://img.shields.io/github/commit-activity/y/sidofc/carbon.nvim)
- [elihunter173/dirbuf.nvim](https://github.com/elihunter173/dirbuf.nvim) ![](https://img.shields.io/github/stars/elihunter173/dirbuf.nvim) ![](https://img.shields.io/github/last-commit/elihunter173/dirbuf.nvim) ![](https://img.shields.io/github/commit-activity/y/elihunter173/dirbuf.nvim)
- [Furkanzmc/firvish.nvim](https://github.com/Furkanzmc/firvish.nvim) ![](https://img.shields.io/github/stars/Furkanzmc/firvish.nvim) ![](https://img.shields.io/github/last-commit/Furkanzmc/firvish.nvim) ![](https://img.shields.io/github/commit-activity/y/Furkanzmc/firvish.nvim)
- [uga-rosa/filittle.nvim](https://github.com/uga-rosa/filittle.nvim) ![](https://img.shields.io/github/stars/uga-rosa/filittle.nvim) ![](https://img.shields.io/github/last-commit/uga-rosa/filittle.nvim) ![](https://img.shields.io/github/commit-activity/y/uga-rosa/filittle.nvim)
- [bobrown101/minimal-nnn.nvim](https://github.com/bobrown101/minimal-nnn.nvim) ![](https://img.shields.io/github/stars/bobrown101/minimal-nnn.nvim) ![](https://img.shields.io/github/last-commit/bobrown101/minimal-nnn.nvim) ![](https://img.shields.io/github/commit-activity/y/bobrown101/minimal-nnn.nvim)
- [ten3roberts/graphene.nvim](https://github.com/ten3roberts/graphene.nvim) ![](https://img.shields.io/github/stars/ten3roberts/graphene.nvim) ![](https://img.shields.io/github/last-commit/ten3roberts/graphene.nvim) ![](https://img.shields.io/github/commit-activity/y/ten3roberts/graphene.nvim)
- [lewis6991/brodir.nvim](https://github.com/lewis6991/brodir.nvim) ![](https://img.shields.io/github/stars/lewis6991/brodir.nvim) ![](https://img.shields.io/github/last-commit/lewis6991/brodir.nvim) ![](https://img.shields.io/github/commit-activity/y/lewis6991/brodir.nvim)
- [kbario/spear.nvim](https://github.com/kbario/spear.nvim) ![](https://img.shields.io/github/stars/kbario/spear.nvim) ![](https://img.shields.io/github/last-commit/kbario/spear.nvim) ![](https://img.shields.io/github/commit-activity/y/kbario/spear.nvim)
- [bobrown101/fff.nvim](https://github.com/bobrown101/fff.nvim) ![](https://img.shields.io/github/stars/bobrown101/fff.nvim) ![](https://img.shields.io/github/last-commit/bobrown101/fff.nvim) ![](https://img.shields.io/github/commit-activity/y/bobrown101/fff.nvim)
- [Rizwanelansyah/simplyfile.nvim](https://github.com/Rizwanelansyah/simplyfile.nvim) ![](https://img.shields.io/github/stars/Rizwanelansyah/simplyfile.nvim) ![](https://img.shields.io/github/last-commit/Rizwanelansyah/simplyfile.nvim) ![](https://img.shields.io/github/commit-activity/y/Rizwanelansyah/simplyfile.nvim)
- [nganhkhoa/portal.nvim](https://github.com/nganhkhoa/portal.nvim) ![](https://img.shields.io/github/stars/nganhkhoa/portal.nvim) ![](https://img.shields.io/github/last-commit/nganhkhoa/portal.nvim) ![](https://img.shields.io/github/commit-activity/y/nganhkhoa/portal.nvim)
- [hubertk132/treedx.nvim](https://github.com/hubertk132/treedx.nvim) ![](https://img.shields.io/github/stars/hubertk132/treedx.nvim) ![](https://img.shields.io/github/last-commit/hubertk132/treedx.nvim) ![](https://img.shields.io/github/commit-activity/y/hubertk132/treedx.nvim)
- [latteyt/dirvish.nvim](https://github.com/latteyt/dirvish.nvim) ![](https://img.shields.io/github/stars/latteyt/dirvish.nvim) ![](https://img.shields.io/github/last-commit/latteyt/dirvish.nvim) ![](https://img.shields.io/github/commit-activity/y/latteyt/dirvish.nvim)
- [Jlesster/FileMatrix.nvim](https://github.com/Jlesster/FileMatrix.nvim) ![](https://img.shields.io/github/stars/Jlesster/FileMatrix.nvim) ![](https://img.shields.io/github/last-commit/Jlesster/FileMatrix.nvim) ![](https://img.shields.io/github/commit-activity/y/Jlesster/FileMatrix.nvim)

### Floating Style

- [TimUntersberger/neofs](https://github.com/TimUntersberger/neofs) ![](https://img.shields.io/github/stars/TimUntersberger/neofs) ![](https://img.shields.io/github/last-commit/TimUntersberger/neofs) ![](https://img.shields.io/github/commit-activity/y/TimUntersberger/neofs)
- [wingitman/listicles.nvim](https://github.com/wingitman/listicles.nvim) ![](https://img.shields.io/github/stars/wingitman/listicles.nvim) ![](https://img.shields.io/github/last-commit/wingitman/listicles.nvim) ![](https://img.shields.io/github/commit-activity/y/wingitman/listicles.nvim)
- [fehawen/nobro.nvim](https://github.com/fehawen/nobro.nvim) ![](https://img.shields.io/github/stars/fehawen/nobro.nvim) ![](https://img.shields.io/github/last-commit/fehawen/nobro.nvim) ![](https://img.shields.io/github/commit-activity/y/fehawen/nobro.nvim)
- [Muuuush/filess.nvim](https://github.com/Muuuush/filess.nvim) ![](https://img.shields.io/github/stars/Muuuush/filess.nvim) ![](https://img.shields.io/github/last-commit/Muuuush/filess.nvim) ![](https://img.shields.io/github/commit-activity/y/Muuuush/filess.nvim)

### FuzzyFinder Style

- [conweller/findr.vim](https://github.com/conweller/findr.vim) ![](https://img.shields.io/github/stars/conweller/findr.vim) ![](https://img.shields.io/github/last-commit/conweller/findr.vim) ![](https://img.shields.io/github/commit-activity/y/conweller/findr.vim)
- [nvim-telescope/telescope-file-browser.nvim](https://github.com/nvim-telescope/telescope-file-browser.nvim) ![](https://img.shields.io/github/stars/nvim-telescope/telescope-file-browser.nvim) ![](https://img.shields.io/github/last-commit/nvim-telescope/telescope-file-browser.nvim) ![](https://img.shields.io/github/commit-activity/y/nvim-telescope/telescope-file-browser.nvim)
- [is0n/fm-nvim](https://github.com/is0n/fm-nvim) ![](https://img.shields.io/github/stars/is0n/fm-nvim) ![](https://img.shields.io/github/last-commit/is0n/fm-nvim) ![](https://img.shields.io/github/commit-activity/y/is0n/fm-nvim)
- [Simondp/nvim-file_navigator](https://github.com/Simondp/nvim-file_navigator) ![](https://img.shields.io/github/stars/Simondp/nvim-file_navigator) ![](https://img.shields.io/github/last-commit/Simondp/nvim-file_navigator) ![](https://img.shields.io/github/commit-activity/y/Simondp/nvim-file_navigator)
- [nvim-jo/file-browser.nvim](https://github.com/nvim-jo/file-browser.nvim) ![](https://img.shields.io/github/stars/nvim-jo/file-browser.nvim) ![](https://img.shields.io/github/last-commit/nvim-jo/file-browser.nvim) ![](https://img.shields.io/github/commit-activity/y/nvim-jo/file-browser.nvim)
- [night0721/ccc.nvim](https://github.com/night0721/ccc.nvim) ![](https://img.shields.io/github/stars/night0721/ccc.nvim) ![](https://img.shields.io/github/last-commit/night0721/ccc.nvim) ![](https://img.shields.io/github/commit-activity/y/night0721/ccc.nvim)
- [youguanxinqing/find-file.nvim](https://github.com/youguanxinqing/find-file.nvim) ![](https://img.shields.io/github/stars/youguanxinqing/find-file.nvim) ![](https://img.shields.io/github/last-commit/youguanxinqing/find-file.nvim) ![](https://img.shields.io/github/commit-activity/y/youguanxinqing/find-file.nvim)
- [grecodavide/file_browser.nvim](https://github.com/grecodavide/file_browser.nvim) ![](https://img.shields.io/github/stars/grecodavide/file_browser.nvim) ![](https://img.shields.io/github/last-commit/grecodavide/file_browser.nvim) ![](https://img.shields.io/github/commit-activity/y/grecodavide/file_browser.nvim)
- [JonLD/snacks-file-browser.nvim](https://github.com/JonLD/snacks-file-browser.nvim) ![](https://img.shields.io/github/stars/JonLD/snacks-file-browser.nvim) ![](https://img.shields.io/github/last-commit/JonLD/snacks-file-browser.nvim) ![](https://img.shields.io/github/commit-activity/y/JonLD/snacks-file-browser.nvim)
- [alexmccray23/filebrowser-picker.nvim](https://github.com/alexmccray23/filebrowser-picker.nvim) ![](https://img.shields.io/github/stars/alexmccray23/filebrowser-picker.nvim) ![](https://img.shields.io/github/last-commit/alexmccray23/filebrowser-picker.nvim) ![](https://img.shields.io/github/commit-activity/y/alexmccray23/filebrowser-picker.nvim)
- [68mschmitt/DirQuest.nvim](https://github.com/68mschmitt/DirQuest.nvim) ![](https://img.shields.io/github/stars/68mschmitt/DirQuest.nvim) ![](https://img.shields.io/github/last-commit/68mschmitt/DirQuest.nvim) ![](https://img.shields.io/github/commit-activity/y/68mschmitt/DirQuest.nvim)
- [wym2010/spark.nvim](https://github.com/wym2010/spark.nvim) ![](https://img.shields.io/github/stars/wym2010/spark.nvim) ![](https://img.shields.io/github/last-commit/wym2010/spark.nvim) ![](https://img.shields.io/github/commit-activity/y/wym2010/spark.nvim)
- [dolmens/finder.nvim](https://github.com/dolmens/finder.nvim) ![](https://img.shields.io/github/stars/dolmens/finder.nvim) ![](https://img.shields.io/github/last-commit/dolmens/finder.nvim) ![](https://img.shields.io/github/commit-activity/y/dolmens/finder.nvim)
- [SoryEscobar/file-browser-fzf.nvim](https://github.com/SoryEscobar/file-browser-fzf.nvim) ![](https://img.shields.io/github/stars/SoryEscobar/file-browser-fzf.nvim) ![](https://img.shields.io/github/last-commit/SoryEscobar/file-browser-fzf.nvim) ![](https://img.shields.io/github/commit-activity/y/SoryEscobar/file-browser-fzf.nvim)

### Emacs style

- [X3eRo0/dired.nvim](https://github.com/X3eRo0/dired.nvim) ![](https://img.shields.io/github/stars/X3eRo0/dired.nvim) ![](https://img.shields.io/github/last-commit/X3eRo0/dired.nvim) ![](https://img.shields.io/github/commit-activity/y/X3eRo0/dired.nvim)
- [2hdddg/fex.nvim](https://github.com/2hdddg/fex.nvim) ![](https://img.shields.io/github/stars/2hdddg/fex.nvim) ![](https://img.shields.io/github/last-commit/2hdddg/fex.nvim) ![](https://img.shields.io/github/commit-activity/y/2hdddg/fex.nvim)
- [nvimdev/dired.nvim](https://github.com/nvimdev/dired.nvim) ![](https://img.shields.io/github/stars/nvimdev/dired.nvim) ![](https://img.shields.io/github/last-commit/nvimdev/dired.nvim) ![](https://img.shields.io/github/commit-activity/y/nvimdev/dired.nvim)

### nnn wrapper

- [luukvbaal/nnn.nvim](https://github.com/luukvbaal/nnn.nvim) ![](https://img.shields.io/github/stars/luukvbaal/nnn.nvim) ![](https://img.shields.io/github/last-commit/luukvbaal/nnn.nvim) ![](https://img.shields.io/github/commit-activity/y/luukvbaal/nnn.nvim)
- [ggustafsson/nnn-dir.nvim](https://github.com/ggustafsson/nnn-dir.nvim) ![](https://img.shields.io/github/stars/ggustafsson/nnn-dir.nvim) ![](https://img.shields.io/github/last-commit/ggustafsson/nnn-dir.nvim) ![](https://img.shields.io/github/commit-activity/y/ggustafsson/nnn-dir.nvim)

### ranger

- [ipod825/ranger.nvim](https://github.com/ipod825/ranger.nvim) ![](https://img.shields.io/github/stars/ipod825/ranger.nvim) ![](https://img.shields.io/github/last-commit/ipod825/ranger.nvim) ![](https://img.shields.io/github/commit-activity/y/ipod825/ranger.nvim)
- [kelly-lin/ranger.nvim](https://github.com/kelly-lin/ranger.nvim) ![](https://img.shields.io/github/stars/kelly-lin/ranger.nvim) ![](https://img.shields.io/github/last-commit/kelly-lin/ranger.nvim) ![](https://img.shields.io/github/commit-activity/y/kelly-lin/ranger.nvim)
- [theniceboy/joshuto.nvim](https://github.com/theniceboy/joshuto.nvim) ![](https://img.shields.io/github/stars/theniceboy/joshuto.nvim) ![](https://img.shields.io/github/last-commit/theniceboy/joshuto.nvim) ![](https://img.shields.io/github/commit-activity/y/theniceboy/joshuto.nvim)
- [Kicamon/ranger.nvim](https://github.com/Kicamon/ranger.nvim) ![](https://img.shields.io/github/stars/Kicamon/ranger.nvim) ![](https://img.shields.io/github/last-commit/Kicamon/ranger.nvim) ![](https://img.shields.io/github/commit-activity/y/Kicamon/ranger.nvim)
- [devallabharath/explorer.nvim](https://github.com/devallabharath/explorer.nvim) ![](https://img.shields.io/github/stars/devallabharath/explorer.nvim) ![](https://img.shields.io/github/last-commit/devallabharath/explorer.nvim) ![](https://img.shields.io/github/commit-activity/y/devallabharath/explorer.nvim)
- [thilobro/gofileyourself.nvim](https://github.com/thilobro/gofileyourself.nvim) ![](https://img.shields.io/github/stars/thilobro/gofileyourself.nvim) ![](https://img.shields.io/github/last-commit/thilobro/gofileyourself.nvim) ![](https://img.shields.io/github/commit-activity/y/thilobro/gofileyourself.nvim)
- [sontixyou/ranger.nvim](https://github.com/sontixyou/ranger.nvim) ![](https://img.shields.io/github/stars/sontixyou/ranger.nvim) ![](https://img.shields.io/github/last-commit/sontixyou/ranger.nvim) ![](https://img.shields.io/github/commit-activity/y/sontixyou/ranger.nvim)
- [vimburton/neoranger.nvim](https://github.com/vimburton/neoranger.nvim) ![](https://img.shields.io/github/stars/vimburton/neoranger.nvim) ![](https://img.shields.io/github/last-commit/vimburton/neoranger.nvim) ![](https://img.shields.io/github/commit-activity/y/vimburton/neoranger.nvim)
- [TheOddKn1ght/neoranger.nvim](https://github.com/TheOddKn1ght/neoranger.nvim) ![](https://img.shields.io/github/stars/TheOddKn1ght/neoranger.nvim) ![](https://img.shields.io/github/last-commit/TheOddKn1ght/neoranger.nvim) ![](https://img.shields.io/github/commit-activity/y/TheOddKn1ght/neoranger.nvim)

#### Joshuto

#### yazi

- [mikavilpas/yazi.nvim](https://github.com/mikavilpas/yazi.nvim) ![](https://img.shields.io/github/stars/mikavilpas/yazi.nvim) ![](https://img.shields.io/github/last-commit/mikavilpas/yazi.nvim) ![](https://img.shields.io/github/commit-activity/y/mikavilpas/yazi.nvim)
- [Kicamon/yazi.nvim](https://github.com/Kicamon/yazi.nvim) ![](https://img.shields.io/github/stars/Kicamon/yazi.nvim) ![](https://img.shields.io/github/last-commit/Kicamon/yazi.nvim) ![](https://img.shields.io/github/commit-activity/y/Kicamon/yazi.nvim)
- [MaJinjie/yazi-meta.nvim](https://github.com/MaJinjie/yazi-meta.nvim) ![](https://img.shields.io/github/stars/MaJinjie/yazi-meta.nvim) ![](https://img.shields.io/github/last-commit/MaJinjie/yazi-meta.nvim) ![](https://img.shields.io/github/commit-activity/y/MaJinjie/yazi-meta.nvim)
- [KamiSenpai64/nvim-yazi](https://github.com/KamiSenpai64/nvim-yazi) ![](https://img.shields.io/github/stars/KamiSenpai64/nvim-yazi) ![](https://img.shields.io/github/last-commit/KamiSenpai64/nvim-yazi) ![](https://img.shields.io/github/commit-activity/y/KamiSenpai64/nvim-yazi)
- [Durelius/yazi-lsp-info.nvim](https://github.com/Durelius/yazi-lsp-info.nvim) ![](https://img.shields.io/github/stars/Durelius/yazi-lsp-info.nvim) ![](https://img.shields.io/github/last-commit/Durelius/yazi-lsp-info.nvim) ![](https://img.shields.io/github/commit-activity/y/Durelius/yazi-lsp-info.nvim)
- [kevinhwang91/nvim-yzfm](https://github.com/kevinhwang91/nvim-yzfm) ![](https://img.shields.io/github/stars/kevinhwang91/nvim-yzfm) ![](https://img.shields.io/github/last-commit/kevinhwang91/nvim-yzfm) ![](https://img.shields.io/github/commit-activity/y/kevinhwang91/nvim-yzfm)

### fm

- [qkzk/fm-picker.nvim](https://github.com/qkzk/fm-picker.nvim) ![](https://img.shields.io/github/stars/qkzk/fm-picker.nvim) ![](https://img.shields.io/github/last-commit/qkzk/fm-picker.nvim) ![](https://img.shields.io/github/commit-activity/y/qkzk/fm-picker.nvim)

### superfile

- [aquibbaig/superfile.nvim](https://github.com/aquibbaig/superfile.nvim) ![](https://img.shields.io/github/stars/aquibbaig/superfile.nvim) ![](https://img.shields.io/github/last-commit/aquibbaig/superfile.nvim) ![](https://img.shields.io/github/commit-activity/y/aquibbaig/superfile.nvim)
- [sonictim/superfile.nvim](https://github.com/sonictim/superfile.nvim) ![](https://img.shields.io/github/stars/sonictim/superfile.nvim) ![](https://img.shields.io/github/last-commit/sonictim/superfile.nvim) ![](https://img.shields.io/github/commit-activity/y/sonictim/superfile.nvim)

### lf wrapper

- [coldpatch/lf-simple.nvim](https://github.com/coldpatch/lf-simple.nvim) ![](https://img.shields.io/github/stars/coldpatch/lf-simple.nvim) ![](https://img.shields.io/github/last-commit/coldpatch/lf-simple.nvim) ![](https://img.shields.io/github/commit-activity/y/coldpatch/lf-simple.nvim)
- [jackielii/snacks-lf.nvim](https://github.com/jackielii/snacks-lf.nvim) ![](https://img.shields.io/github/stars/jackielii/snacks-lf.nvim) ![](https://img.shields.io/github/last-commit/jackielii/snacks-lf.nvim) ![](https://img.shields.io/github/commit-activity/y/jackielii/snacks-lf.nvim)

### Network File Manager

- [miversen33/netman.nvim](https://github.com/miversen33/netman.nvim) ![](https://img.shields.io/github/stars/miversen33/netman.nvim) ![](https://img.shields.io/github/last-commit/miversen33/netman.nvim) ![](https://img.shields.io/github/commit-activity/y/miversen33/netman.nvim)
- [iharkatkavets/remotify.nvim](https://github.com/iharkatkavets/remotify.nvim) ![](https://img.shields.io/github/stars/iharkatkavets/remotify.nvim) ![](https://img.shields.io/github/last-commit/iharkatkavets/remotify.nvim) ![](https://img.shields.io/github/commit-activity/y/iharkatkavets/remotify.nvim)
- [poppanda/zero.nvim](https://github.com/poppanda/zero.nvim) ![](https://img.shields.io/github/stars/poppanda/zero.nvim) ![](https://img.shields.io/github/last-commit/poppanda/zero.nvim) ![](https://img.shields.io/github/commit-activity/y/poppanda/zero.nvim)
- [hdoi/mewrw.nvim](https://github.com/hdoi/mewrw.nvim) ![](https://img.shields.io/github/stars/hdoi/mewrw.nvim) ![](https://img.shields.io/github/last-commit/hdoi/mewrw.nvim) ![](https://img.shields.io/github/commit-activity/y/hdoi/mewrw.nvim)
- [pedrosanto90/neo-tree-ssh.nvim](https://github.com/pedrosanto90/neo-tree-ssh.nvim) ![](https://img.shields.io/github/stars/pedrosanto90/neo-tree-ssh.nvim) ![](https://img.shields.io/github/last-commit/pedrosanto90/neo-tree-ssh.nvim) ![](https://img.shields.io/github/commit-activity/y/pedrosanto90/neo-tree-ssh.nvim)
- [j4rviscmd/nvim-scp](https://github.com/j4rviscmd/nvim-scp) ![](https://img.shields.io/github/stars/j4rviscmd/nvim-scp) ![](https://img.shields.io/github/last-commit/j4rviscmd/nvim-scp) ![](https://img.shields.io/github/commit-activity/y/j4rviscmd/nvim-scp)

### Open directory

- [tomato3713/hijack-open-directory.nvim](https://github.com/tomato3713/hijack-open-directory.nvim) ![](https://img.shields.io/github/stars/tomato3713/hijack-open-directory.nvim) ![](https://img.shields.io/github/last-commit/tomato3713/hijack-open-directory.nvim) ![](https://img.shields.io/github/commit-activity/y/tomato3713/hijack-open-directory.nvim)
- [metalelf0/supermover.nvim](https://github.com/metalelf0/supermover.nvim) ![](https://img.shields.io/github/stars/metalelf0/supermover.nvim) ![](https://img.shields.io/github/last-commit/metalelf0/supermover.nvim) ![](https://img.shields.io/github/commit-activity/y/metalelf0/supermover.nvim)
- [fbuchlak/telescope-directory.nvim](https://github.com/fbuchlak/telescope-directory.nvim) ![](https://img.shields.io/github/stars/fbuchlak/telescope-directory.nvim) ![](https://img.shields.io/github/last-commit/fbuchlak/telescope-directory.nvim) ![](https://img.shields.io/github/commit-activity/y/fbuchlak/telescope-directory.nvim)
- [albenisolmos/telescope-oil.nvim](https://github.com/albenisolmos/telescope-oil.nvim) ![](https://img.shields.io/github/stars/albenisolmos/telescope-oil.nvim) ![](https://img.shields.io/github/last-commit/albenisolmos/telescope-oil.nvim) ![](https://img.shields.io/github/commit-activity/y/albenisolmos/telescope-oil.nvim)
- [synic/telescope-dirpicker.nvim](https://github.com/synic/telescope-dirpicker.nvim) ![](https://img.shields.io/github/stars/synic/telescope-dirpicker.nvim) ![](https://img.shields.io/github/last-commit/synic/telescope-dirpicker.nvim) ![](https://img.shields.io/github/commit-activity/y/synic/telescope-dirpicker.nvim)
- [otavioschwanck/fzf-lua-explorer.nvim](https://github.com/otavioschwanck/fzf-lua-explorer.nvim) ![](https://img.shields.io/github/stars/otavioschwanck/fzf-lua-explorer.nvim) ![](https://img.shields.io/github/last-commit/otavioschwanck/fzf-lua-explorer.nvim) ![](https://img.shields.io/github/commit-activity/y/otavioschwanck/fzf-lua-explorer.nvim)

### Find specific file

- [afj8z/helpfile.nvim](https://github.com/afj8z/helpfile.nvim) ![](https://img.shields.io/github/stars/afj8z/helpfile.nvim) ![](https://img.shields.io/github/last-commit/afj8z/helpfile.nvim) ![](https://img.shields.io/github/commit-activity/y/afj8z/helpfile.nvim)
- [janecodelife/folders-bookmark.nvim](https://github.com/janecodelife/folders-bookmark.nvim) ![](https://img.shields.io/github/stars/janecodelife/folders-bookmark.nvim) ![](https://img.shields.io/github/last-commit/janecodelife/folders-bookmark.nvim) ![](https://img.shields.io/github/commit-activity/y/janecodelife/folders-bookmark.nvim)

### Filer switcher

- [glmlm/file-association.nvim](https://github.com/glmlm/file-association.nvim) ![](https://img.shields.io/github/stars/glmlm/file-association.nvim) ![](https://img.shields.io/github/last-commit/glmlm/file-association.nvim) ![](https://img.shields.io/github/commit-activity/y/glmlm/file-association.nvim)
- [ingur/fzf-oil.nvim](https://github.com/ingur/fzf-oil.nvim) ![](https://img.shields.io/github/stars/ingur/fzf-oil.nvim) ![](https://img.shields.io/github/last-commit/ingur/fzf-oil.nvim) ![](https://img.shields.io/github/commit-activity/y/ingur/fzf-oil.nvim)

### broot

- [aohoyd/broot.nvim](https://github.com/aohoyd/broot.nvim) ![](https://img.shields.io/github/stars/aohoyd/broot.nvim) ![](https://img.shields.io/github/last-commit/aohoyd/broot.nvim) ![](https://img.shields.io/github/commit-activity/y/aohoyd/broot.nvim)

### Create directory

- [aikooo7/funnyfiles.nvim](https://github.com/aikooo7/funnyfiles.nvim) ![](https://img.shields.io/github/stars/aikooo7/funnyfiles.nvim) ![](https://img.shields.io/github/last-commit/aikooo7/funnyfiles.nvim) ![](https://img.shields.io/github/commit-activity/y/aikooo7/funnyfiles.nvim)

### Create file

- [sociale11/touche.nvim](https://github.com/sociale11/touche.nvim) ![](https://img.shields.io/github/stars/sociale11/touche.nvim) ![](https://img.shields.io/github/last-commit/sociale11/touche.nvim) ![](https://img.shields.io/github/commit-activity/y/sociale11/touche.nvim)
- [nocere-dev/spawn.nvim](https://github.com/nocere-dev/spawn.nvim) ![](https://img.shields.io/github/stars/nocere-dev/spawn.nvim) ![](https://img.shields.io/github/last-commit/nocere-dev/spawn.nvim) ![](https://img.shields.io/github/commit-activity/y/nocere-dev/spawn.nvim)
- [hpcsc/create-path.nvim](https://github.com/hpcsc/create-path.nvim) ![](https://img.shields.io/github/stars/hpcsc/create-path.nvim) ![](https://img.shields.io/github/last-commit/hpcsc/create-path.nvim) ![](https://img.shields.io/github/commit-activity/y/hpcsc/create-path.nvim)
- [CRY-TeX/advanced-new-file.nvim](https://github.com/CRY-TeX/advanced-new-file.nvim) ![](https://img.shields.io/github/stars/CRY-TeX/advanced-new-file.nvim) ![](https://img.shields.io/github/last-commit/CRY-TeX/advanced-new-file.nvim) ![](https://img.shields.io/github/commit-activity/y/CRY-TeX/advanced-new-file.nvim)

### Tree View

- [amlanjlahkar/splitree.nvim](https://github.com/amlanjlahkar/splitree.nvim) ![](https://img.shields.io/github/stars/amlanjlahkar/splitree.nvim) ![](https://img.shields.io/github/last-commit/amlanjlahkar/splitree.nvim) ![](https://img.shields.io/github/commit-activity/y/amlanjlahkar/splitree.nvim)
- [elanmed/tree.nvim](https://github.com/elanmed/tree.nvim) ![](https://img.shields.io/github/stars/elanmed/tree.nvim) ![](https://img.shields.io/github/last-commit/elanmed/tree.nvim) ![](https://img.shields.io/github/commit-activity/y/elanmed/tree.nvim)
- [DanielTellier/multi-tree.nvim](https://github.com/DanielTellier/multi-tree.nvim) ![](https://img.shields.io/github/stars/DanielTellier/multi-tree.nvim) ![](https://img.shields.io/github/last-commit/DanielTellier/multi-tree.nvim) ![](https://img.shields.io/github/commit-activity/y/DanielTellier/multi-tree.nvim)
- [keathmilligan/super-tree.nvim](https://github.com/keathmilligan/super-tree.nvim) ![](https://img.shields.io/github/stars/keathmilligan/super-tree.nvim) ![](https://img.shields.io/github/last-commit/keathmilligan/super-tree.nvim) ![](https://img.shields.io/github/commit-activity/y/keathmilligan/super-tree.nvim)
- [nabekou29/trev.nvim](https://github.com/nabekou29/trev.nvim) ![](https://img.shields.io/github/stars/nabekou29/trev.nvim) ![](https://img.shields.io/github/last-commit/nabekou29/trev.nvim) ![](https://img.shields.io/github/commit-activity/y/nabekou29/trev.nvim)
- [hl037/filetreeasy.nvim](https://github.com/hl037/filetreeasy.nvim) ![](https://img.shields.io/github/stars/hl037/filetreeasy.nvim) ![](https://img.shields.io/github/last-commit/hl037/filetreeasy.nvim) ![](https://img.shields.io/github/commit-activity/y/hl037/filetreeasy.nvim)
  - [hl037/treeasy.nvim](https://github.com/hl037/treeasy.nvim) ![](https://img.shields.io/github/stars/hl037/treeasy.nvim) ![](https://img.shields.io/github/last-commit/hl037/treeasy.nvim) ![](https://img.shields.io/github/commit-activity/y/hl037/treeasy.nvim)
- [0ax1/tree.nvim](https://github.com/0ax1/tree.nvim) ![](https://img.shields.io/github/stars/0ax1/tree.nvim) ![](https://img.shields.io/github/last-commit/0ax1/tree.nvim) ![](https://img.shields.io/github/commit-activity/y/0ax1/tree.nvim)
- [tadashi-aikawa/etoile.nvim](https://github.com/tadashi-aikawa/etoile.nvim) ![](https://img.shields.io/github/stars/tadashi-aikawa/etoile.nvim) ![](https://img.shields.io/github/last-commit/tadashi-aikawa/etoile.nvim) ![](https://img.shields.io/github/commit-activity/y/tadashi-aikawa/etoile.nvim)
- [HundredBillion/svgtree.nvim](https://github.com/HundredBillion/svgtree.nvim) ![](https://img.shields.io/github/stars/HundredBillion/svgtree.nvim) ![](https://img.shields.io/github/last-commit/HundredBillion/svgtree.nvim) ![](https://img.shields.io/github/commit-activity/y/HundredBillion/svgtree.nvim)
- [WKDSteve/filetree.nvim](https://github.com/WKDSteve/filetree.nvim) ![](https://img.shields.io/github/stars/WKDSteve/filetree.nvim) ![](https://img.shields.io/github/last-commit/WKDSteve/filetree.nvim) ![](https://img.shields.io/github/commit-activity/y/WKDSteve/filetree.nvim)
- [Tyy47/f-tree.nvim](https://github.com/Tyy47/f-tree.nvim) ![](https://img.shields.io/github/stars/Tyy47/f-tree.nvim) ![](https://img.shields.io/github/last-commit/Tyy47/f-tree.nvim) ![](https://img.shields.io/github/commit-activity/y/Tyy47/f-tree.nvim)
- [LCEBurton/tree-view.nvim](https://github.com/LCEBurton/tree-view.nvim) ![](https://img.shields.io/github/stars/LCEBurton/tree-view.nvim) ![](https://img.shields.io/github/last-commit/LCEBurton/tree-view.nvim) ![](https://img.shields.io/github/commit-activity/y/LCEBurton/tree-view.nvim)
- [ue555/nvpm-tree.nvim](https://github.com/ue555/nvpm-tree.nvim) ![](https://img.shields.io/github/stars/ue555/nvpm-tree.nvim) ![](https://img.shields.io/github/last-commit/ue555/nvpm-tree.nvim) ![](https://img.shields.io/github/commit-activity/y/ue555/nvpm-tree.nvim)
- [Jacky-Lzx/file-tools.nvim](https://github.com/Jacky-Lzx/file-tools.nvim) ![](https://img.shields.io/github/stars/Jacky-Lzx/file-tools.nvim) ![](https://img.shields.io/github/last-commit/Jacky-Lzx/file-tools.nvim) ![](https://img.shields.io/github/commit-activity/y/Jacky-Lzx/file-tools.nvim)
- [statiolake/nvim-tree-ui.devhub](https://github.com/statiolake/nvim-tree-ui.devhub) ![](https://img.shields.io/github/stars/statiolake/nvim-tree-ui.devhub) ![](https://img.shields.io/github/last-commit/statiolake/nvim-tree-ui.devhub) ![](https://img.shields.io/github/commit-activity/y/statiolake/nvim-tree-ui.devhub)
- [aferro-dev/nvim-pathfinder](https://github.com/aferro-dev/nvim-pathfinder) ![](https://img.shields.io/github/stars/aferro-dev/nvim-pathfinder) ![](https://img.shields.io/github/last-commit/aferro-dev/nvim-pathfinder) ![](https://img.shields.io/github/commit-activity/y/aferro-dev/nvim-pathfinder)
- [nyatsui/luafx.nvim](https://github.com/nyatsui/luafx.nvim) ![](https://img.shields.io/github/stars/nyatsui/luafx.nvim) ![](https://img.shields.io/github/last-commit/nyatsui/luafx.nvim) ![](https://img.shields.io/github/commit-activity/y/nyatsui/luafx.nvim)
- [tyzerrr/sap.nvim](https://github.com/tyzerrr/sap.nvim) ![](https://img.shields.io/github/stars/tyzerrr/sap.nvim) ![](https://img.shields.io/github/last-commit/tyzerrr/sap.nvim) ![](https://img.shields.io/github/commit-activity/y/tyzerrr/sap.nvim)
- [GurpsEnjoyer/jank.nvim](https://github.com/GurpsEnjoyer/jank.nvim) ![](https://img.shields.io/github/stars/GurpsEnjoyer/jank.nvim) ![](https://img.shields.io/github/last-commit/GurpsEnjoyer/jank.nvim) ![](https://img.shields.io/github/commit-activity/y/GurpsEnjoyer/jank.nvim)
- [synchronal/sidebar.nvim](https://github.com/synchronal/sidebar.nvim) ![](https://img.shields.io/github/stars/synchronal/sidebar.nvim) ![](https://img.shields.io/github/last-commit/synchronal/sidebar.nvim) ![](https://img.shields.io/github/commit-activity/y/synchronal/sidebar.nvim)
- [luisfer-cli/file-tree-aerial.nvim](https://github.com/luisfer-cli/file-tree-aerial.nvim) ![](https://img.shields.io/github/stars/luisfer-cli/file-tree-aerial.nvim) ![](https://img.shields.io/github/last-commit/luisfer-cli/file-tree-aerial.nvim) ![](https://img.shields.io/github/commit-activity/y/luisfer-cli/file-tree-aerial.nvim)
- [yukimemi/futae.nvim](https://github.com/yukimemi/futae.nvim) ![](https://img.shields.io/github/stars/yukimemi/futae.nvim) ![](https://img.shields.io/github/last-commit/yukimemi/futae.nvim) ![](https://img.shields.io/github/commit-activity/y/yukimemi/futae.nvim)
- [kylesnowschwartz/sidetree.nvim](https://github.com/kylesnowschwartz/sidetree.nvim) ![](https://img.shields.io/github/stars/kylesnowschwartz/sidetree.nvim) ![](https://img.shields.io/github/last-commit/kylesnowschwartz/sidetree.nvim) ![](https://img.shields.io/github/commit-activity/y/kylesnowschwartz/sidetree.nvim)

### File rename

- [JulienZD/file-case-gen.nvim](https://github.com/JulienZD/file-case-gen.nvim) ![](https://img.shields.io/github/stars/JulienZD/file-case-gen.nvim) ![](https://img.shields.io/github/last-commit/JulienZD/file-case-gen.nvim) ![](https://img.shields.io/github/commit-activity/y/JulienZD/file-case-gen.nvim)
- [marcesengel/renamer.nvim](https://github.com/marcesengel/renamer.nvim) ![](https://img.shields.io/github/stars/marcesengel/renamer.nvim) ![](https://img.shields.io/github/last-commit/marcesengel/renamer.nvim) ![](https://img.shields.io/github/commit-activity/y/marcesengel/renamer.nvim)
- [opsaaaaa/movefile.nvim](https://github.com/opsaaaaa/movefile.nvim) ![](https://img.shields.io/github/stars/opsaaaaa/movefile.nvim) ![](https://img.shields.io/github/last-commit/opsaaaaa/movefile.nvim) ![](https://img.shields.io/github/commit-activity/y/opsaaaaa/movefile.nvim)
- [tiyn/file-renamer.nvim](https://github.com/tiyn/file-renamer.nvim) ![](https://img.shields.io/github/stars/tiyn/file-renamer.nvim) ![](https://img.shields.io/github/last-commit/tiyn/file-renamer.nvim) ![](https://img.shields.io/github/commit-activity/y/tiyn/file-renamer.nvim)
- [dbestevez/rename.nvim](https://github.com/dbestevez/rename.nvim) ![](https://img.shields.io/github/stars/dbestevez/rename.nvim) ![](https://img.shields.io/github/last-commit/dbestevez/rename.nvim) ![](https://img.shields.io/github/commit-activity/y/dbestevez/rename.nvim)

### Trash

- [yaeju1205/trash.nvim](https://github.com/yaeju1205/trash.nvim) ![](https://img.shields.io/github/stars/yaeju1205/trash.nvim) ![](https://img.shields.io/github/last-commit/yaeju1205/trash.nvim) ![](https://img.shields.io/github/commit-activity/y/yaeju1205/trash.nvim)
- [babarot/rm.nvim](https://github.com/babarot/rm.nvim) ![](https://img.shields.io/github/stars/babarot/rm.nvim) ![](https://img.shields.io/github/last-commit/babarot/rm.nvim) ![](https://img.shields.io/github/commit-activity/y/babarot/rm.nvim)

### Elio

- [Xpos587/elio.nvim](https://github.com/Xpos587/elio.nvim) ![](https://img.shields.io/github/stars/Xpos587/elio.nvim) ![](https://img.shields.io/github/last-commit/Xpos587/elio.nvim) ![](https://img.shields.io/github/commit-activity/y/Xpos587/elio.nvim)
- [hsanson/elio.nvim](https://github.com/hsanson/elio.nvim) ![](https://img.shields.io/github/stars/hsanson/elio.nvim) ![](https://img.shields.io/github/last-commit/hsanson/elio.nvim) ![](https://img.shields.io/github/commit-activity/y/hsanson/elio.nvim)

### Tuzi

- [WayenVan/tuzi.nvim](https://github.com/WayenVan/tuzi.nvim) ![](https://img.shields.io/github/stars/WayenVan/tuzi.nvim) ![](https://img.shields.io/github/last-commit/WayenVan/tuzi.nvim) ![](https://img.shields.io/github/commit-activity/y/WayenVan/tuzi.nvim)

### nnnyaz

- [TonyLocP/nnnyaz.nvim](https://github.com/TonyLocP/nnnyaz.nvim) ![](https://img.shields.io/github/stars/TonyLocP/nnnyaz.nvim) ![](https://img.shields.io/github/last-commit/TonyLocP/nnnyaz.nvim) ![](https://img.shields.io/github/commit-activity/y/TonyLocP/nnnyaz.nvim)
