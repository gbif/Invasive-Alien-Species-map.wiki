# Time Sliced Cumulative Coordinate Data
The goal here is to get data based on [ISSG](https://www.gbif.org/publisher/cdef28b1-db4e-4c58-aa71-3c5238c2d0b5) checklists[1] from GBIF and onto to a map application. 
The first step is to run the names of one of the ISSG checklists through the GBIF taxonomic name parser and get the taxon keys ready for querying the GBIF occurrence store. 

The SQL below will pull out time-sliced data based on the sub query SQL that is indented. From the ISSG DwC archive we need tables based the species_profile and distribution files. These are the *default.ias_ie_dist* and *default.speciesprofile* tables in the query. 

What distinguishes this query from other more straight forward SQL, is the need to have time-slice data cumulatively alongside coordinates, hence the CASE statement. Now, time-slicing and doing cumulative counts is not the issue as 'windowing' queries can accomplish this. Approaching things using windowing you can preserve the identity of the records while at the same time aggregating numbers. However, when there is a generic property (like time-slice) AND a more specific property (such as coordinates) the record identity becomes complex. This means that there can be data in the 1970 decade time-slice that does not show up in the 1980 decade, because a specific coordinate might not have been sampled in that particular decade at all.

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
	    JOIN user_DB.ias_ireland ia ON ia.usagekey = o.specieskey 
	    JOIN user_DB.ias_ie_dist di ON di.id = ia.id
	    JOIN user_DB.speciesprofile sp ON sp.id = di.id
	    WHERE o.countrycode = 'IE' AND di.establishmentmeans = 'alien' AND o.hascoordinate = TRUE AND o.hasgeospatialissues = false AND o.year IS NOT NULL
	    AND sp.isinvasive = 'invasive' AND o.year < 2018
	    GROUP BY o.year-pmod(o.year,10)+10, o.kingdom, round(o.decimallatitude, 2), round(o.decimallongitude, 2)

	)t1
	
	ORDER BY t1.decade

The table resulting from the above query goes into an R application that creates heat maps based on the time-slices and on the taxonomic group.

[1] <https://www.gbif.org/publisher/cdef28b1-db4e-4c58-aa71-3c5238c2d0b5> 