# SatChat Live

Phone-first UI for FAT/SAT test-script Excels stored in SharePoint / OneDrive.
After a Microsoft sign-in the page reads the test script from the Excel and writes each
verdict, comment, "executed by" and date straight into the workbook cells via Microsoft Graph,
with an offline queue and a read-before-write conflict check.

This repository contains only the page itself: no test scripts, results or other project data.
