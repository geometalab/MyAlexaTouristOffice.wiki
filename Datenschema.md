Tabelle "Activities"

* id, Number, mandatory
* activity, String, optional
* season, String, optional (Bemerkung: Enum(winter, sommer, alle))
* rain_capable, boolean, optional


Tabelle "PointsOfInterest"

* id, Number, mandatory (Bemerkung: Primary partition key)
* poi, String, optional
* detail, String, optional
* is_am_see, boolean, optional
* preis, String, optional


Tabelle "Events"

* id, Number, mandatory
* event, String, optional
* start_date, String, optional (Bemerkung: Tagesdatum, z.B. 2018-04-25)
* end_date, String, optional (Bemerkung: Tagesdatum, z.B. 2018-04-25)