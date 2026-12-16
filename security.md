# Table of Contents

<!-- toc -->

- [Security](#security)
  - [Scan](#scan)
  - [Security Code Review](#security-code-review)
  - [Fluid Attacks](#fluid-attacks)
  - [Secrets](#secrets)
  - [Password Manager](#password-manager)
    - [KeePassXC](#keepassxc)
    - [1Password](#1password)
  - [Encrypt](#encrypt)
- [Privacy](#privacy)
- [GPG](#gpg)
  - [Keychain](#keychain)
- [Mask](#mask)
- [Sigma rule](#sigma-rule)
- [Vulnerability test](#vulnerability-test)
- [Solana](#solana)
- [SARIF](#sarif)
- [docket](#docket)

<!-- tocstop -->

## Security

- [laytan/cloak.nvim](https://github.com/laytan/cloak.nvim) ![](https://img.shields.io/github/stars/laytan/cloak.nvim) ![](https://img.shields.io/github/last-commit/laytan/cloak.nvim) ![](https://img.shields.io/github/commit-activity/y/laytan/cloak.nvim)
- [kurotych/ccryptor.nvim](https://github.com/kurotych/ccryptor.nvim) ![](https://img.shields.io/github/stars/kurotych/ccryptor.nvim) ![](https://img.shields.io/github/last-commit/kurotych/ccryptor.nvim) ![](https://img.shields.io/github/commit-activity/y/kurotych/ccryptor.nvim)
- [roberte777/keep-it-secret.nvim](https://github.com/roberte777/keep-it-secret.nvim) ![](https://img.shields.io/github/stars/roberte777/keep-it-secret.nvim) ![](https://img.shields.io/github/last-commit/roberte777/keep-it-secret.nvim) ![](https://img.shields.io/github/commit-activity/y/roberte777/keep-it-secret.nvim)
- [Praczet/encrypt-text.nvim](https://github.com/Praczet/encrypt-text.nvim) ![](https://img.shields.io/github/stars/Praczet/encrypt-text.nvim) ![](https://img.shields.io/github/last-commit/Praczet/encrypt-text.nvim) ![](https://img.shields.io/github/commit-activity/y/Praczet/encrypt-text.nvim)
- [Kolkhis/streamer-mode.nvim](https://github.com/Kolkhis/streamer-mode.nvim) ![](https://img.shields.io/github/stars/Kolkhis/streamer-mode.nvim) ![](https://img.shields.io/github/last-commit/Kolkhis/streamer-mode.nvim) ![](https://img.shields.io/github/commit-activity/y/Kolkhis/streamer-mode.nvim)
- [prismatic-koi/nvim-sops](https://github.com/prismatic-koi/nvim-sops) ![](https://img.shields.io/github/stars/prismatic-koi/nvim-sops) ![](https://img.shields.io/github/last-commit/prismatic-koi/nvim-sops) ![](https://img.shields.io/github/commit-activity/y/prismatic-koi/nvim-sops)
- [KingMichaelPark/age.nvim](https://github.com/KingMichaelPark/age.nvim) ![](https://img.shields.io/github/stars/KingMichaelPark/age.nvim) ![](https://img.shields.io/github/last-commit/KingMichaelPark/age.nvim) ![](https://img.shields.io/github/commit-activity/y/KingMichaelPark/age.nvim)
- [bgaillard/readonly.nvim](https://github.com/bgaillard/readonly.nvim) ![](https://img.shields.io/github/stars/bgaillard/readonly.nvim) ![](https://img.shields.io/github/last-commit/bgaillard/readonly.nvim) ![](https://img.shields.io/github/commit-activity/y/bgaillard/readonly.nvim)
- [GeekMasher/DevSecInspect.nvim](https://github.com/GeekMasher/DevSecInspect.nvim) ![](https://img.shields.io/github/stars/GeekMasher/DevSecInspect.nvim) ![](https://img.shields.io/github/last-commit/GeekMasher/DevSecInspect.nvim) ![](https://img.shields.io/github/commit-activity/y/GeekMasher/DevSecInspect.nvim)
- [michaelPotter/secure-settings.nvim](https://github.com/michaelPotter/secure-settings.nvim) ![](https://img.shields.io/github/stars/michaelPotter/secure-settings.nvim) ![](https://img.shields.io/github/last-commit/michaelPotter/secure-settings.nvim) ![](https://img.shields.io/github/commit-activity/y/michaelPotter/secure-settings.nvim)
- [fouladi/ccrypt-wrapper.nvim](https://github.com/fouladi/ccrypt-wrapper.nvim) ![](https://img.shields.io/github/stars/fouladi/ccrypt-wrapper.nvim) ![](https://img.shields.io/github/last-commit/fouladi/ccrypt-wrapper.nvim) ![](https://img.shields.io/github/commit-activity/y/fouladi/ccrypt-wrapper.nvim)
- [MannuVilasara/env-hide.nvim](https://github.com/MannuVilasara/env-hide.nvim) ![](https://img.shields.io/github/stars/MannuVilasara/env-hide.nvim) ![](https://img.shields.io/github/last-commit/MannuVilasara/env-hide.nvim) ![](https://img.shields.io/github/commit-activity/y/MannuVilasara/env-hide.nvim)
- [stasfilin/nvim-sandman](https://github.com/stasfilin/nvim-sandman) ![](https://img.shields.io/github/stars/stasfilin/nvim-sandman) ![](https://img.shields.io/github/last-commit/stasfilin/nvim-sandman) ![](https://img.shields.io/github/commit-activity/y/stasfilin/nvim-sandman)
- [anotherhadi/jwt-tui.nvim](https://github.com/anotherhadi/jwt-tui.nvim) ![](https://img.shields.io/github/stars/anotherhadi/jwt-tui.nvim) ![](https://img.shields.io/github/last-commit/anotherhadi/jwt-tui.nvim) ![](https://img.shields.io/github/commit-activity/y/anotherhadi/jwt-tui.nvim)
- [minoritea/icebox.nvim](https://github.com/minoritea/icebox.nvim) ![](https://img.shields.io/github/stars/minoritea/icebox.nvim) ![](https://img.shields.io/github/last-commit/minoritea/icebox.nvim) ![](https://img.shields.io/github/commit-activity/y/minoritea/icebox.nvim)
- [xynorash/xyno-sandbox.nvim](https://github.com/xynorash/xyno-sandbox.nvim) ![](https://img.shields.io/github/stars/xynorash/xyno-sandbox.nvim) ![](https://img.shields.io/github/last-commit/xynorash/xyno-sandbox.nvim) ![](https://img.shields.io/github/commit-activity/y/xynorash/xyno-sandbox.nvim)
- [AlexPiquard/trust.nvim](https://github.com/AlexPiquard/trust.nvim) ![](https://img.shields.io/github/stars/AlexPiquard/trust.nvim) ![](https://img.shields.io/github/last-commit/AlexPiquard/trust.nvim) ![](https://img.shields.io/github/commit-activity/y/AlexPiquard/trust.nvim)
- [PixxelFD/vc-jwt-decoder.nvim](https://github.com/PixxelFD/vc-jwt-decoder.nvim) ![](https://img.shields.io/github/stars/PixxelFD/vc-jwt-decoder.nvim) ![](https://img.shields.io/github/last-commit/PixxelFD/vc-jwt-decoder.nvim) ![](https://img.shields.io/github/commit-activity/y/PixxelFD/vc-jwt-decoder.nvim)

### Scan

- [Poojsri/nvim-secscan](https://github.com/Poojsri/nvim-secscan) ![](https://img.shields.io/github/stars/Poojsri/nvim-secscan) ![](https://img.shields.io/github/last-commit/Poojsri/nvim-secscan) ![](https://img.shields.io/github/commit-activity/y/Poojsri/nvim-secscan)
- [johnsaigle/zizmor.nvim](https://github.com/johnsaigle/zizmor.nvim) ![](https://img.shields.io/github/stars/johnsaigle/zizmor.nvim) ![](https://img.shields.io/github/last-commit/johnsaigle/zizmor.nvim) ![](https://img.shields.io/github/commit-activity/y/johnsaigle/zizmor.nvim)
- [f0rest3xplorer/redline.nvim](https://github.com/f0rest3xplorer/redline.nvim) ![](https://img.shields.io/github/stars/f0rest3xplorer/redline.nvim) ![](https://img.shields.io/github/last-commit/f0rest3xplorer/redline.nvim) ![](https://img.shields.io/github/commit-activity/y/f0rest3xplorer/redline.nvim)
- [qwexvf/aegis.nvim](https://github.com/qwexvf/aegis.nvim) ![](https://img.shields.io/github/stars/qwexvf/aegis.nvim) ![](https://img.shields.io/github/last-commit/qwexvf/aegis.nvim) ![](https://img.shields.io/github/commit-activity/y/qwexvf/aegis.nvim)
- [JohnKingKong/impostor-pkg.nvim](https://github.com/JohnKingKong/impostor-pkg.nvim) ![](https://img.shields.io/github/stars/JohnKingKong/impostor-pkg.nvim) ![](https://img.shields.io/github/last-commit/JohnKingKong/impostor-pkg.nvim) ![](https://img.shields.io/github/commit-activity/y/JohnKingKong/impostor-pkg.nvim)
- [fionn/nvim-taint-analysis](https://github.com/fionn/nvim-taint-analysis) ![](https://img.shields.io/github/stars/fionn/nvim-taint-analysis) ![](https://img.shields.io/github/last-commit/fionn/nvim-taint-analysis) ![](https://img.shields.io/github/commit-activity/y/fionn/nvim-taint-analysis)
- [yechielw/cx-ast.nvim](https://github.com/yechielw/cx-ast.nvim) ![](https://img.shields.io/github/stars/yechielw/cx-ast.nvim) ![](https://img.shields.io/github/last-commit/yechielw/cx-ast.nvim) ![](https://img.shields.io/github/commit-activity/y/yechielw/cx-ast.nvim)
- [j4flmao/secret-scanner.nvim](https://github.com/j4flmao/secret-scanner.nvim) ![](https://img.shields.io/github/stars/j4flmao/secret-scanner.nvim) ![](https://img.shields.io/github/last-commit/j4flmao/secret-scanner.nvim) ![](https://img.shields.io/github/commit-activity/y/j4flmao/secret-scanner.nvim)
- [gadventures/wiz.nvim](https://github.com/gadventures/wiz.nvim) ![](https://img.shields.io/github/stars/gadventures/wiz.nvim) ![](https://img.shields.io/github/last-commit/gadventures/wiz.nvim) ![](https://img.shields.io/github/commit-activity/y/gadventures/wiz.nvim)

### Security Code Review

- [h0pes/screw.nvim](https://github.com/h0pes/screw.nvim) ![](https://img.shields.io/github/stars/h0pes/screw.nvim) ![](https://img.shields.io/github/last-commit/h0pes/screw.nvim) ![](https://img.shields.io/github/commit-activity/y/h0pes/screw.nvim)
- [0xricksanchez/vitriol.nvim](https://github.com/0xricksanchez/vitriol.nvim) ![](https://img.shields.io/github/stars/0xricksanchez/vitriol.nvim) ![](https://img.shields.io/github/last-commit/0xricksanchez/vitriol.nvim) ![](https://img.shields.io/github/commit-activity/y/0xricksanchez/vitriol.nvim)
- [sebastianosrt/nvim-weaudit](https://github.com/sebastianosrt/nvim-weaudit) ![](https://img.shields.io/github/stars/sebastianosrt/nvim-weaudit) ![](https://img.shields.io/github/last-commit/sebastianosrt/nvim-weaudit) ![](https://img.shields.io/github/commit-activity/y/sebastianosrt/nvim-weaudit)
- [irwinarruda/vimmune.nvim](https://github.com/irwinarruda/vimmune.nvim) ![](https://img.shields.io/github/stars/irwinarruda/vimmune.nvim) ![](https://img.shields.io/github/last-commit/irwinarruda/vimmune.nvim) ![](https://img.shields.io/github/commit-activity/y/irwinarruda/vimmune.nvim)

### Fluid Attacks

- [caverav/retrieves.nvim](https://github.com/caverav/retrieves.nvim) ![](https://img.shields.io/github/stars/caverav/retrieves.nvim) ![](https://img.shields.io/github/last-commit/caverav/retrieves.nvim) ![](https://img.shields.io/github/commit-activity/y/caverav/retrieves.nvim)

### Secrets

- [connerohnesorge/doppler.nvim](https://github.com/connerohnesorge/doppler.nvim) ![](https://img.shields.io/github/stars/connerohnesorge/doppler.nvim) ![](https://img.shields.io/github/last-commit/connerohnesorge/doppler.nvim) ![](https://img.shields.io/github/commit-activity/y/connerohnesorge/doppler.nvim)
- [lemarsu/sops.nvim](https://github.com/lemarsu/sops.nvim) ![](https://img.shields.io/github/stars/lemarsu/sops.nvim) ![](https://img.shields.io/github/last-commit/lemarsu/sops.nvim) ![](https://img.shields.io/github/commit-activity/y/lemarsu/sops.nvim)
- [diogo464/sops.nvim](https://github.com/diogo464/sops.nvim) ![](https://img.shields.io/github/stars/diogo464/sops.nvim) ![](https://img.shields.io/github/last-commit/diogo464/sops.nvim) ![](https://img.shields.io/github/commit-activity/y/diogo464/sops.nvim)
- [BB223/redact_pass.nvim](https://github.com/BB223/redact_pass.nvim) ![](https://img.shields.io/github/stars/BB223/redact_pass.nvim) ![](https://img.shields.io/github/last-commit/BB223/redact_pass.nvim) ![](https://img.shields.io/github/commit-activity/y/BB223/redact_pass.nvim)
- [anokfireball/sops-edit.nvim](https://github.com/anokfireball/sops-edit.nvim) ![](https://img.shields.io/github/stars/anokfireball/sops-edit.nvim) ![](https://img.shields.io/github/last-commit/anokfireball/sops-edit.nvim) ![](https://img.shields.io/github/commit-activity/y/anokfireball/sops-edit.nvim)
- [jellydn/tiny-cloak.nvim](https://github.com/jellydn/tiny-cloak.nvim) ![](https://img.shields.io/github/stars/jellydn/tiny-cloak.nvim) ![](https://img.shields.io/github/last-commit/jellydn/tiny-cloak.nvim) ![](https://img.shields.io/github/commit-activity/y/jellydn/tiny-cloak.nvim)
- [zeybek/camouflage.nvim](https://github.com/zeybek/camouflage.nvim) ![](https://img.shields.io/github/stars/zeybek/camouflage.nvim) ![](https://img.shields.io/github/last-commit/zeybek/camouflage.nvim) ![](https://img.shields.io/github/commit-activity/y/zeybek/camouflage.nvim)
- [pedropombeiro/uncloak.nvim](https://github.com/pedropombeiro/uncloak.nvim) ![](https://img.shields.io/github/stars/pedropombeiro/uncloak.nvim) ![](https://img.shields.io/github/last-commit/pedropombeiro/uncloak.nvim) ![](https://img.shields.io/github/commit-activity/y/pedropombeiro/uncloak.nvim)
- [RMTT/sops.nvim](https://github.com/RMTT/sops.nvim) ![](https://img.shields.io/github/stars/RMTT/sops.nvim) ![](https://img.shields.io/github/last-commit/RMTT/sops.nvim) ![](https://img.shields.io/github/commit-activity/y/RMTT/sops.nvim)
- [jmpTeixeira02/sops.nvim](https://github.com/jmpTeixeira02/sops.nvim) ![](https://img.shields.io/github/stars/jmpTeixeira02/sops.nvim) ![](https://img.shields.io/github/last-commit/jmpTeixeira02/sops.nvim) ![](https://img.shields.io/github/commit-activity/y/jmpTeixeira02/sops.nvim)
- [wbr4inst0p/nvim-keychain](https://github.com/wbr4inst0p/nvim-keychain) ![](https://img.shields.io/github/stars/wbr4inst0p/nvim-keychain) ![](https://img.shields.io/github/last-commit/wbr4inst0p/nvim-keychain) ![](https://img.shields.io/github/commit-activity/y/wbr4inst0p/nvim-keychain)
- [karleinarb/lazysecrets.nvim](https://github.com/karleinarb/lazysecrets.nvim) ![](https://img.shields.io/github/stars/karleinarb/lazysecrets.nvim) ![](https://img.shields.io/github/last-commit/karleinarb/lazysecrets.nvim) ![](https://img.shields.io/github/commit-activity/y/karleinarb/lazysecrets.nvim)
- [thomazmoura/locksmith.nvim](https://github.com/thomazmoura/locksmith.nvim) ![](https://img.shields.io/github/stars/thomazmoura/locksmith.nvim) ![](https://img.shields.io/github/last-commit/thomazmoura/locksmith.nvim) ![](https://img.shields.io/github/commit-activity/y/thomazmoura/locksmith.nvim)
- [rjousse18/openbao.nvim](https://github.com/rjousse18/openbao.nvim) ![](https://img.shields.io/github/stars/rjousse18/openbao.nvim) ![](https://img.shields.io/github/last-commit/rjousse18/openbao.nvim) ![](https://img.shields.io/github/commit-activity/y/rjousse18/openbao.nvim)

### Password Manager

- [nacro90/omen.nvim](https://github.com/nacro90/omen.nvim) ![](https://img.shields.io/github/stars/nacro90/omen.nvim) ![](https://img.shields.io/github/last-commit/nacro90/omen.nvim) ![](https://img.shields.io/github/commit-activity/y/nacro90/omen.nvim)
- [mrjones2014/op.nvim](https://github.com/mrjones2014/op.nvim) ![](https://img.shields.io/github/stars/mrjones2014/op.nvim) ![](https://img.shields.io/github/last-commit/mrjones2014/op.nvim) ![](https://img.shields.io/github/commit-activity/y/mrjones2014/op.nvim)
- [NeverW8/nvim_pw.nvim](https://github.com/NeverW8/nvim_pw.nvim) ![](https://img.shields.io/github/stars/NeverW8/nvim_pw.nvim) ![](https://img.shields.io/github/last-commit/NeverW8/nvim_pw.nvim) ![](https://img.shields.io/github/commit-activity/y/NeverW8/nvim_pw.nvim)
- [jwvictor/nvim-cubby](https://github.com/jwvictor/nvim-cubby) ![](https://img.shields.io/github/stars/jwvictor/nvim-cubby) ![](https://img.shields.io/github/last-commit/jwvictor/nvim-cubby) ![](https://img.shields.io/github/commit-activity/y/jwvictor/nvim-cubby)
- [aashan10/passbolt.nvim](https://github.com/aashan10/passbolt.nvim) ![](https://img.shields.io/github/stars/aashan10/passbolt.nvim) ![](https://img.shields.io/github/last-commit/aashan10/passbolt.nvim) ![](https://img.shields.io/github/commit-activity/y/aashan10/passbolt.nvim)
- [fionn/nvim-redact-pass](https://github.com/fionn/nvim-redact-pass) ![](https://img.shields.io/github/stars/fionn/nvim-redact-pass) ![](https://img.shields.io/github/last-commit/fionn/nvim-redact-pass) ![](https://img.shields.io/github/commit-activity/y/fionn/nvim-redact-pass)
- [davidmh/pass.nvim](https://github.com/davidmh/pass.nvim) ![](https://img.shields.io/github/stars/davidmh/pass.nvim) ![](https://img.shields.io/github/last-commit/davidmh/pass.nvim) ![](https://img.shields.io/github/commit-activity/y/davidmh/pass.nvim)

#### KeePassXC

- [alexruzenhack/keepassxc-cli-butler.nvim](https://github.com/alexruzenhack/keepassxc-cli-butler.nvim) ![](https://img.shields.io/github/stars/alexruzenhack/keepassxc-cli-butler.nvim) ![](https://img.shields.io/github/last-commit/alexruzenhack/keepassxc-cli-butler.nvim) ![](https://img.shields.io/github/commit-activity/y/alexruzenhack/keepassxc-cli-butler.nvim)

#### 1Password

- [simeonoff/1password.nvim](https://github.com/simeonoff/1password.nvim) ![](https://img.shields.io/github/stars/simeonoff/1password.nvim) ![](https://img.shields.io/github/last-commit/simeonoff/1password.nvim) ![](https://img.shields.io/github/commit-activity/y/simeonoff/1password.nvim)
- [SektorCERT/op-secret-peek.nvim](https://github.com/SektorCERT/op-secret-peek.nvim) ![](https://img.shields.io/github/stars/SektorCERT/op-secret-peek.nvim) ![](https://img.shields.io/github/last-commit/SektorCERT/op-secret-peek.nvim) ![](https://img.shields.io/github/commit-activity/y/SektorCERT/op-secret-peek.nvim)
- [gwenwindflower/provisions.nvim](https://github.com/gwenwindflower/provisions.nvim) ![](https://img.shields.io/github/stars/gwenwindflower/provisions.nvim) ![](https://img.shields.io/github/last-commit/gwenwindflower/provisions.nvim) ![](https://img.shields.io/github/commit-activity/y/gwenwindflower/provisions.nvim)

### Encrypt

- [elentok/encrypt.nvim](https://github.com/elentok/encrypt.nvim) ![](https://img.shields.io/github/stars/elentok/encrypt.nvim) ![](https://img.shields.io/github/last-commit/elentok/encrypt.nvim) ![](https://img.shields.io/github/commit-activity/y/elentok/encrypt.nvim)
- [trixnz/sops.nvim](https://github.com/trixnz/sops.nvim) ![](https://img.shields.io/github/stars/trixnz/sops.nvim) ![](https://img.shields.io/github/last-commit/trixnz/sops.nvim) ![](https://img.shields.io/github/commit-activity/y/trixnz/sops.nvim)
- [MrMichou/nvim-hiera.nvim](https://github.com/MrMichou/nvim-hiera.nvim) ![](https://img.shields.io/github/stars/MrMichou/nvim-hiera.nvim) ![](https://img.shields.io/github/last-commit/MrMichou/nvim-hiera.nvim) ![](https://img.shields.io/github/commit-activity/y/MrMichou/nvim-hiera.nvim)
- [surgiie/encbuf.nvim](https://github.com/surgiie/encbuf.nvim) ![](https://img.shields.io/github/stars/surgiie/encbuf.nvim) ![](https://img.shields.io/github/last-commit/surgiie/encbuf.nvim) ![](https://img.shields.io/github/commit-activity/y/surgiie/encbuf.nvim)
- [artstisen/marbles.nvim](https://github.com/artstisen/marbles.nvim) ![](https://img.shields.io/github/stars/artstisen/marbles.nvim) ![](https://img.shields.io/github/last-commit/artstisen/marbles.nvim) ![](https://img.shields.io/github/commit-activity/y/artstisen/marbles.nvim)
- [iharkatkavets/fcrypt.nvim](https://github.com/iharkatkavets/fcrypt.nvim) ![](https://img.shields.io/github/stars/iharkatkavets/fcrypt.nvim) ![](https://img.shields.io/github/last-commit/iharkatkavets/fcrypt.nvim) ![](https://img.shields.io/github/commit-activity/y/iharkatkavets/fcrypt.nvim)
- [abaj8494/bytelocker.nvim](https://github.com/abaj8494/bytelocker.nvim) ![](https://img.shields.io/github/stars/abaj8494/bytelocker.nvim) ![](https://img.shields.io/github/last-commit/abaj8494/bytelocker.nvim) ![](https://img.shields.io/github/commit-activity/y/abaj8494/bytelocker.nvim)
- [enie123/sops.nvim](https://github.com/enie123/sops.nvim) ![](https://img.shields.io/github/stars/enie123/sops.nvim) ![](https://img.shields.io/github/last-commit/enie123/sops.nvim) ![](https://img.shields.io/github/commit-activity/y/enie123/sops.nvim)
- [atmask/sops.nvim](https://github.com/atmask/sops.nvim) ![](https://img.shields.io/github/stars/atmask/sops.nvim) ![](https://img.shields.io/github/last-commit/atmask/sops.nvim) ![](https://img.shields.io/github/commit-activity/y/atmask/sops.nvim)
- [Thrimbda/sops.nvim](https://github.com/Thrimbda/sops.nvim) ![](https://img.shields.io/github/stars/Thrimbda/sops.nvim) ![](https://img.shields.io/github/last-commit/Thrimbda/sops.nvim) ![](https://img.shields.io/github/commit-activity/y/Thrimbda/sops.nvim)
- [volkangulen/ansible-vault-encrypt.nvim](https://github.com/volkangulen/ansible-vault-encrypt.nvim) ![](https://img.shields.io/github/stars/volkangulen/ansible-vault-encrypt.nvim) ![](https://img.shields.io/github/last-commit/volkangulen/ansible-vault-encrypt.nvim) ![](https://img.shields.io/github/commit-activity/y/volkangulen/ansible-vault-encrypt.nvim)
- [adalbertjnr/pemviewer.nvim](https://github.com/adalbertjnr/pemviewer.nvim) ![](https://img.shields.io/github/stars/adalbertjnr/pemviewer.nvim) ![](https://img.shields.io/github/last-commit/adalbertjnr/pemviewer.nvim) ![](https://img.shields.io/github/commit-activity/y/adalbertjnr/pemviewer.nvim)
- [masterj122517/Jen.nvim](https://github.com/masterj122517/Jen.nvim) ![](https://img.shields.io/github/stars/masterj122517/Jen.nvim) ![](https://img.shields.io/github/last-commit/masterj122517/Jen.nvim) ![](https://img.shields.io/github/commit-activity/y/masterj122517/Jen.nvim)
- [modulomedito/rookie_aes.nvim](https://github.com/modulomedito/rookie_aes.nvim) ![](https://img.shields.io/github/stars/modulomedito/rookie_aes.nvim) ![](https://img.shields.io/github/last-commit/modulomedito/rookie_aes.nvim) ![](https://img.shields.io/github/commit-activity/y/modulomedito/rookie_aes.nvim)
- [modulomedito/rookie_ssl.nvim](https://github.com/modulomedito/rookie_ssl.nvim) ![](https://img.shields.io/github/stars/modulomedito/rookie_ssl.nvim) ![](https://img.shields.io/github/last-commit/modulomedito/rookie_ssl.nvim) ![](https://img.shields.io/github/commit-activity/y/modulomedito/rookie_ssl.nvim)
- [tar80/cryption.nvim](https://github.com/tar80/cryption.nvim) ![](https://img.shields.io/github/stars/tar80/cryption.nvim) ![](https://img.shields.io/github/last-commit/tar80/cryption.nvim) ![](https://img.shields.io/github/commit-activity/y/tar80/cryption.nvim)
- [dawidd6/nvim-sops](https://github.com/dawidd6/nvim-sops) ![](https://img.shields.io/github/stars/dawidd6/nvim-sops) ![](https://img.shields.io/github/last-commit/dawidd6/nvim-sops) ![](https://img.shields.io/github/commit-activity/y/dawidd6/nvim-sops)
- [TheConcours/pq-age.nvim](https://github.com/TheConcours/pq-age.nvim) ![](https://img.shields.io/github/stars/TheConcours/pq-age.nvim) ![](https://img.shields.io/github/last-commit/TheConcours/pq-age.nvim) ![](https://img.shields.io/github/commit-activity/y/TheConcours/pq-age.nvim)
- [konradmalik/sops.nvim](https://github.com/konradmalik/sops.nvim) ![](https://img.shields.io/github/stars/konradmalik/sops.nvim) ![](https://img.shields.io/github/last-commit/konradmalik/sops.nvim) ![](https://img.shields.io/github/commit-activity/y/konradmalik/sops.nvim)
- [gdemoro/inline-age.nvim](https://github.com/gdemoro/inline-age.nvim) ![](https://img.shields.io/github/stars/gdemoro/inline-age.nvim) ![](https://img.shields.io/github/last-commit/gdemoro/inline-age.nvim) ![](https://img.shields.io/github/commit-activity/y/gdemoro/inline-age.nvim)
- [nicholasmello/age-pass.nvim](https://github.com/nicholasmello/age-pass.nvim) ![](https://img.shields.io/github/stars/nicholasmello/age-pass.nvim) ![](https://img.shields.io/github/last-commit/nicholasmello/age-pass.nvim) ![](https://img.shields.io/github/commit-activity/y/nicholasmello/age-pass.nvim)
- [so1ve/tiny-age.nvim](https://github.com/so1ve/tiny-age.nvim) ![](https://img.shields.io/github/stars/so1ve/tiny-age.nvim) ![](https://img.shields.io/github/last-commit/so1ve/tiny-age.nvim) ![](https://img.shields.io/github/commit-activity/y/so1ve/tiny-age.nvim)
- [knowald/sops.nvim](https://github.com/knowald/sops.nvim) ![](https://img.shields.io/github/stars/knowald/sops.nvim) ![](https://img.shields.io/github/last-commit/knowald/sops.nvim) ![](https://img.shields.io/github/commit-activity/y/knowald/sops.nvim)
- [Himpoke/nvim-ansible-vault](https://github.com/Himpoke/nvim-ansible-vault) ![](https://img.shields.io/github/stars/Himpoke/nvim-ansible-vault) ![](https://img.shields.io/github/last-commit/Himpoke/nvim-ansible-vault) ![](https://img.shields.io/github/commit-activity/y/Himpoke/nvim-ansible-vault)

## Privacy

- [skeletony007/private-mode.nvim](https://github.com/skeletony007/private-mode.nvim) ![](https://img.shields.io/github/stars/skeletony007/private-mode.nvim) ![](https://img.shields.io/github/last-commit/skeletony007/private-mode.nvim) ![](https://img.shields.io/github/commit-activity/y/skeletony007/private-mode.nvim)
- [vipul-sharma20/privacy-mode.nvim](https://github.com/vipul-sharma20/privacy-mode.nvim) ![](https://img.shields.io/github/stars/vipul-sharma20/privacy-mode.nvim) ![](https://img.shields.io/github/last-commit/vipul-sharma20/privacy-mode.nvim) ![](https://img.shields.io/github/commit-activity/y/vipul-sharma20/privacy-mode.nvim)
- [cxwx/shadowMyName.nvim](https://github.com/cxwx/shadowMyName.nvim) ![](https://img.shields.io/github/stars/cxwx/shadowMyName.nvim) ![](https://img.shields.io/github/last-commit/cxwx/shadowMyName.nvim) ![](https://img.shields.io/github/commit-activity/y/cxwx/shadowMyName.nvim)

## GPG

- [defyus/doxly.nvim](https://github.com/defyus/doxly.nvim) ![](https://img.shields.io/github/stars/defyus/doxly.nvim) ![](https://img.shields.io/github/last-commit/defyus/doxly.nvim) ![](https://img.shields.io/github/commit-activity/y/defyus/doxly.nvim)
- [benoror/gpg.nvim](https://github.com/benoror/gpg.nvim) ![](https://img.shields.io/github/stars/benoror/gpg.nvim) ![](https://img.shields.io/github/last-commit/benoror/gpg.nvim) ![](https://img.shields.io/github/commit-activity/y/benoror/gpg.nvim)
- [markbragin/pivo.nvim](https://github.com/markbragin/pivo.nvim) ![](https://img.shields.io/github/stars/markbragin/pivo.nvim) ![](https://img.shields.io/github/last-commit/markbragin/pivo.nvim) ![](https://img.shields.io/github/commit-activity/y/markbragin/pivo.nvim)
- [icarios-dev/privymd.nvim](https://github.com/icarios-dev/privymd.nvim) ![](https://img.shields.io/github/stars/icarios-dev/privymd.nvim) ![](https://img.shields.io/github/last-commit/icarios-dev/privymd.nvim) ![](https://img.shields.io/github/commit-activity/y/icarios-dev/privymd.nvim)
- [zhafacai/authinfo.nvim](https://github.com/zhafacai/authinfo.nvim) ![](https://img.shields.io/github/stars/zhafacai/authinfo.nvim) ![](https://img.shields.io/github/last-commit/zhafacai/authinfo.nvim) ![](https://img.shields.io/github/commit-activity/y/zhafacai/authinfo.nvim)
- [dijeferson/gpg.nvim](https://github.com/dijeferson/gpg.nvim) ![](https://img.shields.io/github/stars/dijeferson/gpg.nvim) ![](https://img.shields.io/github/last-commit/dijeferson/gpg.nvim) ![](https://img.shields.io/github/commit-activity/y/dijeferson/gpg.nvim)
- [grahamlopez/softlock.nvim](https://github.com/grahamlopez/softlock.nvim) ![](https://img.shields.io/github/stars/grahamlopez/softlock.nvim) ![](https://img.shields.io/github/last-commit/grahamlopez/softlock.nvim) ![](https://img.shields.io/github/commit-activity/y/grahamlopez/softlock.nvim)

### Keychain

- [actionshrimp/keychain-environment.nvim](https://github.com/actionshrimp/keychain-environment.nvim) ![](https://img.shields.io/github/stars/actionshrimp/keychain-environment.nvim) ![](https://img.shields.io/github/last-commit/actionshrimp/keychain-environment.nvim) ![](https://img.shields.io/github/commit-activity/y/actionshrimp/keychain-environment.nvim)

## Mask

- [ChrisO345/shroud.nvim](https://github.com/ChrisO345/shroud.nvim) ![](https://img.shields.io/github/stars/ChrisO345/shroud.nvim) ![](https://img.shields.io/github/last-commit/ChrisO345/shroud.nvim) ![](https://img.shields.io/github/commit-activity/y/ChrisO345/shroud.nvim)
- [kjaymiller/nvim-secrets](https://github.com/kjaymiller/nvim-secrets) ![](https://img.shields.io/github/stars/kjaymiller/nvim-secrets) ![](https://img.shields.io/github/last-commit/kjaymiller/nvim-secrets) ![](https://img.shields.io/github/commit-activity/y/kjaymiller/nvim-secrets)

## Sigma rule

- [pop-ecx/sigma_picker.nvim](https://github.com/pop-ecx/sigma_picker.nvim) ![](https://img.shields.io/github/stars/pop-ecx/sigma_picker.nvim) ![](https://img.shields.io/github/last-commit/pop-ecx/sigma_picker.nvim) ![](https://img.shields.io/github/commit-activity/y/pop-ecx/sigma_picker.nvim)

## Vulnerability test

- [propilideno/vulntest.nvim](https://github.com/propilideno/vulntest.nvim) ![](https://img.shields.io/github/stars/propilideno/vulntest.nvim) ![](https://img.shields.io/github/last-commit/propilideno/vulntest.nvim) ![](https://img.shields.io/github/commit-activity/y/propilideno/vulntest.nvim)
- [devjasha/bounty.nvim](https://github.com/devjasha/bounty.nvim) ![](https://img.shields.io/github/stars/devjasha/bounty.nvim) ![](https://img.shields.io/github/last-commit/devjasha/bounty.nvim) ![](https://img.shields.io/github/commit-activity/y/devjasha/bounty.nvim)

## Solana

- [johnsaigle/solana-radar.nvim](https://github.com/johnsaigle/solana-radar.nvim) ![](https://img.shields.io/github/stars/johnsaigle/solana-radar.nvim) ![](https://img.shields.io/github/last-commit/johnsaigle/solana-radar.nvim) ![](https://img.shields.io/github/commit-activity/y/johnsaigle/solana-radar.nvim)

## SARIF

- [nifey/sarif.nvim](https://github.com/nifey/sarif.nvim) ![](https://img.shields.io/github/stars/nifey/sarif.nvim) ![](https://img.shields.io/github/last-commit/nifey/sarif.nvim) ![](https://img.shields.io/github/commit-activity/y/nifey/sarif.nvim)
- [fguisso/sfer.nvim](https://github.com/fguisso/sfer.nvim) ![](https://img.shields.io/github/stars/fguisso/sfer.nvim) ![](https://img.shields.io/github/last-commit/fguisso/sfer.nvim) ![](https://img.shields.io/github/commit-activity/y/fguisso/sfer.nvim)
- [goropikari/sarif.nvim](https://github.com/goropikari/sarif.nvim) ![](https://img.shields.io/github/stars/goropikari/sarif.nvim) ![](https://img.shields.io/github/last-commit/goropikari/sarif.nvim) ![](https://img.shields.io/github/commit-activity/y/goropikari/sarif.nvim)

## docket
