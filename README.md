# Florida College Admissions Profiles

A single-page, sortable reference of average GPA, SAT, ACT and acceptance rates for
all 12 Florida public universities and 18 private institutions.

Everything lives in `index.html`. No build step, no dependencies, no external assets.
Open it locally or serve it from any static host.

## Updating the data

All figures live in the `DATA` array inside the `<script>` block near the bottom of
`index.html`. Each school is one object:

```js
{school:"University of Florida", city:"Gainesville", type:"public",
 gpa:"3.90",        // what the table displays
 gpaQ:"unweighted, enrolled",   // the small grey qualifier line underneath
 gpaS:3.90,         // the value used for sorting (null if not published)
 sat:"1330 to 1490", satQ:"enrolled, median 1410", satS:1410,
 act:"29 to 33", actS:31,
 acc:"20.3%", accS:20.3,
 year:"Fall 2025"}
```

Set the display field to `null` for anything a school does not publish and the table
will render "not published" and sort it to the bottom.

## Data currency

Figures reflect the most recent entering class each institution has published, which
ranges from Fall 2023 to Fall 2026. Schools typically release a new Common Data Set in
the summer, so this is worth a refresh each August.

## Sources

Institutional Common Data Sets, official admissions and class-profile pages, Florida
Board of Governors accountability plans, and NCES IPEDS College Navigator.

---

Prepared by Santagata Consulting LLC
