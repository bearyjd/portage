# Provider authoring

Moved verbatim from CLAUDE.md.

## Provider authoring (undocumented-until-now convention — 12 existing providers follow this)

Every data domain (contacts, calendar, call log, SMS, MMS, settings, wallpaper, sound, bluetooth,
app-backup-relay, user files, app inventory/APK) follows the same unnamed three-part shape. When
adding a new domain, replicate it:

1. **`XyzStore` interface** — the only seam allowed to touch Android APIs directly
   (`ContentResolver`, `PackageManager`, etc.). Never call Android APIs from the export/apply
   provider itself.
2. **`AndroidXyzStore`** — the real implementation of that interface, isolated so tests can swap
   in an in-memory fake (see `MemoryContactsStore` in `LoopbackTransferSmokeTest.kt` for the
   pattern) instead of touching real content providers.
3. **`XyzExportProvider` / `XyzApplyProvider`** — pure Kotlin, operate only against the `Store`
   interface. Two conventions are copy-pasted across every existing provider and MUST be
   replicated (there is no shared base class enforcing them — `ExportProvider`/`ApplyProvider`
   are bare interfaces):
   - `available()` is always `runCatching { store.count() > 0 }.getOrDefault(false)` —
     permission-denied and genuinely-empty collapse to the same "unavailable" result by design.
   - `apply()` returns `ItemStatus.WRITE_ERROR` if and only if the input was non-empty but **zero**
     records made it into the store (permission denial mid-apply, corrupt payload, etc.); partial
     success is still `ItemStatus.OK`. See `ContactsProviders.kt` / `CallLogProviders.kt` for the
     reference shape.

**Wiring a new `ItemKind` end-to-end is a manual 4-point checklist — nothing fails at compile time
if you miss one, it silently degrades to `ItemStatus.UNKNOWN_KIND` at transfer time:**
1. Add the enum entry in `core-model/src/main/kotlin/com/ventouxlabs/portage/model/Manifest.kt`
   (`ItemKind`), append-only, with a `wire` string and `Tier`.
2. Register the export instance in the `listOf(...)` in
   `app-send/src/main/kotlin/com/ventouxlabs/portage/send/MainActivity.kt`.
3. Register the apply instance in the `ApplyProviderRegistry(listOf(...))` in
   `app-recv/src/main/kotlin/com/ventouxlabs/portage/recv/MainActivity.kt`.
4. Add any new `uses-permission` to `app-send/src/main/AndroidManifest.xml`; if the domain is
   settings-shaped, add the corresponding entries to `settings-catalog`'s `SettingsAllowlist`
   (cross-referenced against `docs/prp/settings_allowlist.md`).

Flavor gating (degoogle vs play) for privilege-dependent features is expressed by Gradle
source-set, not code branches: a `providers/`-level seam interface (e.g. `ApkSilentInstaller`,
`TierOneGrant`, `RuntimePermissionGranter`) gets a real implementation under
`app-recv/src/degoogle/...` and a no-op/unavailable stub under `app-recv/src/play/...`. Never add
a Tier-1/privileged code path directly under `src/main` — it will leak into the play flavor and
break the CI no-bridge assert.

See `.agent_native/agent_roadmap.md` for the prioritized backlog of gaps in this area (a
completeness test for the 4-point checklist above, a canonical multi-kind end-to-end test harness,
and a recorded-session replay fixture format for reproducing bug reports without hardware).
