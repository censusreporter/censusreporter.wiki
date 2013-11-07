As with age and sex, Census data of all types is reported by race. However, there are a small number of tables which tabulate answers to the Census question on race.

The primary tabulation of responses to the race question is the table **B02001**. However, **be warned**: Census data about race is complicated. While casual language and even much reporting proceeds as if each person had exactly one race, the Census Bureau allows each person to claim up to six races in any combination. Furthermore, "hispanic/latino" is not a race, but a characteristic tracked independently.

In many cases, reporters wish to treat 'hispanic' as a race-like category. In that case, use the **B03002** table. If your geography is included in the ACS 1-year and 3-year release, you may prefer to use the **C03002** table, which has the same data, but omits the columns detailing the race of hispanics. This table is not included in the ACS 5-year release. If you simply want the total of people who are Hispanic/Latino in a given geography, you can simplify further using the **B03003** table, which has three columns: total population, hispanic, and not-hispanic.

If you do not want or need to distinguish "hispanic/latino" as a race-like category, you can use the **B02001** table, which provides counts of people who selected only one race for each of the six choices, as well as a count of people who selected two or more races. In 2012, about 97% of the population were estimated to be of one race alone, and less than 0.2% were estimated to be of more than two races.

There are six tables summarizing the number of people claiming each of the six race choices. Each table has exactly one column.
* B02008 White Alone or in Combination With One or More Other Races
* B02009 Black or African American Alone or in Combination With One or More Other Races
* B02010 American Indian and Alaska Native Alone or in Combination With One or More Other Races
* B02011 Asian Alone or in Combination With One or More Other Races
* B02012 Native Hawaiian and Other Pacific Islander Alone or in Combination With One or More Other Races
* B02013 Some Other Race Alone or in Combination With One or More Other Races

Of course, a single person may be counted in more than one of these tables, so the sum of these for a given geography will almost certainly be more than the total estimated population for that geography. Do not make the mistake of adding them.

## Details
Finally, there are a number of "detailed" tables which can be used to find estimates of specialized populations and subgroups. However, because of sample size and privacy concerns, many of the detailed tables are only provided at the state and national level.

### B02003: Detailed Race
This table provides estimates for all possible combinations of the six race choices. It is only available at the national level.

### Subgroups: Choctaw and Chinese
When considering race, the Census Bureau treat "Black" and "White" as simple "yes/no" questions. However, for the other race options, respondents can be much more specific. The ACS question on race has specific checkboxes for "Chinese," "Japanese," "Guamian," "Samoan," and others, as well as a blank where respondents can enter a race which is not already listed when checking "Other Asian" or "Other Pacific Islander."

In the 2011 American Community Survey, [the Census Bureau changed the way these responses were reported](http://www.census.gov/acs/www/data_documentation/2011_data_product_changes/). Previously, there had been tables for each of "American Indian and Alaska Native," (AIAN) "Asian," and "Native Hawaiian and other Pacific Islander" (NHPI). The tables estimated the population for people of one of these races alone in many subgroupings. With the 2011 1-year data release, those tables were discontinued, replaced by three tables with the same name but different codes, and three more tables tabulating estimates for all people specifying that race, alone or in any combination. 

|          | race alone, or hispanic origin                   | alone or in any combo   |
|----------|--------------------------------------------------|-------------------------|
| AIAN     | **B02014** (55 columns), **C02014** (9 columns)  | **B02017** (54 columns) |
| Asian    | **B02015** (25 columns), **C02014** (8 columns)  | **B02018** (24 columns) |
| NHPI     | **B02016** (12 columns), **C02016** (5 columns)  | **B02019** (11 columns) |
| Hispanic | **B03001** (31 columns), **C03001** (10 columns) | n/a                     |

### ACS Questions
* ACS questions about [race](http://www.census.gov/acs/www/Downloads/QbyQfact/race.pdf) (PDF)
* ACS questions about [hispanic origin](http://www.census.gov/acs/www/Downloads/QbyQfact/hispanic.pdf) (PDF)

