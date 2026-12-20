# Table of Contents

<!-- toc -->

- [Neovim Usage Analytics](#neovim-usage-analytics)
  - [Coding time](#coding-time)
    - [Timewarrior](#timewarrior)
    - [Solidtime](#solidtime)
    - [ActivityWatch](#activitywatch)
    - [Local](#local)
  - [Wakatime](#wakatime)
  - [Mapping stat](#mapping-stat)
  - [Typing speed](#typing-speed)
  - [Writing metrics](#writing-metrics)
  - [Operation Log](#operation-log)
  - [Clockify](#clockify)
  - [Clockwork](#clockwork)
  - [Performance Test](#performance-test)
- [Neovim Profiler](#neovim-profiler)
- [Code Statistics](#code-statistics)

<!-- tocstop -->

## Neovim Usage Analytics

- [diego-rapoport/wt.nvim](https://github.com/diego-rapoport/wt.nvim) ![](https://img.shields.io/github/stars/diego-rapoport/wt.nvim) ![](https://img.shields.io/github/last-commit/diego-rapoport/wt.nvim) ![](https://img.shields.io/github/commit-activity/y/diego-rapoport/wt.nvim)
- [rohanorton/mytime.nvim](https://github.com/rohanorton/mytime.nvim) ![](https://img.shields.io/github/stars/rohanorton/mytime.nvim) ![](https://img.shields.io/github/last-commit/rohanorton/mytime.nvim) ![](https://img.shields.io/github/commit-activity/y/rohanorton/mytime.nvim)
- [gaborvecsei/usage-tracker.nvim](https://github.com/gaborvecsei/usage-tracker.nvim) ![](https://img.shields.io/github/stars/gaborvecsei/usage-tracker.nvim) ![](https://img.shields.io/github/last-commit/gaborvecsei/usage-tracker.nvim) ![](https://img.shields.io/github/commit-activity/y/gaborvecsei/usage-tracker.nvim)
- [kimpors/progress.nvim](https://github.com/kimpors/progress.nvim) ![](https://img.shields.io/github/stars/kimpors/progress.nvim) ![](https://img.shields.io/github/last-commit/kimpors/progress.nvim) ![](https://img.shields.io/github/commit-activity/y/kimpors/progress.nvim)
- [Lamby777/timewasted.nvim](https://github.com/Lamby777/timewasted.nvim) ![](https://img.shields.io/github/stars/Lamby777/timewasted.nvim) ![](https://img.shields.io/github/last-commit/Lamby777/timewasted.nvim) ![](https://img.shields.io/github/commit-activity/y/Lamby777/timewasted.nvim)
- [OscarCreator/keystats.nvim](https://github.com/OscarCreator/keystats.nvim) ![](https://img.shields.io/github/stars/OscarCreator/keystats.nvim) ![](https://img.shields.io/github/last-commit/OscarCreator/keystats.nvim) ![](https://img.shields.io/github/commit-activity/y/OscarCreator/keystats.nvim)
- [FriedemannG/klog.nvim](https://github.com/FriedemannG/klog.nvim) ![](https://img.shields.io/github/stars/FriedemannG/klog.nvim) ![](https://img.shields.io/github/last-commit/FriedemannG/klog.nvim) ![](https://img.shields.io/github/commit-activity/y/FriedemannG/klog.nvim)
- [rymdlego/readtime.nvim](https://github.com/rymdlego/readtime.nvim) ![](https://img.shields.io/github/stars/rymdlego/readtime.nvim) ![](https://img.shields.io/github/last-commit/rymdlego/readtime.nvim) ![](https://img.shields.io/github/commit-activity/y/rymdlego/readtime.nvim)
- [Forsigg/daily-symbols-count.nvim](https://github.com/Forsigg/daily-symbols-count.nvim) ![](https://img.shields.io/github/stars/Forsigg/daily-symbols-count.nvim) ![](https://img.shields.io/github/last-commit/Forsigg/daily-symbols-count.nvim) ![](https://img.shields.io/github/commit-activity/y/Forsigg/daily-symbols-count.nvim)
- [lincore81/eigenzeit.nvim](https://github.com/lincore81/eigenzeit.nvim) ![](https://img.shields.io/github/stars/lincore81/eigenzeit.nvim) ![](https://img.shields.io/github/last-commit/lincore81/eigenzeit.nvim) ![](https://img.shields.io/github/commit-activity/y/lincore81/eigenzeit.nvim)
- [maorun/timeTrack.nvim](https://github.com/maorun/timeTrack.nvim) ![](https://img.shields.io/github/stars/maorun/timeTrack.nvim) ![](https://img.shields.io/github/last-commit/maorun/timeTrack.nvim) ![](https://img.shields.io/github/commit-activity/y/maorun/timeTrack.nvim)
- [3rd/time-tracker.nvim](https://github.com/3rd/time-tracker.nvim) ![](https://img.shields.io/github/stars/3rd/time-tracker.nvim) ![](https://img.shields.io/github/last-commit/3rd/time-tracker.nvim) ![](https://img.shields.io/github/commit-activity/y/3rd/time-tracker.nvim)
- [Aityz/usage.nvim](https://github.com/Aityz/usage.nvim) ![](https://img.shields.io/github/stars/Aityz/usage.nvim) ![](https://img.shields.io/github/last-commit/Aityz/usage.nvim) ![](https://img.shields.io/github/commit-activity/y/Aityz/usage.nvim)
- [felipejoribeiro/dunedo.nvim](https://github.com/felipejoribeiro/dunedo.nvim) ![](https://img.shields.io/github/stars/felipejoribeiro/dunedo.nvim) ![](https://img.shields.io/github/last-commit/felipejoribeiro/dunedo.nvim) ![](https://img.shields.io/github/commit-activity/y/felipejoribeiro/dunedo.nvim)
- [mgastonportillo/yerbreak.nvim](https://github.com/mgastonportillo/yerbreak.nvim) ![](https://img.shields.io/github/stars/mgastonportillo/yerbreak.nvim) ![](https://img.shields.io/github/last-commit/mgastonportillo/yerbreak.nvim) ![](https://img.shields.io/github/commit-activity/y/mgastonportillo/yerbreak.nvim)
- [guilhermec-costa/Tracker.nvim](https://github.com/guilhermec-costa/Tracker.nvim) ![](https://img.shields.io/github/stars/guilhermec-costa/Tracker.nvim) ![](https://img.shields.io/github/last-commit/guilhermec-costa/Tracker.nvim) ![](https://img.shields.io/github/commit-activity/y/guilhermec-costa/Tracker.nvim)
- [QuentinGruber/timespent.nvim](https://github.com/QuentinGruber/timespent.nvim) ![](https://img.shields.io/github/stars/QuentinGruber/timespent.nvim) ![](https://img.shields.io/github/last-commit/QuentinGruber/timespent.nvim) ![](https://img.shields.io/github/commit-activity/y/QuentinGruber/timespent.nvim)
- [lnus/stalker.nvim](https://github.com/lnus/stalker.nvim) ![](https://img.shields.io/github/stars/lnus/stalker.nvim) ![](https://img.shields.io/github/last-commit/lnus/stalker.nvim) ![](https://img.shields.io/github/commit-activity/y/lnus/stalker.nvim)
- [jmwinn21/habit-tracker.nvim](https://github.com/jmwinn21/habit-tracker.nvim) ![](https://img.shields.io/github/stars/jmwinn21/habit-tracker.nvim) ![](https://img.shields.io/github/last-commit/jmwinn21/habit-tracker.nvim) ![](https://img.shields.io/github/commit-activity/y/jmwinn21/habit-tracker.nvim)
- [Shingi-Michael/StreakTracker.nvim](https://github.com/Shingi-Michael/StreakTracker.nvim) ![](https://img.shields.io/github/stars/Shingi-Michael/StreakTracker.nvim) ![](https://img.shields.io/github/last-commit/Shingi-Michael/StreakTracker.nvim) ![](https://img.shields.io/github/commit-activity/y/Shingi-Michael/StreakTracker.nvim)
- [jmkel/quantity.nvim](https://github.com/jmkel/quantity.nvim) ![](https://img.shields.io/github/stars/jmkel/quantity.nvim) ![](https://img.shields.io/github/last-commit/jmkel/quantity.nvim) ![](https://img.shields.io/github/commit-activity/y/jmkel/quantity.nvim)
- [TomJo2000/clocwork.nvim](https://github.com/TomJo2000/clocwork.nvim) ![](https://img.shields.io/github/stars/TomJo2000/clocwork.nvim) ![](https://img.shields.io/github/last-commit/TomJo2000/clocwork.nvim) ![](https://img.shields.io/github/commit-activity/y/TomJo2000/clocwork.nvim)
- [17xande/track-action.nvim](https://github.com/17xande/track-action.nvim) ![](https://img.shields.io/github/stars/17xande/track-action.nvim) ![](https://img.shields.io/github/last-commit/17xande/track-action.nvim) ![](https://img.shields.io/github/commit-activity/y/17xande/track-action.nvim)
- [mtarld/tempo.nvim](https://github.com/mtarld/tempo.nvim) ![](https://img.shields.io/github/stars/mtarld/tempo.nvim) ![](https://img.shields.io/github/last-commit/mtarld/tempo.nvim) ![](https://img.shields.io/github/commit-activity/y/mtarld/tempo.nvim)
- [Josie5734/NeoStats.nvim](https://github.com/Josie5734/NeoStats.nvim) ![](https://img.shields.io/github/stars/Josie5734/NeoStats.nvim) ![](https://img.shields.io/github/last-commit/Josie5734/NeoStats.nvim) ![](https://img.shields.io/github/commit-activity/y/Josie5734/NeoStats.nvim)
- [samonide/timesense.nvim](https://github.com/samonide/timesense.nvim) ![](https://img.shields.io/github/stars/samonide/timesense.nvim) ![](https://img.shields.io/github/last-commit/samonide/timesense.nvim) ![](https://img.shields.io/github/commit-activity/y/samonide/timesense.nvim)
- [kristijanhusak/usage-tracker.nvim](https://github.com/kristijanhusak/usage-tracker.nvim) ![](https://img.shields.io/github/stars/kristijanhusak/usage-tracker.nvim) ![](https://img.shields.io/github/last-commit/kristijanhusak/usage-tracker.nvim) ![](https://img.shields.io/github/commit-activity/y/kristijanhusak/usage-tracker.nvim)
- [thrr0/stats.nvim](https://github.com/thrr0/stats.nvim) ![](https://img.shields.io/github/stars/thrr0/stats.nvim) ![](https://img.shields.io/github/last-commit/thrr0/stats.nvim) ![](https://img.shields.io/github/commit-activity/y/thrr0/stats.nvim)
- [saeedafzal/code-tracker.nvim](https://github.com/saeedafzal/code-tracker.nvim) ![](https://img.shields.io/github/stars/saeedafzal/code-tracker.nvim) ![](https://img.shields.io/github/last-commit/saeedafzal/code-tracker.nvim) ![](https://img.shields.io/github/commit-activity/y/saeedafzal/code-tracker.nvim)

### Coding time

- [rmarinn/codetime.nvim](https://github.com/rmarinn/codetime.nvim) ![](https://img.shields.io/github/stars/rmarinn/codetime.nvim) ![](https://img.shields.io/github/last-commit/rmarinn/codetime.nvim) ![](https://img.shields.io/github/commit-activity/y/rmarinn/codetime.nvim)
- [ptdewey/pendulum-nvim](https://github.com/ptdewey/pendulum-nvim) ![](https://img.shields.io/github/stars/ptdewey/pendulum-nvim) ![](https://img.shields.io/github/last-commit/ptdewey/pendulum-nvim) ![](https://img.shields.io/github/commit-activity/y/ptdewey/pendulum-nvim)
- [vsinagl/codetracker.nvim](https://github.com/vsinagl/codetracker.nvim) ![](https://img.shields.io/github/stars/vsinagl/codetracker.nvim) ![](https://img.shields.io/github/last-commit/vsinagl/codetracker.nvim) ![](https://img.shields.io/github/commit-activity/y/vsinagl/codetracker.nvim)
- [williambdean/toggl.nvim](https://github.com/williambdean/toggl.nvim) ![](https://img.shields.io/github/stars/williambdean/toggl.nvim) ![](https://img.shields.io/github/last-commit/williambdean/toggl.nvim) ![](https://img.shields.io/github/commit-activity/y/williambdean/toggl.nvim)
- [ervan0707/codestats.nvim](https://github.com/ervan0707/codestats.nvim) ![](https://img.shields.io/github/stars/ervan0707/codestats.nvim) ![](https://img.shields.io/github/last-commit/ervan0707/codestats.nvim) ![](https://img.shields.io/github/commit-activity/y/ervan0707/codestats.nvim)
- [oniSG/session-timer.nvim](https://github.com/oniSG/session-timer.nvim) ![](https://img.shields.io/github/stars/oniSG/session-timer.nvim) ![](https://img.shields.io/github/last-commit/oniSG/session-timer.nvim) ![](https://img.shields.io/github/commit-activity/y/oniSG/session-timer.nvim)
- [walker84837/playtime.nvim](https://github.com/walker84837/playtime.nvim) ![](https://img.shields.io/github/stars/walker84837/playtime.nvim) ![](https://img.shields.io/github/last-commit/walker84837/playtime.nvim) ![](https://img.shields.io/github/commit-activity/y/walker84837/playtime.nvim)
- [mraspaud/timelog.nvim](https://github.com/mraspaud/timelog.nvim) ![](https://img.shields.io/github/stars/mraspaud/timelog.nvim) ![](https://img.shields.io/github/last-commit/mraspaud/timelog.nvim) ![](https://img.shields.io/github/commit-activity/y/mraspaud/timelog.nvim)
- [Leonardo-Luz/time.nvim](https://github.com/Leonardo-Luz/time.nvim) ![](https://img.shields.io/github/stars/Leonardo-Luz/time.nvim) ![](https://img.shields.io/github/last-commit/Leonardo-Luz/time.nvim) ![](https://img.shields.io/github/commit-activity/y/Leonardo-Luz/time.nvim)
- [frenki123/timepilot.nvim](https://github.com/frenki123/timepilot.nvim) ![](https://img.shields.io/github/stars/frenki123/timepilot.nvim) ![](https://img.shields.io/github/last-commit/frenki123/timepilot.nvim) ![](https://img.shields.io/github/commit-activity/y/frenki123/timepilot.nvim)
- [HarshK200/playtime.nvim](https://github.com/HarshK200/playtime.nvim) ![](https://img.shields.io/github/stars/HarshK200/playtime.nvim) ![](https://img.shields.io/github/last-commit/HarshK200/playtime.nvim) ![](https://img.shields.io/github/commit-activity/y/HarshK200/playtime.nvim)
- [lsshawn/tracktime.nvim](https://github.com/lsshawn/tracktime.nvim) ![](https://img.shields.io/github/stars/lsshawn/tracktime.nvim) ![](https://img.shields.io/github/last-commit/lsshawn/tracktime.nvim) ![](https://img.shields.io/github/commit-activity/y/lsshawn/tracktime.nvim)
- [SanzharKuandyk/toggl-track.nvim](https://github.com/SanzharKuandyk/toggl-track.nvim) ![](https://img.shields.io/github/stars/SanzharKuandyk/toggl-track.nvim) ![](https://img.shields.io/github/last-commit/SanzharKuandyk/toggl-track.nvim) ![](https://img.shields.io/github/commit-activity/y/SanzharKuandyk/toggl-track.nvim)
- [taigrr/blast.nvim](https://github.com/taigrr/blast.nvim) ![](https://img.shields.io/github/stars/taigrr/blast.nvim) ![](https://img.shields.io/github/last-commit/taigrr/blast.nvim) ![](https://img.shields.io/github/commit-activity/y/taigrr/blast.nvim)
- [sabiqazhar/tailtime.nvim](https://github.com/sabiqazhar/tailtime.nvim) ![](https://img.shields.io/github/stars/sabiqazhar/tailtime.nvim) ![](https://img.shields.io/github/last-commit/sabiqazhar/tailtime.nvim) ![](https://img.shields.io/github/commit-activity/y/sabiqazhar/tailtime.nvim)
- [keeles/hours.nvim](https://github.com/keeles/hours.nvim) ![](https://img.shields.io/github/stars/keeles/hours.nvim) ![](https://img.shields.io/github/last-commit/keeles/hours.nvim) ![](https://img.shields.io/github/commit-activity/y/keeles/hours.nvim)
- [tspader/friends.nvim](https://github.com/tspader/friends.nvim) ![](https://img.shields.io/github/stars/tspader/friends.nvim) ![](https://img.shields.io/github/last-commit/tspader/friends.nvim) ![](https://img.shields.io/github/commit-activity/y/tspader/friends.nvim)
- [SiiahK/focusd.nvim](https://github.com/SiiahK/focusd.nvim) ![](https://img.shields.io/github/stars/SiiahK/focusd.nvim) ![](https://img.shields.io/github/last-commit/SiiahK/focusd.nvim) ![](https://img.shields.io/github/commit-activity/y/SiiahK/focusd.nvim)
- [AndresYague/time-tracker.nvim](https://github.com/AndresYague/time-tracker.nvim) ![](https://img.shields.io/github/stars/AndresYague/time-tracker.nvim) ![](https://img.shields.io/github/last-commit/AndresYague/time-tracker.nvim) ![](https://img.shields.io/github/commit-activity/y/AndresYague/time-tracker.nvim)
- [acfatah/codetime-dev.nvim](https://github.com/acfatah/codetime-dev.nvim) ![](https://img.shields.io/github/stars/acfatah/codetime-dev.nvim) ![](https://img.shields.io/github/last-commit/acfatah/codetime-dev.nvim) ![](https://img.shields.io/github/commit-activity/y/acfatah/codetime-dev.nvim)

#### Timewarrior

- [gallois/timewarrior.nvim](https://github.com/gallois/timewarrior.nvim) ![](https://img.shields.io/github/stars/gallois/timewarrior.nvim) ![](https://img.shields.io/github/last-commit/gallois/timewarrior.nvim) ![](https://img.shields.io/github/commit-activity/y/gallois/timewarrior.nvim)
- [luisfer-cli/autotrack.nvim](https://github.com/luisfer-cli/autotrack.nvim) ![](https://img.shields.io/github/stars/luisfer-cli/autotrack.nvim) ![](https://img.shields.io/github/last-commit/luisfer-cli/autotrack.nvim) ![](https://img.shields.io/github/commit-activity/y/luisfer-cli/autotrack.nvim)

#### Solidtime

- [nick22985/solidtime.nvim](https://github.com/nick22985/solidtime.nvim) ![](https://img.shields.io/github/stars/nick22985/solidtime.nvim) ![](https://img.shields.io/github/last-commit/nick22985/solidtime.nvim) ![](https://img.shields.io/github/commit-activity/y/nick22985/solidtime.nvim)

#### ActivityWatch

- [lowitea/aw-watcher.nvim](https://github.com/lowitea/aw-watcher.nvim) ![](https://img.shields.io/github/stars/lowitea/aw-watcher.nvim) ![](https://img.shields.io/github/last-commit/lowitea/aw-watcher.nvim) ![](https://img.shields.io/github/commit-activity/y/lowitea/aw-watcher.nvim)
- [taigrr/activity-watch.nvim](https://github.com/taigrr/activity-watch.nvim) ![](https://img.shields.io/github/stars/taigrr/activity-watch.nvim) ![](https://img.shields.io/github/last-commit/taigrr/activity-watch.nvim) ![](https://img.shields.io/github/commit-activity/y/taigrr/activity-watch.nvim)

#### Local

- [dee9c-git/playtime.nvim](https://github.com/dee9c-git/playtime.nvim) ![](https://img.shields.io/github/stars/dee9c-git/playtime.nvim) ![](https://img.shields.io/github/last-commit/dee9c-git/playtime.nvim) ![](https://img.shields.io/github/commit-activity/y/dee9c-git/playtime.nvim)

### Wakatime

- [Rtarun3606k/TakaTime](https://github.com/Rtarun3606k/TakaTime) ![](https://img.shields.io/github/stars/Rtarun3606k/TakaTime) ![](https://img.shields.io/github/last-commit/Rtarun3606k/TakaTime) ![](https://img.shields.io/github/commit-activity/y/Rtarun3606k/TakaTime)

### Mapping stat

- [gmatheu/keymap-stats.nvim](https://github.com/gmatheu/keymap-stats.nvim) ![](https://img.shields.io/github/stars/gmatheu/keymap-stats.nvim) ![](https://img.shields.io/github/last-commit/gmatheu/keymap-stats.nvim) ![](https://img.shields.io/github/commit-activity/y/gmatheu/keymap-stats.nvim)
- [dougrocha/keytrack.nvim](https://github.com/dougrocha/keytrack.nvim) ![](https://img.shields.io/github/stars/dougrocha/keytrack.nvim) ![](https://img.shields.io/github/last-commit/dougrocha/keytrack.nvim) ![](https://img.shields.io/github/commit-activity/y/dougrocha/keytrack.nvim)
- [menisadi/keychain.nvim](https://github.com/menisadi/keychain.nvim) ![](https://img.shields.io/github/stars/menisadi/keychain.nvim) ![](https://img.shields.io/github/last-commit/menisadi/keychain.nvim) ![](https://img.shields.io/github/commit-activity/y/menisadi/keychain.nvim)
- [ryoppippi/nvim-in-the-loop](https://github.com/ryoppippi/nvim-in-the-loop) ![](https://img.shields.io/github/stars/ryoppippi/nvim-in-the-loop) ![](https://img.shields.io/github/last-commit/ryoppippi/nvim-in-the-loop) ![](https://img.shields.io/github/commit-activity/y/ryoppippi/nvim-in-the-loop)
- [duotang12/vft.nvim](https://github.com/duotang12/vft.nvim) ![](https://img.shields.io/github/stars/duotang12/vft.nvim) ![](https://img.shields.io/github/last-commit/duotang12/vft.nvim) ![](https://img.shields.io/github/commit-activity/y/duotang12/vft.nvim)
- [pollocje/strokes.nvim](https://github.com/pollocje/strokes.nvim) ![](https://img.shields.io/github/stars/pollocje/strokes.nvim) ![](https://img.shields.io/github/last-commit/pollocje/strokes.nvim) ![](https://img.shields.io/github/commit-activity/y/pollocje/strokes.nvim)
- [beso1225/nvim-key-insights](https://github.com/beso1225/nvim-key-insights) ![](https://img.shields.io/github/stars/beso1225/nvim-key-insights) ![](https://img.shields.io/github/last-commit/beso1225/nvim-key-insights) ![](https://img.shields.io/github/commit-activity/y/beso1225/nvim-key-insights)
- [ActualLearner/keycoach.nvim](https://github.com/ActualLearner/keycoach.nvim) ![](https://img.shields.io/github/stars/ActualLearner/keycoach.nvim) ![](https://img.shields.io/github/last-commit/ActualLearner/keycoach.nvim) ![](https://img.shields.io/github/commit-activity/y/ActualLearner/keycoach.nvim)
- [vim-pro/fingers.nvim](https://github.com/vim-pro/fingers.nvim) ![](https://img.shields.io/github/stars/vim-pro/fingers.nvim) ![](https://img.shields.io/github/last-commit/vim-pro/fingers.nvim) ![](https://img.shields.io/github/commit-activity/y/vim-pro/fingers.nvim)
- [dev-shimada/keyrank.nvim](https://github.com/dev-shimada/keyrank.nvim) ![](https://img.shields.io/github/stars/dev-shimada/keyrank.nvim) ![](https://img.shields.io/github/last-commit/dev-shimada/keyrank.nvim) ![](https://img.shields.io/github/commit-activity/y/dev-shimada/keyrank.nvim)

### Typing speed

- [JakobSachs/typing-metrics.nvim](https://github.com/JakobSachs/typing-metrics.nvim) ![](https://img.shields.io/github/stars/JakobSachs/typing-metrics.nvim) ![](https://img.shields.io/github/last-commit/JakobSachs/typing-metrics.nvim) ![](https://img.shields.io/github/commit-activity/y/JakobSachs/typing-metrics.nvim)
- [Pekikii/apm.nvim](https://github.com/Pekikii/apm.nvim) ![](https://img.shields.io/github/stars/Pekikii/apm.nvim) ![](https://img.shields.io/github/last-commit/Pekikii/apm.nvim) ![](https://img.shields.io/github/commit-activity/y/Pekikii/apm.nvim)
- [XiaoConstantine/mongoose.nvim](https://github.com/XiaoConstantine/mongoose.nvim) ![](https://img.shields.io/github/stars/XiaoConstantine/mongoose.nvim) ![](https://img.shields.io/github/last-commit/XiaoConstantine/mongoose.nvim) ![](https://img.shields.io/github/commit-activity/y/XiaoConstantine/mongoose.nvim)
- [Hashino/speed.nvim](https://github.com/Hashino/speed.nvim) ![](https://img.shields.io/github/stars/Hashino/speed.nvim) ![](https://img.shields.io/github/last-commit/Hashino/speed.nvim) ![](https://img.shields.io/github/commit-activity/y/Hashino/speed.nvim)
- [Hashino/speed.nvim](https://github.com/Hashino/speed.nvim) ![](https://img.shields.io/github/stars/Hashino/speed.nvim) ![](https://img.shields.io/github/last-commit/Hashino/speed.nvim) ![](https://img.shields.io/github/commit-activity/y/Hashino/speed.nvim)
- [JohnnyJumper/neotypist.nvim](https://github.com/JohnnyJumper/neotypist.nvim) ![](https://img.shields.io/github/stars/JohnnyJumper/neotypist.nvim) ![](https://img.shields.io/github/last-commit/JohnnyJumper/neotypist.nvim) ![](https://img.shields.io/github/commit-activity/y/JohnnyJumper/neotypist.nvim)
- [leonardcser/wpm-tracker.nvim](https://github.com/leonardcser/wpm-tracker.nvim) ![](https://img.shields.io/github/stars/leonardcser/wpm-tracker.nvim) ![](https://img.shields.io/github/last-commit/leonardcser/wpm-tracker.nvim) ![](https://img.shields.io/github/commit-activity/y/leonardcser/wpm-tracker.nvim)
- [DuckDood/wpm.nvim](https://github.com/DuckDood/wpm.nvim) ![](https://img.shields.io/github/stars/DuckDood/wpm.nvim) ![](https://img.shields.io/github/last-commit/DuckDood/wpm.nvim) ![](https://img.shields.io/github/commit-activity/y/DuckDood/wpm.nvim)
- [saltytine/typestats.nvim](https://github.com/saltytine/typestats.nvim) ![](https://img.shields.io/github/stars/saltytine/typestats.nvim) ![](https://img.shields.io/github/last-commit/saltytine/typestats.nvim) ![](https://img.shields.io/github/commit-activity/y/saltytine/typestats.nvim)
- [slowy07/mywpm.nvim](https://github.com/slowy07/mywpm.nvim) ![](https://img.shields.io/github/stars/slowy07/mywpm.nvim) ![](https://img.shields.io/github/last-commit/slowy07/mywpm.nvim) ![](https://img.shields.io/github/commit-activity/y/slowy07/mywpm.nvim)
- [casni14/TypeCheck.nvim](https://github.com/casni14/TypeCheck.nvim) ![](https://img.shields.io/github/stars/casni14/TypeCheck.nvim) ![](https://img.shields.io/github/last-commit/casni14/TypeCheck.nvim) ![](https://img.shields.io/github/commit-activity/y/casni14/TypeCheck.nvim)
- [znuznu/typist.nvim](https://github.com/znuznu/typist.nvim) ![](https://img.shields.io/github/stars/znuznu/typist.nvim) ![](https://img.shields.io/github/last-commit/znuznu/typist.nvim) ![](https://img.shields.io/github/commit-activity/y/znuznu/typist.nvim)
- [uhvesta/flowstate.nvim](https://github.com/uhvesta/flowstate.nvim) ![](https://img.shields.io/github/stars/uhvesta/flowstate.nvim) ![](https://img.shields.io/github/last-commit/uhvesta/flowstate.nvim) ![](https://img.shields.io/github/commit-activity/y/uhvesta/flowstate.nvim)
- [z1g-zag-zoomer/nvim-speedster](https://github.com/z1g-zag-zoomer/nvim-speedster) ![](https://img.shields.io/github/stars/z1g-zag-zoomer/nvim-speedster) ![](https://img.shields.io/github/last-commit/z1g-zag-zoomer/nvim-speedster) ![](https://img.shields.io/github/commit-activity/y/z1g-zag-zoomer/nvim-speedster)
- [iliailmer/nvim-wpm](https://github.com/iliailmer/nvim-wpm) ![](https://img.shields.io/github/stars/iliailmer/nvim-wpm) ![](https://img.shields.io/github/last-commit/iliailmer/nvim-wpm) ![](https://img.shields.io/github/commit-activity/y/iliailmer/nvim-wpm)
- [farbzen/tacho.nvim](https://github.com/farbzen/tacho.nvim) ![](https://img.shields.io/github/stars/farbzen/tacho.nvim) ![](https://img.shields.io/github/last-commit/farbzen/tacho.nvim) ![](https://img.shields.io/github/commit-activity/y/farbzen/tacho.nvim)

### Writing metrics

- [jameskeim/nvim-writing-metrics](https://github.com/jameskeim/nvim-writing-metrics) ![](https://img.shields.io/github/stars/jameskeim/nvim-writing-metrics) ![](https://img.shields.io/github/last-commit/jameskeim/nvim-writing-metrics) ![](https://img.shields.io/github/commit-activity/y/jameskeim/nvim-writing-metrics)
- [leonardofmoura/writing-sessions.nvim](https://github.com/leonardofmoura/writing-sessions.nvim) ![](https://img.shields.io/github/stars/leonardofmoura/writing-sessions.nvim) ![](https://img.shields.io/github/last-commit/leonardofmoura/writing-sessions.nvim) ![](https://img.shields.io/github/commit-activity/y/leonardofmoura/writing-sessions.nvim)
- [ruinivist/loc.nvim](https://github.com/ruinivist/loc.nvim) ![](https://img.shields.io/github/stars/ruinivist/loc.nvim) ![](https://img.shields.io/github/last-commit/ruinivist/loc.nvim) ![](https://img.shields.io/github/commit-activity/y/ruinivist/loc.nvim)
- [ku7nal/lineofcontrol.nvim](https://github.com/ku7nal/lineofcontrol.nvim) ![](https://img.shields.io/github/stars/ku7nal/lineofcontrol.nvim) ![](https://img.shields.io/github/last-commit/ku7nal/lineofcontrol.nvim) ![](https://img.shields.io/github/commit-activity/y/ku7nal/lineofcontrol.nvim)

### Operation Log

- [icholy/keylog.nvim](https://github.com/icholy/keylog.nvim) ![](https://img.shields.io/github/stars/icholy/keylog.nvim) ![](https://img.shields.io/github/last-commit/icholy/keylog.nvim) ![](https://img.shields.io/github/commit-activity/y/icholy/keylog.nvim)
- [glottologist/keylog.nvim](https://github.com/glottologist/keylog.nvim) ![](https://img.shields.io/github/stars/glottologist/keylog.nvim) ![](https://img.shields.io/github/last-commit/glottologist/keylog.nvim) ![](https://img.shields.io/github/commit-activity/y/glottologist/keylog.nvim)
- [jeremytregunna/contextdb.nvim](https://github.com/jeremytregunna/contextdb.nvim) ![](https://img.shields.io/github/stars/jeremytregunna/contextdb.nvim) ![](https://img.shields.io/github/last-commit/jeremytregunna/contextdb.nvim) ![](https://img.shields.io/github/commit-activity/y/jeremytregunna/contextdb.nvim)
- [ShevlukVasiliy/actions-tracker.nvim](https://github.com/ShevlukVasiliy/actions-tracker.nvim) ![](https://img.shields.io/github/stars/ShevlukVasiliy/actions-tracker.nvim) ![](https://img.shields.io/github/last-commit/ShevlukVasiliy/actions-tracker.nvim) ![](https://img.shields.io/github/commit-activity/y/ShevlukVasiliy/actions-tracker.nvim)
- [BinFlush/daylog.nvim](https://github.com/BinFlush/daylog.nvim) ![](https://img.shields.io/github/stars/BinFlush/daylog.nvim) ![](https://img.shields.io/github/last-commit/BinFlush/daylog.nvim) ![](https://img.shields.io/github/commit-activity/y/BinFlush/daylog.nvim)
- [SachitoGH/playback.nvim](https://github.com/SachitoGH/playback.nvim) ![](https://img.shields.io/github/stars/SachitoGH/playback.nvim) ![](https://img.shields.io/github/last-commit/SachitoGH/playback.nvim) ![](https://img.shields.io/github/commit-activity/y/SachitoGH/playback.nvim)
- [XXiaoA/encore.nvim](https://github.com/XXiaoA/encore.nvim) ![](https://img.shields.io/github/stars/XXiaoA/encore.nvim) ![](https://img.shields.io/github/last-commit/XXiaoA/encore.nvim) ![](https://img.shields.io/github/commit-activity/y/XXiaoA/encore.nvim)
- [Xadeck/golf-tracker.nvim](https://github.com/Xadeck/golf-tracker.nvim) ![](https://img.shields.io/github/stars/Xadeck/golf-tracker.nvim) ![](https://img.shields.io/github/last-commit/Xadeck/golf-tracker.nvim) ![](https://img.shields.io/github/commit-activity/y/Xadeck/golf-tracker.nvim)
- [EnierGonzalezIbarra/bufaudit.nvim](https://github.com/EnierGonzalezIbarra/bufaudit.nvim) ![](https://img.shields.io/github/stars/EnierGonzalezIbarra/bufaudit.nvim) ![](https://img.shields.io/github/last-commit/EnierGonzalezIbarra/bufaudit.nvim) ![](https://img.shields.io/github/commit-activity/y/EnierGonzalezIbarra/bufaudit.nvim)
- [kshksdrt/jumpgraph.nvim](https://github.com/kshksdrt/jumpgraph.nvim) ![](https://img.shields.io/github/stars/kshksdrt/jumpgraph.nvim) ![](https://img.shields.io/github/last-commit/kshksdrt/jumpgraph.nvim) ![](https://img.shields.io/github/commit-activity/y/kshksdrt/jumpgraph.nvim)

### Clockify

- [felipejoribeiro/clockify.nvim](https://github.com/felipejoribeiro/clockify.nvim) ![](https://img.shields.io/github/stars/felipejoribeiro/clockify.nvim) ![](https://img.shields.io/github/last-commit/felipejoribeiro/clockify.nvim) ![](https://img.shields.io/github/commit-activity/y/felipejoribeiro/clockify.nvim)

### Clockwork

- [davec504/clockwork.nvim](https://github.com/davec504/clockwork.nvim) ![](https://img.shields.io/github/stars/davec504/clockwork.nvim) ![](https://img.shields.io/github/last-commit/davec504/clockwork.nvim) ![](https://img.shields.io/github/commit-activity/y/davec504/clockwork.nvim)

### Performance Test

- [pseudocc/nvim-apm](https://github.com/pseudocc/nvim-apm) ![](https://img.shields.io/github/stars/pseudocc/nvim-apm) ![](https://img.shields.io/github/last-commit/pseudocc/nvim-apm) ![](https://img.shields.io/github/commit-activity/y/pseudocc/nvim-apm)

## Neovim Profiler

- [mgerb/metrics.nvim](https://github.com/mgerb/metrics.nvim) ![](https://img.shields.io/github/stars/mgerb/metrics.nvim) ![](https://img.shields.io/github/last-commit/mgerb/metrics.nvim) ![](https://img.shields.io/github/commit-activity/y/mgerb/metrics.nvim)
- [wookayin/nvim-profiler](https://github.com/wookayin/nvim-profiler) ![](https://img.shields.io/github/stars/wookayin/nvim-profiler) ![](https://img.shields.io/github/last-commit/wookayin/nvim-profiler) ![](https://img.shields.io/github/commit-activity/y/wookayin/nvim-profiler)
- [stevearc/benchmark.nvim](https://github.com/stevearc/benchmark.nvim) ![](https://img.shields.io/github/stars/stevearc/benchmark.nvim) ![](https://img.shields.io/github/last-commit/stevearc/benchmark.nvim) ![](https://img.shields.io/github/commit-activity/y/stevearc/benchmark.nvim)
- [S1M0N38/ccusage.nvim](https://github.com/S1M0N38/ccusage.nvim) ![](https://img.shields.io/github/stars/S1M0N38/ccusage.nvim) ![](https://img.shields.io/github/last-commit/S1M0N38/ccusage.nvim) ![](https://img.shields.io/github/commit-activity/y/S1M0N38/ccusage.nvim)
- [CrestNiraj12/observe.nvim](https://github.com/CrestNiraj12/observe.nvim) ![](https://img.shields.io/github/stars/CrestNiraj12/observe.nvim) ![](https://img.shields.io/github/last-commit/CrestNiraj12/observe.nvim) ![](https://img.shields.io/github/commit-activity/y/CrestNiraj12/observe.nvim)
- [pradhyu/super-perf.nvim](https://github.com/pradhyu/super-perf.nvim) ![](https://img.shields.io/github/stars/pradhyu/super-perf.nvim) ![](https://img.shields.io/github/last-commit/pradhyu/super-perf.nvim) ![](https://img.shields.io/github/commit-activity/y/pradhyu/super-perf.nvim)

## Code Statistics

- [Mirac61/code-stats.nvim](https://github.com/Mirac61/code-stats.nvim) ![](https://img.shields.io/github/stars/Mirac61/code-stats.nvim) ![](https://img.shields.io/github/last-commit/Mirac61/code-stats.nvim) ![](https://img.shields.io/github/commit-activity/y/Mirac61/code-stats.nvim)
- [EddyBel/weight-balance.nvim](https://github.com/EddyBel/weight-balance.nvim) ![](https://img.shields.io/github/stars/EddyBel/weight-balance.nvim) ![](https://img.shields.io/github/last-commit/EddyBel/weight-balance.nvim) ![](https://img.shields.io/github/commit-activity/y/EddyBel/weight-balance.nvim)
- [im-ansam/trackme.nvim](https://github.com/im-ansam/trackme.nvim) ![](https://img.shields.io/github/stars/im-ansam/trackme.nvim) ![](https://img.shields.io/github/last-commit/im-ansam/trackme.nvim) ![](https://img.shields.io/github/commit-activity/y/im-ansam/trackme.nvim)
- [iknevo/code-lines-count.nvim](https://github.com/iknevo/code-lines-count.nvim) ![](https://img.shields.io/github/stars/iknevo/code-lines-count.nvim) ![](https://img.shields.io/github/last-commit/iknevo/code-lines-count.nvim) ![](https://img.shields.io/github/commit-activity/y/iknevo/code-lines-count.nvim)
