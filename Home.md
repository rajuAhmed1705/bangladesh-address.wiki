# Bangladesh Address

A TypeScript/JavaScript package providing complete data for Bangladesh's administrative divisions, districts, upazilas, and metropolitan thanas.

[![npm version](https://badge.fury.io/js/%40bangladeshi%2Fbangladesh-address.svg)](https://www.npmjs.com/package/@bangladeshi/bangladesh-address)

## Installation

```bash
npm install @bangladeshi/bangladesh-address
```

## Quick Links

- [Roadmap](Roadmap) - Future versions and planned features
- [API Reference](API-Reference) - Complete function documentation
- [Migration Guide](Migration-Guide) - Upgrading from v1.x to v2.0.0
- [Database Dumps](Database-Dumps) - SQL/NoSQL dumps for PHP, Python, Java, Go, etc.

## Data Coverage

| Level | Count | Description |
|-------|-------|-------------|
| Divisions | 8 | All administrative divisions |
| Districts | 64 | All districts |
| Upazilas | 495 | Updated July 2021 |
| Thanas | 26 | Metropolitan police stations |

## Quick Example

```typescript
import {
  allDivision,
  districtsOf,
  upazilasOf,
  DivisionName
} from '@bangladeshi/bangladesh-address';

// Get all divisions
allDivision(); // ['Dhaka', 'Chattogram', ...]

// Get districts in a division
districtsOf(DivisionName.Dhaka); // ['Dhaka', 'Gazipur', ...]

// Get upazilas in a district
upazilasOf('Dhaka'); // [{ upazila: 'Savar', district: 'Dhaka', division: 'Dhaka' }, ...]
```

## Contributing

We welcome contributions! See [CONTRIBUTING.md](https://github.com/rajuAhmed1705/bangladesh-address/blob/master/CONTRIBUTING.md) for guidelines.

### Priority Areas
- Union data (~4,500 unions)
- Bengali language support
- Postal codes
- Geographic coordinates
