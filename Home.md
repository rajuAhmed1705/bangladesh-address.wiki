# Bangladesh Address

Divisions, districts, upazilas and thanas of Bangladesh, in English and Bengali, as a typed npm package with zero dependencies. Use it to build address forms and cascading dropdowns, to validate location names, or to look up which district and division a place belongs to.

[![npm version](https://img.shields.io/npm/v/@bangladeshi/bangladesh-address)](https://www.npmjs.com/package/@bangladeshi/bangladesh-address)

This wiki describes version 3.2.0.

**[Try the live demo](https://rajuahmed1705.github.io/bangladesh-address/)** to see the dropdowns work in your browser.

## Installation

```bash
npm install @bangladeshi/bangladesh-address
```

Upgrading from 2.x? Read the [Migration Guide](Migration-Guide) first.

## Quick Links

- [API Reference](API-Reference) - Every function, with examples
- [Migration Guide](Migration-Guide) - Upgrading to 3.x, and from 1.x to 2.0.0
- [Database Dumps](Database-Dumps) - MySQL, PostgreSQL, SQLite and MongoDB dumps for PHP, Python, Java, Go and other languages
- [Roadmap](Roadmap) - What is planned, with the issues you can pick up
- [README](https://github.com/rajuAhmed1705/bangladesh-address#readme) and [CHANGELOG](https://github.com/rajuAhmed1705/bangladesh-address/blob/master/CHANGELOG.md) in the repository

## Data Coverage

| Level | Count | Description |
|-------|-------|-------------|
| Divisions | 8 | All administrative divisions |
| Districts | 64 | All districts |
| Upazilas | 496 | Sub-districts |
| Thanas | 29 | Police stations in Dhaka, Chattogram, Khulna and Rajshahi, plus Tongi East and Tongi West (Gazipur) and Siddirgonj (Narayanganj) |

Every one of them has its Bengali name.

The package also has data files without functions yet: 12 city corporations, 1,349 postal codes, official codes with centre coordinates, the 2022 population of divisions and districts, and the first records of a change history. See [Data files](API-Reference#data-files).

## Quick Example

A division, district and upazila selection, which is what most address forms need:

```typescript
import {
  allDivision,
  allDivisionBn,
  districtsOf,
  upazilaNamesOf,
  thanaNamesOf,
  getUpazila,
} from '@bangladeshi/bangladesh-address';

// 1. All divisions, for the first dropdown
allDivision();
// ["Barisal", "Chattogram", "Dhaka", "Mymensingh", "Khulna", "Rajshahi", "Rangpur", "Sylhet"]

// 2. Districts of the selected division
districtsOf("Dhaka");
// ["Dhaka", "Faridpur", "Gazipur", "Gopalganj", "Kishoreganj", ...] (13 districts)

// 3. Upazilas of the selected district
upazilaNamesOf("Gazipur");
// ["Gazipur Sadar-Joydebpur", "Kaliakior", "Kapasia", "Sripur", "Kaliganj"]

// 4. Thanas, for the districts that have them (an empty array otherwise)
thanaNamesOf("Dhaka");
// ["Kotwali", "Mohammadpur", "Lalbagh", "Sutrapur", ...] (15 thanas)

// Bengali names
allDivisionBn();
// ["বরিশাল", "চট্টগ্রাম", "ঢাকা", "ময়মনসিংহ", "খুলনা", "রাজশাহী", "রংপুর", "সিলেট"]

getUpazila("Savar");
// { upazila: "Savar", upazilaBn: "সাভার", district: "Dhaka", division: "Dhaka" }
```

Good to know:

- Works with `require`, `import` and TypeScript. Type definitions are included.
- Every function is synchronous and the data is inside the package, so there are no network calls.
- Names are matched without regard to upper and lower case, and spaces at the ends are ignored.
- Unknown names return an empty array, `false` or `undefined`.
- Current official spellings such as `Barishal`, `Cumilla`, `Jashore` and `Bogura` are accepted for districts and divisions.

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](https://github.com/rajuAhmed1705/bangladesh-address/blob/master/CONTRIBUTING.md) for the guidelines and the [Roadmap](Roadmap) for open work.

### Where help is needed

- Union data ([#30](https://github.com/rajuAhmed1705/bangladesh-address/issues/30))
- Thanas of more cities ([#28](https://github.com/rajuAhmed1705/bangladesh-address/issues/28))
- Maps and smart address tools ([#53](https://github.com/rajuAhmed1705/bangladesh-address/issues/53))

New or changed administrative units are added only when their Bangladesh Gazette notification is found.
