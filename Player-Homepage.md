# Specification
## Sign up
![SIGN UP IMG](https://i.imgur.com/yR0dV0G.png)
## Summary
This is the homepage of the app. User need to choose which role he/ she want to be: **Player** or **Host**
### Items description
* Item-1: Player option
* Item-2: Host option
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