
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
Insightly::getEvent(int $event_id);
```



### Create event
Single argument, `apiEvent` with the value of a JSON object, as below.
```php
Insightly::createEvent(array $args);
```
```JSON
{
  "TITLE": "string",
  "LOCATION": "string",
  "DETAILS": "string",
  "START_DATE_UTC": "2016-07-05T08:44:33.287Z",
  "END_DATE_UTC": "2016-07-05T08:44:33.287Z",
  "ALL_DAY": true,
  "PUBLICLY_VISIBLE": true,
  "REMINDER_DATE_UTC": "2016-07-05T08:44:33.287Z",
  "REMINDER_SENT": true,
  "EVENTLINKS": [
    {
      "EVENT_LINK_ID": 0,
      "EVENT_ID": 0,
      "CONTACT_ID": 0,
      "ORGANISATION_ID": 0,
      "OPPORTUNITY_ID": 0,
      "PROJECT_ID": 0,
      "LEAD_ID": 0
    }
  ],
  "OWNER_USER_ID": 0,
}
```


### Update event
Same `$args` as Create event above but with `"EVENT_ID":123` included in JSON object.
```php
Insightly::updateEvent(array $args);
```


### Delete event
```php
Insightly::deleteEvent(int $event_id);
```
