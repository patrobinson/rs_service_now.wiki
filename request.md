# Request mechanism

The request mechanism uses a combination of the _getKeys_ and _getRecords_ SOAP methods to retrieve all records matching a query (formatted as an encoded query) 250 at a time. It does this by:

* Getting a list of keys, discarding the keys and just using the count to determine how many records match
* Looping to retrieve all records using the _first_row_ and _last_row_ query parameters

It then returns an array of hashes containing all fields in the record.