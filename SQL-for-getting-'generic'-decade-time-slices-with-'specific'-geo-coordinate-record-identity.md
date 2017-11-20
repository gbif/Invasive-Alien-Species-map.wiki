# Time Sliced Cumulative Coordinate Data
The goal here is to get data based on [ISSG](https://www.gbif.org/publisher/cdef28b1-db4e-4c58-aa71-3c5238c2d0b5) checklists[1] from GBIF and onto to a map application. 
The first step is to run the names of one of the ISSG checklists through the GBIF taxonomic name parser and get the taxon keys ready for querying the GBIF occurrence store. 


	SELECT *,
	CASE WHEN t1.decade < 1970 then 1970 END AS d1970, 
	CASE WHEN t1.decade < 1980 then 1980 END AS d1980,
	CASE WHEN t1.decade < 1990 then 1990 END AS d1990,
	CASE WHEN t1.decade < 2000 then 2000 END AS d2000,
	CASE WHEN t1.decade < 2010 then 2010 END AS d2010,
	CASE WHEN t1.decade <= 2020 then 2018 END AS d2018 
	FROM (
	SELECT o.year-pmod(o.year,10)+10 as decade, count(*) AS cnt, o.kingdom AS kingdom, round(o.decimallatitude, 2) AS lat, round(o.decimallongitude, 2) AS long
	FROM prod_d.occurrence_hdfs o
	JOIN jan.ias_ireland ia ON ia.usagekey = o.specieskey 
	JOIN default.ias_ie_dist di ON di.id = ia.id
	JOIN default.speciesprofile sp ON sp.id = di.id
	WHERE o.countrycode = 'IE' AND di.establishmentmeans = 'alien' AND o.hascoordinate = TRUE AND o.hasgeospatialissues = false AND o.year IS NOT NULL
	AND sp.isinvasive = 'invasive' AND o.year < 2018
	GROUP BY o.year-pmod(o.year,10)+10, o.kingdom, round(o.decimallatitude, 2), round(o.decimallongitude, 2)
	)t1
	
	ORDER BY t1.decade


[1] <https://www.gbif.org/publisher/cdef28b1-db4e-4c58-aa71-3c5238c2d0b5> 