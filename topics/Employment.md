The Census Bureau asks a number of questions about whether individuals are employed, and if they are not unemployed or retired, about their occupation and industry. Census Reporter collects these together under the tag 'employment'. There are also questions about where geographically people are employed, how they get to work, how long it takes to get to work, and similar questions, which Census Reporter collects under the tag '[[commute]]'.

# Should I use American Community Survey data for this?
Note that the ACS is only one Census product about employment, and may not always be the best for your purposes. Another source of data about the labor force is the [Current Population Survey, or CPS](http://www.bls.gov/cps/). The CPS is the official source of employment statistics that make for monthly news pegs (the "jobs numbers"). Simplistically, the CPS is better for timely data (it's reported monthly), is better for change over time (data has been collected for much longer than the ACS) and is a survey directly targeted at information about employment; meanwhile, the ACS data can be found for smaller geographies, and is more readily comparable to non-employment statistics. 

The Census Bureau also partners with the U.S. states to produce the [Longitudinal Employer–Household Dynamics (LEHD)](http://www.census.gov/ces/dataproducts/lehddata.html) data. Compared to the ACS, this data provides more direct information on changes in the workforce (hiring, quits and layoffs), and can also give insight into commuting flows.

* For a general introduction to using the CPS for journalism, watch [this presentation by New York Times reporter Rob Gebeloff](http://cronkite.asu.edu/census2010#cas). 
* For a general introduction to using the LEHD data for journalism, watch [this presentation by USA Today reporter Paul Overberg](http://cronkite.asu.edu/census2010#lehd). 
* For a detailed explanation of the differences between the two surveys, see this [Census Bureau report](http://www.census.gov/people/laborforce/publications/ACS-CPS_Comparison_Report.pdf).

## Employment Status
When talking about employment status, the Census Bureau divides the population 16 years and older into two categories: in the labor force or not in the labor force. People who have never worked or who are retired are not in the labor force. (or haven't worked for > 5 years? check on that.)  People who are not currently working but have recently and would like to are considered in the labor force, but unemployed. People who are actively working are described as either in the civilian labor force or in the armed forces. This is probably easier understood when shown as a set of nested lists:

<ul>
  <li>Total: 
  <ul>
    <li>In labor force: 
    <ul>
      <li>Civilian labor force: 
      <ul>
        <li>Employed</li>
        <li>Unemployed</li>
      </ul></li>
    </ul></li>
    <li>Armed Forces</li>
    <li>Not in labor force</li>
  </ul></li>
</ul>

The simplest presentation of this data is in table **B23025** which has simply those columns. (This table was added to the ACS in 2011 for all three releases.) For finer detail, table **B23001** breaks down those respondents into male and female and then within the sexes, into age brackets of varying sizes. In the ACS 1- and 3-year releases, a collapsed version of this table, **C23001** has the same basic structure but fewer distinct age brackets.

Employment status is reported by sex, age and race in the **B23002** and **C23002** series of tables. Neither of these tables appear in a non-racial tabulation, but each is tabulated in the standard nine subsets for race and hispanic origin. The **C23002** tables have only two age brackets: 16-64 and 65 and older. The **C23002** tables are available for all releases, but the **B23002** tables are only offered in the ACS 1- and 3-year releases.

There are dozens more tables which crosstabulate employment status with other characteristics, such as education, poverty status, disability status, veteran status and more. Should we list those all here? It seems like it would be clutter. 

## Industry / Occupation / Class of Worker
The ACS provides some pretty detailed information about the specific kinds of work Americans do. These tables are gathered together in a series whose table codes begin with **B24** and **C24**.

### Occupation
The "detailed occupation" tables include over 500 occupations, but are only available summarized at the national level. Below the national level, begin with tables **B24010** and **B24020** to analyze the work people do in a place. In these and the other occupation tables, occupations are organized into five high level groups:

* Management, business, science, and arts occupations
* Natural resources, construction, and maintenance occupations
* Production, transportation, and material moving occupations
* Sales and office occupations
* Service occupations

In different tables, these groups are subdivided to varying depths. For **B24010/B24020**, there are a total of 150 columns for each of male and female workers. These columns are nested so that some values represent the total of columns below them. If you do your own summing, Be careful not to double-count by mixing columns of different depths.

### Industry
In addition to the work Americans do, the ACS counts the industries in which they do that work. In these tables, there are 13 top level categories for industries. For **B02030** and **B02040**, these are further subdivided into a total of 103 industries. For other tables, the industries generally don't go that deep. As with occupations, be careful not to double-count if you are doing your own summing.

These are the 13 top-level industries:

* Agriculture, forestry, fishing and hunting, and mining
* Arts, entertainment, and recreation, and accommodation and food services
* Construction
* Educational services, and health care and social assistance
* Finance and insurance, and real estate and rental and leasing
* Information
* Manufacturing
* Other services, except public administration
* Professional, scientific, and management, and administrative and waste management services
* Public administration
* Retail trade
* Transportation and warehousing, and utilities
* Wholesale trade

### Class of Worker
These are the tabulation options for "class of worker." Note that in the 
<ul>
  <li>Private for-profit wage and salary workers:</li>
    <ul>  
      <li>Employee of private company workers</li>
      <li>Self-employed in own incorporated business workers</li>
    </ul>  
  <li>Private not-for-profit wage and salary workers</li>
  <li>Local government workers</li>
  <li>State government workers</li>
  <li>Federal government workers</li>
  <li>Self-employed in own not incorporated business workers</li>
  <li>Unpaid family workers</li>
</ul>

In some cross-tabulations, the three classes of government work are collapsed into one. Also, in some cross-tabulations, "Self-employed in own not incorporated business workers" and "unpaide family workers" are combined.

## Industry / Occupation / Class of Worker table details
Besides the tables in the '24' series, ACS data about [commuting](Commute) includes tabulations about how people get to work by industry, occupation, and class of worker.

Below is a summary of all the tables that the Census Bureau includes in the "Industry / Occupation / Class of Worker" series. For the following tables, all references to employment are for the civilian population 16 years and older. Median earnings are for the last 12 months in dollars adjusted to the year of the ACS release.

|   code     |subject|
|------------|-------|
| **B24010<sup>†‡</sup>** |Sex by Occupation |
| **B24011** |Occupation by Median Earnings |
| **B24012** |Sex by Occupation and Median Earnings |
| **B24020<sup>‡</sup>** |Sex by Occupation (Full-time, Year-round)|
| **B24021** |Occupation by Median Earnings (Full-time, Year-round)|
| **B24022** |Sex by Occupation and Median Earnings (Full-time, Year-round)|
| **B24030<sup>‡</sup>** |Sex by Industry |
| **B24031** |Industry by Median Earnings |
| **B24032** |Sex by Industry and Median Earnings |
| **B24040<sup>‡</sup>** |Sex by Industry (Full-time, Year-round)|
| **B24041** |Industry by Median Earnings (Full-time, Year-round)|
| **B24042** |Sex by Industry and Median Earnings (Full-time, Year-round)|
| **B24050<sup>‡</sup>** |Industry by Occupation |
| **B24060<sup>‡</sup>** |Occupation by Class of Worker |
| **B24070<sup>‡</sup>** |Industry by Class of Worker |
| **B24080<sup>‡</sup>** |Sex by Class of Worker |
| **B24081** |Class of Worker by Median Earnings |
| **B24082** |Sex by Class of Worker and Median Earnings|
| **B24090<sup>‡</sup>** |Sex by Class of Worker (Full-time, Year-round)|
| **B24091** |Class of Worker by Median Earnings (Full-time, Year-round)|
| **B24092** |Sex by Class of Worker and Median Earnings (Full-time, Year-round)|
| **B24121<sup>∫</sup>** |Detailed Occupation by Median Earnings (Full-time, Year-round)|
| **B24122<sup>∫</sup>** |Detailed Occupation by Median Earnings (Full-time, Year-round, Male only)|
| **B24123<sup>∫</sup>** |Detailed Occupation by Median Earnings (Full-time, Year-round, Female only)|
| **B24124<sup>∫</sup>** |Detailed Occupation (Full-time, Year-round)|
| **B24125<sup>∫</sup>** |Detailed Occupation (Full-time, Year-round, Male only)|
| **B24126<sup>∫</sup>** |Detailed Occupation (Full-time, Year-round, Female only)|

<sup>†</sup>Tables **B24010** and **C24010** also available in racial iterations using codes **A-I**:
* **B24010A,C24010A**: White alone
* **B24010B,C24010B**: Black or African American Alone
* **B24010C,C24010C**: American Indian and Alaska Native Alone
* **B24010D,C24010D**: Asian Alone
* **B24010E,C24010E**: Native Hawaiian and Other Pacific Islander Alone
* **B24010F,C24010F**: Some Other Race Alone
* **B24010G,C24010G**: Two or More Races
* **B24010H,C24010H**: White Alone, Not Hispanic or Latino
* **B24010I,C24010I**: Hispanic or Latino

<sup>‡</sup>Table also available in "collapsed" version: change "B" to "C" for table code.

<sup>∫</sup>Detailed occupation tables only available at the national level.

### ACS Questions
 * ACS questions about [labor force status](http://www.census.gov/acs/www/Downloads/QbyQfact/labor.pdf) (PDF)
 * ACS questions about [work status](http://www.census.gov/acs/www/Downloads/QbyQfact/work_status.pdf) (PDF)
 * ACS questions about [class of worker, industry and occupation](http://www.census.gov/acs/www/Downloads/QbyQfact/worker.pdf) (PDF)

