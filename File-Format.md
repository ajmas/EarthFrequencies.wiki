This file format is very much a working draft, but should illustrate where we are trying to go with this. Any feedback and contributions are appreciated.

Typically, you'll find the following in any radio frequency allocation chart or document:

- The frequency blocks
- The frequency allocations
- ITU footnotes
- Regional footnotes

The choice of tab-delimited file for the data was inspired by the GTFS and the realisation that in to make open data easy, we need to use data formats that are easy to contribute to. This typically means something that can easily be exported by Excel or other data source with the minimal of coding. Making use of computer parseable data is relatively straightforward, while encouraging people who are not IT experts to make data open is another challenge.

**File: Manifest.txt**

This is takes the form of 'field: value' and is intended to act as high level description of the data.

- Region: two letter country code or itu/region-1, itu/region-2, itu/region-3 -- what about sub-regions?
- Year: Year the information corresponds to
- Website: Link to the official source for the data
- Official: true/false -- whether the data represents an official source or community provide interpretation
- Language: Two letter language code. While many countries default to using English for these documents, some countries prefer to use their own language. One such example is Brazil.

**File: frequency-bands.txt**

- column 1: Start frequency with unit
- column 2: End frequency with unit
- column 3: Footnotes

**File: allocations.txt**

The allocations should fall within the blocks defined in the frequency-blocks.txt file.

- column 1: Start frequency with unit
- column 2: End frequency with unit
- column 3: Service Category
- column 4: Primary/Secondary use
- column 5: Reference
- column 6: Description, optionally marked-up in HTML
- column 7: Government/Non-Government/Shared used
- column 8: Use
- column 9: Footnotes
- additional columns: these may exist and are defined by heading. For example used by EU: applications, european footnotes, standard, notes, ECC/ERC harmonisation measure

**File: footnotes.txt**

TODO

**File: acronyms.txt**

- column 1: acronym
- column 2: Definition