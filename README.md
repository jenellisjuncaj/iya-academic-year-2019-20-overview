# Academic Year 2019–20 Enrollment Overview

USC Iovine and Young Academy. ACAD and IDSN courses. Uses supplied USC RNR section summaries for Fall 2019 (20193), Spring 2020 (20201), and Summer 2020 (20202).

## GitHub and Netlify setup

1. Extract the website ZIP.
2. Create a GitHub repository named `iya-academic-year-2019-20-overview`.
3. Upload this folder's contents, including `scripts/`, at the repository root. Upload extracted files, not the ZIP or an enclosing folder.
4. Commit the files.
5. In Netlify, import the GitHub repository. Use project name `iya-academic-year-2019-20`, if available.
6. Branch: `main`. Base directory: leave blank. Build command: `node build.cjs`. Publish directory: `.` (one period).
7. Deploy and open the published site. These build settings are already in netlify.toml.

No external packages, API calls, or credentials are required. The historical SIS data does not refresh automatically. For GitHub Pages, publish `main` from `/ (root)`; snapshot.js is already built.

## Verified figures

| Metric | Fall 2019 | Spring 2020 | Summer 2020 | Annual |
|---|---:|---:|---:|---:|
| Course enrollments | 857 | 930 | 226 | 2,013 |
| Student credit hours | 2,922 | 3,078 | 645 | 6,645 |
| Included sections | 37 | 48 | 13 | 98 |
| Section capacity | 977 | 1,359 | 294 | 2,630 |
| Available seats | 120 | 429 | 68 | 617 |
| Capacity utilization | 87.7% | 68.4% | 76.9% | 76.5% |

42 distinct program + course numbers. Program enrollments: ACAD 1,111 and IDSN 902. Program filtering updates KPIs, comparisons, chart, courses, section details and CSV exports. Source reconciliation covers all reports.

Course enrollments count section registrations, not unique students.

## Inclusion and source notes

CurEnr is enrollment. EstEnr is the section enrollment cap, as confirmed by Academic Program Management. SCH = enrollment × numeric fixed units. Variable or unknown units are not estimated. Available seats = sum(max(capacity − enrollment, 0)). Utilization uses combined enrollment / combined capacity.

Deduplicate each term + section number before applying exclusions. Exclude sections with blank enrollment and sections whose AssignedRoom or Note is marked Cancel. Keep non-cancelled sections with numeric zero enrollment, including the Spring 2020 unpublished zero-enrollment rows.

Fall: 74 report rows = 37 included sections + 20 excluded records + 17 duplicate rows.
Spring: 90 report rows = 48 included sections + 24 excluded records + 18 duplicate rows.
Summer: 51 report rows = 13 included sections + 19 excluded records + 19 duplicate rows.

Spring IDSN 590 source lines 85 and 86 have neither section identifiers nor enrollment. Both are excluded as source records, without inventing identifiers or inferring a duplicate section. Other identifiable sections are deduplicated by term and section number.

Spring ACAD 350 section 10212 is marked Cancel on one repeated row and has blank enrollment. The importer retains cancellation if either repeated row is marked Cancel. Conflicting course/count/unit values still stop import.

Pub=N alone is not cancellation. Unpublished, non-cancelled sections with numeric zero enrollment remain included, including Spring ACAD 178 section 10204 and ACAD 180 section 10203. A numeric single section-unit value is used as reported even when the course unit type is Variable. Ranges are not estimated.

The website uses all three supplied SIS reports, not a mixture of SIS and API snapshots. Original reports remain unchanged. Only normalized course/section values, provenance and audit notes are bundled; no student-level or instructor/contact details are included.

The source reports do not state an enrollment as-of date. The preparation timestamp is not an enrollment as-of date. Raw reports are not bundled. data.json contains normalized course/section values, source filenames, line numbers, file hashes, and exclusion reasons. Original source reports are unchanged.

## Update using corrected RNR reports

The importer accepts the same tab-delimited .xls export format. Place the extracted .xls reports for 20193, 20201 and 20202 in a local folder and run, from this website folder:

    node scripts/import-rnr.cjs "C:/path/to/report-folder"
    node build.cjs

The importer validates ACAD/IDSN scope, numeric values and conflicting duplicate counts. When Sect/Sess is blank, an explicit five-digit section ID with D/R in RoomNeeds is recovered with a correction note; session remains unknown. It removes repeated normalized section rows and applies the cancellation/missing-enrollment exclusions.

Upload the revised data.json and snapshot.js to GitHub to update the site. Avoid uploading private email files.

## Files

index.html, app.js and styles.css provide the dashboard. data.json contains normalized data. snapshot.js allows direct opening without a server. build.cjs rebuilds snapshot.js. scripts/import-rnr.cjs imports replacement reports. netlify.toml configures hosting.

Course and section CSV exports follow the search filter. “Not counted” means no included section for that course and term. All excludes are listed under Counting Rules & Data Notes.
