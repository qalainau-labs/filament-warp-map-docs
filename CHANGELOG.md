# Changelog

All notable changes to `qalainau/filament-warp-map` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.7.0] - 2026-12-26

Run `php artisan filament:assets` after this update.

### Security

- A signed-in user who could open the boundary import of the Territories page could get the address of another file on the same storage disk. The field now takes only a file you upload.
- On a shared browser, the filters and hidden territories of one person are no longer applied for the next person.
- A KML file that would use too much memory when opened is refused.
- Some crafted KML files that could keep the server busy are refused, and the points of a file are counted while it is read. Files from Google Earth, Google My Maps and GIS tools are read as before.

### Changed

- The view of the map remembered by the browser (hidden types and territories, filters, heat map) is reset once after this update.

### Fixed

- Adopting a plan with a date that ends in a line break is now ignored like any other invalid date, instead of showing an error page.

## [1.6.0] - 2026-12-25

Run `php artisan filament:assets` after this update.

### Changed

- Saving **Edit** on a territory, **Rename** on a plan, **Route settings** or the **Note** of a visit on *My route* writes only the fields you changed. Before, every field was written back, which undid what a colleague had changed after you opened the window. If you both changed the same field, nothing is saved, a message names the field and your input stays in the window; close it and open it again to see the current values.
- **Save the shape** is refused when someone else changed that territory’s shape after your page read it. Your drawing stays on the map. Press **Cancel** to see their shape, then draw again.

### Fixed

- Adopting a plan is now all or nothing. Before, if it stopped while places were being moved to their new territories, the territories had already been replaced.

## [1.5.3] - 2026-12-13

### Fixed

- `php artisan migrate` no longer stops with “no such table: warp_map_assignments” when one of your own data migrations saves or deletes a model that uses `HasLocation`. The Warp Map tables are created after your app's migrations, so while they don't exist yet, saving skips the territory assignment (there are no territories to match) and deleting skips removing it (there is nothing to remove). With a `sync` queue, finding the position of an address also skips the address cache until its table exists. Outside migrations nothing changes.

## [1.5.2] - 2026-12-13

### Fixed

- The day field on the Routes and My route pages was the browser's own date input, so it showed the day the browser's way (“12/14/2026”, “2026/12/14”) instead of the panel's language, and looked different from the date in the “Add to route” window (“Dec 14, 2026”). Both pages now use the same Filament date picker as that window. The ‹ › buttons and Today move it too.
- On the map page with `exportImage()`, the toolbar no longer drops “Print” onto a second line on a 1280px screen. When the toolbar is narrow, Save image and Print show only their icons (their names stay in the tooltip and for screen readers).
- PHP 8.5: a map without tile choices no longer raises the deprecation “Using null as an array offset” every time the map settings are read.

## [1.5.1] - 2026-12-11

### Fixed

- When the stylesheets do not reach the page (for example `php artisan filament:assets` was not run after an update), a map no longer grows taller and taller (up to 4,096px) while the page is open. The map's canvas now places itself, so the browser no longer reports “ResizeObserver loop” errors hundreds of times.

## [1.5.0] - 2026-12-07

### Added

- `php artisan warp:doctor --database=<connection>` checks the migrations and the rows without a tenant on that database connection instead of the default one, for apps that keep the Warp tables on another connection.

### Fixed

- German, French, Spanish, Italian and Brazilian Portuguese: messages with a number no longer read wrongly when the number is 1 (for example “1 Personen” instead of one person). The number now comes after the word, as in “Personen: 1”.
- The table’s map view with `maxPoints(1)` said “Only the first 1 are on the map” (“los primeros 1”, “die ersten 1”). With a limit of 1 it now says that only the first one is on the map.
- `php artisan warp:doctor` no longer repeats a table's "rows without a tenant" line once for every database on the same MySQL or PostgreSQL server that has a table with the same name (Laravel 12 and later). It now counts only the database the app uses, so the numbers are right too.

## [1.4.0] - 2026-12-05

### Added

- Grouped writes expose a hidden `warp_change` Laravel Context with a source and shared operation UUID for other audit packages (owen-it, spatie), without adding a dependency or changing default output.
- Opt-in selection by drive time with OSRM or Google, configurable minutes and destination limits, cached results and per-user rate limiting.
- Opt-in PNG image saving and printing on the map page and table map with visible legends, page heading, date and attribution via `exportImage()`.
- Opt-in address search on the map page with tenant-specific remembered results, nearby selection and per-location `createUrl()` links.
- Opt-in draggable pins with saved positions, per-record permissions (only people allowed to update the record, when the model has a policy) and optional protection from address-based geocoding via `MapLocation::movable()` and `movedAtColumn()`.
- Opt-in map / satellite style switching with `tileChoices()`, translated or custom labels, and browser persistence.
- Opt-in full screen and scale controls with `mapControls(['fullscreen', 'scale'])`.
- Optional per-record Google Street View links in map and table popups with `MapLocation::streetViewLink()`; no API key required.
- `php artisan warp:doctor` checks the installed Warp plugins in one go without changing anything: versions, the Filament and Livewire minimums, assets that were not published with `php artisan filament:assets`, migrations that have not run, saved rows without a tenant, and the queue. `php artisan about` shows a short "Warp" section. With several Warp plugins installed there is still one command and one section.
- Smooth scrolling stops when the device asks for reduced motion, and focus rings and selected states stay visible with Windows high contrast (forced colors) and the increase contrast setting: they are drawn with lines instead of colors and shadows only. Nothing changes for other users.

### Fixed

- With OSRM, places within about a metre of the prime meridian or the equator (for example around Greenwich) made the road service refuse the request, because a coordinate like -0.0000123 was sent as `-1.2E-5`; routes then quietly fell back to straight-line estimates. Coordinates are now always sent as plain decimals.

## [1.3.0] - 2026-12-03

### Added

- When Warp Audit is installed, adopting a proposed distribution of stops is recorded as one named operation (`warp-map.adopt`) instead of many separate changes.

## [1.2.0] - 2026-12-01

### Added

- CSP nonce support: when the app gives responses a nonce with `Vite::useCspNonce()` (a Content Security Policy without `'unsafe-inline'`), the plugin adds it to the small inline script it adds to panel pages (early Alpine components). Without a nonce the HTML is unchanged.

## [1.1.5] - 2026-11-30

### Fixed

- Under heavy load, the buttons that open a form on the map pages (route settings, add stops, territories…) could do nothing, or show an error in the browser console. They now try once more if the form has not opened, and say so if it still cannot open. Confirming a route, CSV exports and custom selection actions are not sent twice; when their reply is lost, the map reloads and tells you to check it.

## [1.1.4] - 2026-11-28

### Fixed

- **When the server's reply to a change went missing, the map pages reloaded without a word** (since 1.1.3). Marking a visit done or skipped, "Arrived", reordering territories, changing a route (reorder, optimize, add or remove a visit) and adopting a distribution now say "We could not confirm that your change was saved. The map has been reloaded, so check it before trying again." and show what the server actually has. Saving a territory shape kept the drawing open with no message, although the server may have saved it: it now says so and keeps your drawing, so pressing "Save the shape" again only overwrites the same shape (new text keys `map.save_unknown` and `territories.shape_unknown`, 10 languages).

## [1.1.3] - 2026-11-28

### Fixed

- **Under heavy load, the map, routes, territories and table map pages could stop with an error** (`Cannot read properties of undefined (reading 'types')`, `'date'`, `'people'`, `'plan'`, `'points'`, `'length'`) when the server's reply went missing. Reading points, routes and areas now asks once more and otherwise keeps what the page already shows; "Nearest people" can be pressed again. Changes (adding or removing a visit, reordering, marking a visit done, arriving, adopting a distribution, saving an area) are never sent twice: when their reply is missing, the page reloads instead of saying "added".
- A map whose Livewire component was replaced while its points were still loading (switching between table and map, re-filtering) no longer throws `Source "warp-points" already exists` when the late answer arrives. The same late answer is now ignored on every map page.

## [1.1.2] - 2026-11-27

### Fixed

- **The calendar stayed open over the person field**: in “Add to a route” (on the map and as the table's bulk action) and in “Share between people”, the calendar of the date stayed open after you chose a date and covered the field below it, so the first click on “Person” did nothing. The calendar now closes as soon as a date is chosen.

## [1.1.1] - 2026-11-26

### Fixed

- Waiting for the public Nominatim server's turn (one request a second) now counts its 5 seconds on the real clock. Tests that freeze time with `travelTo()` while another request held the turn waited forever. After 5 seconds it still throws `LockTimeoutException`, as before.

## [1.1.0] - 2026-11-22

### Fixed

- **The default name of an imported plan uses the panel's date**: it used the app's UTC date, so it could show the next day during the UTC night. It now uses the panel's time zone.
- **`Invalid LngLat latitude value` in the browser console**: typing a value outside the range into the latitude or longitude of `LocationField` (for example 95, or -200 on its way to -20) made the map throw an error in the console. Now the map ignores a value outside latitude -90…90 / longitude -180…180 while you type: the pin stays where it was, and moves again as soon as both numbers are back in range.

### Added

- **`LocationField::required()`**: makes both the latitude and the longitude required. The range check (latitude -90 to 90, longitude -180 to 180) was already there and stays on whether or not the field is required. Without `required()` nothing changes.
- **Swap a standard page**: `mapPage()`, `territoriesPage()`, `routesPage()` and `myRoutePage()` on `FilamentWarpMapPlugin` take a class that extends the standard page (the URL and route name stay the same, so links between pages keep working). `mapPage(false)` leaves the map page out; the other three follow `territories()` and `routes()`. Matching getters: `getMapPage()`, `getTerritoriesPage()`, `getRoutesPage()`, `getMyRoutePage()`.

### Fixed

- **Page access rules on a replaced page**: when the app replaced a standard page or resource with a subclass (`xxxPage()`/`xxxResource()`), `canAccessUsing()` and `canWriteUsing()` received the subclass as `$page`, so a rule such as `$page !== Projects::class` did not match and a page the app had closed still opened (HTTP 200). `$page` is now always the plugin's own standard class, whatever the app swaps in. A rule that compared `$page` with the app's own subclass must compare with the standard class instead.

## [1.0.2] - 2026-11-20

### Fixed

- **Easier-to-read small text**: the hint under the location and area fields in dark mode, and the gray line under the selected person on the routes page, now have enough contrast against their background (they were below the WCAG AA ratio of 4.5:1).

## [1.0.1] - 2026-11-20

### Fixed

- **Console error `warpMap is not defined`**: on pages where Livewire re-renders a map inside another Alpine component, the browser console could show `warpMap is not defined` before the component's script had arrived. Empty components are now registered up front, and the real ones replace them as soon as they load. No visible change.

## [1.0.0] - 2026-11-19

### Added

- Map page: your own models on a map (`MapLocation`), with clusters that take the color of their places (grey when mixed), filters, search, drawing to select and selecting around a point.
- Heatmap on the map page, by the number of places or weighted by a `measure()`, following every filter.
- Territories drawn on the map or listed by postal code, with owners, totals and manual assignment; **Shade by** the number of places or a measure, with a scale and the value under each name.
- **Import shapes** on the territories page: territories from a GeoJSON or KML file, into a new plan by default (size, shape and point limits; KML with a DOCTYPE or entities is refused). `BoundaryImport` for your own code.
- Plans: an automatic split by count or by a measure, side-by-side comparison and adoption.
- Routes with the best order (opening hours, time at each place, lunch break, the way home), drag to reorder, confirm, print and CSV.
- **Share between people** on the map page: the selected places are shared between several people's days (even numbers counting visits already planned, nearest home first, each day in the best order), shown as a proposal and adopted or discarded. `Distributor` (`propose()`, `adopt()`, `assign()`) for your own code.
- My route for phones: **Whole route in Google Maps** (the visits still to do as one link, the next 10 when there are more), **Show where I am**, **Directions from here**, and **Arrived**, which records the time and, only then and only if the browser gives it, the position (`recordArrivalPosition(false)` to record the time only). Distances under a tenth of a mile are written in feet.
- Visits due: `MapLocation::visitEvery()` and `lastVisitedAt()`; the map colors places by when the next visit is due (overdue, due soon, not due yet), filters by state and selects every overdue place. `VisitDueColumn` for tables and `$record->mapVisitDue()`. `MapLocation::lastVisitsUsing()` reads the last visits of many places in one query (from your own records, such as the last completed work order).
- `HasMapView`: a **Table / Map** button for any Filament table (list pages, relation managers, table widgets). The map shows what the table's search, filters and tabs leave, from every page; drawing around places selects them for the table's bulk actions.
- Road distances from OSRM or Google, and straight-line estimates without a key.
- Geocoding with Nominatim or Google, remembered per tenant (`rememberFor()`, `remember(false)`, `Geocoding::forget()`, the `warp-map:prune-geocodes` command), and `geocodeOnSave(false)` for the whole panel.
- `LocationField` (hides **Find from the address** with `geocoding(false)`), `LocationEntry`, bulk actions and widgets for your own forms, pages and tables.
- `AreaField`: draw a polygon or a circle in your own form and save it in a JSON column. `Area` (`contains()`, `containsLocation()`, `whereInBounds()`, `toGeoJson()`) and the `AsArea` cast answer "is this point inside?".
- Warp Scheduler integration (`TravelTime`, `OrderDayAction`), used only when Warp Scheduler is installed.
- `canAccessUsing()` and `canWriteUsing()` decide per page who can open it and who can only look (for your app's own roles); they stop the navigation, the URL and Livewire calls alike.
- `navigationGroup()` and `SelectionAction::label()` take a closure too, called in the current language each time they are shown.
- Filament multi-tenancy.
- Ten languages: English, Japanese, German, French, Spanish, Italian, Brazilian Portuguese, Korean, Simplified Chinese and Traditional Chinese.
