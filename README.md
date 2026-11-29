# ARCSOM Commissioning

Field application for executing commissioning test scripts (FAT, SAT, L1–L5) stored as Excel files in
SharePoint / OneDrive. After Microsoft sign-in the application reads the test script from the Excel and writes
each result (Passed, comment, executed by, execution date) directly into the workbook cells via Microsoft Graph,
with an offline queue and a read-before-write conflict check.

This repository contains only the application itself: no test scripts, results or other project data.
