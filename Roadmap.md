# Roadmap

This page shows what `@bangladeshi/bangladesh-address` has today, what is being worked on, and what is planned. Every open item links to a GitHub issue you can pick up.

## Current Version: v2.2.0

### What's Working
- 8 divisions of Bangladesh
- 64 districts
- 495 upazilas (updated July 2021)
- 26 metropolitan thanas (Dhaka, Chattogram, Rajshahi, Khulna)
- Alternative spellings for districts and divisions (`Barishal`, `Bogura`, `Cumilla`, `Jashore`, `Chittagong` and others)
- Database dumps for MySQL, PostgreSQL, SQLite and MongoDB
- Raw JSON over CDN and an `llms.txt` summary for AI coding assistants

### Available Functions
`allDivision()`, `divisionalDataOf()`, `districtsOf()`, `allDistricts()`, `upazilasOf()`, `upazilaNamesOf()`, `allUpazila()`, `isUpazila()`, `getUpazila()`, `allThana()`, `allThanaNames()`, `thanasOf()`, `thanaNamesOf()`, `isThana()`, `getThana()`, `isValidDivision()`, `isValidDistrict()`, `getDivisionOfDistrict()`, `getDistrictOfUpazila()`, `upazilasOfDivision()`, `upazilaNamesOfDivision()`, `searchLocations()`

Also exported: `upazilaData`, `thanaData`, `districtAliases`, `divisionAliases`.

### Recently Completed
- **v2.2.0** - Spelling aliases, Quick Start, `llms.txt`, CDN URLs for the raw JSON
- **v2.1.1** - Fixed the build layout that made v2.1.0 impossible to import
- **v2.1.0** - Database dumps (MySQL, PostgreSQL, SQLite, MongoDB)

Full history: [CHANGELOG.md](https://github.com/rajuAhmed1705/bangladesh-address/blob/master/CHANGELOG.md) and [docs/ROADMAP.md](https://github.com/rajuAhmed1705/bangladesh-address/blob/master/docs/ROADMAP.md).

---

## v2.3.0 - Bengali Language Support (In Progress)

Focus: Add Bengali names for all locations. Tracking issue: [#17](https://github.com/rajuAhmed1705/bangladesh-address/issues/17).

The finished parts are merged on `master` but not released on npm yet.

### Data
- [x] `nameBn` for the 8 divisions and 64 districts ([#18](https://github.com/rajuAhmed1705/bangladesh-address/issues/18))
- [x] `thanaBn` for the 26 metropolitan thanas ([#19](https://github.com/rajuAhmed1705/bangladesh-address/issues/19))
- [x] `upazilaBn` for Rajshahi division, 66 upazilas ([#25](https://github.com/rajuAhmed1705/bangladesh-address/issues/25))
- [ ] `upazilaBn` for Barisal division, 42 upazilas ([#20](https://github.com/rajuAhmed1705/bangladesh-address/issues/20))
- [ ] `upazilaBn` for Chattogram division, 102 upazilas ([#21](https://github.com/rajuAhmed1705/bangladesh-address/issues/21))
- [ ] `upazilaBn` for Dhaka division, 91 upazilas ([#22](https://github.com/rajuAhmed1705/bangladesh-address/issues/22))
- [ ] `upazilaBn` for Khulna division, 59 upazilas ([#23](https://github.com/rajuAhmed1705/bangladesh-address/issues/23))
- [ ] `upazilaBn` for Mymensingh division, 36 upazilas ([#24](https://github.com/rajuAhmed1705/bangladesh-address/issues/24))
- [ ] `upazilaBn` for Rangpur division, 58 upazilas ([#26](https://github.com/rajuAhmed1705/bangladesh-address/issues/26))
- [ ] `upazilaBn` for Sylhet division, 41 upazilas ([#27](https://github.com/rajuAhmed1705/bangladesh-address/issues/27))

### After the data is in
- [ ] Add the Bengali fields to the TypeScript interfaces
- [ ] Add `LocalizedName` type for bilingual support
- [ ] `allDivisionBn()` - Get all division names in Bengali
- [ ] `allDistrictsBn()` - Get all district names in Bengali
- [ ] `searchLocationsBn(query)` - Search using Bengali text
- [ ] Fill `name_bn` in the database dumps
- [ ] Document the Bengali fields in the README

---

## v2.4.0 - Union Data (Planned)

Focus: Add the 4th administrative level - unions. Issue: [#30](https://github.com/rajuAhmed1705/bangladesh-address/issues/30).

### Data Addition
- [ ] Compile union data (~4,500 unions) from the source named in the issue
- [ ] Create `bd-union.json` with union, upazila, district, division fields
- [ ] Add `Union` interface to types
- [ ] Add `unionBn` Bengali names to union data

### New Functions
- [ ] `allUnion()` - Get all union names
- [ ] `allUnionData()` - Get all union objects
- [ ] `unionsOf(upazila)` - Get unions for an upazila
- [ ] `unionNamesOf(upazila)` - Get union names for an upazila
- [ ] `isUnion(name)` - Check if location is a union
- [ ] `getUnion(name, upazila?)` - Get union object by name
- [ ] `getUpazilaOfUnion(union)` - Reverse lookup: get upazila from union

### Data Integrity
- [ ] Validate all unions reference valid upazilas
- [ ] Add union count tests per upazila

---

## v2.5.0 - Postal Codes (Planned)

Focus: Add postal code data for Bangladesh. Issue: [#34](https://github.com/rajuAhmed1705/bangladesh-address/issues/34).

### Data Addition
- [ ] Create `bd-postal.json` with postal code mappings (4-digit codes)
- [ ] Map postal codes to upazilas/thanas

### New Functions
- [ ] `allPostalCodes()` - Get all postal codes
- [ ] `postalCodesOf(district)` - Get postal codes for a district
- [ ] `getLocationByPostalCode(code)` - Get location details from postal code
- [ ] `isValidPostalCode(code)` - Validate postal code format and existence

---

## v2.6.0 - BBS Geocodes & Coordinates (Planned)

Focus: Add official BBS geocodes and latitude/longitude for divisions, districts and upazilas. Issue: [#35](https://github.com/rajuAhmed1705/bangladesh-address/issues/35).

### Data Updates
- [ ] Add BBS geocodes to division, district and upazila data
- [ ] Add `lat`, `lng` fields to division data (central point)
- [ ] Add `lat`, `lng` fields to district data
- [ ] Add `lat`, `lng` fields to upazila data
- [ ] Add `lat`, `lng` fields to thana data (not covered by #35, needs its own source)

### New Functions
- [ ] `getCoordinates(location)` - Get lat/lng for any location
- [ ] `findNearbyLocations(lat, lng, radius)` - Find locations within radius
- [ ] `getDistanceBetween(location1, location2)` - Calculate distance

### Interfaces
- [ ] Add `Coordinates` interface `{ lat: number, lng: number }`
- [ ] Update location interfaces to include optional coordinates

---

## Other Open Work

Smaller items that are not tied to a version:

- [ ] Add the 12 city corporations ([#36](https://github.com/rajuAhmed1705/bangladesh-address/issues/36))
- [ ] Add thanas for more metropolitan areas and check the existing cities are complete ([#28](https://github.com/rajuAhmed1705/bangladesh-address/issues/28))
- [ ] Add a cascading division, district, upazila dropdown example ([#29](https://github.com/rajuAhmed1705/bangladesh-address/issues/29))

---

## v3.0.0 - ESM & Modern JavaScript (Planned)

Focus: Modern module system and build improvements.

### Build System
- [ ] Dual ESM/CommonJS output
- [ ] Tree-shaking support
- [ ] Smaller bundle size with code splitting

### Package Updates
- [ ] Add `"type": "module"` to package.json
- [ ] Add `exports` field for proper module resolution
- [ ] Maintain backward compatibility with CommonJS

### Developer Experience
- [ ] Improve TypeScript strict mode compliance
- [ ] Add source maps
- [ ] Optimize build for modern bundlers (Vite, esbuild)

---

## Future Considerations (Not Scheduled)

These items are under consideration but not yet planned:

- **Ward data**: Ward mappings for the city corporations
- **Autocomplete helpers**: Fuzzy matching and suggestion algorithms
- **Offline-first**: Service worker support for offline access

---

## Contributing

We welcome contributions! Please see [CONTRIBUTING.md](https://github.com/rajuAhmed1705/bangladesh-address/blob/master/CONTRIBUTING.md) for guidelines.

### How to Help
1. Check [GitHub Issues](https://github.com/rajuAhmed1705/bangladesh-address/issues) for open tasks
2. Look for `good first issue` labels
3. Comment on the issue before you start, so two people do not do the same work
4. Submit PRs following our contribution guidelines
