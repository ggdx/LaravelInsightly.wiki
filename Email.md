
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
Insightly::getEmails(array $args);
```

### Get an email
```php
Insightly::getEmail(int $email_id);
```

### Get an email's comments
```php
Insightly::getEmailComments(int $email_id);
```

### Create a comment on an email
The only `$args` here is `apiComment`, so `$args = ['apiComment' => 'Your comment string'];` 
**TODO:** Remove reliance on array for this.
```php
Insightly::createEmailComment(int $email_id, array $args);
```
