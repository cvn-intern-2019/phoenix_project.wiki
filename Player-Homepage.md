# Specification
## Player Homepage
![SIGN UP IMG](https://i.imgur.com/yR0dV0G.png)
## Summary
This is the homepage for player of the app. User need to fill the room's `PIN` and `Nickname` of that user
### Items description
* Item-1: PIN
* Item-2: Nickname
* Item-3: Join button
### Operations
* When user access this page:
  * User fill in 2 items (1 - 2)
* After user clicking Item-3
  * Item-1-Error: The system check if the `PIN` in Item-1 is correct or not, if not error will pop up.
  * Item-2-Error: The system check if the `Nickname` in Item-2 is null or not, if not error will pop up.
# Internal specification
## Parameters of request
* POST / Join room

| Change type | Parameters | Value  | Note              |
|-------------|------------|--------|-------------------|
| Add         | _token     | String | Hidden CSRF token |
| Add         | PIN        | String | Room's PIN        |
| Add         | Nickname   | String | User's nickname   |

## Restriction
* `PIN`: must be 4 characters (0 ➜ 9) and is required
* `Nickname`: must be more than 3 characters and is required
## Checklist

| Game PIN | Nickname |    Expectation response   |
|:--------:|:--------:|:--------------------------|
|   Empty  |   Empty  | Ask user to fill          |
|   Empty  |    Any   | Ask user to fill          |
|    Any   |   Empty  | Ask user to fill          |
|  Invalid |  Invalid | Wrong format notification |
|  Invalid |   Valid  | Wrong format notification |
|   Valid  |  Invalid | Wrong format notification |
|   Valid  |   Valid  | Redirect to Waiting       |

* Empty: Leave the fill empty.
* Any: Filled by any data.
* Invalid: `PIN` or `Nickname` which not following format.
* Valid: An right formatted `PIN` or `Nickname`