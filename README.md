# Country State Data

A simple TypeScript library providing structured country and state data with comprehensive information including country codes, regions, and administrative subdivisions.

## Features

- 🌍 Complete country information (ISO codes, regions, subregions)
- 🏛️ Capital cities
- 🗺️ State/province data with codes and subdivisions
- 📦 Fully typed with TypeScript
- 🚀 Zero dependencies

## Installation

```bash
npm install country-state-data
```

## File Structure

```
src/
├── types.ts    # TypeScript interfaces
└── data.ts     # Country and state data
```

## Usage

### Basic Import

```typescript
import { countries } from './data';
import { Country, State } from './types';
```

### Get All Countries

```typescript
import { countries } from './data';

console.log(countries);
// Returns array of all countries with their states
```

### Find a Specific Country

```typescript
import { countries } from './data';

// By country code (ISO 3166-1 alpha-2)
const usa = countries.find(c => c.code2 === 'US');

// By country name
const vietnam = countries.find(c => c.name === 'Vietnam');

console.log(usa?.capital); // "Washington, D.C."
console.log(vietnam?.region); // "Asia"
```

### Get Country States

```typescript
import { countries } from './data';

const usa = countries.find(c => c.code2 === 'US');

if (usa) {
    console.log(usa.states);
    // [
    //   { code: 'AL', name: 'Alabama', subdivision: null },
    //   { code: 'AK', name: 'Alaska', subdivision: null },
    //   ...
    // ]
}
```

### Filter by Region

```typescript
import { countries } from './data';

// Get all Asian countries
const asianCountries = countries.filter(c => c.region === 'Asia');

// Get all European countries
const europeanCountries = countries.filter(c => c.region === 'Europe');

console.log(asianCountries.map(c => c.name));
```

### Filter by Subregion

```typescript
import { countries } from './data';

// Get Southeast Asian countries
const southeastAsia = countries.filter(c => c.subregion === 'South-eastern Asia');

console.log(southeastAsia.map(c => ({ name: c.name, capital: c.capital })));
```

### Working with States

```typescript
import { countries } from './data';

const country = countries.find(c => c.code2 === 'US');

if (country) {
    // Find a specific state
    const california = country.states.find(s => s.code === 'CA');
    console.log(california?.name); // "California"

    // Get all state names
    const stateNames = country.states.map(s => s.name);
    
    // Filter states with subdivisions
    const withSubdivisions = country.states.filter(s => s.subdivision !== null);
}
```

### Type-Safe Helper Functions

```typescript
import { countries } from './data';
import { Country, State } from './types';

// Helper: Get country by code
function getCountryByCode(code: string): Country | undefined {
    return countries.find(c => 
        c.code2 === code.toUpperCase() || 
        c.code3 === code.toUpperCase()
    );
}

// Helper: Get all states from a country
function getStatesByCountry(countryCode: string): State[] {
    const country = getCountryByCode(countryCode);
    return country?.states || [];
}

// Helper: Search countries by name
function searchCountries(query: string): Country[] {
    return countries.filter(c => 
        c.name.toLowerCase().includes(query.toLowerCase())
    );
}

// Usage
const vietnam = getCountryByCode('VN');
const usStates = getStatesByCountry('US');
const results = searchCountries('united');
```

## Data Structure

### Country Interface

```typescript
interface Country {
    code2: string;        // ISO 3166-1 alpha-2 code (e.g., "US")
    code3: string;        // ISO 3166-1 alpha-3 code (e.g., "USA")
    name: string;         // Country name
    capital: string;      // Capital city
    region: string;       // Geographic region (e.g., "Asia", "Europe")
    subregion: string;    // Geographic subregion (e.g., "South-eastern Asia")
    states: State[];      // Array of states/provinces
}
```

### State Interface

```typescript
interface State {
    code: string;                        // State/province code
    name: string;                        // State/province name
    subdivision: string | string[] | null; // Administrative subdivisions (if any)
}
```

## Example Data

```typescript
{
    code2: "VN",
    code3: "VNM",
    name: "Vietnam",
    capital: "Hanoi",
    region: "Asia",
    subregion: "South-eastern Asia",
    states: [
        {
            code: "SG",
            name: "Ho Chi Minh City",
            subdivision: null
        },
        {
            code: "HN",
            name: "Hanoi",
            subdivision: null
        }
        // ... more states
    ]
}
```

## License

MIT

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.