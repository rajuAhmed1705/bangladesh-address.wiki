# Roadmap

This page shows what `@bangladeshi/bangladesh-address` has today and what is planned. Every open item links to a GitHub issue you can pick up.

## Current Version: v3.2.0

### What's Working
- 8 divisions of Bangladesh
- 64 districts
- 496 upazilas
- 29 thanas (Dhaka, Chattogram, Rajshahi, Khulna, Gazipur, Narayanganj)
- Bengali names for every division, district, upazila and thana
- `suggest()`: one ranked search for English and Bengali names, with other spellings and typo tolerance
- Other spellings for districts and divisions (`Barishal`, `Bogura`, `Cumilla`, `Jashore`, `Chittagong` and others)
- Data files: 12 city corporations, 1,349 postal codes, official codes with centre coordinates, 2022 population, the first records of the change history
- Database dumps for MySQL, PostgreSQL, SQLite and MongoDB, with Bengali names
- Raw JSON over CDN and an `llms.txt` summary for AI coding assistants
- A [live demo](https://rajuahmed1705.github.io/bangladesh-address/) with its source in `examples/react-dropdown/`

### Available Functions
`allDivision()`, `divisionalDataOf()`, `getDivision()`, `districtsOf()`, `allDistricts()`, `upazilasOf()`, `upazilaNamesOf()`, `allUpazila()`, `isUpazila()`, `getUpazila()`, `findUpazilas()`, `allThana()`, `allThanaNames()`, `thanasOf()`, `thanaNamesOf()`, `isThana()`, `getThana()`, `findThanas()`, `isValidDivision()`, `isValidDistrict()`, `getDivisionOfDistrict()`, `getDistrictOfUpazila()`, `upazilasOfDivision()`, `upazilaNamesOfDivision()`, `searchLocations()`, `suggest()`, `allDivisionBn()`, `allDistrictsBn()`, `districtsOfBn()`

Also exported: `upazilaData`, `thanaData`, `districtAliases`, `divisionAliases`.

See the [API Reference](API-Reference) for each of them.

### Recently Completed
- **v3.2.0** - `bd-changes.json`: the first records of the change history, each with its official source ([#58](https://github.com/rajuAhmed1705/bangladesh-address/issues/58)); safer import commands in the docs of the database dumps
- **v3.1.0** - `findUpazilas()` and `findThanas()` for names that exist in several districts, the spelling `Narayanganj Sadar` corrected, results returned as copies, a faster `suggest()`
- **v3.0.1** - Fixed TypeScript error TS2732; `suggest()` finds another spelling that is incomplete or misspelled
- **v3.0.0** - Bengali names for every location, `suggest()`, four new data files, a corrected upazila list (see the [Migration Guide](Migration-Guide))
- **v2.2.0** - Spelling aliases, Quick Start, `llms.txt`, CDN URLs for the raw JSON

Full history: [CHANGELOG.md](https://github.com/rajuAhmed1705/bangladesh-address/blob/master/CHANGELOG.md) and [docs/ROADMAP.md](https://github.com/rajuAhmed1705/bangladesh-address/blob/master/docs/ROADMAP.md).

---

## Done in v3.0.0

### Bengali names (tracking issue [#17](https://github.com/rajuAhmed1705/bangladesh-address/issues/17))
- [x] `nameBn` for the 8 divisions and 64 districts ([#18](https://github.com/rajuAhmed1705/bangladesh-address/issues/18))
- [x] `thanaBn` for every thana ([#19](https://github.com/rajuAhmed1705/bangladesh-address/issues/19))
- [x] `upazilaBn` for the upazilas of all 8 divisions ([#20](https://github.com/rajuAhmed1705/bangladesh-address/issues/20) to [#27](https://github.com/rajuAhmed1705/bangladesh-address/issues/27))
- [x] `allDivisionBn()`, `allDistrictsBn()`, `districtsOfBn(division)`
- [x] `name_bn` filled in the database dumps

### Search
- [x] `suggest(query, options?)` - One search box for Bengali and English names ([#55](https://github.com/rajuAhmed1705/bangladesh-address/issues/55))

### New data files (no functions yet)
- [x] `bd-geo.json` - Official code (BBS geocode) and centre point for divisions, districts and upazilas ([#35](https://github.com/rajuAhmed1705/bangladesh-address/issues/35))
- [x] `bd-population.json` - 2022 population for divisions and districts ([#60](https://github.com/rajuAhmed1705/bangladesh-address/issues/60))
- [x] `bd-postal.json` - Postal codes ([#34](https://github.com/rajuAhmed1705/bangladesh-address/issues/34))
- [x] `bd-city-corporation.json` - The 12 city corporations ([#36](https://github.com/rajuAhmed1705/bangladesh-address/issues/36))

### Data corrections
- [x] Added the missing upazilas Naldanga and Mokamtola ([#45](https://github.com/rajuAhmed1705/bangladesh-address/issues/45))
- [x] Added the missing upazilas Karnaphuli, Lalmai and Guimara ([#46](https://github.com/rajuAhmed1705/bangladesh-address/issues/46))
- [x] Removed Shahbazpur Town and Narundi Police I.C, and moved Tongi and Siddirgonj to the thana data ([#48](https://github.com/rajuAhmed1705/bangladesh-address/issues/48))

### Examples
- [x] A runnable React dropdown example in `examples/react-dropdown/` ([#29](https://github.com/rajuAhmed1705/bangladesh-address/issues/29))

---

## Planned

The three items below are not tied to a version number yet.

### Coordinate Functions

Focus: Functions on top of `bd-geo.json`. The data itself shipped in v3.0.0.

- [ ] Add `lat`, `lng` for thanas (not covered by #35, needs its own source)
- [ ] `getCoordinates(location)` - Get lat/lng for any location
- [ ] `findNearbyLocations(lat, lng, radius)` - Find locations within radius
- [ ] `getDistanceBetween(location1, location2)` - Calculate distance
- [ ] Add `Coordinates` interface `{ lat: number, lng: number }`

### Union Data

Focus: Add the 4th administrative level - unions. Issue: [#30](https://github.com/rajuAhmed1705/bangladesh-address/issues/30).

This is about union names. Union boundaries (map shapes) are not planned: the source says that level is not officially confirmed, and the only open set is from 2020.

- [ ] Compile union data (~4,500 unions) from the source named in the issue
- [ ] Create `bd-union.json` with union, upazila, district, division fields
- [ ] Add `unionBn` Bengali names to union data
- [ ] `allUnion()`, `allUnionData()`, `unionsOf(upazila)`, `unionNamesOf(upazila)`
- [ ] `isUnion(name)`, `getUnion(name, upazila?)`, `getUpazilaOfUnion(union)`
- [ ] Validate that all unions reference valid upazilas

### Postal Code Functions

Focus: Functions on top of `bd-postal.json`. The data itself shipped in v3.0.0.

- [ ] Map postal codes to upazilas/thanas
- [ ] `allPostalCodes()` - Get all postal codes
- [ ] `postalCodesOf(district)` - Get postal codes for a district
- [ ] `getLocationByPostalCode(code)` - Get location details from postal code
- [ ] `isValidPostalCode(code)` - Validate postal code format and existence

---

## Maps & Smart Address Tools (Planned)

Focus: Maps, location lookup and smarter address entry, all from static files with no server and no API key. Tracking issue: [#53](https://github.com/rajuAhmed1705/bangladesh-address/issues/53).

These are not tied to a version number yet. Map data will be a separate package, so the main package stays small.

### Foundation
- [x] Official codes and centre points, in v3.0.0 ([#35](https://github.com/rajuAhmed1705/bangladesh-address/issues/35))
- [ ] History of administrative changes, each with its official source ([#58](https://github.com/rajuAhmed1705/bangladesh-address/issues/58)). The file and its first 2 records are in v3.2.0; the other changes named in the issue are open.

### Maps and location
- [ ] Map data for divisions, districts and upazilas, small enough for the web ([#54](https://github.com/rajuAhmed1705/bangladesh-address/issues/54))
- [ ] Find the division, district and upazila of a GPS point, offline ([#56](https://github.com/rajuAhmed1705/bangladesh-address/issues/56))

### Address entry
- [x] `suggest(query)` - One search box for Bengali and English names, in v3.0.0 ([#55](https://github.com/rajuAhmed1705/bangladesh-address/issues/55))
- [ ] `parseAddress(text)` - Paste a whole address and get the fields ([#59](https://github.com/rajuAhmed1705/bangladesh-address/issues/59))

### Use from any language
- [ ] Static JSON API and demo site on GitHub Pages ([#57](https://github.com/rajuAhmed1705/bangladesh-address/issues/57))

### Extra data
- [x] 2022 population for divisions and districts, in v3.0.0 ([#60](https://github.com/rajuAhmed1705/bangladesh-address/issues/60))
- [ ] Research: bank routing number format ([#61](https://github.com/rajuAhmed1705/bangladesh-address/issues/61))

### Sources and licences
- Boundaries will come from the HDX dataset COD-AB (from BBS, published by UN OCHA) and population from the HDX dataset COD-PS (from UNFPA and the US Census Bureau). Both are CC BY-IGO and are credited separately from the MIT-licensed code.
- Only primary sources are used. New administrative units are added only after their gazette is published.

---

## Other Open Work

Smaller items that are not tied to a version:

- [ ] Add thanas for more metropolitan areas and check the existing cities are complete ([#28](https://github.com/rajuAhmed1705/bangladesh-address/issues/28))
- [ ] Add the units created in 2026, each one only after its gazette is published ([#47](https://github.com/rajuAhmed1705/bangladesh-address/issues/47))

---

## v4.0.0 - ESM & Modern JavaScript (Planned)

Focus: Modern module system and build improvements.

### Build System
- [ ] Dual ESM/CommonJS output
- [ ] Tree-shaking support
- [ ] Smaller bundle size with code splitting

### Package Updates
- [ ] Add `"type": "module"` to package.json
- [ ] Add `exports` field for proper module resolution
- [ ] Keep `build/json/*` in the `exports` map, because the data files are loaded with deep requires since v3.0.0
- [ ] Maintain backward compatibility with CommonJS

### Developer Experience
- [ ] Improve TypeScript strict mode compliance
- [ ] Add source maps
- [ ] Optimize build for modern bundlers (Vite, esbuild)

---

## Future Considerations (Not Scheduled)

These items are under consideration but not yet planned:

- **Ward data**: Ward mappings for the city corporations
- **Address form component**: A ready-made form that works in any framework
- **Plus Codes**: Short location codes for places that have no street address
- **Other languages**: Packages for Laravel, Flutter and Python generated from the same data
- **Offline-first**: Service worker support for offline access

Not planned: union boundaries, street-level address search, courier area lists, bank branch lists, and data from GADM or OpenStreetMap inside the package. The reasons are in [#53](https://github.com/rajuAhmed1705/bangladesh-address/issues/53).

---

## Contributing

We welcome contributions! Please see [CONTRIBUTING.md](https://github.com/rajuAhmed1705/bangladesh-address/blob/master/CONTRIBUTING.md) for guidelines.

### How to Help
1. Check [GitHub Issues](https://github.com/rajuAhmed1705/bangladesh-address/issues) for open tasks
2. Look for `good first issue` labels
3. Comment on the issue before you start, so two people do not do the same work
4. Submit PRs following our contribution guidelines
