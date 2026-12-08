# Spare: shot list

Source: https://github.com/akira-foundation/spare (private; native SwiftUI disk cleaner for macOS 27). Build from
branch `feat/screenshot-scenario` (later `develop`) with `make app`. Demo data only: every shot is taken with
`-scenario` pointing at `spare/scenario.json`, which makes Spare show that file instead of scanning the Mac. Window-only
`screencapture` on Retina, never cropped or edited.

## How to launch

Quit any running Spare first, or `open` brings the old instance forward and ignores the arguments:

```
pkill -x Spare; sleep 1
open -n build/Spare.app --args -scenario ~/kidiatoliny/screenshots/spare/scenario.json \
    -didOnboard YES -developerMode YES -appearance dark -route overview
```

- `-appearance dark|light`, `-route overview|space|nodeModules|xcode|docker|appCaches`, `-language en|pt-PT`.
- `-previewMenuBar YES` opens the menu bar panel in a window, so it can be shot window-only.
- Keep the default window size (1120 × 740). Don't hover or select anything unless the shot says so.
- Before each shot check the disk reads "Macintosh HD" with 148 GB free and the projects are atlas-web, harbor-…:
  anything else means the scenario didn't load. Never shoot then.
- Not covered by the scenario (they show this Mac's real data, don't shoot them): Dev servers, Login items,
  Maintenance, Security, Duplicates, Apps, History.

## Landing page

For `kidiatoliny/spare-landing-page`. Each shot in dark (theme A) and light (theme B), same framing.

- [x] `landing/01-overview-dark.png`, `landing/01-overview-light.png`: Overview right after the scan, with the reclaimable total and the categories.
- [x] `landing/02-space-dark.png`, `landing/02-space-light.png`: Space (`-route space`) opened on the demo home folder, the treemap of Library, Movies, Code, Pictures…
- [x] `landing/03-reasons-dark.png`, `landing/03-reasons-light.png`: node_modules (`-route nodeModules`): the stale projects pre-selected, each with its "Last commit …" reason, and the two active ones left unticked.
- [x] `landing/04-xcode-dark.png`, `landing/04-xcode-light.png`: Xcode (`-route xcode`): DerivedData and DeviceSupport selected, the simulator runtime shown as report-only, Archives as check-first.
- [x] `landing/05-menubar-dark.png`, `landing/05-menubar-light.png`: the menu bar panel (`-previewMenuBar YES`) with the disk gauge and the categories.
- [x] Optional `landing/06-overview-pt-dark.png`: shot 01 with `-language pt-PT`, for a Portuguese version of the page.
