### `/users/{uid}`

> collection of conference hall users

| name              | type     | description                    |
| ----------------- | -------- | ------------------------------ |
| `uid`             | `string` | _from firebase authentication_ |
| `email`           | `string` | _from firebase authentication_ |
| `displayName`     | `string` | _from firebase authentication_ |
| `photoURL`        | `string` | _from firebase authentication_ |
| `company`         | `string` |                                |
| `city`            | `string` |                                |
| `language`        | `string` |                                |
| `phone`           | `string` |                                |
| `bio`             | `string` |                                |
| `updateTimestamp` | `Date`   | _update date_                  |
| `createTimestamp` | `Date`   | _creation date_                |

### `/users/{uid}/lastevents/{id}`

> collection of last events consulted by a user <br />
> `/lastevents/{id}` is the [event id](#eventsid) <br />
> the document will contains stats of the user proposals about the event

| name              | type     | description                                          |
| ----------------- | -------- | ---------------------------------------------------- |
| `id`              | `string` | _[event id](#eventsid)_                              |
| `proposals`       | `array`  | array of _[talk id](#talksid)_ with user's proposals |
| `updateTimestamp` | `Date`   | _update date_                                        |
| `createTimestamp` | `Date`   | _creation date_                                      |

### `/events/{id}`

> collection of conference hall events

| name               | type      | description                                                         |
| ------------------ | --------- | ------------------------------------------------------------------- |
| `id`               | `string`  | _generated id_                                                      |
| `name`             | `string`  |                                                                     |
| `description`      | `string`  |                                                                     |
| `type`             | `string`  | _`meetup` or `conference`_                                          |
| `address`          | `string`  |                                                                     |
| `website`          | `string`  |                                                                     |
| `conferenceDates`  | `object`  | `{ start: <Date>, end: <Date> }`                                    |
| `cfpOpened`        | `boolean` | _only for type 'meetup'_                                            |
| `cfpDates`         | `object`  | _only for type 'conference'_ <br/> `{ start: <Date>, end: <Date> }` |
| `deliberationDate` | `Date`    | _only for type 'conference'_                                        |
| `categories`       | `array`   | `[{ id: <string>, name: <string>, description: <string>}]`          |
| `formats`          | `array`   | `[{ id: <string>, name: <string>, description: <string>}]`          |
| `owner`            | `string`  | _[user document id of the owner](#usersuid)_                        |
| `updateTimestamp`  | `Date`    | _update date_                                                       |
| `createTimestamp`  | `Date`    | _creation date_                                                     |

### `/events/{id}/proposals/{id}`

> collection of proposals of the event <br />
> `/proposals/{id}` is the [talk id](#talksid)

| name              | type     | description                                      |
| ----------------- | -------- | ------------------------------------------------ |
| `id`              | `string` | _[talk id](#talksid)_                            |
| `status`          | `string` | _`proposed`, `accepted`, `rejected` or `backup`_ |
| `updateTimestamp` | `Date`   | _update date_                                    |
| `createTimestamp` | `Date`   | _creation date_                                  |

### `/talks/{id}`

> collection of conference hall talks

| name              | type     | description                                                                                            |
| ----------------- | -------- | ------------------------------------------------------------------------------------------------------ |
| `id`              | `string` | _generated id_                                                                                         |
| `title`           | `string` |                                                                                                        |
| `abstract`        | `string` |                                                                                                        |
| `references`      | `string` |                                                                                                        |
| `level`           | `string` | `beginner`, `intermediate` or `advanced`                                                               |
| `speakers`        | `object` | `{ [user-id]: bool, ... }` with _[user document id](#usersuid)_ of speakers to `true`                  |
| `submissions`     | `object` | `{ [event-id]: string, ... }` with _[event document id](#eventsuid)_ submited to `talk state in event` |
| `updateTimestamp` | `Date`   | _update date_                                                                                          |
| `createTimestamp` | `Date`   | _creation date_                                                                                        |
