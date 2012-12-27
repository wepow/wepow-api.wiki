.

## JSON Data Types

All the data types described by the [JSON RFC](http://www.ietf.org/rfc/rfc4627.txt) may be used. For reference, these are:

* String
* Number
* Boolean
* Null
* Object
* Array

## Special Data Types

Where the previous data types are not sufficient, other standards are used to fill the gaps:

* Date: A string containing an [ISO 8601](http://dotat.at/tmp/ISO_8601-2004_E.pdf) date (e.g. 2012-12-26).
* DateTime: A string containing an [ISO 8601](http://dotat.at/tmp/ISO_8601-2004_E.pdf) date + time + timezone (e.g. 2012-12-26T01:29+00:00). Unless specified, UTC will be used.