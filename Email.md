
### Search Emails
* (str) email_from
* (str) email_to
* (str) tag
* (bool) brief - returns only basic info
* (int) skip - offset results
* (int) top - number of results to return
* (bool) count_total - returns the number of returned emails
```php
Insightly::searchEmails(array $filter);
```

### List Emails
As search but with basic filtering only
* (bool) brief - returns only basic info
* (int) skip - offset results
* (int) top - number of results to return
* (bool) count_total - returns the number of returned emails
```php
Insightly::getEmails(array $filter);
```