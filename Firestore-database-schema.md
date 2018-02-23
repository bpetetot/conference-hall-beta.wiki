### `/users/{uid}`

> collection of conference hall users

| name              | type     | description                  |
| ----------------- | -------- | ---------------------------- |
| `uid`             | `string` | from firebase authentication |
| `email`           | `string` | from firebase authentication |
| `displayName`     | `string` | from firebase authentication |
| `photoURL`        | `string` | from firebase authentication |
| `company`         | `string` |                              |
| `city`            | `string` |                              |
| `language`        | `string` |                              |
| `phone`           | `string` |                              |
| `bio`             | `string` |                              |
| `twitter`         | `string` |                              |
| `github`          | `string` |                              |
| `updateTimestamp` | `Date`   | update date                  |
| `createTimestamp` | `Date`   | creation date                |

### `/talks/{id}`

> collection of conference hall talks

| name              | type     | description                                                                                              |
| ----------------- | -------- | -------------------------------------------------------------------------------------------------------- |
| `id`              | `string` | _generated id_                                                                                           |
| `title`           | `string` |                                                                                                          |
| `abstract`        | `string` |                                                                                                          |
| `references`      | `string` |                                                                                                          |
| `level`           | `string` | `beginner`, `intermediate` or `advanced`                                                                 |
| `references`      | `string` |                                                                                                          |
| `owner`           | `string` | _[user document id of the owner](#usersuid)_                                                             |
| `speakers`        | `object` | `{ [user-id]: bool, ... }` with _[user document id](#usersuid)_ of speakers to `true`                    |
| `submissions`     | `object` | `{ [event-id]: <object>, ... }` with _[event document id](#eventsuid)_ submited to `talk state in event` |
| `updateTimestamp` | `Date`   | update date                                                                                              |
| `createTimestamp` | `Date`   | creation date                                                                                            |

### `/events/{id}`

> collection of conference hall events

| name               | type      | description                                                       |
| ------------------ | --------- | ----------------------------------------------------------------- |
| `id`               | `string`  | _generated id_                                                    |
| `name`             | `string`  |                                                                   |
| `description`      | `string`  |                                                                   |
| `type`             | `string`  | `meetup` or `conference`                                          |
| `address`          | `string`  |                                                                   |
| `website`          | `string`  |                                                                   |
| `conferenceDates`  | `object`  | `{ start: <Date>, end: <Date> }`                                  |
| `cfpOpened`        | `boolean` | only for type 'meetup'                                            |
| `cfpDates`         | `object`  | only for type 'conference' <br/> `{ start: <Date>, end: <Date> }` |
| `deliberationDate` | `Date`    | only for type 'conference'                                        |
| `categories`       | `array`   | `[{ id: <string>, name: <string>, description: <string>}]`        |
| `formats`          | `array`   | `[{ id: <string>, name: <string>, description: <string>}]`        |
| `owner`            | `string`  | _[user document id of the owner](#usersuid)_                      |
| `updateTimestamp`  | `Date`    | update date                                                       |
| `createTimestamp`  | `Date`    | creation date                                                     |

### `/events/{id}/proposals/{id}`

> collection of proposals of the event <br /> `/proposals/{id}` is the [talk id](#talksid)

| name                              | type     | description                                     |
| --------------------------------- | -------- | ----------------------------------------------- |
| `id`                              | `string` | _[talk id](#talksid)_                           |
| `status`                          | `string` | `submitted`, `accepted`, `rejected` or `backup` |
| `formats`                         | `string` |                                                 |
| `categories`                      | `string` |                                                 |
| `message`                         | `string` |                                                 |
| `rating`                          | `number` | average rating of all ratings                   |
| _[...copy of the talk](#talksid)_ |          | All fields of the submitted talk (copy)         |
| `updateTimestamp`                 | `Date`   | update date                                     |
| `createTimestamp`                 | `Date`   | creation date                                   |

### `/events/{id}/proposals/{id}/ratings/{uid}`

> collection of proposals ratings by users

| name              | type     | description                               |
| ----------------- | -------- | ----------------------------------------- |
| `uid`             | `string` | _[user id](#usersid)_                     |
| `rating`          | `number` | rating between 0 and 5                    |
| `feeling`         | `string` | feeling about : `neutral`, `hate`, `love` |
| `updateTimestamp` | `Date`   | update date                               |
