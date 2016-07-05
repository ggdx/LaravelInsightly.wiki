
### Search Events
* (str) title
* (int) owner_user_id
* (str) start_date_utc
* (str) end_date_utc
* (str) updated_after
* (str) brief - returns only basic info
* (int) skip - offset results
* (int) top - number of results to return
* (bool) count_total - returns the number of returned emails
```php
Insightly::searchEvents(array $filter);
```


### List Events
* (str) brief - returns only basic info
* (int) skip - offset results
* (int) top - number of results to return
* (bool) count_total - returns the number of returned emails
```php
Insightly::getEvents(array $filter);
```


### Get single event
```php
Insightly::getEvents(int $event_id);
```

