# Specification
## Sign up
![SIGN UP IMG](https://i.imgur.com/yR0dV0G.png)
## Summary
This is the homepage for player of the app. User need to fill the room's **PIN** and **Nickname** of that user
### Items description
* Item-1: PIN
* Item-2: Nickname
* Item-3: Join button
### Operations
* After user clicking **item-1**, user will be redirect to **Player-Homepage** page.
* After user clicking **item-2**, user will be redirect to **Sign in** page.
# Internal specification
## Parameters of request
* GET/ Player-Homepage
* GET/ Sign in
## Restriction
NULL
## Checklist

| PLayer-Homepage | Sign in | Expectation response                   |
|:---------------:|:-------:|----------------------------------------|
|      Click      |   None  | App will redirect to `Player-Homepage` |
|       None      |  Click  | App will redirect to `Sign in`         |

* Click: click on that option
* None: not do anything with that option