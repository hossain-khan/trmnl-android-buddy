# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- **Reproducible Google Play Store Asset Generator** (`scripts/play-store/`): Added a Python + Pillow + headless Chrome pipeline aligned with the official `trmnl.com` design system (`lander_v2` palette, bundled `TRMNL Sans` OFL 1.1 variable font, and e-paper grain texture) to generate 24-bit RGB Play Store phone screenshots (`1080×1920`, including a 2-slide panoramic hero), Feature Graphic (`1024×500`), and `preview-grid.png` contact sheet (`project-resources/google-play/generated/v2.4.0/`).
- **GitHub README 3:1 Banners (Light & Dark)** (`project-resources/gh-banner/readme-banner-light.png`, `readme-banner-dark.png`): Added theme-aware `1800×600` (3:1) README hero banner generation to `scripts/play-store/generate_listing_assets.py` aligned with the `trmnl.com` visual design system and embedded them in `README.md` with `<picture>` `prefers-color-scheme` support.

### Changed
- Synced `CLAUDE.md`, `AGENTS.md` (`.github/copilot-instructions.md`), `README.md`, and `docs/GOOGLE_PLAY_LISTING.md` with `v2.21.0` features and current dependency versions (`Metro 1.6.0`, `Kotlin 2.4.21`, `Circuit 0.39.0`, `AGP 9.5.1`).
- Replaced fully qualified class names with explicit `import` statements across `api`, `app`, and `content` modules and formatted Kotlin sources with Kotlinter.
- Updated Gradle dependencies: Metro (`1.6.0`), KSP (`2.3.14`), Lifecycle Runtime KTX (`2.11.1`), Robolectric (`4.18.1`), and AndroidX Biometric (`1.4.0-rc01`).
- Updated `TrmnlDeviceWidget` to follow Glance canonical layout guidelines: set `SizeMode.Exact` with `LocalSize`-responsive padding, moved widget provider dimensions to `dimens.xml`, applied theme-aware `ColorFilter.tint` to widget icons, enlarged the refresh tap target, and added Glance `@Preview` composables with `glance-preview` / `glance-appwidget-preview` dependencies.
- Added `WidgetBitmapUtils` to downsample widget bitmaps to target widget dimensions and enforce the `RemoteViews` memory cap, hoisted/cached bitmap decoding in `TrmnlDeviceWidget.provideGlance` outside `provideContent`, added a zero-bitmap `onCompositionError` fallback, and added the `ActionCallback` ProGuard keep rule in `app/proguard-rules.pro`.

## [2.21.0] - 2026-11-14

### Added
- **Creator Analytics: Plugin Errors & Uninstall Feedback**:
  - Migrated `getRecipesAnalytics` to `GET /api/analytics` (from legacy `/analytics.json`) so scoped `trmnl_` API keys work without HTTP 401, and handled nullable plugin `state` and 90-day growth series.
  - Upgraded the `RecipesAnalyticsScreen` growth trend chart to a Vico line & area chart with auto-fitted Y-axis bounds and horizontal scrolling across the 90-day install growth series.
  - Added `GET /api/analytics/errors` and `GET /api/analytics/uninstall_feedback` API models and `TrmnlApiService` endpoints.
  - Enhanced `RecipesAnalyticsScreen` to display failing plugin installs (with owner attribution, error count, and last-seen date) and 30-day uninstall feedback (total uninstalls, typical days installed, reason breakdown, and recent user comments).
  - Added a dedicated empty state on `RecipesAnalyticsScreen` for accounts without published recipes, plus clear positive/empty states when there are no failing installs or uninstall feedback.
  - Added `String?.isLegacyApiToken()` / `UserPreferences.isLegacyApiToken` utility so `SettingsScreen` skips calling `/api/analytics` (with debug logging) for legacy `user_` tokens and shows an upgrade dialog prompting the user to generate a scoped token when tapping **Recipes Analytics**.
- **Device Catalog brand logo & filter (`Waveshare`)**: Added `DeviceKind.WAVESHARE` (`waveshare_logo.png`), filter chip, and `waveshare_` device model mapping in `DeviceCatalogScreen`.
- **Device Catalog Info & Statistics Sheet**: Added an info icon button in the `DeviceCatalogScreen` top app bar that opens a bottom sheet showing catalog summary, brand and color capability distribution stats (with tap-to-filter support), and `GET https://trmnl.com/api/models` source attribution.

### Changed
- Redesigned device log cards on `DeviceDiagnosticsScreen` (`Logs` tab) to show minimal top-level event metadata (level, source, timestamp, optional message, and dump log record count) with tap-to-expand syntax-highlighted JSON inspection (powered by `compose-highlight`) instead of duplicating unparsed raw dump text.
- Unified legacy `user_` token detection in `AccessTokenPresenter` to reuse `String?.isLegacyApiToken()` (case-insensitive) instead of a duplicate helper.
- Updated Waveshare brand logo (`waveshare_logo.png`) to higher-resolution asset.
- Updated color capability labels in `DeviceCatalogInfoBottomSheet` to show accurate color counts (`Grayscale (256 colors)`, `Full Color (4,096+ colors)`).
- Migrated deprecated Compose `SwipeToDismissBox` (`AnnouncementsContent`), Vico `lineModel` (`BatteryChartContent`), and removed unnecessary `!!` (`PlaylistItemsContent`) compiler warnings.

### Fixed
- Skipped calling `/api/analytics` on `TrmnlDevicesScreen` startup when using a legacy `user_` API token (with debug logging), avoiding wasted HTTP 403 requests.

## [2.20.0] - 2026-11-13

### Added
- **Device Diagnostics & Check-in Forecast** (`DeviceDiagnosticsScreen`) accessible from Device Details:
  - **Forecast tab**: Shows the next expected wake-up time, scheduled screen, and upcoming check-in steps (`12h`, `24h`, `48h`).
  - **Timeline tab**: Displays device check-in health (`On Time`, `Overdue`, `Asleep`), recorded activity events, and expected steps (`3h`, `12h`, `24h`).
  - **Logs tab**: Shows filterable device logs (`All`, `Error`, `Warn`, `Info`, `Debug`) with cursor-based pagination for older entries.
  - **API Key Capability Prompt**: Surfaces HTTP 403 legacy/insufficient-capability key errors with direct actions to create a new key at `trmnl.com/account` or update the key in-app.
- Diagnostics summary card on Device Details with prefetched next check-in time.
- **Device Catalog brand logos & filters (`Joan`, `Inkplate`)**:
  - Added `DeviceKind.JOAN` (`joan_logo.xml`) and `DeviceKind.INKPLATE` (`soldered_inkplate_logo.xml`) categories, filter chips, and brand logos in `DeviceCatalogScreen`.
  - Consolidated `DeviceKind.logoResource` mapping in `DeviceModelExt`.
- **Legacy API Key Detection & Capability Guidance** (`AccessTokenScreen`):
  - Detects legacy `user_` tokens inline and displays a Material 3 warning card explaining that newer features (Device Diagnostics, Timeline & Logs, Account Info) require a capability-scoped `trmnl_` key.
  - Lists recommended capabilities (**Read**, **Content**, **Profile**, **Whole account (no limit)**) with a direct **Create `trmnl_` Key** link to `https://trmnl.com/account`, while allowing users to replace the key or explicitly **Continue with Legacy Key**.
  - Updated token placeholder and setup hints for `trmnl_` capability-scoped keys.

### Changed
- Disabled automatic GitHub Actions triggers for JetBrains Junie workflows (`junie.yml` and `junie-code-review.yml`), leaving `workflow_dispatch` for manual runs.

### Fixed
- **Account screen missing `Profile` scope handling & logging**:
  - Injected `TrmnlApiService` via Metro DI in `UserAccountPresenter` instead of creating an unlogged `TrmnlApiClient.create()` instance, restoring OkHttp debug logging for `GET /api/me`.
  - Added `@DecodeErrorBody` to `TrmnlApiService.userInfo()`.
  - Added a Material 3 **Profile Permission Required** card on `UserAccountScreen` when `GET /api/me` returns HTTP `403`, explaining that the **Profile** capability is required and providing actions to open `trmnl.com/account`, update the key in-app, or retry.
- **Content Hub double top/bottom insets**: Disabled redundant `Scaffold` window insets in embedded `AnnouncementsContent` and `BlogPostsContent` (`showTopBar == false`) so `ContentHubScreen` no longer adds extra blank space below the top app bar.
- **Edge-to-Edge & IME compatibility**:
  - Enabled `enableEdgeToEdge()` in `WidgetConfigurationActivity`.
  - Set `window.isNavigationBarContrastEnforced = false` on API 29+ in `MainActivity` for `NavigationBar` edge-to-edge rendering.
  - Added `consumeWindowInsets(innerPadding)` and `imePadding()` to `AccessTokenContent` and `DeviceTokenContent` so the soft keyboard doesn't obscure input fields or action buttons.

## [2.19.1] - 2026-11-12

### Fixed
- **Blog post image loading for relative RSS image URLs**: Resolved root-relative and protocol-relative `<img src>` URLs (e.g. `/rails/active_storage/...`) against `https://trmnl.com` in `BlogPostRepository` and normalized cached URLs in `BlogPostsContent` so rotating blog post images load reliably.
- **Replaced hardcoded UI colors with `MaterialTheme.colorScheme` tokens**:
  - Removed debug `Color.Red` background in `ContentHubScreen` placeholder preview.
  - Removed hardcoded `Color.Blue` default parameter from `htmlToAnnotatedString`.
  - Replaced `Color(colorResource(...).value)` in `UserAccountScreen` and `WelcomeContent` with `MaterialTheme.colorScheme` tokens (`primaryContainer`, `onPrimaryContainer`, `primary`) for full Material You dynamic color support.
- **Proper `CancellationException` propagation in coroutines**: Added `catch (e: CancellationException) { throw e }` before generic `catch (e: Exception)` blocks across Circuit presenters, WorkManager workers, repositories, `WorkManagerObserver`, `WidgetConfigurationActivity`, and `ImageDownloadUtils` to preserve structured concurrency and coroutine cancellation.

## [2.19.0] - 2026-11-12

### Added
- **JetBrains Junie GitHub Actions automation**: Integrated JetBrains Junie (`@junie-agent`) for automated PR code reviews and interactive issue/PR assistance powered by OpenRouter BYOK.
  - Interactive agent workflow (`.github/workflows/junie.yml`) with trusted-user authorization (`OWNER`, `MEMBER`, `COLLABORATOR`).
  - Automated code review workflow (`.github/workflows/junie-code-review.yml`) on non-draft pull requests targeting `main`.
  - Guidelines symlink (`.junie/guidelines.md`) and agent guidelines symlink (`AGENTS.md`) linking to `.github/copilot-instructions.md`.
  - Comprehensive documentation in `docs/JUNIE_AUTOMATION.md`.

### Changed
- **Updated documentation tech stack versions**: Synced `.github/copilot-instructions.md` (`AGENTS.md`), `docs/PRD.md`, and `docs/project-analysis.html` with the latest AGP (`9.5.1`), Gradle (`9.6.0`), Kotlin (`2.4.21`), Metro (`1.5.2`), Circuit (`0.39.0`), Compose BOM (`2026.09.00`), OkHttp (`5.5.1`), Coroutines (`1.11.0`), Coil (`3.6.3`), Telephoto (`0.19.0`), and Kover (`0.9.11`) versions.
- **Upgraded Vico chart library to `3.3.1`**:
  - Removed deprecated `com.patrykandpatrick.vico:core` dependency and migrated `BatteryChartContent` to Vico 3 `com.patrykandpatrick.vico.compose.*` APIs (`Fill(Color)`, `CircleShape`, `size = 8.dp`, and lambda axis titles).
- **Updated AndroidX, Compose, networking, and testing libraries to latest stable**:
  - Updated Compose BOM (`2025.09.01` → `2026.09.00`), `activity-compose` (`1.11.0` → `1.13.0`), `core-ktx` (`1.17.0` → `1.19.1`), `ui-text-google-fonts` (`1.9.2` → `1.12.1`), `lifecycle-runtime-ktx` (`2.9.4` → `2.11.0`), `work-runtime-ktx` (`2.10.5` → `2.12.0`), `datastore-preferences` (`1.1.2` → `1.3.0`), `room` (`2.8.3` → `2.8.5`), `browser` (`1.8.0` → `1.10.0`), and `glance` (`1.2.0-rc01` → `1.2.0`).
  - Updated `okhttp` (`5.1.0` → `5.5.1`), `kotlinx-serialization-json` (`1.9.0` → `1.13.0`), `kotlinx-coroutines` (`1.10.2` → `1.11.0`), `coil` (`3.3.0` → `3.6.3`), `rssparser` (`6.0.8` → `6.2.0`), `turbine` (`1.2.0` → `1.2.1`), and `androidx.test:core` (`1.6.1` → `1.7.0`).
- **Upgraded to Android Gradle Plugin (AGP) 9.5.1 and Gradle 9.6.0**:
  - Migrated to AGP built-in Kotlin (removed `org.jetbrains.kotlin.android` and unused `org.jetbrains.kotlin.kapt` plugins, removed deprecated `android.kotlinOptions` block in `:content`).
  - Updated `compileSdk` to `37` to satisfy `androidx.biometric:1.4.0-beta01` AAR metadata requirements, and updated `androidx.biometric` from `1.4.0-alpha07` to `1.4.0-beta01`.
  - Updated Kotlin (`2.4.21`), KSP (`2.3.13`), Metro (`1.5.2`), Circuit (`0.39.0`), Robolectric (`4.17`), Kotlinter (`5.7.0`), and Kover (`0.9.11`).
  - Migrated to Metro's built-in Circuit codegen (`enableCircuitCodegen.set(true)`), `@BindingContainer` on `AppBindings`/`CircuitProviders`, and `() -> Activity` function syntax in `AppGraph`/`ComposeAppComponentFactory`.
  - Migrated `@Parcelize` screens/results to `ParcelableScreen`/`ParcelablePopResult`, updated `GestureNavigationDecorationFactory()` and `rememberAnsweringNavigator` import for Circuit `0.39.0`.
  - Migrated `@AssistedFactory` targets from `@Inject` to `@AssistedInject`, added `AnnotationTarget.FUNCTION` to `WorkerKey`, and updated `AuthenticationPresenter` Compose `LocalContext` handling for Kotlin 2.4 / Metro 1.5.2 compatibility.

## [2.18.1] - 2026-08-17

### Added
- **Smart sleep mode & rotation duplicate detection in device preview**: Added smart detection to full-screen device preview to handle sleeping devices and single-screen rotations gracefully (#520).
  - Normalized pre-signed S3 / DigitalOcean storage URLs by stripping dynamic signature query parameters (`normalizeImageUrl`).
  - Detects `filename: "sleep"` or `special_function: "sleep"` from TRMNL server and alerts user without duplicating screen history.
  - Detects single-screen rotations where the server returns the same underlying image and informs the user.
  - Added `special_function` property to `Display` API model.

### Changed
- Removed redundant success snackbar on successful next display image load in full-screen preview.

## [2.18.0] - 2026-08-16

### Added
- **Next display image loading & navigation in full-screen preview**: Added ability to load the next display image from TRMNL server (`GET /api/display`) and navigate back and forward through display screen history while retaining an in-memory session cache (#517, #518).
  - Floating bottom navigation pill with Previous (`<`), Counter (`X / Y`), and Next (`>`) controls (centered on portrait, docked to bottom-right on landscape).
  - Navigation controls and API requests are automatically enabled when the device is configured with a Device API key and hidden otherwise.
  - Next button displays a loading progress indicator while fetching new screen rotations.
  - Display refresh and navigation results propagate back to parent screens.
  - Added `getDisplay` endpoint to `TrmnlApiService` for auto-advancing playlist content via the TRMNL API.

### Fixed
- Fixed tautological assertions in `WorkerSchedulerTest` that compared each worker ID to itself instead of verifying IDs are distinct across workers
- Strengthened conditional assertion in `WorkerSchedulerTest` for `triggerLowBatteryNotificationNow` network constraint to always verify the constraint rather than silently skip when work list happens to be empty

## [2.17.0] - 2026-05-03

### Added
- **Home screen widget (Compose Glance)**: Added a resizable home screen widget that displays the current e-ink display image from a selected TRMNL device
  - Widget configuration activity (`WidgetConfigurationActivity`) to select a device from the account's device list when adding the widget
  - Automatic image refresh based on the device's `refresh_rate` from the TRMNL display API (minimum 15 minutes)
  - Four widget states: Unconfigured (tap to select device), Loading (while first image is fetched), Content (showing the device image with device name and refresh button), and Error (showing a message with tap-to-retry)
  - `TrmnlWidgetRefreshWorker` (WorkManager) fetches the current display via the TRMNL API, downloads and caches the image as PNG, and reschedules itself using the API's `refreshRate`
  - `RefreshWidgetCallback` handles manual refresh taps within the widget
  - Minimum refresh interval of 15 minutes; uses device-specific API token for authentication

### Changed
- **Glance library upgrade**: Updated Glance from `1.1.1` to `1.2.0-rc01`; leverages new `Image` alpha parameter (added in 1.2.0) to render loading and warning icons at reduced opacity for a softer look
- **Widget loading state UI**: Replaced plain loading text with a clock icon, the device name as a primary label, and a secondary "Fetching display…" caption for clearer visual hierarchy
- **Widget error state UI**: Replaced raw error text with a warning icon, friendly "Couldn't refresh display" message, and a larger retry button (32 dp) for easier tapping
- **Widget device configuration screen UI**: Replaced flat list with card-based layout matching the main app's device list style. Each device item is now a `Card` with the device icon, bold device name, subtle ID label, and a trailing chevron. Empty and error states now include an icon for better visual feedback.
- **Widget tap opens devices screen**: Tapping the widget body (display image, loading state, or error state) now launches the app directly on the TRMNL Devices screen, skipping the welcome screen. `MainActivity` detects the `EXTRA_OPEN_DEVICES_SCREEN` intent extra set by the widget and uses `TrmnlDevicesScreen` as the back-stack root instead of `WelcomeScreen`.
- **Widget refresh-in-progress indicator**: The widget refresh icon is now replaced with a static clock-loader icon (non-tappable) immediately when the user taps refresh, giving instant visual feedback while `TrmnlWidgetRefreshWorker` runs. The icon reverts to the normal refresh button once the worker completes (success, error, or retry).
- **Widget configuration disables devices without API key**: Devices that do not have a Device API key configured are now shown as disabled (dimmed) in the widget configuration screen. The subtitle now reads "ID: … · Device API key not configured" for those entries, and they cannot be selected until the key is set in the app.

### Fixed
- **Widget periodic refresh stops after first successful fetch**: Fixed `TrmnlWidgetRefreshWorker` using `ExistingWorkPolicy.KEEP` when self-rescheduling the next periodic refresh. WorkManager treats `RUNNING` state as "work already present" under `KEEP`, so the new delayed job was silently dropped every time the worker called `enqueue()` before returning `Result.success()`. After the first successful fetch, no follow-up job was ever queued and periodic refresh stopped entirely. Changed to `ExistingWorkPolicy.APPEND_OR_REPLACE`, which chains the new delayed job as a child of the current run without cancelling it.
- **Widget display image not loading on first add**: Fixed the widget remaining permanently in "Loading…" state after being added for the first time. On many OEM Android devices (Samsung, Xiaomi, etc.) with aggressive process management, the app process is killed before WorkManager can execute the initial `TrmnlWidgetRefreshWorker`, leaving the widget stuck with no image. The configuration activity now performs an **inline image fetch** while still in the foreground (before returning `RESULT_OK`), so the widget shows the display image immediately upon being placed on the home screen. If the inline fetch fails (no device token, network error, timeout) the activity still completes and the scheduled WorkManager job retries in the background as before. Also fixed a secondary issue where `TrmnlWidgetRefreshWorker` was silently returning `Result.success()` when the Glance widget ID could not be found — it now returns `Result.retry()` so a timing race on first add does not permanently stall the widget.
- **Widget stays on Loading after inline fetch**: Fixed a Glance session deduplication issue where the widget still showed "Loading…" even after the inline image fetch succeeded. Glance uses `ExistingWorkPolicy.KEEP` for session workers, so `update()` calls made while a session is already active are silently dropped. The active session (started by the initial `onUpdate`) captured `bitmap = null` at `provideGlance` invocation time, and state changes to `IMAGE_FILE_PATH_KEY` only triggered reactive recompositions — which still used the captured null bitmap. Fixed by moving bitmap decoding inside `provideContent` using `LaunchedEffect(imageFilePath)`, making the bitmap fully reactive to state changes without requiring a new `provideGlance` invocation.
- **Widget worker cancellation loop**: Fixed `WorkerStoppedException` spam caused by `onUpdate` using `ExistingWorkPolicy.REPLACE`. Multiple `onUpdate` calls (triggered by the Glance session lifecycle) were cancelling any in-progress `TrmnlWidgetRefreshWorker`. Changed `onUpdate` to use `ExistingWorkPolicy.KEEP` so a running fetch is never interrupted; manual refresh from the widget refresh button continues to use `REPLACE` for an immediate restart.
- **Widget stuck on Loading after device selection**: Fixed widget remaining permanently in Loading state after selecting a device and the refresh worker successfully downloading the image. The root cause was a stale-capture bug in `TrmnlDeviceWidget.provideGlance`: the decoded `bitmap` was captured once at `provideGlance` invocation time (null when no image exists), and a path-comparison guard in `provideContent` returned `null` whenever Glance reactively recomposed with the new image path (before `provideGlance` re-ran via `update()`). Removed the guard so `provideContent` always uses the bitmap decoded during the most recent `provideGlance` run.

## [2.16.0] - 2026-04-23

### Fixed
- **`PlaylistItemsResponse` parsing failure**: Fixed `MissingFieldException` crash when deserializing `GET /playlists/items` responses where the API returns `plugin_setting: {}` (an empty object) instead of a fully-populated object. Made all fields in `PluginSetting` nullable with defaults so that empty objects deserialize without error. Updated `PlaylistItem.displayName()` to fall back to `"Plugin #<id>"` when `plugin_setting.name` is null. Added a regression test covering the empty object case.
- **Playlist items screen error message**: Fixed cryptic error message (e.g., `r8.f@b87fba8`) shown when tapping "View" on the Playlist Items section of the device detail screen. In release builds, R8 minification was causing `ApiResult.Failure.toString()` to return an obfuscated class name instead of a readable error. Now uses `ErrorMapper.toUserMessage()` for proper user-friendly error messages.

### Changed
- **Circuit best practices**: Updated Circuit dependency from `0.30.0` to `0.33.1` and aligned code with Circuit best practices
  - Upgraded all `sealed class Event : CircuitUiEvent` to `sealed interface Event : CircuitUiEvent` across all screens for improved Compose compatibility
  - Converted inner sealed state classes (`DownloadState`, `RefreshState` in `DevicePreviewScreen`) to `sealed interface`
  - Converted `RecipesAnalyticsState` sealed class to `sealed interface`

## [2.15.0] - 2026-04-18

### Added
- **Recipes Health Card on Devices List**: Added compact `RecipesHealthCard` to the main devices dashboard
  - Shows at-a-glance recipe health status ("All healthy" or "N unhealthy") after the content carousel
  - Card only appears when analytics data is loaded and the user has published plugins
  - Smooth fade-in animation when data becomes available
  - Tapping the card navigates directly to the full Recipes Analytics screen
  - New `RecipesHealthCardData` model and `RecipesAnalyticsUi.toHealthCardData()` extension function
  - New `ViewRecipesAnalyticsClicked` event on `TrmnlDevicesScreen`
  - Composable previews for light and dark themes added
- **Settings toggle for Recipe Health Card visibility**: Added a toggle in Settings to control the visibility of the RecipesHealthCard on the devices list screen
  - Toggle only appears in a new "Recipe Health Card" section when the user has published recipes (analytics has data)
  - Section positioned after "Low Battery Alerts" section in Settings
  - Preference saved to DataStore via `UserPreferencesRepository`; defaults to enabled (true)
  - Toggle is part of `SettingsScreen.State` (`showRecipeHealthCard`) and triggered by `RecipeHealthCardToggled` event
  - DevicesListScreen reads the preference and conditionally renders the card
  - Added `RecipesAnalytics.toUi()` shared mapper extension to avoid duplicated conversion logic
- **Development screen analytics testing scenarios** (DEBUG builds only): Added analytics simulation test scenarios to DevelopmentScreen for comprehensive UI testing
  - `NoRecipes` - Verify RecipeHealthCardSection doesn't appear when user has no published recipes
  - `AllHealthy` - Test display when all recipes are healthy (>95% health)
  - `AllUnhealthy` - Test warning state when all recipes are unhealthy
  - `PartiallyHealthy(unhealthyCount)` - Test mixed health state with count display
  - `Loading` - Test loading state skeleton/placeholder
  - `Error` - Test error handling and graceful degradation
  - `LargeDataset(recipeCount, unhealthyPercent)` - Test performance with large recipe sets
  - `ClearAnalyticsCache` - Test cache invalidation and fresh data fetch

### Changed
- **Settings screen organization**: Moved "Show Recipe Health Card" toggle from Extras section to its own dedicated "Recipe Health Card" section
  - New section appears after "Low Battery Alerts" and before "Extras"
  - Only visible when user has published recipes (analytics data available)
  - Created new `RecipeHealthCardSection` composable for better organization

### Fixed
- **Edge-to-edge display improvements**: Fixed edge-to-edge display support for proper inset handling
  - Added `android:windowSoftInputMode="adjustResize"` to `MainActivity` in `AndroidManifest.xml` to prevent text fields from being covered by the soft keyboard
  - Fixed `AnnouncementsContent`: removed `@SuppressLint("UnusedMaterial3ScaffoldPaddingParameter")` suppression and applied `innerPadding` to the content `Column` so content respects system bar insets
  - Fixed `BlogPostsContent`: removed `@SuppressLint("UnusedMaterial3ScaffoldPaddingParameter")` suppression and applied `innerPadding` to all content states (loading, error, empty, and list) so content respects system bar insets
- **Health percentages normalization**: Added temporary normalization of analytics health percentages from TRMNL API
  - API returns invalid percentages that don't sum to 100% (e.g., 121.3% + 1.0% + 0.3% = 122.6%)
  - Added `normalizeHealthPercentages()` helper function to convert invalid percentages to valid 0-100% range
  - Android display now matches web dashboard behavior until backend returns valid percentages
  - Includes unit tests verifying normalization logic works correctly
- **Recipe Health Card status text**: Fixed status text in `RecipesHealthCard` to use `unhealthyCount == 0` instead of the health percentage threshold; ensures "All healthy" is only shown when there are truly zero unhealthy plugins
- **Recipe Health Card KDoc**: Updated `RecipesHealthCardData.isHealthy` KDoc to accurately reflect the threshold comparison (`>95%` rather than `≥95%`)
- **ViewRecipesAnalyticsClicked test**: Fixed test to wait until `analyticsState` data is loaded before sending the navigation event, preventing potential test flakiness

## [2.14.0] - 2026-04-16

### Added
- **Recipes Analytics API endpoint**: Added `getRecipesAnalytics()` endpoint to fetch aggregated statistics about plugins in the TRMNL catalog
  - Endpoint URL: `https://trmnl.com/analytics.json` with Bearer token authentication
  - Created comprehensive data models: `RecipesAnalytics`, `RecipeAnalyticsPlugin`, `RecipeAnalyticsStats`, `RecipeAnalyticsHealth`, `GrowthDataPoint`, and `RecipesAnalyticsResponse`
  - Implemented custom `GrowthDataPointSerializer` to deserialize JSON array format `["2026-04-09", 0]` into typed data objects
  - Added comprehensive unit tests covering success responses, authorization failures, server errors, and growth data deserialization
  - Added serialization/deserialization tests in `RecipesAnalyticsJsonParsingTest` with:
    - Tests for authenticated responses with full plugin data
    - Tests for unauthenticated responses with empty data and null health percentages
    - Tests for custom serializer with varying growth data points
    - Tests for plugins with varying health states (healthy, degraded, erroring)
- **Recipes Analytics UI Screen**: Added comprehensive Material 3 dashboard for viewing recipes analytics
  - Created `RecipesAnalyticsScreen` with Circuit-based UDF architecture
  - Implemented `RecipesAnalyticsContent` composable with 5 distinct sections:
    - **Health Status Section**: Three-column health card layout showing healthy, degraded, and erroring plugin percentages with semantic colors
    - **Metrics Card**: Displays key metrics (total plugins, connections, pageviews)
    - **Growth Chart**: Bar chart showing page view trend over time
    - **Plugins List**: LazyColumn showing individual plugin analytics with health status badges using AssistChip
    - **Empty State**: Gracefully handles case when user has no plugins
  - Added `RecipesAnalyticsUi` Parcelable DTOs for safe Circuit screen navigation (RecipesAnalyticsUi, GrowthDataPointUi, PluginAnalyticsUi)
  - Implemented Compose previews for both light and dark theme variants
  - Added SimpleGrowthChart bar height limiting (max 80% of container) to prevent label overlap
  - Added 4 preview variations showcasing different data patterns (normal, flat, spike, mixed)
- **Upfront Analytics Fetch in Settings Screen**: Integrated analytics fetching into SettingsScreen presenter
  - Implemented `LaunchedEffect` to fetch analytics on screen load (only when API token is available)
  - Silently handles API failures - analytics displays only when successfully fetched
  - Converts full `RecipesAnalyticsResponse` to simplified `RecipesAnalyticsUi` DTO for safe serialization
  - Uses in-memory caching via `RecipesAnalyticsRepository` to reduce redundant API calls
- **Conditional Analytics Option in Extras Section**: Added "Recipes Analytics" navigation option in Settings
  - Only displays when user has plugins (totalPlugins > 0)
  - Uses chart_data icon for visual distinction
  - Navigates to new RecipesAnalyticsScreen with pre-fetched analytics data
  - Includes full documentation with example responses and usage examples
- **Open Analytics Dashboard Button**: Added TopAppBar action button to access full TRMNL analytics dashboard
  - Clicking button opens `https://trmnl.com/analytics` in browser using idiomatic Compose `LocalUriHandler`
  - Uses Material 3 IconButton with proper accessibility (content description)

### Changed
- **Analytics Performance**: Implemented in-memory caching for recipes analytics data using `@SingleIn(AppScope::class)` Metro DI pattern
  - Cache keyed by authorization token for multi-user support
  - Automatic cache invalidation when token changes
  - Reduces API calls when Settings screen is opened multiple times
  - Uses Mutex for thread-safe concurrent access

## [2.13.0] - 2026-02-14

### Added
- **Support for Onyx BOOX devices**: Added new device kind filter for BOOX e-readers, tablets, and monitors
  - Devices with name containing `boox` are now categorized as BOOX instead of generic BYOD
  - New filter chip in device catalog for easy filtering by BOOX brand
  - Custom BOOX logo displayed in device lists and details
  - https://www.boox.com/
- **Playlist item statistics in device detail card**: Display real-time statistics when viewing device details
  - Shows total number of playlist items for the device
  - Displays the currently playing/displayed item name
  - Updates reactively when playlist cache changes
  - Uses repository utility function to find item with most recent renderedAt timestamp

### Changed
- **Consolidated `formatRelativeDate()` into shared utility**: Extracted duplicate `formatRelativeDate()` function from BlogPostsContent, AnnouncementsContent, and ContentCarouselComponents into `FormattingUtils.kt`
  - Reduces code duplication across 3 files
  - Added KDoc documentation and unit tests for the shared function
- **Reduced ApiResult error handling duplication**: Created `ApiResultExt.kt` utility with `toResult()` and `toResultDirect()` extension functions
  - Provides standardized error messages for HTTP, Network, API, and Unknown failures
  - RecipesRepository updated to use simplified extension functions (reduced from ~50 lines to ~10 lines of error handling)
  - This is the first step in a broader refactoring effort to reduce error handling duplication across the codebase
  - Note: Presenters and workers with custom error handling logic (e.g., specific HTTP code handling) intentionally retain their existing patterns
  - Error handling is tested indirectly through existing repository integration tests
- **Enhanced Circuit presenter and screen documentation**: Added comprehensive KDoc to key presenters and screens
  - Documented complex state management patterns (retention strategies, data loading)
  - Added architecture explanations for TrmnlDevicesPresenter, DeviceDetailPresenter, and AuthenticationPresenter
  - Documented state composition, event handling, and navigation patterns
  - Improved understanding of Circuit best practices (remember vs rememberRetained vs rememberSaveable)
- **Recipes catalog fetch flow reuse**: Extracted shared first-page fetch helper and updated KDoc to match current behavior, reducing duplicated loading/error handling code in the presenter

### Fixed
- **Disclaimer card visibility**: DisclaimerCard is now only shown when there is an actual battery prediction available
  - Removed redundant UI element that appeared even when battery tracking was disabled or insufficient data existed
  - Disclaimer now only displays alongside the battery prediction that it explains
- **Playlist visibility toggle robustness improvements** (follow-up to PR #434 Copilot review feedback):
  - **KDoc synchronization**: Updated TrmnlApiService KDoc to match actual method signature (body parameter instead of visible)
  - **API key error handling**: Fetch API key before performing optimistic cache update to prevent inconsistent state on auth failure
  - **Exception rollback**: Added automatic cache revert in catch block for unexpected exceptions during visibility toggle
  - **Request state reset**: Added finally block to reset toggleRequest after completion, enabling proper retry of identical toggle requests
  - **Error UI feedback**: Toggle failures now propagate error messages to UI state for user visibility
  - **Unit test coverage**: Added 3 comprehensive tests for ToggleItemVisibility event (success, failure, and retry scenarios)

## [2.12.0] - 2026-02-13

### Added
- **Playlist item visibility toggle**: Added inline eye icon button to toggle visibility status of playlist items
  - Click eye icon to hide/show items from playlist
  - Optimistic UI updates with automatic revert on API failure
  - Uses Material 3 filled/outlined visibility icons based on current state
  - PATCH endpoint integration with `/playlists/items/{id}` API
  - Repository-level caching with reactive updates via StateFlow

## [2.11.0] - 2026-02-13

### Added
- Test coverage for formatRelativeTime() function with 9 comprehensive test cases
- **Playlist items prefetching on device screen load**: Now automatically prefetches playlist items when DeviceDetailScreen is displayed
  - Reduces wait time when user navigates to playlist screen
  - Shows loading spinner (CircularProgressIndicator) in playlist card while request is in-flight
  - Caches data using PlaylistItemsRepository for instant access when user clicks "View"
  - Gracefully handles errors without blocking UI interactions

### Changed
- Playlist items now show relative time for rendered status (e.g., "Displayed 2 hours ago") instead of ISO timestamps
- PlaylistItemsCard now displays loading indicator while prefetching playlist items
  - Reactive updates via StateFlow for real-time cache synchronization across screens
  - Force refresh option and manual cache invalidation support
  - Comprehensive KDoc documentation on caching strategy and usage patterns
- **Playlist Items navigation from Device Detail screen**: Added "View Playlist" button to navigate from Device Detail screen to Playlist Items screen
  - New "Playlist Items" card in Device Detail screen with descriptive text and "View" button
  - Uses Material 3 `ListItem` with playlist icon and primary color accent
  - Navigates to PlaylistItemsScreen to view device's content rotation schedule
  - Added optional `deviceNumericId` parameter to DeviceDetailScreen for API integration
  - Added `ViewPlaylistItems` event to DeviceDetailScreen.Event
- **Playlist Items architecture refactoring**: Migrated from direct API access to repository pattern with domain models
  - Replaced API model usage with `PlaylistItemUi` domain model in UI layer
  - Simplified presenter logic by 55% - removed manual API token handling and 5-case error branching
  - Cleaner separation of concerns: UI → Repository → API Service
  - Pre-computed display fields eliminate runtime calculations in UI
- **Improved cache debugging**: Added detailed logging to PlaylistItemsRepository to track cache hits, misses, and staleness
  - Logs show cache age, TTL status, and whether data came from cache or API
  - Removed misleading post-fetch cache check in presenter (was always showing "from cache" after API call)
  - Repository now logs `[PlaylistItemsRepository] Cache HIT/MISS/STALE` for debugging

### Fixed

- **Playlist Items repository singleton**: Fixed cache not persisting between screen navigations
  - Added **`@SingleIn(AppScope::class)`** to make repository a true singleton scoped to app lifecycle
  - `@ContributesBinding` alone is insufficient - Metro requires `@SingleIn` annotation for singleton scope
  - Created interface/implementation pattern (`PlaylistItemsRepository`/`PlaylistItemsRepositoryImpl`) for proper Metro DI
  - Without singleton scope, Metro was creating new instances on each navigation, losing cached data
  - Cache now properly persists across all screens, ensuring API is called only once per day (or on force refresh)
  - Reference: [Metro Scopes Documentation](https://zacsweers.github.io/metro/latest/scopes/)
- **Deprecated Kotlin time APIs**: Migrated from `kotlinx.datetime` to `kotlin.time` APIs
  - Updated to use `kotlin.time.Clock` and `kotlin.time.Instant` instead of deprecated `kotlinx.datetime` versions
  - Added `@OptIn(ExperimentalTime::class)` for experimental Kotlin time APIs
  - Removed `kotlinx-datetime` dependency entirely (reduces APK size and uses built-in APIs)
- **Playlist Items device filtering**: Pass numeric device ID when navigating to Device Detail screen, enabling device-specific playlist filtering
  - Playlist Items screen now shows only items for the selected device instead of all devices
  - Update `DeviceClicked` event handler to pass `deviceNumericId = event.device.id`
- **Playlist Items API serialization error**: Fixed `MissingFieldException` when `plugin_setting` field is omitted from API response
  - Made `plugin_setting` field truly optional by adding default value (`= null`)
  - API sometimes omits the field entirely for mashup items instead of setting it to null
  - Added test case to verify handling of missing `plugin_setting` field in JSON responses
  - Added defensive defaults to other nullable/optional fields (`pluginSettingId`, `mashupId`, `renderedAt`, `visible`, `mirror`) to prevent future serialization errors

## [2.10.0] - 2026-02-10

### Added

- **Refresh rate display in Device Detail screen**: Added device refresh rate to Current Status Card alongside battery and WiFi metrics
  - Displays refresh rate when device API token is configured and preview data is available
  - Uses progress bar UI matching battery and WiFi design for visual consistency
  - Dynamic mapping system that adapts to TRMNL's refresh rate options
  - Finds closest predefined option using distance calculation for accurate representation
  - Equal-weighted progress bar automatically adjusts to number of available options
  - Currently supports 13 predefined options: 5, 10, 15, 30, 45, 60, 90, 120, 240, 360, 480, 720, 1440 minutes
  - **Future-proof design**: Simply add new options to `TRMNL_REFRESH_RATE_OPTIONS` list to support them
  - Smart label formatting matching TRMNL's UI: "Every 5 mins", "Hourly", "4x /day", "1x /day", etc.
  - Material 3 design with refresh icon and themed progress indicator
  - Conditionally rendered - only appears when refresh rate data is available
  - Passed from device preview info to Device Detail screen via navigation parameters

### Fixed

- **Refresh rate display inconsistency**: Fixed discrepancy between device list and device details refresh rate display
  - Device list was showing "1h" while details showed "2h" for the same device (e.g., 6812 seconds)
  - Root cause: Device list used integer division (truncation), details used closest-match logic
  - Solution: Updated `formatRefreshRate()` to use same closest-match algorithm as device details
  - Now both screens consistently map to official TRMNL refresh rate options
  - Example fixes:
    - 6812s (113.5 mins) now correctly shows "2h" in both screens (closest to 120 mins)
    - 912s (15.2 mins) now correctly shows "15m" in both screens (closest to 15 mins)
  - Updated unit tests to verify closest-match behavior
- **Refresh rate explanation toast inconsistency**: Fixed toast message showing incorrect refresh rate when tapping preview chip
  - Toast was showing "every 1 hour" while chip displayed "2h" for the same device
  - Root cause: `formatRefreshRateExplanation()` used integer division, chip used closest-match
  - Solution: Updated explanation function to use same closest-match algorithm
  - Now both chip display and toast message consistently show the same refresh rate
  - Example fix: 6812s now shows "2h" chip and "every 2 hours" in toast (both mapped to 120 mins)

## [2.9.0] - 2026-02-01

### Added

- **Battery depletion prediction on Device Detail screen**: Added intelligent battery life prediction based on historical drainage trends
  - Predicts when device battery will run out using linear regression analysis
  - Displays time remaining in user-friendly format (months, weeks, days)
  - Smart charging spike detection: Automatically filters out charging events (>50% battery jumps)
  - Uses longest continuous drainage sequence for accurate predictions
  - Shows prediction card above disclaimer note when ≥3 data points available
  - Displays drainage rate (% per day) and number of data points used
  - Added `BatteryHistoryAnalyzer.predictBatteryDepletion()` function with comprehensive logic
  - Added `BatteryPrediction` data class with `formatTimeRemaining()` helper
  - Material 3 design with primaryContainer color for emphasis
  - Added 15 comprehensive unit tests covering various scenarios (all passing)

### Changed

- Updated TRMNL domain references from `usetrmnl.com` to `trmnl.com` for documentation and guides
  - Updated all documentation files (README.md, CLAUDE.md, copilot-instructions.md, PRD.md, GOOGLE_PLAY_LISTING.md)
  - Updated API documentation comments and example URLs
  - Updated RSS feed URLs in content module (`announcements.xml` and `posts.xml`)
  - Updated UI component links (account settings, help docs, device settings, blog posts)
  - Updated preview/test data URLs to use new domain
  - Updated API base URL from `usetrmnl.com/api` to `trmnl.com/api`
  - **Note**: Test data files contain historical API responses from old domain (for reference, see [TRMNL Domain Migration](https://trmnl.com/blog/trmnl-dot-com))

## [2.8.0] - 2026-01-20

### Added

- **Visual badges for device color capabilities in catalog**: Added color capability badges to device list items to help users quickly identify device characteristics at a glance
  - Badge types: Full Color (>1000 colors), Grayscale (17-1000 colors), Multi-tone (4-16 colors), Monochrome (2-3 colors)
  - Created `ColorCapability` enum to categorize devices by color count
  - Created `ColorCapabilityBadge` composable component with Material 3 design
  - Uses MaterialTheme.colorScheme for consistent theming in both light and dark modes
  - Includes accessibility labels for screen readers
  - Added comprehensive unit tests for color capability categorization logic (15 tests, all passing)
- **New DeviceModel API fields**: Added support for three new API fields in `DeviceModel` data class
  - `imageSizeLimit` (Int?): Maximum file size in bytes for images (optional, nullable)
  - `imageUploadSupported` (Boolean?): Flag indicating if image upload is supported for the device (optional, nullable)
  - `css` (DeviceCss?): Device styling configuration for web display (optional, nullable)
  - Created new data classes: `DeviceCss` and `DeviceCssClasses` to handle CSS configuration structure
  - Added comprehensive unit tests for JSON deserialization with new optional fields
  - Tests verify backward compatibility with missing fields (all new fields default to null)
  - Tests cover mixed presence of fields across multiple device models
  - Maintains full backward compatibility with existing API responses
- **Device Details Bottom Sheet enhancements**: Display image upload capabilities
  - Added "Image Size Limit" row showing file size limit in KB (when available)
  - Added "Image Upload" row with "✓ Supported" or "Not Supported" indicator (when available)
  - Updated clipboard copy function to include image upload information
  - Enhanced preview device models with sample image upload data
- **Rainbow gradient border to FULL_COLOR badge**: FULL_COLOR device capability badges now display with vibrant gradient border (1.5dp)
  - Uses primary→tertiary→secondary color gradient from Material theme
  - Border adds subtle but effective visual distinction
  - Makes devices like Tidbyt (16M colors) immediately recognizable while maintaining professional appearance

### Fixed

- **ColorCapabilityBadge layout in portrait mode**: Fixed horizontal space constraint by moving badge from beside title to below device specifications
  - Badge now displays under device specs instead of beside title
  - Added 4dp spacing between specs and badge for visual separation
  - Provides better layout on smaller screens while maintaining visual hierarchy
- **Recipe screenshot display with adaptive height**: Improved recipe screenshot display with better visual consistency
  - Changed screenshot from fixed 300.dp to adaptive height based on image aspect ratio
  - Uses ContentScale.FillWidth to fill width while maintaining aspect ratio
  - Added 250.dp placeholder height to prevent UI jumping during image load
  - Loading indicator shows in centered placeholder before image loads
  - After load, image naturally adapts to its aspect ratio

## [2.7.2] - 2025-12-28

### Fixed

- **Device list loading error**: Fixed app crash when loading device models with missing `published_at` field
  - Made `published_at` field optional (nullable) in `DeviceModel` to handle API responses that don't include this field
  - Added defensive deserialization with default value `null` for missing `published_at`
  - Added unit tests for missing `published_at` field scenarios and mixed presence across models
  - Prevents crash with error: "Field 'published_at' is required for type with serial name 'ink.trmnl.android.buddy.api.models.DeviceModel', but it was missing"

## [2.7.1] - 2025-12-05

### Fixed

- **Recipe Catalog Crash Fix**: Fixed app crash when browsing Recipe Catalog list with duplicate recipe IDs
  - Error: `IllegalArgumentException: Key "182990" was already used` in LazyColumn
  - Root cause: API pagination could return duplicate recipes across pages
  - Solution: Filter out duplicate recipes by ID when loading more pages using `distinctBy { it.id }`

## [2.7.0] - 2025-12-05

### Added

- **Categories API integration** - Integrated TRMNL `/api/categories` endpoint for dynamic category filtering
  - Added `CategoriesResponse` model with 27 available plugin categories (analytics, art, calendar, comics, crm, custom, discovery, ecommerce, education, email, entertainment, environment, finance, games, humor, images, kpi, life, marketing, nature, news, personal, productivity, programming, sales, sports, travel)
  - Added `getCategories()` endpoint to `TrmnlApiService` for fetching category list (no authentication required)
  - Added `getCategories()` method to `TrmnlDeviceRepository` with EitherNet's `ApiResult` for type-safe error handling
  - Comprehensive unit tests in `TrmnlCategoriesApiTest` using MockWebServer and AssertK assertions
  - Foundation for recipe filtering by category (see Issue #384)
- **Category filtering for recipe catalog** - Implemented client-side category filtering for recipes with Material 3 UI
  - Added `category` field to `AuthorBio` model to support comma-separated category values (e.g., "calendar,custom")
  - Extended `RecipesCatalogScreen.State` with `availableCategories` and `selectedCategories` fields
  - Added category selection events: `CategorySelected`, `CategoryDeselected`, `ClearCategoryFilters`
  - Implemented `filterRecipesByCategories()` with OR matching logic (recipe matches if it has ANY selected category)
  - Client-side filtering using `remember()` derived state for instant category toggling without API calls
  - Fetches categories on screen init with non-blocking error handling
  - Added `CategoryFilterRow` with Material 3 FilterChip components in horizontal scrollable row
  - Shows "Clear All" chip with close icon when categories are selected for quick deselection
  - Implemented `FilteredEmptyState` showing selected categories and "Clear Category Filters" button when no recipes match
  - Material You theme-aware with proper color scheme usage from `MaterialTheme.colorScheme`
  - Resolves Issue #384
- **Collapsible filters for recipes catalog** - Added space-saving collapsible filter UI to reduce vertical space usage
  - Filter toggle button positioned next to search bar with filter icon
  - Filters (sort + category rows) can be shown/hidden with single tap
  - Default state: filters hidden to maximize recipe list space
  - Toggle icon switches between `filter_alt` (collapsed) and `filter_alt_off` (expanded) for clear visual feedback
  - Icon tint changes to primary color when any filters are active (categories selected or sort changed from default)
  - Smooth expand/collapse animation using `AnimatedVisibility` with `expandVertically`/`shrinkVertically`
  - Animations happen in place below search bar without disrupting layout
  - Improves mobile UX by reducing clutter and maximizing content visibility
- **Increased test coverage for Device model** - Added missing unit tests for `isBatteryLow()`, `isWifiWeak()`, `getBatteryStatus()` Low status, and `getWifiStatus()` Weak status in `DeviceModelTest`
- **Test coverage for PrivacyUtils.redactApiKey()** - Added comprehensive tests for API key redaction including standard keys, longer keys, short keys, exact boundary cases, and empty strings
- **APK size trend report** - Added Python script to generate historical APK size analysis across all releases
  - Downloads Diffuse tool from source and builds it locally
  - Analyzes 22 releases from 1.0.0 to 2.6.0
  - Generates comprehensive trend report in `docs/apk-size-trend.md` with size evolution, method counts, and percentage changes
  - Creates detailed Diffuse comparison reports for each consecutive release pair in `docs/apk-diffs/`
  - Script located at `scripts/generate_apk_trend_report.py` for regenerating report
  - Release metadata stored in `scripts/releases.json` for easy updates
- **APK size analysis with Diffuse** - Integrated Diffuse tool to automatically track APK size, method count, and code complexity changes in pull requests
  - Uses [diffuse-action](https://github.com/usefulness/diffuse-action) for simplified GitHub Actions integration
  - Compares PR APK against latest release APK (production baseline)
  - Posts detailed Diffuse report as PR comment with size/method count changes
  - Updates existing comment on subsequent pushes to avoid spam
  - Uploads APKs as artifacts for manual inspection (7-day retention)
  - Comprehensive documentation in `docs/DIFFUSE_APK_ANALYSIS.md` with usage guide, best practices, and optimization tips
- **Jetpack Compose previews for UI components** - Added `@Preview` annotations to composables that were missing them for better development experience and visual verification:
  - `TrmnlTitle` component with previews for short text, long text, and dark theme
  - `DeviceDetailContent` internal composables including LowBatteryBanner, CurrentStatusCard, BatteryHistoryChart states, DisclaimerCard, and ManualBatteryRecordingCard with various states and themes

### Changed

- **Optimized Gradle build performance** - Applied advanced JVM and GC settings from [Now in Android](https://github.com/android/nowinandroid) project
  - JVM arguments: G1GC, soft reference tuning, increased code cache (256m), 4g max heap
  - Kotlin daemon: Same GC optimizations with 320m code cache for compiler
  - Enabled parallel execution (`org.gradle.parallel=true`)
  - Enabled configuration caching for improved build times
  - Disabled unused build features (resvalues, shaders) to reduce build overhead
- **Refactored UI architecture for better maintainability** - Split five monolithic Circuit UI screen files into separate Screen, Presenter, and Content files following the established `BookmarkedRecipesScreen` pattern:
  - `BlogPostsScreen.kt` (953 lines) → `BlogPostsScreen.kt` (55 lines) + `BlogPostsPresenter.kt` (157 lines) + `BlogPostsContent.kt` (757 lines)
  - `AnnouncementsScreen.kt` (1038 lines) → `AnnouncementsScreen.kt` (57 lines) + `AnnouncementsPresenter.kt` (164 lines) + `AnnouncementsContent.kt` (834 lines)
  - `WelcomeScreen.kt` (644 lines) → `WelcomeScreen.kt` (28 lines) + `WelcomePresenter.kt` (144 lines) + `WelcomeContent.kt` (482 lines)
  - `DeviceTokenScreen.kt` (690 lines) → `DeviceTokenScreen.kt` (42 lines) + `DeviceTokenPresenter.kt` (117 lines) + `DeviceTokenContent.kt` (539 lines)
  - `DeviceDetailScreen.kt` (894 lines) → `DeviceDetailScreen.kt` (53 lines) + `DeviceDetailPresenter.kt` (176 lines) + `DeviceDetailContent.kt` (683 lines)
  - Benefits: Clear separation of concerns (state contract, business logic, UI composition), easier navigation with focused ~100-200 line files instead of 600-1000 line files, improved testability with business logic isolated from UI concerns
- **Applied Jetpack Compose best practices for performance** - Optimized composable functions by memoizing expensive calculations with `remember`, avoiding unnecessary recompositions. Key improvements:
  - Memoized filter counts in DeviceCatalogContent to prevent recalculation on every recomposition
  - Memoized filtered device list based on selection to avoid redundant filtering
  - Pre-sorted battery history in BatteryChart to avoid repeated sorting in valueFormatter
  - Memoized date formatter in BatteryChart to avoid recreating SimpleDateFormat
  - Memoized logo resource lookup in DeviceListItem based on device kind
- **Refactored UI architecture** - Split `AccessTokenScreen`, `AuthenticationScreen`, and `DevicePreviewScreen` into separate files following the pattern of `BookmarkedRecipesScreen`:
  - Screen definition (State, Event) in `*Screen.kt`
  - Presenter logic in `*Presenter.kt`
  - UI composables in `*Content.kt`
  - Improves code organization, maintainability, and follows project architecture patterns
- Removed duplicate test `parse actual recipe_list json file successfully` from `TrmnlRecipesApiTest` that was already covered by `RecipeListJsonParsingTest`
- Reduced code duplication in tests by consolidating fake DAO implementations:
  - `TrmnlDevicesScreenTest` now uses shared `FakeAnnouncementDao` and `FakeBlogPostDao` from `ink.trmnl.android.buddy.content.db` package instead of private inline implementations

### Fixed

- **Fixed dev container permission errors** - Added `sudo` commands in post-create script for Android SDK installation to resolve permission denied errors when creating directories in `/usr/local/lib/android`
- **Added IntelliJ IDEA keybindings extension** - Pre-installed `k--kato.intellij-idea-keybindings` extension for developers familiar with IntelliJ IDEA keyboard shortcuts
- **Removed untestable ignored unit tests** - Removed 6 DevelopmentPresenterTest tests that were fundamentally untestable due to Circuit test framework limitations with CompositionLocalProvider and Activity context requirements. The removed tests were redundant with existing passing tests.
- **Standardized test error messages** - Fixed TODO() statements in DeviceCatalogPresenterTest and standardized NotImplementedError messages across test files to use "Not needed for [SpecificTest] tests" format for better clarity and consistency

### Changed

- **Improved ignored test documentation** - Enhanced TrmnlRecipesApiTest @Ignore annotation to explain architectural constraints: recipe endpoints use hardcoded absolute URLs that bypass MockWebServer. JSON parsing is already covered by RecipeListJsonParsingTest.
- **Refactored API test base class** - Created `BaseApiTest` base class to eliminate duplicate MockWebServer and Retrofit setup across 7 API test files, reducing ~50 lines of boilerplate per test file and improving test maintainability
- **Optimized unit test setup code** - Created shared `ApiServiceTestHelper` to centralize duplicate Retrofit/OkHttp test setup logic, improving test maintainability.
- **Optimized RecipesCatalogPresenterTest performance** - Achieved 97% speed improvement (~36s → ~0.6s) by fixing test patterns, splitting monolithic test into 5 separate tests, and replacing arbitrary delays with proper test scheduler usage
- **Refactored centralized test fakes** - Consolidated duplicate fake implementations to centralized fakes in `ink.trmnl.android.buddy.fakes`, eliminating ~160 lines of duplicate code across 4 test files. Enhanced fakes with MutableStateFlow for reactive updates, initialHistory/initialTokens parameters, error injection support, and notification helpers.


## [2.6.0] - 2025-11-12

### Added

- **Comprehensive test coverage for `api` module**: Increased code coverage from ~60% to ~85%
  - Added `TrmnlDeviceRepositoryTest` with 11 tests covering all repository methods
  - Added `TrmnlApiClientTest` with 11 tests covering OkHttpClient and Retrofit factory methods
  - Added `DeviceModelTest` with 13 tests covering Device model helper methods
  - Tests include success cases, error handling, filtering methods, and edge cases
- **Code Coverage with Kover**: Integrated Kotlinx Kover plugin (v0.9.1) for Kotlin code coverage reporting
  - Generates XML reports for all modules (app, api, content)
  - Merged coverage reports available at `build/reports/kover/report.xml`
  - Coverage reports uploaded to Codecov.io via GitHub Actions
- **Codecov.io Integration**: Added automated coverage reporting to Codecov.io
  - Uploads coverage reports after test runs in CI
  - Configured in GitHub Actions workflow
- **Test Analytics**: Added Codecov Test Analytics for tracking test run times and failure rates
  - JUnit XML test results automatically uploaded to Codecov
  - Helps identify flaky tests and improve CI reliability
- Battery alert indicators in Device List and Device Details screens
  - Low battery icon button appears next to settings icon when device battery is below user-configured threshold
  - Tapping battery alert icon shows snackbar with battery percentage and threshold information
  - Device Details screen displays prominent banner when battery is below threshold
  - Banner prompts user to charge device to ensure continuous operation
  - Uses existing low battery notification settings (enabled/disabled and threshold percentage)
  - Material 3 compliant with theme-aware colors (error color for alerts)
  - Comprehensive unit tests for battery alert logic
- **Clear Battery History Card**: Added ability to clear battery history data when charging events or stale data is detected
- **Unit tests for `ink.trmnl.android.buddy.data` package**:
  - Added `RecipesRepositoryTest` for testing recipe catalog operations
  - Added `DeviceTokenRepositoryTest` for testing device token storage
  - Added `UserPreferencesRepositoryTest` for testing user preferences storage
  - All tests use fake implementations following repository testing patterns
  - Increases code coverage for the data layer
- **Content Module Test Coverage**: Added comprehensive unit tests for content module
  - RssParserFactoryTest: Tests for RSS parser factory
  - AnnouncementRepositoryTest: 11 tests covering announcement repository functionality
  - ContentFeedRepositoryTest: 9 tests covering combined content feed repository
  - Increased test count from 23 to 45 tests (22 new tests)
  - Automatically detects charging events (battery level jumps >50% between readings)
  - Identifies stale data (battery history older than 6 months)
  - Shows recommendation card on Device Detail screen when conditions are met
  - Confirmation dialog before clearing history to prevent accidental data loss
  - Comprehensive unit tests for battery history analysis logic
  - Material 3 themed UI components with proper color scheme support

### Changed

- **Battery History Chart Auto-Scroll**: The battery history chart now automatically scrolls to show the latest data point when the screen loads or when new data is added, improving UX by eliminating the need for manual horizontal scrolling to view recent battery readings

### Fixed

- **API Module Kotlinter Plugin**: Added missing `kotlinter` plugin to the `api` module build configuration to ensure consistent code formatting and linting across all modules (app, api, content). The API module code has been formatted to match the project's code style standards.

## [2.5.0] - 2025-11-08

### Added

- Recipe descriptions in Recipes Catalog list items from `author_bio.description` field
- Haptic feedback for blog post and recipe bookmarks providing subtle tactile confirmation when adding or removing bookmarks
- **Content Hub in Settings Extras**: Added Content Hub to the Settings screen Extras section for quick access to announcements and blog posts
- Unit test to validate parsing of actual recipe_list.json API response

### Fixed

- Recipe parsing error caused by unused polymorphic fields in `custom_fields` 
  - Removed `options` field (not used in app, was causing parsing errors with mixed types)
  - Removed `default` field (not used in app, was polymorphic string/number/array/object)
  - Keeps DTO clean without exposing `JsonElement` types

## [2.4.0] - 2025-11-04

### Added

- **Pinch to Zoom Support**: Added pinch-to-zoom functionality to Device Preview Screen using Telephoto library
  - Users can now pinch to zoom in/out on device preview images for better detail inspection
  - Double-tap to zoom in and out with smooth animations
  - Maximum zoom factor of 4x for detailed viewing
  - Integrated with existing shared element transitions
  - Uses Telephoto 0.18.0 library for robust zoom handling
- **Smart Image Color Inverter in Dark Mode**: Automatically inverts dark recipe icons for better visibility
  - Analyzes recipe icon images to detect if they are predominantly dark (80%+ dark pixels)
  - Intelligently inverts dark icons only in dark mode using Coil image transformation
  - Improves readability of dark icons (e.g., Sentry, GitHub) against dark backgrounds
  - Modular implementation with reusable `SmartInvertTransformation` and brightness analysis utilities
  - Comprehensive unit tests for image brightness detection with Robolectric
- **Recipe Bookmarking Feature**: Save and manage favorite recipes for quick access
  - Bookmark any recipe from the Recipes Catalog with animated bookmark icon toggle
  - Persistent storage using Room database with automatic migration from v1 to v2
  - View all bookmarked recipes in dedicated Bookmarked Recipes screen
  - Remove bookmarks with single tap on bookmark icon
  - Clear all bookmarks with confirmation dialog to prevent accidental deletion
  - Share bookmarked recipes via Android share sheet with formatted recipe list
  - Copy bookmarked recipe names to clipboard automatically when sharing
  - Bookmarks sync in real-time across all screens
  - Smooth Material 3 animations for bookmark state transitions (fade + scale)
- **Recipes Catalog Screen**: Browse and discover TRMNL community plugin recipes
    - Search functionality with real-time filtering and debouncing (500ms delay)
    - Sort recipes by Newest, Oldest, Popular, Most Installed, or Most Forked
    - Pagination support with "Load More" button for browsing large catalog
    - Material 3 SearchBar with clear button for intuitive search experience
    - Display recipe icons, names, install counts, and fork counts
    - Accessible from Settings > Extras > Recipes Catalog
    - Note: API endpoint is in alpha testing and may be moved before end of 2025
- **Device Catalog Screen**: View all supported TRMNL e-ink device models with specifications
  - Browse 17 device models including official TRMNL devices, Amazon Kindle e-readers, and BYOD options
  - Filter devices by category: All (17), TRMNL (2), Kindle (6), or BYOD (9)
  - View detailed specifications: resolution, color depth, bit depth for each model
  - Access from Settings > Extras > Supported Device Catalog
  - Fully Material 3 compliant with theme-aware colors and dynamic theming support
- **API Tests**: Additional unit tests for DeviceModels API endpoint
  - Added test for HTTP 404 Not Found error handling
  - Added test for malformed JSON response handling
  - Added test for network timeout scenarios
  - Completes test coverage for `getDeviceModels()` endpoint with 8 comprehensive tests
- **Device Details Bottom Sheet**: Tap any device to view full specifications in a scrollable bottom sheet
  - Shows all device properties: resolution, colors, bit depth, scale factor, rotation, MIME type, offsets, color palettes, and publish date
  - Copy all device details to clipboard with formatted text
  - Scrollable content for landscape orientation and smaller screens
  - Material 3 modal bottom sheet with proper theming

### Changed

- **Recipes Catalog UI**: Improved Material 3 SearchBar implementation and spacing
  - Migrated from deprecated SearchBar API to new `inputField` parameter pattern
  - Uses `SearchBarDefaults.InputField` for proper Material 3 compliance
  - Removed excess vertical padding (4.dp) for proper spacing between TopAppBar and SearchBar
  - SearchBar now uses only horizontal padding (16.dp) following Material Design guidelines
- **Code Quality**: Refactored device type identification logic to extension property
    - Created `DeviceModel.deviceKind` extension property for centralized device type detection
    - Replaced duplicated `when` expressions across 3 locations with single source of truth
    - Improved maintainability and type safety for device filtering and UI logic

### Fixed

- **SearchBar Deprecation Warning**: Fixed deprecated SearchBar API usage in RecipesCatalogScreen
  - Updated to use new Material 3 SearchBar pattern with `inputField` parameter
  - Eliminates deprecation warnings and ensures future compatibility

## [2.3.0] - 2025-11-01

### Added

- **Content Hub Navigation**: Unread count badges now appear on navigation bar items
  - Announcements and Blog Posts tabs display badge indicators showing number of unread items
  - Badges automatically update in real-time as content is read or new items arrive
  - Uses Material 3's `BadgedBox` component for proper theming and accessibility
  - Helps users quickly identify where new content is available
- **Settings Screen**: Version text now links to GitHub releases page when tapped
  - Users can tap on the version information to view all releases at https://github.com/hossain-khan/trmnl-android-buddy/releases/
  - Provides quick access to release notes and changelogs

### Changed

- **Welcome Screen**: Button text now adapts based on user state
  - New users see "Get Started" button (leads to API token setup)
  - Returning users see "Dashboard" button (leads to devices/authentication)
  - Provides clearer context about what action the button performs

### Fixed

- **RecipesCatalogPresenterTest**: Fixed 3 ignored tests that were previously failing
  - Fixed "back clicked navigates back" test by checking for PopEvent instead of screen equality
  - Fixed "load more appends next page of recipes" test by implementing page-specific responses in FakeRecipesRepository
  - Fixed "all sort options work correctly" test by creating fresh presenter instances for each sort option to avoid state pollution
- **Device Preview Image Refresh**: Thumbnail in device list now updates when preview image is refreshed
  - Fixed issue where refreshing image in `DevicePreviewScreen` didn't update the thumbnail in `TrmnlDevicesScreen`
  - Implemented Circuit's `PopResult` pattern to communicate image URL changes between screens
  - Parent screen now receives and handles result from child screen to update thumbnail state
  - Ensures visual consistency between preview and list views
- **Content Carousel Size Transitions**: Smoothly animate carousel height changes when switching between different-sized content
  - Added `animateContentSize()` modifier with 300ms animation to the carousel container
  - Prevents jarring visual jumps when transitioning between announcements (shorter) and blog posts (longer)
  - Creates a fluid, polished user experience when content auto-rotates or user manually swipes

## [2.2.1] - 2025-11-01

### Fixed

- **Content Carousel Blog Posts**: Fixed carousel not showing blog posts when only announcements were recent
  - Added `ContentFeedRepository.getLatestUnreadContent()` to fetch only unread content from both sources
  - Carousel now displays the 3 most recent unread items regardless of content type (announcements or blog posts)
  - Previously, carousel would show only announcements if they were more recent, even when unread blog posts existed
  - More efficient: filtering happens at DAO level (SQL) instead of in-memory

### Removed

- Deleted unused `AnnouncementCarousel.kt` from `ui/home` package - orphaned code from before v2.0.0 when `ContentCarousel` was introduced to support combined announcements and blog posts

## [2.2.0] - 2025-10-31

### Added

- **Access Token Screen Enhancement**: Added informational banner about API key requirements
  - Closeable banner with smooth slide-up animation when dismissed
  - Banner explains that at least one device must have a developer edition or BYOD license to enable User API Keys
  - Material You design with primaryContainer color scheme
  - Smooth layout animations when banner is shown/hidden using `animateContentSize()`
  - Info icon and close button for better UX
- **Product Requirements Document (PRD)**: Comprehensive PRD created in `docs/PRD.md`
  - Complete documentation of all features and requirements currently available in the app
  - Covers all 13 UI screens, 4 background workers, 2 databases, and API integration
  - Detailed functional requirements for device management, battery tracking, content feed, authentication, and settings
  - Architecture overview including tech stack, module structure, and data layer
  - UI/UX guidelines following Material You design principles and accessibility standards
  - Security and privacy requirements including data encryption and PII obfuscation
  - Testing requirements with unit tests, instrumentation tests, and code quality standards
  - Release management process and version strategy
  - Generated from complete analysis of CHANGELOG.md and entire codebase

### Changed

- **Code Organization**: Split `TrmnlDevicesScreen` UI components into separate files following Jetpack Compose best practices
  - Created `DeviceCardComponents.kt` for device card related composables
  - Created `ContentCarouselComponents.kt` for content carousel related composables  
  - Created `DevicesListStates.kt` for state composables (LoadingState, ErrorState, EmptyState, DevicesList)
  - Added `@PreviewLightDark` previews for all extracted composables
  - Reduced main screen file from 2133 lines to 697 lines for better maintainability
- Refactored `SettingsScreen` UI into separate composable files for better organization and maintainability
  - Created `RssFeedContentSection.kt` with light/dark previews
  - Created `SecuritySection.kt` with light/dark previews
  - Created `BatteryTrackingSection.kt` with light/dark previews
  - Created `LowBatteryNotificationSection.kt` with light/dark previews
  - Created `DevelopmentSection.kt` with preview
  - Created `AppInformationSection.kt` with preview
  - All composable UI files are in the `ink.trmnl.android.buddy.ui.settings` package
  - Main `SettingsScreen.kt` reduced from 1080 lines to 350 lines

## [2.1.0] - 2025-10-26

### ADDED

- **Security Feature**: Added device native authentication following Android best practices
  - Updated to AndroidX Biometric library 1.4.0-alpha04
  - Now uses `BIOMETRIC_STRONG | DEVICE_CREDENTIAL` authenticators for better UX
  - Removed custom PIN implementation in favor of device's native biometric/credential authentication (fingerprint, face, PIN, pattern, password)
  - Authentication requires explicit user interaction (button click) per Android guidelines
  - Always shows "Unlock" button on authentication screen (no auto-trigger)
  - Simplified security settings to single toggle (no separate PIN/biometric configuration needed)
  - Follows official Android guidelines: https://developer.android.com/identity/sign-in/biometric-auth

### Changed

- **Settings UI Improvements**: Added icons to all settings section titles for better visual hierarchy and consistency
  - TRMNL News Updates: Campaign/announcement icon
  - Security: Fingerprint icon (shows error color when device lock not available)
  - Battery History: Chart/data icon
  - Low Battery Alerts: Battery alert icon
  - Development: Android icon
  - Moved icons from individual list items to section headers for cleaner, more consistent layout
- **Content Carousel Auto-Rotation**: Improved user experience by stopping auto-rotation permanently once user manually swipes
  - Auto-rotation now stops immediately when user demonstrates awareness by swiping left or right
  - Fixed bug where auto-rotation animation was incorrectly detected as user interaction, causing rotation to stop prematurely
  - Now uses `DragInteraction.Start` to accurately detect only user-initiated swipes, not programmatic animations
  - Prevents annoying interruptions after user has started browsing content manually
  - Still pauses during touch interactions and when app is backgrounded

### Fixed

- **Settings Screen Material You Compliance**: Fixed hardcoded divider colors to use Material 3 theme colors
  - Changed `Color.Gray.copy(alpha = 0.3f)` to `MaterialTheme.colorScheme.outlineVariant`
  - Dividers now properly adapt to light/dark theme and dynamic color theming
  - Ensures proper contrast ratios and follows Material 3 design guidelines
- **RSS Feed Content Notifications**: Added missing runtime notification permission check (Android 13+)
  - "Get notified for new content" toggle now properly requests POST_NOTIFICATIONS permission
  - Consistent with Low Battery Alerts permission handling
  - Shows permission denied dialog with settings instructions when permission is not granted
- Fixed MainActivity to extend FragmentActivity (required by BiometricPrompt API) instead of ComponentActivity
- Fixed biometric authentication not showing due to incorrect activity type

## [2.0.0] - 2025-10-25

### Changed

- **Background Sync Optimization**: Updated RSS feed sync workers to reduce server load
  - Changed announcement sync interval from every 4 hours to every 2 days
  - Changed blog post sync interval from daily to every 2 days
  - Added device constraints: runs only when device is idle, charging, and has network connection
  - Uses REPLACE policy to ensure existing users get updated to optimized schedule
  - Reduces unnecessary API calls while ensuring users get updates during optimal conditions

### Added

- **Combined Content Carousel**: Updated devices screen with unified announcements and blog posts carousel (#142, Phase 3)
  - Only displays carousel when there is unread content (filters out items where `isRead = true`)
  - Hides carousel completely when all content has been read for cleaner UX
  - Replaced announcements-only carousel with combined content feed showing both announcements and blog posts
  - Added `ContentCarousel` composable with "Announcements & Blog Posts" header
  - Implemented `ContentItemCard` with Material 3 AssistChip for visual post type differentiation
  - Post type indicators: 🔔 Notification icon for announcements (primaryContainer), 📄 List icon for blog posts (secondaryContainer)
  - Displays unread indicator (8dp circle with primary color)
  - Shows title (max 2 lines), summary (max 2 lines), and metadata row with relative date
  - Blog posts include category badge when available
  - Integrated `ContentFeedRepository` in `TrmnlDevicesPresenter` for fetching latest 3 content items
  - Updated refresh logic to fetch both announcements and blog posts in parallel
  - Type-aware event handling for marking content as read based on content type (Announcement vs BlogPost)
  - Updated State, Event, and all composables to use `ContentItem` instead of `AnnouncementEntity`
  - Added `formatRelativeDate()` helper function for user-friendly time display
  - All preview data updated with sample announcements and blog posts
  - Tests passing: 125 tasks
- **Combined Content Feed Repository**: Unified content feed architecture for announcements and blog posts (#142, Phase 2)
  - Created `BlogPostRepository` for fetching, parsing, and managing blog posts from https://usetrmnl.com/feeds/posts.xml
  - Implemented `ContentItem` sealed class for type-safe representation of announcements and blog posts
  - Built `ContentFeedRepository` to combine both content types, sorted by published date
  - RSS-Parser integration with author extraction, category parsing, and featured image detection
  - Offline-first pattern with read status preservation during refresh
  - Added providers in `AppBindings` for `BlogPostRepository` and `ContentFeedRepository`
  - Support for favorites, reading progress tracking, and search functionality
- **Blog Posts Database Schema**: Extended ContentDatabase for combined announcements and blog posts feed (#142, Phase 1)
  - Created `BlogPostEntity` Room entity with rich metadata: id, title, summary, link, authorName, category, publishedDate, featuredImageUrl, isRead, readingProgressPercent, lastReadAt, fetchedAt, isFavorite
  - Implemented `BlogPostDao` with queries for filtering by category, favorites, unread status, search, and reading progress tracking
  - Migrated `ContentDatabase` from version 1 to version 2 with backward-compatible migration
  - Added `ContentDatabase.MIGRATION_1_2` to create blog_posts table
  - Updated `AppBindings` to provide `BlogPostDao` and include migration in Room builder
  - Foundation complete for unified content feed architecture (announcements + blog posts)
- **Content Module**: Created new `:content` module for RSS feed management (#140, #141)
  - Added RSS-Parser 6.0.8 dependency for parsing Atom/RSS feeds
  - Added Chrome Custom Tabs 1.8.0 dependency for better in-app browser experience
  - **Database Layer**:
    - Created `AnnouncementEntity` Room entity with fields: id, title, summary, link, publishedDate, isRead, fetchedAt
    - Implemented `AnnouncementDao` with queries for fetching, inserting, updating, and marking announcements as read
    - Built `ContentDatabase` with Room type converters for `Instant` serialization
    - Added support for tracking unread announcements and badge counts
  - **Repository Layer**:
    - Implemented `AnnouncementRepository` with offline-first pattern using RSS-Parser and Room
    - Fetches announcements from https://usetrmnl.com/feeds/announcements.xml
    - Provides reactive Flow API for UI updates when data changes
    - Supports read tracking and batch operations
    - Added `markAsUnread()` method for bidirectional read state management
    - Read status preservation during refresh using Flow-based state lookup
  - **Dependency Injection**:
    - Integrated content module with app's Metro DI system
    - Added `ContentDatabase`, `AnnouncementDao`, and `AnnouncementRepository` providers in `AppBindings`
    - RssParser instantiated directly in repository (workaround for Metro compiler limitation)
  - Foundation complete for Issue #141 (Announcements Feed) and Issue #142 (Blog Posts Feed)
- **Announcement Carousel**: Implemented carousel UI component on home screen (#141, Phase 1)
  - Created `AnnouncementCarousel` composable with HorizontalPager
  - Auto-rotation every 5 seconds with pause on manual interaction
  - "View All" button in header to navigate to full announcements screen
  - Displays latest 3 announcements with title, summary, and publish date
  - Shows unread badge for new announcements
  - Page indicators for visual feedback
  - Click to open announcement in Chrome Custom Tabs
  - Manual swipe gestures supported alongside auto-rotation
  - Loading and empty states with Material 3 design
- **Chrome Custom Tabs Integration**: Added in-app browser for announcements (#141, Phase 1)
  - Created `BrowserUtils` utility with theme-aware Custom Tabs configuration
  - Uses Material 3 primary color for toolbar, surface color for secondary elements
  - Share button enabled, URL bar visible for user transparency
  - Automatically marks announcements as read when opened
- **Background Sync**: Implemented WorkManager periodic sync for announcements (#141, Phase 1)
  - Created `AnnouncementSyncWorker` running every 4 hours
  - Network-required constraint to avoid unnecessary battery drain
  - Metro DI integration with @AssistedFactory pattern
  - Auto-scheduled on app startup with KEEP policy to avoid duplicates
  - Timber logging for sync operations and error tracking
- **Manual Refresh**: Added pull-to-refresh functionality (#141, Phase 1)
  - Refresh button syncs both devices and announcements in parallel
  - Shows loading indicators during sync
  - Displays error messages via Snackbar
  - Initial data fetch on first app launch (checks if database empty)
- **Dedicated Announcements Screen**: Full-screen view for all announcements (#141, Phase 2)
  - Created `AnnouncementsScreen` with Circuit architecture (Screen/State/Event/Presenter)
  - **Filtering**: Filter chips for All/Unread/Read views
    - Added `getUnreadAnnouncements()` and `getReadAnnouncements()` repository methods
    - Added `getRead()` DAO query for read-only announcements
    - Reactive filtering with Flow-based updates
  - **Date Grouping**: Announcements grouped by date categories
    - Today, Yesterday, This Week, Older sections
    - Sticky headers for each category using LazyColumn
    - Relative date formatting ("2 days ago")
  - **Interactive Features**:
    - Pull-to-refresh for manual sync
    - FAB to mark all as read (only shown when unread exist)
    - Click announcement to open in Chrome Custom Tabs and mark as read
    - **Swipe-to-Toggle**: Swipe left or right on announcements to toggle read/unread status
      - Visual feedback with eye icons (visibility/visibility_off)
      - Bidirectional swipe support (both directions work)
      - Instant state update without dismissing the item
    - **Unread Count Badge**: Shows circular badge with count in TopAppBar
      - Only visible when unread announcements exist
      - Real-time updates using Flow-based reactive state
    - **Read Status Preservation**: Read status preserved during background sync
      - Existing read/unread states maintained when refreshing feed
      - Prevents previously read announcements from appearing as unread
    - Circular dot indicator for unread announcements (Material 3 design)
  - **Navigation**: ViewAllAnnouncementsClicked event from carousel
  - Material 3 design with proper theming throughout
  - Loading and empty states for each filter view
  - Back button in TopAppBar for easy navigation
  - Displays latest 3 announcements with title, summary, and relative date ("2 days ago")
  - Unread badges with green indicator on unread announcements
  - Page indicators showing current position with circular dots
  - Fade animation between pages for smooth transitions
  - Loading state with CircularProgressIndicator
  - Empty state when no announcements available
  - Integrated into `TrmnlDevicesScreen` above device list
  - **Chrome Custom Tabs Integration**: Clicking announcements opens links in in-app browser
    - Created `BrowserUtils` utility with theme-aware Custom Tabs
    - Uses Material 3 primary and surface colors for toolbar
    - Falls back to default browser if Custom Tabs unavailable
  - **Manual Refresh**: Pull-to-refresh now refreshes both devices and announcements
    - Shows loading indicators for both operations
    - Displays error messages if announcement sync fails
  - **Background Sync**: Automatic announcement refresh every 4 hours
    - Created `AnnouncementSyncWorker` with WorkManager
    - Uses exponential backoff on failures
    - Requires network connection
    - Scheduled on app startup
  - **Initial Fetch**: Announcements automatically fetched on first app launch
    - Checks if database is empty and fetches from RSS feed
    - Runs in background without blocking UI
- **Announcements Toggle**: Added setting to completely disable announcements feature
  - New "Announcements" section in Settings screen with ON/OFF toggle
  - Default: Enabled (announcements shown and synced)
  - When disabled:
    - Announcement carousel hidden from home screen (TrmnlDevicesScreen)
    - Background sync job cancelled (no network usage)
    - Announcements screen still accessible via direct navigation
  - Preference persisted in DataStore
  - Added `isAnnouncementsEnabled` to UserPreferences (defaults to true)
  - WorkerScheduler now includes `scheduleAnnouncementSync()` and `cancelAnnouncementSync()` methods
  - TrmnlDevicesScreen reactively hides/shows carousel based on preference

- **Development Screen for Testing Notifications and Workers** (Debug builds only)
  - Comprehensive testing tools accessible via Settings → Development Tools
  - **Notification Testing with Mock Data**:
    - Low battery notifications (1-5 devices, 5-50% threshold slider)
    - Blog post notifications (1-10 posts slider)
    - Announcement notifications (1-10 announcements slider)
    - Instant testing without API calls or waiting for scheduled intervals
  - **Worker Triggers with Real Data**:
    - Manual one-time execution for LowBatteryNotificationWorker
    - Manual one-time execution for BlogPostSyncWorker
    - Manual one-time execution for AnnouncementSyncWorker
    - Uses real TRMNL API and RSS feed data for integration testing
  - **Permission Management**:
    - Visual permission status display (Android 13+)
    - Color-coded cards: Green (granted) / Red (denied)
    - Quick permission request button
    - Direct link to system notification settings
  - **Architecture**: Circuit UDF with Metro DI, Material 3 UI
  - **Safety**: Gated by `BuildConfig.DEBUG` - not accessible in release builds
  - Updated `docs/TESTING_NOTIFICATIONS.md` with comprehensive Development screen guide

- **Development Configuration for Notification Testing**: Added `AppDevConfig` for testing RSS feed notifications
  - Added `ENABLE_ANNOUNCEMENT_NOTIFICATION` flag to force announcement notifications (bypasses user preference)
  - Added `ENABLE_BLOG_NOTIFICATION` flag to force blog post notifications (bypasses user preference)
  - Added `VERBOSE_NOTIFICATION_LOGGING` flag for detailed notification flow debugging
  - Useful for testing notification content, styling, and behavior without changing user settings
  - Both workers (`AnnouncementSyncWorker` and `BlogPostSyncWorker`) check dev flags alongside user preferences
  - Still respects POST_NOTIFICATIONS permission (Android 13+)
  - Comprehensive documentation in code with warnings about production usage

- **RSS Feed Content Notification Toggle**: Granular control over notifications for new blog posts and announcements
  - Added expandable notification toggle under main RSS feed content setting
  - Disabled by default to respect user privacy and battery life
  - Users can now sync RSS content without receiving notifications
  - Similar UX pattern to Low Battery Notifications with expandable section
  - Added `isRssFeedContentNotificationEnabled` preference field
  - Notifications only sent when user explicitly enables the toggle
  - **Unified notification channel** (`RSS Feed Updates`) for both blog posts and announcements
  - **Permission check** for Android 13+ (`POST_NOTIFICATIONS`)
  - **Consistent branding** using `trmnl_glyph__black` icon for all RSS notifications
  - **BigTextStyle** support for expandable notification content
  - **Auto-cancel** enabled (dismisses when tapped)
  - Announcements now show notifications when new content is available
  - Centralized notification logic in `NotificationHelper` for maintainability

- **Unified RSS Feed Content Toggle**: Single setting to control both blog posts and announcements
  - Renamed `isAnnouncementsEnabled` preference to `isRssFeedContentEnabled` for clarity
  - Toggle now controls both AnnouncementSyncWorker and BlogPostSyncWorker together
  - Blog post sync is now preference-controlled (previously hardcoded to always sync)
  - Added `scheduleBlogPostSync()` and `cancelBlogPostSync()` methods to WorkerScheduler interface
  - Updated SettingsScreen with "Enable Blog Posts & Announcements" toggle
  - Automatic migration from legacy `announcements_enabled` preference key
  - Consistent UX: both content types enabled/disabled together
  - Battery-friendly: users can disable all RSS feed content syncing with one toggle
  - WelcomeScreen now respects `isRssFeedContentEnabled` preference (hides "What's New" section when disabled)

- **Image Carousel for Blog Posts**: Enhanced blog post cards with multi-image support and auto-rotation
  - Extracts all images from RSS feed content (previously only showed first image)
  - Auto-rotates through images every 3 seconds with smooth crossfade animation
  - Shows image counter indicator (e.g., "2/5") when multiple images present
  - Falls back to single image or no image gracefully
  - Improves visual richness and user experience on BlogPostsScreen

- **"What's New" Section on Welcome Screen**: Showcase recent TRMNL content to new users
  - Shows count of recent announcements and blog posts on welcome screen
  - Only appears when content exists (otherwise hidden)
  - TextButton with delightful shimmer effect that plays once to draw attention
  - One-tap access to ContentHubScreen (public content, no API token required)
  - Fetches and caches content on welcome screen load
  - Non-intrusive design below "Get Started" button
  - Shimmer animation runs for 2 seconds then stops naturally
  - Users can explore TRMNL content before setting up API access
  - Helps showcase value proposition and keep users informed

- **Announcements "Mark All Read" Feature**: Extended FAB to mark all announcements as read
  - Upgraded from icon-only FAB to Extended FloatingActionButton with "Mark All Read" text and icon
  - Consistent with BlogPostsScreen FAB implementation
  - Shows only when there are unread announcements
  - Improved accessibility with explicit text label
  - Better UX: clearer action intent for users

- **Blog Posts "Mark All Read" Feature**: Extended FAB to mark all blog posts as read
  - Added Extended FloatingActionButton with "Mark All Read" text and icon
  - Shows only when there are unread blog posts
  - Added `markAllAsRead()` method to BlogPostDao and BlogPostRepository
  - Added `MarkAllAsRead` event to BlogPostsScreen
  - Added `unreadCount` to BlogPostsScreen state to track unread posts
  - Consistent with Announcements screen FAB functionality

- **Announcement Authentication Banner**: Informational banner explaining TRMNL account requirement
  - Dismissible banner shown at top of announcements list
  - Informs users that announcements require authentication to view full details on web
  - Banner remembers dismissed state in user preferences (never shows again after dismissal)
  - Material 3 design with info icon and close button
  - Added `isAnnouncementAuthBannerDismissed` preference to UserPreferences
  - Added `setAnnouncementAuthBannerDismissed()` method to UserPreferencesRepository

### Changed

- **Improved Room Type Converters**: Migrated from comma-separated strings to JSON serialization
  - Changed `Converters.fromStringList()` to use JSON encoding instead of comma delimiter
  - Changed `Converters.toStringList()` to use JSON decoding with error handling
  - Fixes potential data corruption when URLs contain commas (e.g., query parameters)
  - Handles special characters in URLs properly (spaces, ampersands, fragments, etc.)
  - Added comprehensive unit tests for edge cases (URLs with commas, special chars, roundtrip)
  - More robust serialization prevents URL parsing errors

- **UI/UX Refinements for Content Feed**: Complete Material Design 3 and accessibility overhaul
  - **Accessibility Improvements** (Phase 1):
    - Added comprehensive semantic descriptions to all interactive elements
    - Fixed touch target sizes (unread badge now 12dp with semantic wrapper)
    - Replaced manual color alpha with proper semantic color tokens (surfaceContainerLow, outlineVariant, etc.)
    - Added content descriptions for screen readers on carousel, cards, buttons, and indicators
  - **Material Design 3 Compliance** (Phase 2):
    - Applied consistent Material spacing system (4dp, 8dp, 12dp, 16dp)
    - Replaced all manual `.copy(alpha = 0.7f)` with semantic color scheme tokens
    - Upgraded chip implementation from AssistChip to proper semantic Surface with custom styling
    - Used Material elevation tokens (1.dp instead of 2.dp for subtle hierarchy)
    - Added proper ripple effects via interaction states
  - **Performance Optimizations** (Phase 3):
    - Added lifecycle awareness to carousel auto-rotation (pauses when app is backgrounded)
    - Pauses carousel rotation on user interaction (tap/swipe) for 2 seconds
    - Optimized image loading with remember{} for expensive calculations
    - Used DisposableEffect for proper lifecycle observer cleanup
  - **UX Polish** (Phase 4):
    - Implemented shimmer loading skeleton instead of simple spinner
    - Added haptic feedback on content card clicks and "View All" button
    - Animated card elevation and background color on press (150ms tween)
    - Enhanced page indicators with size animation (8dp → 10dp for selected)
    - Improved carousel transitions with scale + alpha animation (92% scale for non-current pages)
    - Added subtle font weight changes (Bold for unread, SemiBold for read titles)
    - Used tertiary color for blog post categories for better visual hierarchy
    - Increased summary max lines from 2 to 3 for better content preview

- **Blog Post Repository Tests**: Comprehensive unit tests for RSS parsing and data transformation
  - Created `BlogPostRepositoryTest` with Robolectric 4.15 for Android framework support
  - 3 test methods covering: RSS parser content extraction, HTML sanitization, full refresh flow
  - Uses real Atom feed XML from `docs/usetrmnl.com-blog-posts.xml` as test data
  - MockWebServer for simulating HTTP responses
  - Validates that RSS parser correctly extracts `<content>` field from Atom feeds
  - Verifies HTML sanitization removes tags and limits to 300 characters
  - All tests passing with comprehensive debug output

- **Combined Content Feed Feature (#142) - Complete Implementation**:
  - **Phase 1-6 Complete**: Full blog posts integration with announcements
  - **Architecture**: Offline-first, reactive Flow-based data layer with Room database
  - **UI/UX**: Material You compliant throughout, supports dynamic theming and dark mode
  
- **Background Blog Post Sync**: Automatic periodic sync worker (#142, Phase 6)
  - Created `BlogPostSyncWorker` with CoroutineWorker and Metro DI integration
  - Periodic sync every 24 hours using WorkManager
  - Work constraints: requires network connectivity and battery not low
  - Smart notification system:
    - Tracks unread count before/after refresh to detect new posts
    - Shows notification only when new posts are available
    - Custom notification channel "Blog Post Updates" (Android O+)
    - Notification displays count (e.g., "3 new blog posts available")
    - Tapping notification opens MainActivity
    - Auto-dismiss on tap
  - Error handling with exponential backoff retry
  - Worker registered in AppWorkerFactory with AssistedFactory pattern
  - Scheduled in TrmnlBuddyApp.onCreate() with KEEP policy (prevents duplicates)
  - Timber logging for debugging
  - Added `getUnreadCount()` to BlogPostRepository (suspending function using Flow.first())

- **Compose Previews for Content Screens**: Added comprehensive preview coverage for better developer experience
  - `AnnouncementsScreen`: 9 preview functions covering loading, empty (all/unread filters), individual items (read/unread), filter chips, full screen, and embedded mode
  - `BlogPostsScreen`: 9 preview functions covering loading, error, empty, cards (with image/favorited/no image), full screen, filtered by category, and embedded mode
  - `ContentHubScreen`: 5 preview functions covering both tabs (announcements/blog posts), unread badges, category filtering, and navigation bar
  - All previews use `@PreviewLightDark` for both light and dark mode rendering
  - Sample data entities created with realistic content and varied states
  - Follows existing app pattern established in `TrmnlDevicesScreen`
  - All previews wrapped in `TrmnlBuddyAppTheme` for Material You theming

- **Copilot Instructions**: Updated GitHub operations guidance for AI assistants
  - Added requirement to always use GitHub MCP tools instead of `gh` CLI
  - Specified MCP tools for PRs, issues, and search operations
  - Added fallback instructions if MCP tools are unavailable
  - Improved consistency and error handling for GitHub operations

- **Always-Visible Filter Bar in Announcements**: Filter chips now permanently pinned at the top
  - Moved filter chips outside the scrollable LazyColumn to ensure they're always visible
  - Filters are now fixed at the top in a separate Surface layer above the pull-to-refresh list
  - Date headers remain sticky within the scrollable area for category navigation
  - Pull-to-refresh functionality preserved and working correctly
  - Better UX: filters never scroll away, users can always change view without scrolling back to top
  - Follows Material Design 3 pattern of persistent filter controls for long lists

- **ContentHubScreen UI Refinement**: Eliminated nested TopAppBars for better space utilization
  - Embedded screens (AnnouncementsScreen, BlogPostsScreen) now hide their TopAppBars when displayed in ContentHubScreen
  - ContentHubScreen's single TopAppBar dynamically shows tab-specific content:
    - Announcements tab: displays unread count badge
    - Blog Posts tab: displays selected category and filter dropdown
  - Added `isEmbedded` parameter to both screen data classes (default: `false`)
  - Presenters automatically set `showTopBar = false` when embedded
  - Improved vertical space efficiency by removing duplicate toolbar areas
  - Full content area now utilizes padding from Scaffold's innerPadding directly
  - Bottom navigation icons updated for better semantic meaning:
    - Announcements: `campaign` icon (megaphone/broadcast symbol)
    - Blog Posts: `newspaper` icon (news/articles symbol)
  - Tests passing: 125 tasks
- **Blog Posts List UI Polish**:
  - Removed redundant category chip from list items (category already shown in TopAppBar filter)
  - Updated favorite icon to use new Material Design icons:
    - Unfavorited: `heart_plus` icon (add to favorites)
    - Favorited: `favorite_fill1` icon (filled heart)
  - Cleaner, more focused list item layout
  - **Summary Text Improvements**:
    - HTML content sanitized to plain text (removes all HTML tags and entities)
    - Summary limited to 300 characters maximum for cleaner display
    - UI updated to show 4 lines max (previously 3) with ellipsis for overflow
    - Normalized whitespace for better readability
    - **Tries content field first, falls back to description** for better summary extraction
    - **Existing posts automatically updated** with sanitized summaries on refresh
- **Blog Posts List Screen**: Full-featured blog posts viewer (#142, Phase 5)
  - Created `BlogPostsScreen` with Circuit architecture (Screen, State, Event, Presenter, Content)
  - List view of all blog posts from TRMNL RSS feed with pull-to-refresh
  - Category filter dropdown with "All" option and dynamic categories from posts
  - Featured image display when available using Coil (180dp height, crop scaling)
  - BlogPostCard component with:
    - Featured image with loading indicator
    - Title (2 line max) with bold styling
    - Summary (4 line max) with overflow ellipsis and sanitized plain text
    - Author name and relative date ("2 days ago")
    - Unread indicator (blue dot) for new posts
    - Favorite toggle button (heart icon with error color when active)
    - **Card tap opens blog post in Chrome Custom Tabs** with theme-aware colors
  - Click to open blog post in Chrome Custom Tabs with theme colors
  - Auto-mark as read when clicked
  - Toggle favorite functionality
  - Loading, error, and empty states with retry functionality
  - TopAppBar with dynamic title showing selected category
  - Replaced placeholder in ContentHubScreen with actual BlogPostsScreen
  - Integrated with existing BlogPostRepository (RSS parsing, offline-first)
  - Material You theming throughout (color schemes, typography, proper contrast)
  - Tests passing: 125 tasks
- **Content Hub Screen**: Unified navigation for announcements and blog posts (#142, Phase 4)
  - Created `ContentHubScreen` with Circuit architecture (Screen, Presenter, Content)
  - Bottom navigation with two tabs: "Announcements" and "Blog Posts"
  - Material 3 NavigationBar with proper icon and label styling
  - Tab selection state management with `rememberRetained`
  - Announcements tab embeds existing `AnnouncementsScreen` using `NavigableCircuitContent`
  - Blog Posts tab shows placeholder UI ("Coming soon in Phase 5")
  - TopAppBar title dynamically updates based on selected tab
  - Updated "View All" navigation from devices screen to open ContentHubScreen
  - Proper Material You theming with color schemes
  - Tests passing: 125 tasks

- **Material 3 Design Enhancements**: Improved UI animations and interactions across ContentHubScreen, BlogPostsScreen, and AnnouncementsScreen
  - **ContentHubScreen**: Added smooth crossfade animation (300ms) when switching between tabs for better visual continuity
  - **BlogPostsScreen**: 
    - Added card press animation with spring physics (scale to 97% with medium bouncy damping) for tactile feedback
    - Enhanced card elevation animation (2dp → 4dp on press) for depth perception
    - Added slide-in animations for list items using `animateItem()` modifier
    - Improved FAB appearance with combined slide, fade, and scale animations
  - **AnnouncementsScreen**:
    - Added list item press animation (scale to 98% with medium bouncy damping) with default Material 3 ripple effect for better interaction feedback
    - Improved list item animations with `animateItem()` for smooth reordering and filtering
    - Improved FAB appearance with combined slide, fade, and scale animations
  - All animations follow Material 3 motion design principles with purposeful, smooth transitions
  - Used spring-based animations for natural, responsive feel
  - Enhanced user delight through micro-interactions and polished UI feedback
  - Animations are consistent across both light and dark themes

- **Logging**: Migrated from `android.util.Log` to Timber library for better logging
  - Added Timber 5.0.1 dependency
  - Initialized Timber in `TrmnlBuddyApp` with `DebugTree` for debug builds
  - Migrated all 7 files using `Log` calls to use Timber's fluent API
  - Removed TAG constants as Timber automatically tags logs with the class name
  - Updated logging patterns to use Timber's format string syntax for better performance

### Fixed
- **Announcement Filter Visibility**: Filter chips now remain visible in all content states
  - Fixed critical UX issue where filter UI disappeared when selected filter had no matching items
  - Users were trapped without ability to change filters except by backing out or switching screens
  - Solution: Moved FilterChips from child component (AnnouncementsList) to parent (AnnouncementsContent)
  - Filters now pinned at top of screen above content area, always accessible
  - Works correctly in all states: loading, empty (any filter), and with data

- **Announcement Filter Animations**: Smooth item transitions when switching between filters
  - Fixed jarring experience where switching filters showed loading spinner instead of animations
  - Removed `isLoading = true` from FilterChanged event handler that was unmounting entire list
  - LazyColumn's `animateItem()` modifier now works properly for enter/exit transitions
  - Items now smoothly fade in/out when changing filters (e.g., "All" → "Unread")
  - LaunchedEffect(filter) handles data updates naturally without disrupting UI

- **Announcement Summary Display**: Hide summary text when it's blank/empty
  - AnnouncementItem now checks if summary is not blank before displaying
  - Prevents showing empty summary text views in the announcements list
  - Improves UI cleanliness when announcements lack summary content

- **Chrome Custom Tabs Launch Fix**: Added FLAG_ACTIVITY_NEW_TASK to fix activity context issue
  - Fixed AndroidRuntimeException when opening blog posts/announcements
  - Error: "Calling startActivity() from outside of an Activity context requires the FLAG_ACTIVITY_NEW_TASK flag"
  - Root cause: Using Application context instead of Activity context to launch Custom Tabs
  - Solution: Added `FLAG_ACTIVITY_NEW_TASK` flag to CustomTabsIntent
  - Links now properly open in Chrome Custom Tabs without errors

- **INTERNET Permission Missing**: Added missing INTERNET permission to AndroidManifest.xml
  - Fixed critical bug where clicking blog posts and announcements didn't open browser
  - Chrome Custom Tabs requires INTERNET permission to launch URLs
  - Now blog post and announcement links properly open in Chrome Custom Tabs

- **Blog Post Summary Logging**: Added Timber logging to help diagnose RSS parsing issues
  - Replaced println statements with proper Timber.d() calls
  - Logs content/description lengths and summary lengths during parsing
  - Logs counter for updated summaries to track refresh behavior
  - Tests prove parsing works correctly; production issues may be due to old cached data

- **Blog Posts Favorite Persistence**: Fixed critical bug where favorite status was not persisted
  - Root cause: `BlogPostDao.insertAll()` was using `OnConflictStrategy.REPLACE` which completely replaced existing rows
  - This overwrote user state fields (`isFavorite`, `isRead`, `readingProgressPercent`) during refresh
  - Solution: Changed to `OnConflictStrategy.IGNORE` to prevent overwriting existing posts
  - Now only new posts are inserted, preserving all user interactions on existing posts
  - Favorite toggle now correctly persists across app restarts and background syncs

- **Content Carousel UI**: Restored horizontal auto-rotating carousel behavior (#142)
  - Fixed regression where carousel displayed 3 cards vertically instead of horizontal pager
  - Re-implemented `HorizontalPager` with auto-rotation every 5 seconds
  - Added page indicators showing current position in carousel
  - Added page alpha animation for smooth fade effect during transitions
  - Updated ContentItemCard to match AnnouncementCard layout style
  - Card now uses surface color with proper elevation instead of surfaceVariant
  - Post type chip (Announcement/Blog) displayed above title
  - Unread badge positioned in top-right corner
  - Improved spacing and typography (titleMedium for title, bodyMedium for summary)
  - Loading and empty states display in fixed height box (120dp)
  - All Material You colors preserved with proper theming support

 - **"What's New" Unread Count**: Dynamic text updates based on read/unread status
  - Fixed bug where count stayed static at total number even after marking all as read
  - Text now shows "X new update(s) from TRMNL →" when unread content exists
  - Text shows "Updates from TRMNL →" when all content has been read
  - Dynamically updates in real-time as user marks items read/unread
  - Tracks unread counts separately from total content count for accurate display

- **Minimum SDK Version Update**: Updated `minSdk` from 26 (Android 8.0 Oreo) to 28 (Android 9.0 Pie)
  - Resolves lint errors: `AppComponentFactory` requires API level 28
  - Fixes `NewApi` lint errors in `ComposeAppComponentFactory`
  - Android Pie (API 28) released in August 2018
  - Market share of Android 8.0-8.1 (API 26-27) is minimal (<2% as of 2025)
  - Improves app stability and allows use of modern Android APIs without compatibility workarounds

## [1.7.0] - 2025-10-23

### Added
- **DevicePreviewScreen Refresh**: Added refresh button to preview screen to reload current display image
  - New refresh button in top app bar alongside download button
  - Calls `/display/current` API to fetch latest device screen image
  - Shows loading indicator while refreshing
  - Displays success/error messages via snackbar
  - Handles HTTP 500 (server error) and 429 (rate limit) with user-friendly messages
  - Updates preview image URL when refresh succeeds

### Changed
- **User Agent**: Implemented dynamic user agent for API requests following industry best practices
  - Format: `TrmnlAndroidBuddy/Version (Android APILevel; DeviceModel) OkHttp/Version`
  - Includes app version from BuildConfig.VERSION_NAME
  - Includes Android API level and device model
  - Includes OkHttp version for better server-side debugging
  - Replaces hardcoded "TrmnlAndroidBuddy/1.0" with dynamic version information

## [1.6.0] - 2025-10-23

### Changed
- **Dependency Updates**: Upgraded key dependencies to stable releases
  - Vico chart library upgraded from 2.0.0-alpha.28 to 2.2.1 (stable)
  - Room database upgraded from 2.7.0-alpha13 to 2.8.3 (stable)
  - Migrated battery history chart to new Vico 2.x API

### Added
- **Privacy Toggle Feedback**: Added snackbar messages when privacy toggle is used in TrmnlDevicesScreen
  - Shows "Personal information hidden for privacy" when privacy is enabled
  - Shows "Personal information now visible" when privacy is disabled
  - Provides clear feedback about PII visibility state changes

### Fixed
- **DeviceTokenScreen UX**: Added clickable link to TRMNL devices page in Device API Key setup
  - Users can now click "device settings" text to navigate directly to https://usetrmnl.com/devices/
  - Improves user experience for finding device API keys during setup
  - Uses Material 3 LinkAnnotation with theme-aware styling

## [1.5.0] - 2025-10-23

### Fixed
- **Critical Crash Fix**: Fixed `ClassCastException` crash on app startup in release builds
  - Added ProGuard rules to prevent R8 from obfuscating Metro DI classes
  - Keeps `TrmnlBuddyApp`, `AppGraph`, and `ComposeAppComponentFactory` classes
  - Prevents dependency injection failures in production builds
  - Resolves crashes reported on Google Pixel 10 Pro (Android 16) and Samsung Galaxy S23 (Android 15)

### Added
- **Low Battery Notification Settings**: New settings section for configuring low battery alerts
  - Master toggle to enable/disable low battery notifications
  - Animated slider to set alert threshold (5% to 50%) with calculated steps for 1% increments
  - Weekly background worker checks battery levels across all devices
  - Aggregated notifications when multiple devices meet the threshold
  - Notification channel for low battery alerts with proper Android O+ support
  - Runtime permission handling for Android 13+ using Accompanist Permissions library (0.37.3)
  - Tappable notifications that open the app via PendingIntent
  - WorkerScheduler interface for testable worker management
  - Debug test button for immediate notification testing (debug builds only)
  - Comprehensive unit tests for settings and preferences
  - Testing documentation in `docs/TESTING_LOW_BATTERY_NOTIFICATIONS.md`
- **Download Display Image Feature**: Added ability to save device preview images to Pictures directory
  - Download button in DevicePreviewScreen top app bar
  - Uses Material 3 image icon with loading indicator during download
  - Downloads via Coil's image cache to avoid re-downloading
  - Saves to device Pictures directory using MediaStore API (Android 10+)
  - No runtime permissions required (uses scoped storage API)
  - Snackbar notification confirms successful save or reports errors
  - Downloaded files named with device name and timestamp (e.g., `Device_Name_20251023_120530.png`)
  - Filename sanitization removes special characters for safe file naming
- **Settings icon in Device Detail screen app bar**
  - Icon displays in top app bar alongside back button
  - Shows "Settings" icon (checkmark) when device token is configured
  - Shows "Configure" icon when device token is not set
  - Icon color changes based on configuration status (primary for configured, onSurfaceVariant for unconfigured)
  - Tapping the icon navigates to Device API Key configuration screen
  - Maintains consistent UX with device list screen settings behavior

## [1.4.0] - 2025-10-22

### Changed
- Moved the image refresh time indicator to the top-right corner of the device preview

### Fixed
- Disabled color inversion for dark mode

## [1.3.0] - 2025-10-22

### Changed
- **Improved Button UX with Text Labels**: Converted icon-only buttons to text buttons with icons for better accessibility and discoverability
  - Settings screen: Account button now displays "Account" text with icon
  - User Account screen: Logout button now displays "Logout" text with icon
  - Follows Material Design 3 guidelines (18dp icons in buttons, 8dp spacing)
  - Improves accessibility by making button actions explicit
  - Maintains theme-aware error color for logout action

## [1.2.0] - 2025-10-21

### Added
- **TRMNL "Works With" Badge on Welcome Screen**: Added official TRMNL branding badge
  - Theme-aware badge that automatically switches between light and dark variants
  - Positioned in bottom right corner of welcome screen (80dp size)
  - Includes official TRMNL brand assets (logos, glyphs, and badge SVGs)
  - Uses `isSystemInDarkTheme()` for seamless theme integration
- **EB Garamond Typography**: Implemented elegant EB Garamond font for branding
  - Applied to all screen titles across the app via `TrmnlTitle` component
  - Google Fonts downloadable font integration with automatic font downloading
  - Created reusable `TrmnlTitle` composable for consistent branding
  - Centralized font logic in single component for maintainability
  - Used on Welcome screen title and all TopAppBar titles (8 screens total)
- **Google Play Store Listing Documentation**: Created `docs/GOOGLE_PLAY_LISTING.md` with comprehensive Google Play Store content
  - App title and descriptions (short and full)
  - Feature sections and highlights
  - Privacy policy information
  - Screenshot captions and promotional text
  - What's new content for version 1.1.0
  - Metadata including category, tags, and content rating
  - Feature graphic ideas and target audience details

## [1.1.0] - 2025-10-21

### Added
- **AAB (Android App Bundle) Distribution**: Release workflow now builds both APK and AAB formats
  - APK for direct installation and sideloading
  - AAB for Google Play Store distribution with optimized downloads
  - Both formats automatically attached to GitHub releases
  - Separate artifacts with version naming (e.g., `trmnl-android-buddy-v1.1.0.apk` and `.aab`)

### Fixed
- **Release Keystore Path Resolution**: Fixed GitHub Actions workflow keystore path issue
  - Changed from module-relative to project-relative path resolution using `rootProject.file()`
  - Resolves workflow failure where keystore file was not found during automated builds
  - Ensures proper keystore location for CI/CD release signing

## [1.0.6] - 2025-10-20

### Added
- **App Information Display**: Version and build type now shown in Settings screen
  - Displays current app version from BuildConfig (e.g., "1.0.5")
  - Shows build type with capitalized first letter (e.g., "Debug" or "Release")
  - Organized in Material 3 card with consistent styling
- **GitHub Project Link**: Direct link to report issues and view project on GitHub
  - "Report Issues" item in App Information section
  - Opens GitHub repository in browser
  - Uses GitHub icon for easy recognition
- **Account Access from Settings**: Added account button to Settings screen app bar
  - Quick access to user account information from Settings
  - Maintains consistent navigation flow
- **Manual Battery Recording**: New button on Device Detail screen to manually record battery levels
  - Allows users to manually track battery health at any time
  - Button automatically disables if battery already recorded today (prevents duplicate same-day entries)
  - Shows success message with checkmark icon when battery is already logged for the day
  - Explains that automatic weekly recordings happen when user preference is enabled
  - Uses Material 3 OutlinedButton design with battery icon
- **Battery History Chart Enhancements**: Improved UX for the battery history chart on Device Detail screen
  - Data point dots: Added circular indicators (8dp) on each data point for better visibility
  - Horizontal scrolling: Chart width dynamically adjusts based on data points (50dp per point) to prevent date label truncation
  - Material 3 theming: Point indicators use primary color for consistency with dynamic theming
- **GitHub Actions Release Workflows**: Automated release build and signing system
  - `android-release.yml` - Builds and publishes release APKs on main branch pushes and GitHub releases
  - `test-keystore-apk-signing.yml` - Manual workflow to validate keystore and APK signing
  - `test-keystore.yml` - Comprehensive keystore diagnostics and troubleshooting workflow
- **CI/CD Release Signing**: Environment variable-based keystore configuration for automated builds
  - Supports `KEYSTORE_FILE`, `KEYSTORE_PASSWORD`, and `KEY_ALIAS` environment variables
  - Falls back to debug keystore for local development
  - Automatic APK attachment to GitHub releases
- **Enhanced Keystore Documentation**: Comprehensive guide for production keystore setup
  - Instructions for creating production release keystore
  - Base64 encoding instructions for GitHub Actions
  - Workflow usage documentation
- **Settings Screen**: New screen for app settings accessible from devices list
  - Battery history tracking toggle to opt-out of periodic data collection
  - Material 3 design with Switch component for easy toggling
  - Navigation from TRMNL Devices screen via settings icon in top app bar
- **Battery Tracking Opt-Out**: Users can now disable automatic battery history collection
  - New `isBatteryTrackingEnabled` preference (default: enabled)
  - BatteryCollectionWorker checks preference before collecting data
  - Settings are persisted in DataStore and survive app restarts
- **Device Detail Screen Enhancement**: Shows when battery tracking is disabled
  - Empty state with friendly message when tracking is turned off
  - Directs users to Settings to re-enable tracking
  - Distinguishes between "no data yet" and "tracking disabled" states
- **Battery History Tracking**: Automatic weekly collection of battery data for health monitoring
  - Background worker collects battery levels for all devices every 7 days
  - Room database stores historical battery data with timestamps
  - Battery data includes percentage charged and voltage (when available)
- **Device Detail Screen**: New screen showing comprehensive device information
  - Current battery and WiFi status with progress indicators
  - Historical battery chart using Vico library
  - Visual battery trajectory over time with date labels
  - Material 3 design with smooth animations
  - Navigation from device list by tapping any device card
- **Battery Trajectory Visualization**: Line chart displaying battery drain over time
  - Interactive chart with date-based x-axis (MM/dd format)
  - Battery percentage on y-axis (0-100%)
  - Automatic data point plotting from historical readings
  - Empty state with friendly message when no data available
- **Prediction Disclaimer**: User-friendly note about battery trajectory accuracy
  - Explains that predictions are based on historical data
  - Notes that actual results may vary by usage and conditions
- Room database integration with Metro DI
  - `TrmnlDatabase` with `BatteryHistoryEntity` and `BatteryHistoryDao`
  - `BatteryHistoryRepository` for data operations
  - Database singleton pattern with application context
- Vico chart library (2.0.0-alpha.28) for Material 3 compatible charting

### Changed
- **Account Navigation**: Moved account button from TRMNL Devices screen to Settings screen
  - Improves UI organization by grouping account access with app settings
  - Reduces clutter in main devices screen top app bar
- Release builds now use separate signing configuration instead of debug keystore
  - Local builds: Falls back to debug keystore when production keystore not configured
  - GitHub Actions: Uses production keystore from repository secrets
- Updated `app/build.gradle.kts` with dual signing configuration (debug and release)
- TRMNL Devices screen: Added settings icon to top app bar (between privacy and account icons)
- Battery collection worker now respects user preference for tracking opt-out
- UserPreferences data class includes `isBatteryTrackingEnabled` field
- Updated WorkManager initialization to schedule weekly battery collection
  - Periodic work runs every 7 days with network connectivity requirement
  - Uses `ExistingPeriodicWorkPolicy.KEEP` to avoid duplicate workers

## [1.0.5] - 2025-10-08

### Added
- Device preview refresh rate indicator on device list screen
  - Semi-transparent overlay with rounded corners displayed on top of preview images
  - Shows refresh rate with refresh icon (e.g., "5m", "300s", "1h")
  - Human-readable format: seconds (< 60s), minutes (< 60m), hours (≥ 60m)
  - Overlay positioned at top-left corner with Material 3 surface styling
  - **Clickable indicator** - Tap to see user-friendly explanation via snackbar
    - Example: "This device checks for new screen content every 5 minutes"
    - Helps users understand what the refresh rate means
- New refresh icon drawable for refresh rate indicator
- `FormattingUtils.kt` utility file for common formatting functions
  - `formatRefreshRate()` - Converts seconds to short format (5m, 300s, 1h)
  - `formatRefreshRateExplanation()` - Generates full sentences for user-friendly explanations
- `DeviceIndicatorUtils.kt` utility file for device status UI helpers
  - `getBatteryColor()` - Returns theme-aware battery color based on charge level
  - `getWifiColor()` - Returns theme-aware WiFi color based on signal strength
  - `getBatteryIcon()` - Returns appropriate battery icon based on charge percentage
  - `getWifiIcon()` - Returns appropriate WiFi icon based on signal strength
- Comprehensive unit tests for `FormattingUtils` with 8 test cases

### Changed
- Device preview data structure now includes refresh rate information
  - Added `DevicePreviewInfo` data class to store both image URL and refresh rate
  - Updated presenter to fetch and store refresh rate from Display API
  - Improved preview loading to utilize complete Display API response
- Refactored formatting functions to `ink.trmnl.android.buddy.util` package for better code organization
- Refactored device indicator helper functions to `ink.trmnl.android.buddy.ui.utils` package for reusability

## [1.0.4] - 2025-10-04

### Changed
- Refactored following screens for better code modularity, organization, maintainability and follow Compose best practices
  - TrmnlDevicesScreen
  - UserAccountScreen
  - DeviceTokenScreen
  - AccessTokenScreen
- Improved Circuit state retention across configuration changes

### Added
- Composable previews with light and dark mode previews using `@PreviewLightDark` annotation for following screens
  - TrmnlDevicesScreen
  - UserAccountScreen
  - DeviceTokenScreen
  - AccessTokenScreen

## [1.0.3] - 2025-10-03

### Added
- "Welcome back!" message on Welcome screen for returning users
  - Displays with emoji_people icon after 800ms delay
  - Smooth 1-second fade-in animation
  - Fixed-height container prevents layout shifts
- TRMNL brand orange colors for user profile card
  - Light mode: `#FFEDE9` container, `#3D1410` on-container
  - Dark mode: `#4A1F15` container, `#FFB4A8` on-container
  - Automatic theme adaptation based on system preferences
- Background logo watermark on User Account screen
  - Semi-transparent TRMNL logo (600dp) positioned on right edge
  - 70% opacity cards allow subtle logo visibility
  - Professional branded appearance without interfering with content readability
- "Reset Token" button on unauthorized (401) error state
  - Appears when API token is invalid or expired
  - Clears stored API token from preferences
  - Navigates user back to Access Token screen to re-enter credentials

### Changed
- Welcome screen: Changed "Get Started" button from filled to outlined style
- User Account screen: Information cards now use 70% opacity for watermark visibility
- Updated Device API Key format guide to reflect actual token format
  - Updated format description: "20+ character hexadecimal string (e.g., 1a2b3c4d5e6f7g8h9i0j...)"
  - Updated placeholder text to show generic hexadecimal pattern
  - Added validation for minimum token length of 20 characters
- Moved `redactApiKey` function to `PrivacyUtils` for better code organization

### Fixed
- Welcome screen now scrollable in landscape mode
- Access Token screen now scrollable in landscape mode
- Both screens properly handle keyboard visibility without cutting off content

## [1.0.2] - 2025-10-03

### Added
- Privacy toggle button in TRMNL Devices screen top app bar
  - Allows users to show/hide device IDs and MAC addresses
  - Uses password_2 icons to indicate privacy state (enabled/disabled)
  - Privacy is enabled by default (device IDs and MAC addresses are obfuscated)
  - Toggle state is preserved during screen navigation

## [1.0.1] - 2025-10-03

### Added
- Visual icons for device list card labels to improve information scannability
  - Device ID: Tag icon for quick identification
  - MAC Address: Barcode icon for hardware identification
  - Battery Level: Dynamic battery icon that changes based on charge level (8 distinct levels)
  - WiFi Signal: Dynamic WiFi icon that changes based on signal strength (4 distinct levels)
  - All icons consistently sized at 16dp with 4dp spacing for visual harmony

### Security
- Extended device ID obfuscation to Device API Key management screen for consistent PII protection

## [1.0.0] - 2025-10-03

### Added
- **Device Management**: View and monitor all TRMNL e-ink display devices
- **Device Status Monitoring**: Real-time display of battery level, WiFi signal strength, and device health
- **Animated Progress Indicators**: Smooth animations for battery and WiFi signal strength on first load
- **Device Preview**: View current screen display for devices with configured device tokens
- **Device Token Configuration**: Store and manage device-level tokens for accessing display content
- **User API Key Setup**: Guided onboarding with clickable links to account settings and help documentation
- **Privacy-First Design**: Obfuscated display of sensitive information (Device IDs and MAC addresses)
  - Device IDs show only first character and last 2 characters (e.g., `A•••23`)
  - MAC addresses show only first and last segments (e.g., `AB:••:••:••:••:56`)
- **Material You Support**: Full Material Design 3 with dynamic color theming from Android 12+
- **Dark Mode**: Automatic theme switching based on system preferences
- **Edge-to-Edge Display**: Modern fullscreen layout with transparent system bars
- **Secure Storage**: Encrypted DataStore for API tokens and device tokens
- **User Account Management**: View account information and logout functionality
- **Navigation**: Seamless navigation between device list, device token setup, and user account screens

### Technical Features
- Built with Jetpack Compose and Material Design 3
- Circuit architecture for type-safe navigation and state management
- Metro dependency injection with KSP
- Coil for async image loading with e-ink display optimization
- EitherNet for type-safe API error handling
- Retrofit 3.0.0 + OkHttp 5.1.0 for network operations
- Kotlinx Coroutines for asynchronous operations
- DataStore Preferences for secure data persistence
- Debug keystore for consistent development signing

### Security
- API tokens stored securely in encrypted DataStore
- Device tokens isolated in separate encrypted storage
- Sensitive information (Device IDs, MAC addresses) obfuscated in UI
- Debug keystore for development (production releases require separate keystore)

[unreleased]: https://github.com/hossain-khan/trmnl-android-buddy/compare/2.21.0...HEAD
[2.21.0]: https://github.com/hossain-khan/trmnl-android-buddy/compare/2.20.0...2.21.0
[2.20.0]: https://github.com/hossain-khan/trmnl-android-buddy/compare/2.19.1...2.20.0
[2.19.1]: https://github.com/hossain-khan/trmnl-android-buddy/compare/2.19.0...2.19.1
[2.19.0]: https://github.com/hossain-khan/trmnl-android-buddy/compare/2.18.1...2.19.0
[2.18.1]: https://github.com/hossain-khan/trmnl-android-buddy/compare/2.18.0...2.18.1
[2.18.0]: https://github.com/hossain-khan/trmnl-android-buddy/compare/2.17.0...2.18.0
[2.17.0]: https://github.com/hossain-khan/trmnl-android-buddy/compare/2.16.0...2.17.0
[2.16.0]: https://github.com/hossain-khan/trmnl-android-buddy/compare/2.15.0...2.16.0
[2.15.0]: https://github.com/hossain-khan/trmnl-android-buddy/compare/2.14.0...2.15.0
[2.14.0]: https://github.com/hossain-khan/trmnl-android-buddy/compare/2.13.0...2.14.0
[2.13.0]: https://github.com/hossain-khan/trmnl-android-buddy/compare/2.12.0...2.13.0
[2.12.0]: https://github.com/hossain-khan/trmnl-android-buddy/compare/2.11.0...2.12.0
[2.11.0]: https://github.com/hossain-khan/trmnl-android-buddy/compare/2.10.0...2.11.0
[2.10.0]: https://github.com/hossain-khan/trmnl-android-buddy/compare/2.9.0...2.10.0
[2.9.0]: https://github.com/hossain-khan/trmnl-android-buddy/compare/2.8.0...2.9.0
[2.8.0]: https://github.com/hossain-khan/trmnl-android-buddy/compare/2.7.2...2.8.0
[2.7.2]: https://github.com/hossain-khan/trmnl-android-buddy/compare/2.7.1...2.7.2
[2.7.1]: https://github.com/hossain-khan/trmnl-android-buddy/compare/2.7.0...2.7.1
[2.7.0]: https://github.com/hossain-khan/trmnl-android-buddy/compare/2.6.0...2.7.0
[2.6.0]: https://github.com/hossain-khan/trmnl-android-buddy/compare/2.5.0...2.6.0
[2.5.0]: https://github.com/hossain-khan/trmnl-android-buddy/compare/2.4.0...2.5.0
[2.4.0]: https://github.com/hossain-khan/trmnl-android-buddy/compare/2.3.0...2.4.0
[2.3.0]: https://github.com/hossain-khan/trmnl-android-buddy/compare/2.2.1...2.3.0
[2.2.1]: https://github.com/hossain-khan/trmnl-android-buddy/compare/2.2.0...2.2.1
[2.2.0]: https://github.com/hossain-khan/trmnl-android-buddy/compare/2.1.0...2.2.0
[2.1.0]: https://github.com/hossain-khan/trmnl-android-buddy/compare/2.0.0...2.1.0
[2.0.0]: https://github.com/hossain-khan/trmnl-android-buddy/compare/1.7.0...2.0.0
[1.7.0]: https://github.com/hossain-khan/trmnl-android-buddy/compare/1.6.0...1.7.0
[1.6.0]: https://github.com/hossain-khan/trmnl-android-buddy/compare/1.5.0...1.6.0
[1.5.0]: https://github.com/hossain-khan/trmnl-android-buddy/compare/1.4.0...1.5.0
[1.4.0]: https://github.com/hossain-khan/trmnl-android-buddy/compare/1.3.0...1.4.0
[1.3.0]: https://github.com/hossain-khan/trmnl-android-buddy/compare/1.2.0...1.3.0
[1.2.0]: https://github.com/hossain-khan/trmnl-android-buddy/compare/1.1.0...1.2.0
[1.1.0]: https://github.com/hossain-khan/trmnl-android-buddy/compare/1.0.6...1.1.0
[1.0.6]: https://github.com/hossain-khan/trmnl-android-buddy/compare/1.0.5...1.0.6
[1.0.5]: https://github.com/hossain-khan/trmnl-android-buddy/compare/1.0.4...1.0.5
[1.0.4]: https://github.com/hossain-khan/trmnl-android-buddy/compare/1.0.3...1.0.4
[1.0.3]: https://github.com/hossain-khan/trmnl-android-buddy/compare/1.0.2...1.0.3
[1.0.2]: https://github.com/hossain-khan/trmnl-android-buddy/compare/1.0.1...1.0.2
[1.0.1]: https://github.com/hossain-khan/trmnl-android-buddy/compare/1.0.0...1.0.1
[1.0.0]: https://github.com/hossain-khan/trmnl-android-buddy/releases/tag/1.0.0
