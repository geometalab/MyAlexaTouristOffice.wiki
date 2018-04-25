Tabelle "Activities"

* id, Number, mandatory
* activity, String
* season, String, optional (Bemerkung: Enum(winter, sommer, alle))
* rain_capable, boolean


Tabelle "PointsOfInterest"

* id, Number, mandatory (Bemerkung: Primary partition key)
* poi, String
* detail, String
* is_am_see, boolean
* preis, String


Tabelle "Events"

* id, Number, mandatory
* event, String
* start_date, String, optional (Bemerkung: Tagesdatum, z.B. 2018-04-25)
* end_date, String, optional (Bemerkung: Tagesdatum, z.B. 2018-04-25)