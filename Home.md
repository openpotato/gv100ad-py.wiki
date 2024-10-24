The [List of Municipalities (GV-ISys)](https://www.destatis.de/EN/Themes/Countries-Regions/Regional-Statistics/OnlineListMunicipalities/_inhalt.html) from [Destatis](https://www.destatis.de/) (Federal Statistical Office of Germany) lists every politically independent municipality in Germany, including variables such as:

+ Official regional code (ARS) and official municipality code (AGS)
+ Municipality name
+ Postal code of the administrative centre of the municipality (or city)
+ Area (km²)
+ Number of inhabitants (total/male/female)
+ Settlement structure categories, such as spatial planning regions or degree of urbanisation.

The **GV100DA file** is a text file which containing a regional breakdown with data on all regional administrative units in Germany (Federal States, administrative regions, administrative districts, associations of municipalities, and municipalities).

This Python library is able to parse GV100AD text files and make their content easily accessible.

## Installation

**gv100ad-py** is available on [PiPy](https://pypi.org/), and installation via [pip](https://pip.pypa.io/) is the recommended way to install:

```
pip install gv100ad-py
```

## Example for reading

This example opens a GV100AD file, iterates through all records and prints all municipalities of Rhineland-Palatinate (Rheinland-Pfalz):

``` python
from gv100ad import *

# Path to the GV100AD file, please adjust.
file_path = "GV100AD_31082024.txt"

# Prints all available attributes of a Municipality object.
def print_municipality_attributes(municipality):
    print(f"Name: {municipality.name}")
    print(f"Regional Code: {municipality.regional_code}")
    print(f"Association: {municipality.association}")
    print(f"Type: {municipality.type}")
    print(f"Area: {municipality.area}")
    print(f"Inhabitants: {municipality.inhabitants}")
    print(f"Inhabitants Male: {municipality.inhabitants_male}")
    print(f"Postal Code: {municipality.postal_code}")
    print(f"Multiple Postal Codes: {municipality.multiple_postal_codes}")
    print(f"Tax Office District: {municipality.tax_office_district}")
    print(f"Higher Regional Court District: {municipality.higher_regional_court_district}")
    print(f"Regional Court District: {municipality.regional_court_district}")
    print(f"Local Court District: {municipality.local_court_district}")
    print(f"Employment Agency District: {municipality.employment_agency_district}")
    print(f"Timestamp: {municipality.timestamp}")
    print()

# Opens the GV100AD file, iterates through all records and prints the attributes only for
# municipalities of Rhineland-Palatinate
with open(file_path, 'r', encoding="utf8") as f:
    gv_reader = GV100ADReader(f)

    for record in gv_reader.read():
        if isinstance(record, Municipality) and (record.regional_code.startswith("07")):
            print_municipality_attributes(record)
```

## Example for async reading

This example opens a GV100AD file, iterates through all records and prints all municipalities of Rhineland-Palatinate (Rheinland-Pfalz) asynchronously:

``` python
import asyncio, aiofiles
from gv100ad import *

# Path to the GV100AD file, please adjust.
file_path = "GV100AD_31082024.txt"

# Prints all available attributes of a Municipality object.
def print_municipality_attributes(municipality):
    print(f"Name: {municipality.name}")
    print(f"Regional Code: {municipality.regional_code}")
    print(f"Association: {municipality.association}")
    print(f"Type: {municipality.type}")
    print(f"Area: {municipality.area}")
    print(f"Inhabitants: {municipality.inhabitants}")
    print(f"Inhabitants Male: {municipality.inhabitants_male}")
    print(f"Postal Code: {municipality.postal_code}")
    print(f"Multiple Postal Codes: {municipality.multiple_postal_codes}")
    print(f"Tax Office District: {municipality.tax_office_district}")
    print(f"Higher Regional Court District: {municipality.higher_regional_court_district}")
    print(f"Regional Court District: {municipality.regional_court_district}")
    print(f"Local Court District: {municipality.local_court_district}")
    print(f"Employment Agency District: {municipality.employment_agency_district}")
    print(f"Timestamp: {municipality.timestamp}")
    print()

# Asynchronously opens the GV100AD file, iterates through all records and prints the attributes only for
# municipalities of Rhineland-Palatinate
async def process_municipalities(file_path):
    async with aiofiles.open(file_path, 'r', encoding="utf8") as f:
        gv_reader = GV100ADReader(f)
        
        async for record in gv_reader.read_async():
            if isinstance(record, Municipality) and record.regional_code.startswith("07"):
                print_municipality_attributes(record)

# Main entry point
async def main():
    await process_municipalities(file_path)

# Runs the async main function
if __name__ == "__main__":
    asyncio.run(main())
```
