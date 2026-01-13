# Dify 1.10.1 – Watercrawl Datasource Setup Fix

## Overview

This repository documents an issue and solution related to configuring Watercrawl as a datasource provider in Dify 1.10.1.

Initially, adding `langgenius/watercrawl_datasource` to  
/app/api/services/datasource_provider_service.py did not work.

However, after changing the entry to `watercrawl/watercrawl_datasource`,  
Watercrawl could be successfully configured on the "Sync from Website" page.

## Issue Description

Dify version: 1.10.1

Initial attempt:
langgenius/watercrawl_datasource  
→ No effect, Watercrawl did not appear or work properly.

Working configuration:
watercrawl/watercrawl_datasource  
→ Watercrawl was successfully set up and usable.

## Solution

Follow the steps below to apply the fix:

1. Download the ZIP file
2. Extract the ZIP file
3. Run the .bat file
4. A modified file will be generated as a .txt file

## Result

After applying this fix:
- Watercrawl appears correctly in the "Sync from Website" page
- Datasource setup works as expected

## Notes

- This fix is specific to Dify 1.10.1
- Make sure you have the required permissions to modify and execute files

## Disclaimer

This repository is provided for reference and troubleshooting purposes only.  
Use it at your own risk.
