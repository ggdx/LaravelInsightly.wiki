### Get filtered contact list
Either all of them or you can filter by the following:
* (str) email
* (str) tag
* (str) phone_number
* (str) first_name
* (str) last_name
* (str) city
* (str) state
* (str) postcode
* (str) country
* (str) organization
* (bool) brief - Basic data returned only
* (int) skip - Number of contacts to offset
* (int) top - Limit the number of results
* (bool) count_total - Return the total number of contacts returned 

```php
Insightly::getFilteredContacts(array $filter = []);
```

### Get a list of contacts 
$args can be:
* (bool) brief - Basic data returned only
* (int) skip - Number of contacts to offset
* (int) top - Limit the number of results
* (bool) count_total - Return the total number of contacts returned 
```php
Insightly::getContacts(array $args = []);
```

### Add a contact
Full list of `$data` arguments can be found [here](https://api.insight.ly/v2.2/#!/Contacts/AddContact).
```php
Insightly::createContact(array $data = []);
```

### Update a contact
Use the same `$data` arguments as adding a contact but remember to use a `CONTACT_ID`.
```php
Insightly::updateContact(array $data = []);
```
### Delete a contact

```php
Insightly::deleteContact(int $contact_id);
```
### Get a contact's image

```php
Insightly::getContactImage(int $contact_id);
```
### Delete a contact's image

```php
Insightly::deleteContactImage(int $contact_id);
```
### Get a contact's notes

```php
Insightly::getContactNotes(int $contact_id);
```
### Get a contact's emails

```php
Insightly::getContactEmails(int $contact_id);
```
### Get a contact's tasks

```php
Insightly::getContactTasks(int $contact_id);
```