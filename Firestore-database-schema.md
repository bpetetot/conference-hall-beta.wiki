### `/users/{uid}`

| name | type | description |
| ---- | ---- | ---- |
| `uid` | `string` | _from firebase authentication_ |
| `email` | `string` | _from firebase authentication_  |
| `displayName` | `string` | _from firebase authentication_  |
| `photoURL` | `string` | _from firebase authentication_  |
| `company` | `string` | |
| `city` | `string` | |
| `language` | `string` | |
| `phone` | `string` | |
| `bio` | `string` | |
| `updateTimestamp` | `Date` | _update date_ |
| `createTimestamp` | `Date` | _creation date_ |


### `/events/{id}`

| name | type | description |
| -----| ---- | ---- |
| `id` | `string` | _generated id_ |
| `name` | `string` |  |
| `description` | `string` |   |
| `type` | `string` | `meetup` or `conference` |
| `address` | `string` |  |
| `website` | `string` |  |
| `conferenceDates` | `object` | `{ start: <Date>, end: <Date> }` |
| `cfpOpened` | `boolean` | _only for type 'meetup'_ |
| `cfpDates` | `object` | _only for type 'conference'_  <br/> `{ start: <Date>, end: <Date> }` |
| `deliberationDate` | `Date` | _only for type 'conference'_ |
| `categories` | `array` | `[{ id: <string>, name: <string>, description: <string>}]` |
| `formats` | `array` | `[{ id: <string>, name: <string>, description: <string>}]` |
| `owner` | `string` |  _[users document](#/users/{uid}) id of the owner_ |
| `updateTimestamp` | `Date` | _update date_ |
| `createTimestamp` | `Date` | _creation date_ |


### `/talks/{id}`

| name | type | description |
| -----| ---- | ---- |
| `id` | `string` | _generated id_ |
| `title` | `string` |  |
| `abstract` | `string` |  |
| `references` | `string` |  |
| `level` | `string` | `beginner`, `intermediate` or `advanced` |
| `speakers` | `object` | `{ [user-id]: bool, ... }` with _[users document](#/users/{uid}) id of speakers to `true`_ |
| `updateTimestamp` | `Date` | _update date_ |
| `createTimestamp` | `Date` | _creation date_ |



