# API Reference

Complete documentation for all functions in `@bangladeshi/bangladesh-address`.

## Division Functions

### `allDivision()`
Get all division names in Bangladesh.

```typescript
allDivision(): string[]
// Returns: ['Dhaka', 'Chattogram', 'Mymensingh', 'Khulna', 'Rajshahi', 'Rangpur', 'Sylhet', 'Barisal']
```

### `divisionalDataOf(division)`
Get all districts and upazilas for a division.

```typescript
divisionalDataOf(division: DivisionName): DivisionalData[]
// Returns: Array of { district, upazila } objects
```

### `isValidDivision(name)`
Check if a name is a valid division.

```typescript
isValidDivision(name: string): boolean
// Example: isValidDivision('Dhaka') // true
// Example: isValidDivision('Invalid') // false
```

---

## District Functions

### `districtsOf(division)`
Get all district names for a division.

```typescript
districtsOf(division: DivisionName): string[]
// Example: districtsOf(DivisionName.Dhaka) // ['Dhaka', 'Gazipur', 'Tangail', ...]
```

### `allDistricts()`
Get all 64 district names in Bangladesh.

```typescript
allDistricts(): string[]
// Returns: Array of all 64 district names
```

### `isValidDistrict(name)`
Check if a name is a valid district.

```typescript
isValidDistrict(name: string): boolean
// Example: isValidDistrict('Dhaka') // true
// Example: isValidDistrict('Savar') // false (Savar is an upazila)
```

### `getDivisionOfDistrict(district)`
Reverse lookup: get the division for a district.

```typescript
getDivisionOfDistrict(district: string): string | undefined
// Example: getDivisionOfDistrict('Tangail') // 'Dhaka'
```

---

## Upazila Functions

### `upazilasOf(district)`
Get all upazila objects for a district.

```typescript
upazilasOf(district: string): Upazila[]
// Returns: Array of { upazila, district, division } objects
```

### `upazilaNamesOf(district)`
Get all upazila names (strings) for a district.

```typescript
upazilaNamesOf(district: string): string[]
// Example: upazilaNamesOf('Dhaka') // ['Dhamrai', 'Dohar', 'Keraniganj', ...]
```

### `allUpazila()`
Get all 495 upazila names.

```typescript
allUpazila(): string[]
// Returns: Array of all 495 upazila names
```

### `isUpazila(name, district?)`
Check if a location is an upazila.

```typescript
isUpazila(name: string, district?: string): boolean
// Example: isUpazila('Savar') // true
// Example: isUpazila('Gulshan') // false (Gulshan is a thana)
```

### `getUpazila(name, district?)`
Get full upazila object by name.

```typescript
getUpazila(name: string, district?: string): Upazila | undefined
// Example: getUpazila('Savar') // { upazila: 'Savar', district: 'Dhaka', division: 'Dhaka' }
```

### `getDistrictOfUpazila(upazila, division?)`
Reverse lookup: get the district for an upazila.

```typescript
getDistrictOfUpazila(upazila: string, division?: string): string | undefined
// Example: getDistrictOfUpazila('Savar') // 'Dhaka'
```

### `upazilasOfDivision(division)`
Get all upazila objects for a division.

```typescript
upazilasOfDivision(division: string): Upazila[]
// Returns: Array of upazila objects in the division
```

### `upazilaNamesOfDivision(division)`
Get all upazila names (strings) for a division.

```typescript
upazilaNamesOfDivision(division: string): string[]
// Returns: Array of upazila names in the division
```

---

## Thana Functions

### `allThana()`
Get all 26 metropolitan thana objects.

```typescript
allThana(): Thana[]
// Returns: Array of { thana, district, division, type } objects
```

### `allThanaNames()`
Get all 26 thana names.

```typescript
allThanaNames(): string[]
// Returns: ['Kotwali', 'Mohammadpur', 'Lalbagh', ...]
```

### `thanasOf(district)`
Get thana objects for a district.

```typescript
thanasOf(district: string): Thana[]
// Example: thanasOf('Dhaka') // Array of 15 thana objects
```

### `thanaNamesOf(district)`
Get thana names (strings) for a district.

```typescript
thanaNamesOf(district: string): string[]
// Example: thanaNamesOf('Dhaka') // ['Kotwali', 'Mohammadpur', ...]
```

### `isThana(name, district?)`
Check if a location is a metropolitan thana.

```typescript
isThana(name: string, district?: string): boolean
// Example: isThana('Gulshan') // true
// Example: isThana('Savar') // false
// Example: isThana('Kotwali', 'Dhaka') // true (disambiguate)
```

### `getThana(name, district?)`
Get full thana object by name.

```typescript
getThana(name: string, district?: string): Thana | undefined
// Example: getThana('Gulshan') // { thana: 'Gulshan', district: 'Dhaka', division: 'Dhaka', type: 'thana' }
```

---

## Search Functions

### `searchLocations(query)`
Search across all locations (divisions, districts, upazilas, thanas).

```typescript
searchLocations(query: string): SearchResult[]
// Example: searchLocations('pur')
// Returns: [
//   { name: 'Rangpur', type: 'division' },
//   { name: 'Rangpur', type: 'district', division: 'Rangpur' },
//   { name: 'Mirpur', type: 'thana', district: 'Dhaka', division: 'Dhaka' },
//   ...
// ]
```

---

## Types

### `DivisionName` (enum)
```typescript
enum DivisionName {
  Dhaka = 'Dhaka',
  Chattogram = 'Chattogram',
  Mymensingh = 'Mymensingh',
  Khulna = 'Khulna',
  Rajshahi = 'Rajshahi',
  Rangpur = 'Rangpur',
  Sylhet = 'Sylhet',
  Barisal = 'Barisal'
}
```

### `Upazila` (interface)
```typescript
interface Upazila {
  upazila: string;
  district: string;
  division: string;
}
```

### `Thana` (interface)
```typescript
interface Thana {
  thana: string;
  district: string;
  division: string;
  type: 'thana';
}
```

### `SearchResult` (interface)
```typescript
interface SearchResult {
  name: string;
  type: 'division' | 'district' | 'upazila' | 'thana';
  district?: string;
  division?: string;
}
```

### `DistrictName` (type)
A union type of all 64 district names for compile-time validation.

```typescript
type DistrictName = 'Dhaka' | 'Chattogram' | 'Khulna' | ... // 64 districts
```

---

## Raw Data Exports

For advanced use cases, raw JSON data is also exported:

```typescript
import { upazilaData, thanaData } from '@bangladeshi/bangladesh-address';

// upazilaData: Array of all 495 upazila objects
// thanaData: Array of all 26 thana objects
```
