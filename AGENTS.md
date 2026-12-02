# AGENTS.md

Guide for coding agents working on **Drivelog**: an Android trip log that records trips together with the car's own
values (odometer, fuel, range, consumption, temperatures, open doors/windows). The car values come from separate
**car plugin apps**; the first one, **Drivelog ID6**, reads a BMW with an NBT Evo or EntryNav2 head unit through
an iDrive plugin that runs inside the head unit. The maintainer writes in Polish; code, comments and README are English.

## Layout

| Path | What | Kind |
|---|---|---|
| `car-api/` | `CarValues` (the neutral car values, `checked()` ranges, `PART_LABELS`) and `Json` (tiny reader/writer) | Kotlin/JVM |
| `plugin-api/` | the Drivelog ↔ plugin contract: AIDL `ICarPlugin` / `ICarDataSink`, `CarPluginContract` (actions, meta-data keys, states, `API_VERSION`), `CarValuesBundle`, the `signature` permission in its manifest | Android library |
| `core/` | Drivelog's logic (`dev.drivelog.core.*`), one package per folder: `trip/` (trips, recorder, `TripStorage`, mileage log `MileageLog`, monthly statistics, GPX/CSV `Export`, `LiveSpeed`), `car/` (`CarData`/`CarState`, `CarDetails` with `VehicleKind` car or motorcycle, `VehicleSummary`, `OpenParts`, `ManualOdometer`, `CarInput`, `CarHealth`, latest values `LastReading`, fuel log `FuelLog`, service log and reminders `Events`, `WidgetChoice`, `Silhouette`), `map/` (map maths, route shape, tiles, weather), `storage/` (store interfaces `Stores.kt`: `TripStore`, `CarDetailsStore`... implemented by the `File...Store` classes; `AtomicFile`, `Backup`, automatic backup rules `BackupRotation`), `text/` (`Lang.kt`: `tr`, `trn`; the texts themselves are in the app's string resources) | Kotlin/JVM |
| `app/` | Drivelog (`dev.drivelog`), one package per folder. The root keeps what all screens share (`Stores.kt`: every data store and its file, build stores only through it; `AppState`, `AppSettings`, `Ui`, `Colors`, `Notifications`) and the classes Android remembers by name (`App`, `MainActivity` = launcher icon): **do not move or rename these**. `widget/` holds the home-screen widgets (`CarWidget` + picker `WidgetCarActivity`, also used by the parking and fuel widgets; `CarsWidget` + `WidgetCarsActivity`; `ServicesWidget`, `LastTripWidget`, `ParkingWidget`, `MonthWidget`, `FuelWidget`; shared setup in `WidgetKit`; maps drawn by `map/WidgetMap` off the main thread). **The one folder whose package differs: its files stay in package `dev.drivelog`**, because Android keeps placed widgets by the provider's class name; never change their package or names. `main/` (the tabs: `TripsTab`, `CarsScreen`, `SettingsTab`, `PermissionsPanel`, `TripStarter`), `car/` (`CarActivity` with `CarPageViews`, `CarPhotos`, `CarInfoDialog`, `CarEditor`, `CarRecordActions`, `ServiceLogPanel`, `FuelPanel`, photos, `CarTripsActivity`), `recording/` (`TripService` with `TripLocation`, `CarConnectionWatch`, `TripPlugin`, `CarRecordKeeper`, `TripDrafts`; the Bluetooth receiver, `PhoneLocation`), `trips/` (`TripActions`, `TripLogEditor`, `TripShare`, `SharedFiles`, `MileageExport` PDF/CSV, `ExportProvider`, `StatsActivity`), `map/` (map view, tiles, places, `WeatherTile`), `backup/` (`BackupFlow`, `AutoBackup` weekly into a chosen folder), `plugin/` (`CarPluginLink.kt`: finds plugins, checks signature, binds), `reminders/` | Android app |
| `plugins/id6/` | Drivelog ID6 (`dev.drivelog.id6`): `Cds.kt` (BMW CDS formats → `CarValues`), `Bridge.kt` (TCP client of the head-unit plugin), `BridgeVersion.kt` (warns about an older head-unit plugin), `HeadUnitRoutes.kt` (the ways to reach the head unit, tried in turn: `WifiRoute`, `CallsRoute`; `PluginStatus`), `CarWifi.kt`, `Id6PluginService.kt`, `InfoActivity` (no launcher icon) | Android app |
| `plugins/ride/` | Drivelog Ride (`dev.drivelog.ride`), for a motorcycle: reads its values from the maker's phone app, which gets them from the motorcycle when it disconnects. `ScreenReaderService` (an accessibility service limited to that app in `res/xml/screen_reader.xml`; after a ride, at the next unlock, it opens the app, taps only the vehicle's picture for the details, reads and goes home; never types), `RideScreen.kt` (the screens' views by id → `CarValues`; `UpdatedAgo` reads "Updated: 2 weeks ago"), `RideStore`, `RidePluginService` (during a ride: the last reading = the start values), `InfoActivity` (tank size: the app shows fuel in %). After the ride the values go to Drivelog as `CarPluginContract.ACTION_READING` (`PluginReadingReceiver`, `core/trip/LateReading.kt`: the newest trip's end values when they fit) | Android app |
| `plugins/ha/` | Drivelog Home Assistant (`dev.drivelog.ha`), an export plugin: `ExportReceiver` takes Drivelog's state (`CarPluginContract.ACTION_EXPORT`), `HaPayload` keeps what the person allows (values, parking place, services), `Sender` posts it to the Home Assistant webhook when it changed; `HaYaml` makes the `configuration.yaml` with template sensors per vehicle; `InfoActivity` (address, webhook id, choices, last send). Drivelog's side: `app/.../plugin/Exports.kt` (sends at most once a minute, with every widget update and on opening; at once when a trip ends (`TripService.finishTrip`) and when a plugin asks: `ACTION_EXPORT_REQUEST`, `plugin/ExportRequestReceiver`; once a day from `ReminderJobService`, even without trips; only to receivers protected by the plugin permission and signed like Drivelog), `core/export/ExportState.kt` (the JSON; vehicles by a hash of their address), `plugin/PluginsCard.kt` (Settings → Plugins: the known plugins, installed or with a link to their APK in the latest GitHub release) | Android app |
| `headunit/` | DrivelogBridge: iDrive PluginApp in C++98 for NBT Evo (QNX 6.5) and EntryNav2 (Linux ARMv7hf); serves 18 CDS values on TCP 7777 as JSON lines. One translation unit: `drivelog_bridge.cpp` (CDS callbacks, screen, app object) includes the parts in `src/bridge_*.hpp` (core logic, framework, platform, log, crash guard, values, clients, listener, caller, network) | C++ |

Data path: car CDS → `headunit/` (TCP, JSON lines; the head unit calls the phone on 7778, or the phone calls 7777) → `plugins/id6` (BMW formats → `CarValues`, sent as a
`Bundle` over AIDL at most once a second, on change) → Drivelog `CarState` → trip recorder / screens.

Background knowledge about the head units (CDS property formats, framework ABI, measurements):
`C:\Dev\BMW_Navi\Drivelog_agent\docs\` (Polish) and the sibling projects `C:\Dev\BMW_Navi\HU_Tools\CdsScan`,
`C:\Dev\BMW_Navi\NBTEVO_GAUGE_APP`.

## Commands

Environment: Windows, PowerShell, Git Bash, Docker Desktop. No Python, g++ or Java on the PATH.

- **JDK 21, not 25:** Kotlin 1.9.25 crashes on Android Studio's JBR 25 (`IllegalArgumentException: 25.0.4`).
  `$env:JAVA_HOME = "$env:USERPROFILE\.jdks\jbr-21.0.11"` before `gradlew.bat`.
- All unit tests (always before finishing a Kotlin change):
  `.\gradlew.bat :car-api:test :core:test :plugins:id6:testDebugUnitTest :plugins:ride:testDebugUnitTest :plugins:ha:testDebugUnitTest`
- The four APKs: `.\gradlew.bat :app:assembleDebug :plugins:id6:assembleDebug :plugins:ride:assembleDebug :plugins:ha:assembleDebug`
- Head-unit plugin, built for ARM and run under qemu against a fake framework (always after a `headunit/` change):
  `bash headunit/toolchain/check.sh` (Git Bash; uses the Docker images `gauge-entrynav2-tc` / `entrynav2-runner`,
  or `drivelog-*` built from `headunit/toolchain/`).
- EntryNav2 package: `headunit/build_entryNav2.bat` (`check` = host test first; or `cd headunit && bash toolchain/run.sh tc make entrynav2-dist`) (needs the car's libs in
  `headunit/lib/entrynav2/`). NBT Evo: `headunit\build_nbt.bat dist` (needs QNX SDP 6.5; not available on this PC)
  → `headunit\dist\drivelog-bridge-nbt\` (USB stick contents) and `.tar`; `build_nbt.bat pack` only packs an
  existing `build\nbt\libDrivelogBridge.so` (`toolchain\pack_nbt.ps1`, Windows' PowerShell and tar).
- Versions: both apps take theirs from the number of commits (`build.gradle`, `1.0.<n>`). The head-unit plugin's is
  `BRIDGE_VERSION` in `headunit/src/bridge_platform.hpp`: raise it with every change the phone needs, together with
  `BridgeVersion.MIN` in `plugins/id6` (the plugin then tells the user to update the head unit).
- CI (`.github/workflows/android.yml`): unit tests and APKs (JDK 21), the head-unit host test in Docker, line endings.
- Manual tests on a phone and in the car: `docs/manual-tests.md` (go through the parts a change touches).
- Line endings are fixed in `.gitattributes` (`*.sh`, `*.py`, `Makefile` LF; `*.bat`, `*.ps1` CRLF): a CR in a script
  that runs on the head unit or in Docker breaks it.
- Text/image database of the head-unit plugin (after editing `headunit/make_db.py`):
  `cd headunit && bash toolchain/run.sh runner make db`. The zips are committed.

## Rules

- **Drivelog knows nothing about the car's make.** Head-unit formats, CDS names and calibration belong in the plugin
  (`plugins/id6/Cds.kt`). Drivelog only sees `CarValues`.
- **No car maker's name in the code** (identifiers, packages, module names, UI texts, comments): packages are
  `dev.drivelog.*`, the plugin is `plugins/id6` / `dev.drivelog.id6` / "Drivelog ID6", plugin id `"id6"`. The one
  exception is the C++ `namespace bmw` / `bmw::` symbols in `headunit/`: they must match the framework's exported
  (mangled) names. The other: the motorcycle app's package name in `plugins/ride`'s `res/xml/screen_reader.xml` and manifest `<queries>` (Android needs it to show the screen reader that one app and to open it; the code takes it from the service's info). The READMEs may name the cars the plugin works with.
- **Renames keep old data readable:** backups named `idrive-trips-backup` (before the rename) are still imported
  (`Backup.OLD_FORMAT`).
- **Changing the contract** (`car-api`, `plugin-api`): new optional `CarValues` fields / `Bundle` keys / states are
  fine without a version bump (unknown keys are ignored). Raise `CarPluginContract.API_VERSION` only for changes the
  other side cannot ignore, and update both apps. Open parts must be labels of `CarValues.PART_LABELS`; `CarPart`
  in `core/car/OpenParts.kt` must list exactly the same (`CarStateTest` checks it).
- **New CDS property:** add it to `kProperties` in `headunit/src/bridge_core.hpp` *and* `CdsProperty` in
  `plugins/id6/Cds.kt` (`PluginSourceTest` fails when they differ), add a stub to `kStubs` in
  `drivelog_bridge.cpp` (one per property; a compile-time check counts them), the parsing in `CdsParser`, and the
  host test's expectations (`props`, value counts, screen texts in `make_db.py`). No personal data (GPS, contacts, VIN, addresses)
  without the maintainer's explicit decision. Decided (Nov 2026): export plugins get each vehicle's parking place
  along with its values and services, for the person's own Home Assistant; that plugin lets each kind be turned off.
- **Texts in Drivelog:** every UI string goes through `tr("English text")` / `trn(n, "{0} one", "{0} others")` in
  the code; the texts live in `app/src/main/res/values/strings.xml` (the same English text) and
  `values-pl/strings.xml` (Polish), under the same key `t_…` (plurals `p_…`, Polish with one/few/many/other). Add a
  new text to both; any key will do, only the English text is looked up. The app hands them to `core`
  (`ResourceTexts` → `Lang.texts`); `LangTest` reads the same files and fails on a missing or unused text, a lost
  `{0}` placeholder, or a text in only one file. Escape `'` and `"` as `\'` `\"`, put a text with spaces at either
  end in double quotes, and mark one with `%` `formatted="false"`. The plugin apps use their own string resources.
- **No libraries** beyond the Android framework and JUnit. Logic that can be plain Kotlin goes into a JVM module with
  unit tests; Android classes stay thin.
- **Security:** Drivelog accepts a plugin only if its service is protected by `dev.drivelog.permission.CAR_PLUGIN`
  and it is signed with Drivelog's key (`CarPluginRegistry`). Keep both checks. Both apps are signed with the debug key
  (also for `release`).
- **Head-unit code** runs inside the car's HMI: an error takes down screen, radio and navigation. C++98 only (QNX GCC
  4.4, EntryNav2 GCC 4.6: no `auto`, lambdas, `nullptr`, `std::thread`), no blocking in CDS callbacks or the HMI
  thread, non-blocking sockets in the network thread, keep the crash guard and `app.disable`. Read only: never call
  `cdsSetPropertyAsync`. Check every new framework symbol is exported by both units' `libAppFramework.A.so`.
  Result must need only `GLIBC_2.4` (the Makefile checks).
- **Never commit** the cars' `libAppFramework.A.so` / `libCoreFramework.A.so` (BMW files; `headunit/lib/` and
  `*.A.so` are git-ignored), build output (`build/`, `.gradle/`, `.idea/`, `local.properties` are git-ignored and
  untracked), or APKs.
- **Commits:** only when the maintainer asks. They usually review first.

## Gotchas

- **Drivelog Ride depends on the motorcycle app's view ids** (`fuel_level`, `remaining_range`, `total_mileage_tile`,
  `current_tire_pressure_*_tile`, `toolbar_subtitle`; see `plugins/ride/src/test/resources/`, real dumps). An update
  of that app can rename them: then take a new `uiautomator dump` of both screens (main, and the motorcycle tapped),
  replace the fixtures (package name and the weather card's town anonymised) and adjust `RideScreen`. The values are
  as fresh as the app's last sync with the motorcycle. Seen on one phone, Polish UI, a bike whose tyre tiles show "--".

- **Wireless Android Auto keeps the car's Wi-Fi to itself** (seen in the car: the plugin saw no Wi-Fi network, no
  Wi-Fi icon on the phone, AA working). An app cannot open a connection to the head unit then. So the head-unit plugin
  calls the phone on port 7778 (`HeadUnitCalls` / `CallsRoute` in the plugin app, `PhoneCaller` in `headunit/src/bridge_caller.hpp`); the phone→car way on 7777
  stays for an ordinary Wi-Fi connection. Keep both.

- **`engine.consumption`** is a raw counter with an unknown unit: `FuelCounter` in `plugins/id6/Cds.kt` assumes about
  1 µl a step (one cold-idle measurement) and Drivelog scales it by the tank level over earlier trips
  (`CounterFuel.factor`). Not checked against a full tank yet. Top speed and moving time come from GPS: the car's
  speed (`driving.speedActual`) arrives only now and then (the plugin sends on a change; seen: 28 s of a 6-minute
  trip counted as moving), so `TripStats` uses it only for a trip without a GPS track. A summary saved by an older
  version is worked out again once (`TripJson.SUMMARY_VERSION`).
- Under qemu on a Windows bind mount, 32-bit `stat()` fails with `EOVERFLOW`: the head-unit host test keeps its data
  folder in the container's `/tmp`. `docker cp` cannot copy symlinks to Windows: the ARM sysroot travels as a tar.
- In Kotlin, `Socket().apply { connect(InetSocketAddress(host, port)) }` reads `Socket.port` (0), not an outer `port`.
- Android launchers: a plugin without a launcher icon may still get a stand-in "App info" icon on Android 10+
  because it requests permissions; that is expected.
- Not verified anywhere yet: the apps on a real phone (plugin discovery, binding, values arriving) and anything in a
  real car (NBT Evo build, head unit's Wi-Fi address, whether the hotspot is on without wireless Android Auto).
  Say so when a change depends on them.
