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
`$args` takes a single argument, `'apiContact' => **JSON_OBJECT**`. Expected JSON is below. 
```php
Insightly::createContact(array $args = []);
```
```JSON
{
  "SALUTATION": "string",
  "FIRST_NAME": "string",
  "LAST_NAME": "string",
  "BACKGROUND": "string",
  "IMAGE_URL": "string",
  "DEFAULT_LINKED_ORGANISATION": 0,
  "OWNER_USER_ID": 0,
  "DATE_CREATED_UTC": "2016-07-05T08:44:32.560Z",
  "DATE_UPDATED_UTC": "2016-07-05T08:44:32.560Z",
  "VISIBLE_TO": "string",
  "VISIBLE_TEAM_ID": 0,
  "VISIBLE_USER_IDS": "string",
  "CUSTOMFIELDS": [
    {
      "CUSTOM_FIELD_ID": "string",
      "FIELD_VALUE": {}
    }
  ],
  "ADDRESSES": [
    {
      "ADDRESS_ID": 0,
      "ADDRESS_TYPE": "string",
      "STREET": "string",
      "CITY": "string",
      "STATE": "string",
      "POSTCODE": "string",
      "COUNTRY": "string"
    }
  ],
  "CONTACTINFOS": [
    {
      "CONTACT_INFO_ID": 0,
      "TYPE": "string",
      "SUBTYPE": "string",
      "LABEL": "string",
      "DETAIL": "string"
    }
  ],
  "DATES": [
    {
      "DATE_ID": 0,
      "OCCASION_NAME": "string",
      "OCCASION_DATE": "2016-07-05T08:44:32.561Z",
      "REPEAT_YEARLY": true,
      "CREATE_TASK_YEARLY": true
    }
  ],
  "TAGS": [
    {
      "TAG_NAME": "string"
    }
  ],
  "LINKS": [
    {
      "LINK_ID": 0,
      "CONTACT_ID": 0,
      "OPPORTUNITY_ID": 0,
      "ORGANISATION_ID": 0,
      "PROJECT_ID": 0,
      "SECOND_PROJECT_ID": 0,
      "SECOND_OPPORTUNITY_ID": 0,
      "ROLE": "string",
      "DETAILS": "string"
    }
  ],
  "CONTACTLINKS": [
    {
      "CONTACT_LINK_ID": 0,
      "FIRST_CONTACT_ID": 0,
      "SECOND_CONTACT_ID": 0,
      "RELATIONSHIP_ID": 0,
      "DETAILS": "string"
    }
  ]
}
```

### Update a contact
Use the same `$data` arguments as adding a contact but remember to use a `CONTACT_ID`.
```php
Insightly::updateContact(array $args = []);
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