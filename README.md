# CISA Known Exploited Vulnerabilities

A small report I made for the Git and GitHub assignment.

I took the CISA Known Exploited Vulnerabilities catalog, cleaned it down to the columns I needed, and built one page from it: how many vulnerabilities get added each year, and which vendors appear the most.

## Files

- `data/kev_vulnerabilities.csv` the dataset
- `dashboard/kev-dashboard.png` the report page as an image
- `dashboard/kev-dashboard.pdf` the same page as a PDF
- `analysis.md` short write-up of what the numbers say

## The data

Source: CISA Known Exploited Vulnerabilities catalog
https://www.cisa.gov/known-exploited-vulnerabilities-catalog

Downloaded 17 December 2026, 1,853 rows.

The catalog lists vulnerabilities that CISA has confirmed were exploited in the wild. Each row has the CVE, the vendor and the product, the date it was added to the catalog, the date CISA requires it to be fixed, whether it has been used in ransomware, and the weakness type (CWE).

I removed the long description and remediation text columns and kept only the fields used in the report. Rows are sorted by date added, oldest first.

## The report

One page: three cards at the top (total entries, vendors affected, ransomware use), a line chart of vulnerabilities added per year, and a bar chart of the eight vendors with the most entries.

Exported as an image and a PDF.

## Note

2021 and 2026 are partial years. The catalog started in November 2021, and 2026 is still running.
