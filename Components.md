For some analysis, you may simply want to compare data between urban, suburban, and rural populations. For larger geographies, the Census Bureau supports this with "geographic component" tabulations.

For the American Community Survey, there are 18 components available. At this time, Census Reporter doesn't make any of the data available, except through our [Postgres database dump](http://censusreporter.tumblr.com/post/55886690087/using-census-data-in-postgresql). 

For the ACS, components are only offered at the state level and higher, and then only if there's a large enough population for that component to meet the statistical significance thresholds. For purposes of the table below, "states" include Washington, DC and Puerto Rico.

|component   |name           | availability               |
|------------|---------------|----------------------------|
00 | Not a component | all geographies
01 | Urban | US, Regions, Divisions and all “states”
43 | Rural | US, Regions, Divisions and all “states” except DC
A0 |  In metropolitan or micropolitan statistical area | US, Regions, Divisions and all “states”
C0 |  In metropolitan statistical area | US, Regions, Divisions and all “states”
C1 |  In metropolitan statistical area—in principal city | US, Regions, Divisions and all “states” (except VT not in 1-year)
C2 |  In metropolitan statistical area—not in principal city | US, Regions, Divisions and most “states”
H0 | Not in metropolitan statistical area | US, Regions, Divisions and most “states”
E0 |  In micropolitan statistical area | US, Regions, Divisions and most “states”
E1 | In micropolitan statistical area—in principal city | US, Regions, Divisions and most “states”
E2 | In micropolitan statistical area—not in principal city | US, Regions, Divisions and most “states”
G0 | Not in metropolitan or micropolitan statistical area | US, Regions, Divisions and most “states”
89 | American Indian Reservation and Trust Land—Federal | US
90 | American Indian Reservation and Trust Land—State | US (5-year only)
91 |  Oklahoma Tribal Statistical Area | US
92 |  Tribal Designated Statistical Area | US (3 and 5-year only)
93 | Alaska Native Village Statistical Area | US
94 | State Designated Tribal Statistical Area | US
95 |  Hawaiian Home Land | US (5-year only)
