# Water Tracker

HarmonyOS smart watch hydration tracker. The dashboard shows today's intake against a daily target with completion and reminder chips, four quick-add presets, a custom log (slider, 50 to 1200 ml) and undo. A history page summarizes the last 14 days with insights, settings change the target (1000 to 5000 ml), the presets and a reminder plan (interval, active hours, quiet hours) that is scheduled as system alarms through the reminder agent. A round 3x3 service widget shows progress and opens the app. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `navDestination` builder, state management V2 (`@ObservedV2`/`@Trace` in `WaterService`) |
| SDK | HarmonyOS 6.0.0(20), target and compatible (`build-profile.json5`) |
| Kits | ArkData (`preferences`), Background Tasks Kit (`reminderAgentManager`), Notification Kit, Form Kit, Ability Kit, ArkUI, Basic Services Kit, Performance Analysis Kit, Core File Kit (backup ability only) |
| Permissions | `ohos.permission.PUBLISH_AGENT_REMINDER` |
| Widget | `EntryFormAbility`, form `hydration_progress_widget`, `3*3`, `circle` shape, `updateDuration: 1` (`form_config.json`) |
| Tested on | Huawei Watch 5 |

## Layout

Sources are under `entry/src/main/ets/`.

| Path | Role |
|---|---|
| `entryability/EntryAbility.ets` | Initializes `WaterService` with the context, loads `ui/pages/Index` |
| `core/services/WaterService.ets` | Singleton app state: log, undo, target, presets, history, day rollover, pushes widget updates (`getPublishedRunningFormInfos` + `updateForm`) |
| `core/services/ReminderService.ets` | Notification permission flow, reminder plan (max 30 alarms, interval at least 15 min), test notification, cancel |
| `core/services/storage/PreferencesStorageService.ets` | `HydrationRepository` on preferences store `hydration_store`, key `hydration_state_v1`, JSON state, 14-day history |
| `core/models/HydrationModels.ets` | State types, defaults (2000 ml target, presets 250/180/420/500, reminders off 08-22) and derived metrics |
| `ui/pages/Index.ets` | Dashboard and route map (`settings`, `log-water`, `HydrationHistoryPage`, `set-target`) |
| `ui/pages/LogWaterPage.ets`, `HistoryPage.ets`, `SettingsPage.ets`, `SetTargetPage.ets` | Destination pages; `SetTargetPage` is mapped but nothing navigates to it |
| `ui/widgets/` | `ActionButton`, `StatChip`, `SingleWaterItem` in use; `SetTargetButton` and `history/` rows are not imported anywhere |
| `entryformability/EntryFormAbility.ets`, `widget/pages/WidgetCard.ets` | Widget provider (reads the same preferences state) and its card UI |

## How reminders work

- The user enables notifications from Settings (`requestEnableNotification`, then `openNotificationSettings` as fallback).
- `evaluateHydrationReminder` cancels all reminders and republishes one `REMINDER_TYPE_ALARM` per time slot (every weekday) when the plan key changes; it suppresses reminders once the target is reached.
- `cancelAllReminders` removes every reminder of the app, so do not add unrelated reminders elsewhere.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later (SDK API 20); the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the wearable emulator; reminders and the widget need a real watch to verify. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Change the stored state shape together with `sanitizeState` in `PreferencesStorageService`, or bump `STATE_KEY`.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2025 Explore-In-HMOS`.
