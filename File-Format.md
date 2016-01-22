File Format
-----------

For the most part the data files are in the form of 'tab delimited' text files, using the
UTF8 character set. This choice was made, since it makes it easier to open and edit the
data files in spreadsheet applications and other applications, without needing to build
any special parsers. The choice of UTF8 allows for broad selection of characters in the
unicode range, while recognising in the general case the 


Fields & their Definitions
--------------------------

### General

   - frequency: specific frequency
   - lower_frequency: lower frequency in a frequency band
   - upper_frequency: upper frequency in a frequency band 
   
### Frequency Allocation Tables

   - region: ITU region (ISO2 format, plus ITU1, ITU2, ITU3)
   - sub-table: certain regions, such as the US, split their tables into 'sub-tables'
   - lower_frequency: as described above
   - upper_frequency: as described above   
   - service: service name as defined in the ITU handbook. An entry with a dash (-) describes the band in general
   - footnotes: footnotes describing service or band
   
### Frequency Allocation Footnotes
   