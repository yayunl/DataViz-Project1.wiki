# Quarterly Workforce Indicators (QWI) (Time Series: 1990 - present)

The [QWI](https://www.census.gov/data/developers/data-sets/qwi.html) are a set of 32 economic indicators including employment, job creation/destruction, wages, hires, and other measures of employment flows. The QWI are reported based on detailed firm characteristics (geography, industry, age, size) and worker demographics (sex, age, education, race, ethnicity) and are available tabulated to national*, state, metropolitan/micropolitan areas, county, and workforce investment areas (WIA). The QWI are unique in their ability to track both firm and worker characteristics over time – enabling analyses such as a longitudinal look at wages by worker sex and age across counties, ranking job creation rates of young firms across NAICS industry groups, and comparing hiring levels by worker race and education levels across a selection of metropolitan areas.

### API Key Register
Register your API key [here](https://api.census.gov/data/key_signup.html).

### Geography
api.census.gov/data/timeseries/qwi/sa?get=Emp&for=county:198&in=state:02&year=2012&quarter=1&sex=1&sex=2&agegrp=A02&agegrp=A07&ownercode=A05&firmsize=1&seasonadj=U&industry=11&key=[userkey]

* Select the desired Geography codes as a “predicate”. If selecting a substate geography, use “&in”, if selecting state-level data, use “&for”.  Geographies can be states, counties, metropolitan/micropolitan areas (i.e. CBSAs that are within state) or Workforce Investment Board areas (WIB) codes. For the latter two areas, substitute “metropolitan+statistical+area/micropolitan+statistical+area” or “workforce+investment+area” for “county” in the above example.   
* View available [here](https://lehd.ces.census.gov/data/schema/latest/label_geography.csv)