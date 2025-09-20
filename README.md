# Airbyte ETL - NY Holidays (2015-2026)

## Project Overview

This project extracts, transforms, and loads (ETL) official holiday data for New York State from 2015 to 2026 using Airbyte, and loads it into a MySQL database.

## Tools Used
- **Airbyte**: Open-source ETL tool for data integration.
- **MySQL**: Target database for storing the data.
- **NagerAPI**: Public API used to fetch New York holidays data.

## Workflow
1. Set up the data source (NagerAPI for NY holidays).
2. Configure Airbyte to connect to the data source.
3. Set up the destination (MySQL) and connect it to Airbyte.
4. Schedule ETL jobs to fetch data from 2015 to 2026.
5. Verify that the data is loaded successfully into the database.

## Notes
- The project covers all official NY holidays from 2015 to 2026.
- You can adjust the time range or data source as needed.
- If you face any issues with connection or operation, check your Airbyte and MySQL connection settings.
# Airbyte-ETL