# API Reference

Every function of `@bangladeshi/bangladesh-address`, version 3.2.0. The results shown here were produced by that version.

- [Rules for every function](#rules-for-every-function)
- [Division functions](#division-functions)
- [District functions](#district-functions)
- [Upazila functions](#upazila-functions)
- [Thana functions](#thana-functions)
- [Bengali names](#bengali-names)
- [Spelling variants](#spelling-variants)
- [Search functions](#search-functions)
- [Types](#types)
- [Raw data exports](#raw-data-exports)
- [Data files](#data-files)

## Rules for every function

- Every function is synchronous. The data is inside the package; nothing is fetched.
- Names are matched without regard to upper and lower case, and spaces at the ends are ignored.
- An unknown name returns an empty array, `false` or `undefined`. Pass texts: other values do not throw, but what they match is not defined.
- Returned names always use the spelling of the data: `Barisal`, `Bogra`, `Comilla`, `Jessore`, `Chattogram`, `Cox's Bazar`. Compare with returned values, not with your own spelling.
- Results are copies. You can change a result without changing the data of the package, and two calls do not return the same object: `getUpazila("Savar") === getUpazila("Savar")` is `false`. Compare the fields.
- The package is CommonJS and has no `default` export of its own. Use named imports, or `import * as address from '@bangladeshi/bangladesh-address'`.

---

## Division Functions

### `allDivision()`
All division names.

```typescript
allDivision(): string[]
// ["Barisal", "Chattogram", "Dhaka", "Mymensingh", "Khulna", "Rajshahi", "Rangpur", "Sylhet"]
```

### `allDivisionBn()`
All division names in Bengali, in the same order as `allDivision()`.

```typescript
allDivisionBn(): string[]
// ["বরিশাল", "চট্টগ্রাম", "ঢাকা", "ময়মনসিংহ", "খুলনা", "রাজশাহী", "রংপুর", "সিলেট"]
```

### `divisionalDataOf(division)`
The district and upazila name of every upazila in a division.

```typescript
divisionalDataOf(division: string): DivisionalData[]
// divisionalDataOf("Dhaka")
// [{ district: "Dhaka", upazila: "Dhamrai" }, { district: "Dhaka", upazila: "Dohar" }, ...] (89 records)
```

### `getDivision(division)`
Every upazila object of a division. The same as `upazilasOfDivision(division)`.

```typescript
getDivision(division: string): Upazila[]
// getDivision("Dhaka") returns 89 upazila objects
```

### `isValidDivision(name)`
Check if a name is a division.

```typescript
isValidDivision(name: string): boolean
// isValidDivision("Dhaka")    // true
// isValidDivision("Barishal") // true (an accepted spelling of Barisal)
// isValidDivision("Invalid")  // false
```

A division can be passed as a text or as a member of the `DivisionName` enum, for example `DivisionName.Dhaka`.

---

## District Functions

### `districtsOf(division)`
The district names of a division.

```typescript
districtsOf(division: string): string[]
// districtsOf("Dhaka")
// ["Dhaka", "Faridpur", "Gazipur", "Gopalganj", "Kishoreganj", ...] (13 districts)
```

### `districtsOfBn(division)`
The same in Bengali, in the same order as `districtsOf(division)`.

```typescript
districtsOfBn(division: string): string[]
// districtsOfBn("Dhaka")
// ["ঢাকা", "ফরিদপুর", "গাজীপুর", "গোপালগঞ্জ", ...]
```

### `allDistricts()`
All 64 district names.

```typescript
allDistricts(): string[]
// ["Barguna", "Barisal", "Bhola", "Jhalokati", ...]
```

### `allDistrictsBn()`
All 64 district names in Bengali, in the same order as `allDistricts()`.

```typescript
allDistrictsBn(): string[]
// ["বরগুনা", "বরিশাল", "ভোলা", "ঝালকাঠি", ...]
```

### `isValidDistrict(name)`
Check if a name is a district.

```typescript
isValidDistrict(name: string): boolean
// isValidDistrict("Dhaka")  // true
// isValidDistrict("Bogura") // true (an accepted spelling of Bogra)
// isValidDistrict("Savar")  // false (Savar is an upazila)
```

### `getDivisionOfDistrict(district)`
The division of a district.

```typescript
getDivisionOfDistrict(district: string): string | undefined
// getDivisionOfDistrict("Tangail") // "Dhaka"
// getDivisionOfDistrict("Jashore") // "Khulna"
// getDivisionOfDistrict("Nowhere") // undefined
```

---

## Upazila Functions

10 upazila names exist in more than one district, for example Kaliganj in 4 districts. For such a name, the functions that return one result return only one of the upazilas. Pass the district as the second argument when you know it, or use `findUpazilas(name)` to get all of them.

### `upazilasOf(district)`
The upazila objects of a district.

```typescript
upazilasOf(district: string): Upazila[]
// upazilasOf("Dhaka") returns 5 objects, the first one:
// { upazila: "Dhamrai", upazilaBn: "ধামরাই", district: "Dhaka", division: "Dhaka" }
// upazilasOf("Nowhere") // []
```

### `upazilaNamesOf(district)`
The upazila names of a district.

```typescript
upazilaNamesOf(district: string): string[]
// upazilaNamesOf("Dhaka")
// ["Dhamrai", "Dohar", "Keraniganj", "Nawabganj", "Savar"]
```

### `allUpazila()`
All 496 upazila names.

```typescript
allUpazila(): string[]
// ["Amtali", "Bamna", "Barguna Sadar", ...]
```

### `isUpazila(name, district?)`
Check if a name is an upazila, in any district or in the given one.

```typescript
isUpazila(name: string, district?: string): boolean
// isUpazila("Savar")                // true
// isUpazila("Gulshan")              // false (Gulshan is a thana)
// isUpazila("Kaliganj", "Satkhira") // true
// isUpazila("Kaliganj", "Dhaka")    // false (no Kaliganj in Dhaka district)
```

### `getUpazila(name, district?)`
One upazila object by name.

```typescript
getUpazila(name: string, district?: string): Upazila | undefined
// getUpazila("Savar")
// { upazila: "Savar", upazilaBn: "সাভার", district: "Dhaka", division: "Dhaka" }
// getUpazila("Kaliganj", "Satkhira")
// { upazila: "Kaliganj", upazilaBn: "কালিগঞ্জ", district: "Satkhira", division: "Khulna" }
// getUpazila("Nowhere") // undefined
```

Without the district, a shared name gives the last upazila with that name in the data: `getUpazila("Kaliganj").district` is `"Lalmonirhat"`.

### `findUpazilas(name)`
Every upazila with a name. Since 3.1.0.

```typescript
findUpazilas(name: string): Upazila[]
// findUpazilas("Kaliganj").map((u) => u.district)
// ["Gazipur", "Jhenaidah", "Satkhira", "Lalmonirhat"]
// findUpazilas("Savar")
// [{ upazila: "Savar", upazilaBn: "সাভার", district: "Dhaka", division: "Dhaka" }]
// findUpazilas("Nowhere") // []
```

### `getDistrictOfUpazila(upazila, division?)`
The district of an upazila.

```typescript
getDistrictOfUpazila(upazila: string, division?: string): string | undefined
// getDistrictOfUpazila("Savar")            // "Dhaka"
// getDistrictOfUpazila("Kaliganj", "Dhaka") // "Gazipur" (the division narrows the search)
```

The division is not always enough: Kaliganj, Phulbari, Pirganj and Shibganj each exist twice in one division. To be sure, use `getUpazila(name, district)` or `findUpazilas(name)`.

### `upazilasOfDivision(division)`
Every upazila object of a division.

```typescript
upazilasOfDivision(division: string): Upazila[]
// upazilasOfDivision("Sylhet") returns 41 objects
```

### `upazilaNamesOfDivision(division)`
Every upazila name of a division.

```typescript
upazilaNamesOfDivision(division: string): string[]
// upazilaNamesOfDivision("Sylhet")
// ["Ajmiriganj", "Baniachang", "Bahubal", ...]
```

---

## Thana Functions

A thana is a police station area inside a district. Thanas are listed separately from upazilas, and most districts have none.

| District | Thanas |
|----------|--------|
| Dhaka | 15 |
| Chattogram | 6 |
| Rajshahi | 2 |
| Khulna | 3 |
| Gazipur | 2 |
| Narayanganj | 1 |

### `allThana()`
All 29 thana objects.

```typescript
allThana(): Thana[]
// The first one:
// { thana: "Kotwali", thanaBn: "কোতোয়ালী", district: "Dhaka", division: "Dhaka", type: "thana" }
```

### `allThanaNames()`
All 29 thana names.

```typescript
allThanaNames(): string[]
// ["Kotwali", "Mohammadpur", "Lalbagh", ...]
```

### `thanasOf(district)`
The thana objects of a district.

```typescript
thanasOf(district: string): Thana[]
// thanasOf("Dhaka") returns 15 objects
```

### `thanaNamesOf(district)`
The thana names of a district. An empty array for a district without thanas.

```typescript
thanaNamesOf(district: string): string[]
// thanaNamesOf("Dhaka")   // ["Kotwali", "Mohammadpur", "Lalbagh", "Sutrapur", ...]
// thanaNamesOf("Gazipur") // ["Tongi East", "Tongi West"]
// thanaNamesOf("Tangail") // []
```

### `isThana(name, district?)`
Check if a name is a thana, in any district or in the given one.

```typescript
isThana(name: string, district?: string): boolean
// isThana("Gulshan")          // true
// isThana("Savar")            // false (Savar is an upazila)
// isThana("Kotwali", "Dhaka") // true
```

### `getThana(name, district?)`
One thana object by name.

```typescript
getThana(name: string, district?: string): Thana | undefined
// getThana("Gulshan")
// { thana: "Gulshan", thanaBn: "গুলশান", district: "Dhaka", division: "Dhaka", type: "thana" }
// getThana("Kotwali", "Chattogram")
// { thana: "Kotwali", thanaBn: "কোতোয়ালী", district: "Chattogram", division: "Chattogram", type: "thana" }
```

Kotwali exists in two districts. Without the district, `getThana("Kotwali").district` is `"Chattogram"`.

### `findThanas(name)`
Every thana with a name. Since 3.1.0.

```typescript
findThanas(name: string): Thana[]
// findThanas("Kotwali").map((t) => t.district)
// ["Dhaka", "Chattogram"]
```

---

## Bengali Names

Every upazila object has `upazilaBn` and every thana object has `thanaBn`. The Bengali names of divisions and districts come from `allDivisionBn()`, `allDistrictsBn()` and `districtsOfBn(division)`.

```typescript
upazilasOf("Tangail").map((u) => u.upazilaBn)
// ["টাঙ্গাইল সদর", "সখিপুর", "বাসাইল", ...]

getThana("Tongi East").thanaBn
// "টঙ্গী পূর্ব"
```

The functions take English names as input. To search with Bengali text, use [`suggest()`](#suggestquery-options).

The spellings are the official ones, from the Bangladesh National Portal and the government portals of the districts, upazilas and police units.

---

## Spelling Variants

Functions that take a district or division name also accept common other spellings, including the official names adopted in 2018. The result always uses the spelling of the data.

| You can pass | Spelling of the data |
|--------------|----------------------|
| Barishal | Barisal (district and division) |
| Chittagong | Chattogram (district and division) |
| Bogura | Bogra |
| Cumilla | Comilla |
| Jashore | Jessore |
| Chapai Nawabganj | Chapainawabganj |
| Coxs Bazar, Cox Bazar | Cox's Bazar |
| Jhalakathi, Jhalokathi | Jhalokati |
| Khagrachhari | Khagrachari |
| Laxmipur | Lakshmipur |
| Maulvibazar, Moulvi Bazar | Moulvibazar |
| Netrakona | Netrokona |
| Jaipurhat | Joypurhat |

```typescript
upazilasOf("Cumilla")[0].district // "Comilla"
getDivisionOfDistrict("Jashore")  // "Khulna"
```

The full lists are exported as `districtAliases` (16 entries) and `divisionAliases`:

```typescript
divisionAliases
// { Barishal: "Barisal", Chittagong: "Chattogram" }
```

Upazila and thana names have no other spellings, with one exception: the former spelling `Naryanganj Sadar`, corrected in 3.1.0, is still accepted as input and gives `"Narayanganj Sadar"`.

---

## Search Functions

### `searchLocations(query)`
Every division, district, upazila and thana whose English name contains the query. No ranking.

```typescript
searchLocations(query: string): SearchResult[]
// searchLocations("pur") returns 91 results, the first three:
// [{ name: "Rangpur", type: "division" }, { name: "Pirojpur", type: "district", division: "Barisal" }, { name: "Chandpur", type: "district", division: "Chattogram" }, ...]
```

An accepted spelling is resolved once it is typed in full:

```typescript
searchLocations("Cumilla")[0] // { name: "Comilla", type: "district", division: "Chattogram" }
searchLocations("Cumil")      // []
```

### `suggest(query, options?)`
A ranked search for autocomplete, in English and Bengali. It accepts other spellings and small typing mistakes. Since 3.0.0.

```typescript
suggest(query: string, options?: SuggestOptions): SuggestResult[]

suggest("kaligonj", { within: { district: "Gazipur" }, limit: 5 })
// [
//   {
//     type: "upazila",
//     name: "Kaliganj",
//     nameBn: "কালীগঞ্জ",
//     path: { division: "Dhaka", district: "Gazipur", upazila: "Kaliganj" },
//     label: "Kaliganj, Gazipur, Dhaka",
//     labelBn: "কালীগঞ্জ, গাজীপুর, ঢাকা",
//     score: 0.89
//   }
// ]

suggest("মিরপুর", { limit: 2 })
// [
//   {
//     type: "upazila",
//     name: "Mirpur",
//     nameBn: "মিরপুর",
//     path: { division: "Khulna", district: "Kushtia", upazila: "Mirpur" },
//     label: "Mirpur, Kushtia, Khulna",
//     labelBn: "মিরপুর, কুষ্টিয়া, খুলনা",
//     score: 1
//   },
//   {
//     type: "thana",
//     name: "Mirpur",
//     nameBn: "মিরপুর",
//     path: { division: "Dhaka", district: "Dhaka", thana: "Mirpur" },
//     label: "Mirpur, Dhaka, Dhaka",
//     labelBn: "মিরপুর, ঢাকা, ঢাকা",
//     score: 1
//   }
// ]

suggest("Chitt", { types: ["division"] }).map((r) => r.name)
// ["Chattogram"]
```

Options:

- `within`: only results inside `{ division?, district? }`. English names, other spellings and Bengali names are accepted.
- `types`: only these kinds, from `"division"`, `"district"`, `"upazila"` and `"thana"`.
- `limit`: the largest number of results. The default is `10`.

Results are sorted by `score`, from 0 to 1. When names tie, as the two Mirpurs above do, divisions come first, then districts, upazilas and thanas.

---

## Types

```typescript
import {
  DivisionName, DistrictName, Upazila, Thana, DivisionalData,
  SearchResult, SuggestResult, SuggestOptions,
} from '@bangladeshi/bangladesh-address';
```

### `DivisionName` (enum)
```typescript
enum DivisionName {
  Dhaka = "Dhaka",
  Chattogram = "Chattogram",
  Mymensingh = "Mymensingh",
  Khulna = "Khulna",
  Rajshahi = "Rajshahi",
  Rangpur = "Rangpur",
  Sylhet = "Sylhet",
  Barisal = "Barisal",
}
```

### `DistrictName` (type)
A union type of all 64 district names.

```typescript
type DistrictName = "Dhaka" | "Chattogram" | "Khulna" | ... // 64 districts
```

### `Upazila` (interface)
```typescript
interface Upazila {
  upazila: string;
  upazilaBn?: string;
  district: string;
  division: string;
}
```

### `Thana` (interface)
```typescript
interface Thana {
  thana: string;
  thanaBn?: string;
  district: string;
  division: string;
  type: "thana";
}
```

The Bengali fields are optional in the types, but in the data of the package every upazila and thana has one.

### `DivisionalData` (interface)
```typescript
interface DivisionalData {
  district: string;
  upazila: string;
}
```

### `SearchResult` (interface)
```typescript
interface SearchResult {
  name: string;
  type: "division" | "district" | "upazila" | "thana";
  district?: string;
  division?: string;
}
```

### `SuggestOptions` and `SuggestResult` (interfaces)
```typescript
interface SuggestOptions {
  within?: { division?: string; district?: string };
  types?: ("division" | "district" | "upazila" | "thana")[];
  limit?: number;
}

interface SuggestResult {
  type: "division" | "district" | "upazila" | "thana";
  name: string;
  nameBn?: string;
  path: { division: string; district?: string; upazila?: string; thana?: string };
  label: string;
  labelBn?: string;
  score: number;
}
```

---

## Raw Data Exports

```typescript
import { upazilaData, thanaData } from '@bangladeshi/bangladesh-address';

// upazilaData: all 496 upazila objects
// thanaData: all 29 thana objects
```

These two are the data of the package itself, not copies. Do not change them.

---

## Data Files

Plain JSON files inside the package at `build/json/`. There are no functions for postal codes, city corporations, coordinates, population or the change history yet; read the files.

```javascript
const postal = require('@bangladeshi/bangladesh-address/build/json/bd-postal.json');
```

The same files can be fetched without installing anything, from `https://cdn.jsdelivr.net/npm/@bangladeshi/bangladesh-address/build/json/<file>`.

One record from each file:

```javascript
// bd-division.json (8 records)
{ name: "Barisal", nameBn: "বরিশাল" }

// bd-district.json (64 records)
{ name: "Bagerhat", division: "Khulna", nameBn: "বাগেরহাট" }

// bd-upazila.json (496 records)
{ upazila: "Amtali", upazilaBn: "আমতলী", district: "Barguna", division: "Barisal" }

// bd-thana.json (29 records)
{ thana: "Kotwali", thanaBn: "কোতোয়ালী", district: "Dhaka", division: "Dhaka", type: "thana" }

// bd-city-corporation.json (12 records)
{ name: "Barishal City Corporation", district: "Barisal", division: "Barisal", bbsCode: "BD10065000" }

// bd-geo.json: { divisions: [...], districts: [...], upazilas: [...] }
{ name: "Barisal", bbsCode: "BD10", lat: 22.39284, lng: 90.40639 }
{ name: "Bagerhat", division: "Khulna", bbsCode: "BD4001", lat: 22.32885, lng: 89.74397 }
{ upazila: "Amtali", district: "Barguna", division: "Barisal", bbsCode: "BD10040009", lat: 22.1465, lng: 90.27004 }

// bd-population.json (72 records; `code` is the bbsCode in bd-geo.json)
{ code: "BD10", level: "division", year: 2022, total: 8110723, female: 4243339, male: 3867384 }

// bd-postal.json (1,349 records)
{ postcode: "1000", postOffice: "Dhaka GPO", thana: "Palton", district: "Dhaka", division: "Dhaka" }

// bd-changes.json (2 records so far; since 3.2.0)
{ date: "2026-05-18", type: "created", level: "upazila", name: "Mokamtola", district: "Bogra", from: ["Shibganj"], source: { type: "gazette", title: "Bangladesh Gazette, Extraordinary, 12 August 2026", url: "https://www.dpp.gov.bd/upload_file/gazettes/62632_37900.pdf" }, addedIn: "3.0.0" }
```

Notes:

- `bd-geo.json` has a code and coordinates for 495 of the 496 upazilas.
- City corporation names use the current official spelling of the source (`Barishal`, `Cumilla`), while their `district` and `division` use the spelling of the data.
- In `bd-postal.json`, `thana` is the postal thana from the source. It is not always one of the 29 thanas of this package.
- `bd-changes.json` records how the administrative units changed, each change with its official source. `type` is `created`, `renamed`, `split` or `upgraded`, and `source.type` is `gazette` or `official-list`. `date`, `district`, `division`, `from` and `addedIn` are optional; a record with a gazette always has a `date`. `addedIn` is the version of this package whose data first has the change, not the version in which the record was written. The file is not a complete history: the changes that are not recorded yet are listed in [issue #58](https://github.com/rajuAhmed1705/bangladesh-address/issues/58).
- How to load the files with `import`, and where the data comes from, is in the [README](https://github.com/rajuAhmed1705/bangladesh-address#data-files).
