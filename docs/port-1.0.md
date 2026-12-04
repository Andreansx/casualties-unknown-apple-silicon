# Porting the 1.0 full release (from the 7.0.1 demo port)

**Status (2026-12-04): BUILT and headless-verified - a pure re-run of `tools/port.sh`.**

```bash
tools/port.sh --win ~/Projects/casualtiesunknowncostam/CasualtiesUnknownv1.0 \
              --out ~/Applications/Casualties.Unknown.v1.0.macOS.arm64.Metal.Native.app
```

~37 s end to end. **68/68 shaders carry Metal** (`verify_metal.py`).

## Triage vs the 7.0.1 demo

| check | 7.0.1 demo | 1.0 full | consequence |
|---|---|---|---|
| Unity | 2022.3.62f3 | **2022.3.62f3** | both donors reusable as-is |
| backend | Mono | **Mono** | native ARM64 CIL premise holds |
| `bundleVersion` | 7.0.1 | **1.0** | see the version-read fix below |
| stock shaders | 40 | **40** | `transplant_stock.py` untouched |
| custom Shader Graphs | 25 | **28** | +`BlueHeartPulseShader`, `DuneShader`, `RedSludgeShader` - all auto-convert + pass `--compile-check` |
| Steamworks | none | **Steamworks.NET 2025.164.0 (SDK 1.64)** | soft dependency, see below |
| managed assemblies | 124 | 125 | only `com.rlabrecque.steamworks.net.dll` added |

`DamageScreen._Pos` / `ScreenPass._PlayerPos` still need the `packed_float2` re-layout - handled
automatically, exactly as in 7.0.

## Steam: soft dependency, no action needed

`SteamManager.Awake` (from the CIL): `SteamAPI.Init()` -> on failure only
`Debug.LogError("Failed to initialize Steam!")`. No `RestartAppIfNecessary`, no quit;
`Update`/`UnlockAchievement` are gated on the init flag. On the native port the Windows
`steam_api64` cannot load, so `Awake` throws **one** `DllNotFoundException` that Unity swallows ->
the game runs without achievements. Verified: `-batchmode -nographics`, **163,016 frames, that
single exception and nothing else**.

NB: the provided archive ships **no `steam_api64.dll`** at all (only `Plugins/Steamworks.NET.txt`);
irrelevant for us since `transplant.sh` drops `Plugins/x86_64` anyway.

Achievements on native would need the macOS (Pack=4) Steamworks.NET of the **same** version +
universal `libsteam_api.dylib` (atomic pair - see the co-op mod notes), a running Steam client and
ownership of appid 4576490. Not done; optional.

## Fix made for 1.0: version read

`port.sh` step 5 read `bundleVersion` with `strings | grep`, and `strings`' default minimum length
is **4** - "7.0.1" passed, **"1.0" was silently skipped**. It now reads
`PlayerSettings.bundleVersion` through UnityPy (fallback: `strings -n 3`).

## Still open (needs a human at an unlocked Mac)

Visual QA of the three new shaders in gameplay, plus the usual
`tools/rewrap/patch_keybinds.py iteminteract LeftAlt` after first launch (settings.json store, as 7.0).
