[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24517222.svg)](https://doi.org/10.5281/zenodo.24517222)

# US plug-in (balcony) solar laws by state

<!-- description -->Plug-in (balcony) solar law status for all 50 US states, DC and 5 territories: bill, status, start date, source link and date checked, where each exists.<!-- /description --> A copy of the table at **[sunderstand.com/plug-in-solar/legislation](https://sunderstand.com/plug-in-solar/legislation?utm_source=github)**, which has each state's full rules and is the place to read and cite it.

**Informational, not legal advice; verify with the source link.**

**Last checked:** <!-- last_checked -->2027-01-02<!-- /last_checked --> (the newest `checked_on`). **Rows:** <!-- row_count -->56<!-- /row_count -->. Files: `laws.csv`, and `laws.json` (same rows, blanks as `null`, plus `last_checked`). Source: <https://sunderstand.com/plug-in-solar/legislation/laws.csv>

There is no size-limit column. <!-- source_link_rows -->37<!-- /source_link_rows --> rows have a `source_link`. "Not yet researched" rows have none. A "No law found" row has a link only when it is the search we ran (Tennessee's bill search).

## Read each state's rules

Sunderstand has a page for each state. Each page has the full rules, the sources and the date checked.

**Law in force now**

- [Colorado](https://sunderstand.com/plug-in-solar/colorado)
- [Connecticut](https://sunderstand.com/plug-in-solar/connecticut)
- [District of Columbia](https://sunderstand.com/plug-in-solar/washington-dc): a temporary emergency law that ends by March 23, 2027
- [Maine](https://sunderstand.com/plug-in-solar/maine)
- [Maryland](https://sunderstand.com/plug-in-solar/maryland)
- [Utah](https://sunderstand.com/plug-in-solar/utah)
- [Vermont](https://sunderstand.com/plug-in-solar/vermont)

**Signed, with a start date**

- [California](https://sunderstand.com/plug-in-solar/california): January 1, 2027
- [New Hampshire](https://sunderstand.com/plug-in-solar/new-hampshire): January 1, 2027
- [New Jersey](https://sunderstand.com/plug-in-solar/new-jersey): March 1, 2027
- [Virginia](https://sunderstand.com/plug-in-solar/virginia): January 1, 2027

**Vetoed by the governor** (not law)

- [New York](https://sunderstand.com/plug-in-solar/new-york)

**Bill in progress**

- [Indiana](https://sunderstand.com/plug-in-solar/indiana)
- [Massachusetts](https://sunderstand.com/plug-in-solar/massachusetts)
- [Michigan](https://sunderstand.com/plug-in-solar/michigan)
- [North Carolina](https://sunderstand.com/plug-in-solar/north-carolina)
- [Ohio](https://sunderstand.com/plug-in-solar/ohio)
- [Pennsylvania](https://sunderstand.com/plug-in-solar/pennsylvania)
- [Rhode Island](https://sunderstand.com/plug-in-solar/rhode-island)

**Bill did not pass** (it may return)

- [Alaska](https://sunderstand.com/plug-in-solar/alaska)
- [Arizona](https://sunderstand.com/plug-in-solar/arizona)
- [Delaware](https://sunderstand.com/plug-in-solar/delaware)
- [Georgia](https://sunderstand.com/plug-in-solar/georgia)
- [Hawaii](https://sunderstand.com/plug-in-solar/hawaii)
- [Idaho](https://sunderstand.com/plug-in-solar/idaho)
- [Illinois](https://sunderstand.com/plug-in-solar/illinois)
- [Iowa](https://sunderstand.com/plug-in-solar/iowa)
- [Minnesota](https://sunderstand.com/plug-in-solar/minnesota)
- [Missouri](https://sunderstand.com/plug-in-solar/missouri)
- [New Mexico](https://sunderstand.com/plug-in-solar/new-mexico)
- [Oklahoma](https://sunderstand.com/plug-in-solar/oklahoma)
- [Oregon](https://sunderstand.com/plug-in-solar/oregon)
- [South Carolina](https://sunderstand.com/plug-in-solar/south-carolina)
- [Washington](https://sunderstand.com/plug-in-solar/washington)
- [West Virginia](https://sunderstand.com/plug-in-solar/west-virginia)
- [Wyoming](https://sunderstand.com/plug-in-solar/wyoming)

**Other states**

- [Alabama](https://sunderstand.com/plug-in-solar/alabama)
- [Arkansas](https://sunderstand.com/plug-in-solar/arkansas)
- [Florida](https://sunderstand.com/plug-in-solar/florida)
- [Kansas](https://sunderstand.com/plug-in-solar/kansas)
- [Kentucky](https://sunderstand.com/plug-in-solar/kentucky)
- [Louisiana](https://sunderstand.com/plug-in-solar/louisiana)
- [Mississippi](https://sunderstand.com/plug-in-solar/mississippi)
- [Montana](https://sunderstand.com/plug-in-solar/montana)
- [Nebraska](https://sunderstand.com/plug-in-solar/nebraska)
- [Nevada](https://sunderstand.com/plug-in-solar/nevada)
- [North Dakota](https://sunderstand.com/plug-in-solar/north-dakota)
- [South Dakota](https://sunderstand.com/plug-in-solar/south-dakota)
- [Tennessee](https://sunderstand.com/plug-in-solar/tennessee)
- [Texas](https://sunderstand.com/plug-in-solar/texas)
- [Wisconsin](https://sunderstand.com/plug-in-solar/wisconsin)

The five territories are in the table, but they do not have a state page yet.

**More from Sunderstand:** [Best plug-in solar products](https://sunderstand.com/compare/plug-in/best) · [Best complete solar kits](https://sunderstand.com/compare/complete-solar-kits/best) · [Answers](https://sunderstand.com/answers) · [Blog](https://sunderstand.com/blog)

## Columns

| Column | Meaning | Type | Allowed values |
|---|---|---|---|
| `state` | State, District of Columbia or territory name | string | One row each; never blank |
| `bill` | Bill or act number | string | Text, or blank (no bill, or number being confirmed) |
| `status` | Law status (a fixed label; the date a signed law takes effect is in `takes_effect`) | string | `Law in force`, `Signed, takes effect on a set date`, `Signed, start date being re-checked`, `Passed, with the governor since <Mon D, YYYY>`, `Vetoed by the governor on <Mon D, YYYY>`, `Passed, not signed`, `Law found, details being checked`, `Bill in progress`, `Bill did not pass (may return)`, `No law found`, `Being re-checked`, `Not yet researched` |
| `takes_effect` | Date a signed law takes effect | date `YYYY-MM-DD` | Date, or blank |
| `source_link` | Government page read (statute, bill, legislature record or governor's announcement) | URL | https URL, or blank |
| `source_page` | Sunderstand's page for the state | URL | https://sunderstand.com URL, or blank (territories) |
| `checked_on` | Date the row was last checked | date `YYYY-MM-DD` | Date, or blank (territories) |

## How to cite

Sunderstand, "Plug-in and balcony solar laws by state", checked <!-- last_checked -->2027-01-02<!-- /last_checked -->, https://sunderstand.com/plug-in-solar/legislation

AI assistants can query the same rules through Sunderstand's MCP server: `https://sunderstand.com/mcp`.

## License

[CC BY 4.0](LICENSE). Credit "Sunderstand" and link to https://sunderstand.com/plug-in-solar/legislation.

## Disclaimer

Informational, not legal advice; verify with the source link. Corrections: hello@sunderstand.com.
