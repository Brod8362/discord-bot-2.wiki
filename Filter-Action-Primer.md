# Filter Action Primer

All you need to know about using Filter Actions to their fullest 

### Sections 
* [What are 'Filter Actions'?](#what-are-filter-actions)
* [How can I use FAs?](#how-can-i-use-fas)
* [Examples](#examples)
* [Command list](#command-list)
* [Filter list](#filter-list)
* [Action list](#action-list)
* [Quirks and features](#quirks-and-features)

## What are 'Filter Actions'?

Filter actions are a powerful way to moderate your server. They're fully customizable, meaning you can adjust them to your heart's content to do exactly what you want. Basically, they apply a set of filters to every single message sent in your server. If they meet all of those filters (which you define), then it performs all actions you define. Everything is fully customizable to your liking.

Throughout this guide, Filter actions will be referred to as FAs for the sake of brevity.

## How can I use FAs?

FAs are controlled by the `filteraction` command, invoked by `[filteraction` (or `[fa` for short.)

There are 7 main subcommands you need to know about. `add`, `remove`, `test`, `trash`, `aa`, `af`, and `list`.

In a nutshell:

`test` allows you to test an FA against your own message, and get detailed information about what filters passed and which didn't.

`add` (alias: `a`) allows you to add new actions or filters to a new or existing FA.

`remove` (alias: `r`) allows you to remove actions or filters from an existing FA.

`trash` allows you to entirely remove an FA.

`availableActions` (alias: `aa`) allows you to see all of the available actions, and the parameters they need. More detail is included in the [action list](#action-list)

`availableFilters` (alias: `af`) allows you to see all of the available filters, and they parameters they need. More detail is inlcuded in the [filter list](#filter-list)

`list` allows you to see all of the FAs active on your server and some quick details about them. You may optionally provide the name of a specific FA to see only it's details.

## Examples
__A filter that kicks a user if their message contains over 20 pings.__

`[fa add pingAutoKick hasPings(20)`

`[fa add pingAutoKick kick<>`

`[fa list pingAutoKick`

> `pingAutoKick: filters [hasPings(20)], actions [kick<>]`

__A filter that bans anyone who says "potato"__

`[fa add potatoBan matchesRegex(.*potato.*)`

`[fa add potatoBan ban<0>`

`[fa list potatoBan`

> `potatoBan: filters [matchesRegex(.*potato.*)], actions [ban<0>]`

__The Thanos filter: it bans everyone who sends a message__

`[fa add thanosSnap matchesRegex(.*)`

`[fa add thanosSnap ban<0>`

`[fa list thanosSnap`

> `thanosSnap: filters [matchesRegex(.*)], actions [ban<0>]`


## Command list

## Filter list

### `isAdmin()`

Arguments - none

Behavior - filter passes when message author has the ADMINISTRATOR permission.

### `hasPings(count)`

Arguments - count (number)

Behavior - filter passes when message has `count` or more user pings.

### `hasRolePings(count)`

Arguments - count (number)

Behavior - filter passes when message has `count` or more role pings.

### `hasInvite()`

Arguments - none

Behavior - filter passes when message has one or more discord invite in it.

### `hereFor(minutes)`

Arguments - minutes (number)

Behavior - filter passes when user has been in the server for LESS than `minutes` minutes.

### `hasRole(roleid)`

Arguments - roleid (role id)

Behavior - filter passes when user has role with ID `roleid`

### `matchesRegex(pattern)`

Arguments - pattern (string)

Behavior - filter passes when message contents match regex pattern `pattern`.

### `msgLength(chars)`

Arguments - chars (number)

Behavior - filter passes when message length is longer than `chars`.

### `true()`

Arguments - none

Behavior - filter always passes. Useful for bypassing the safety measure.

## Action list

### `ban<days>`

Arguments - days (number)

Behavior - Ban the user and delete `days` worth of messages.

### `delete<>`

Arguments - none

Behavior - delete the message. Will fail if MANAGE_MESSAGES permission is not granted.

### `kick<>`

Arguments - none

Behavior - kick the author of the message. Will fail if KICK_MEMBERS permission is not granted.

### `pin<>`

Arguments - none

Behavior - pin the message to the current channel. Will fail if MANAGE_MESSAGES permission is not granted, or if the pins are full (50).

### `reply<content>`

Arguments - content (string)

Behavior - reply to the message with the content `content`. 

### `sendPM<content>`

Arguments - content (string)

Behavior - send a private message to the user with content `content`. Useful in conjunction with `delete<>` as you cannot reply to a deleted message.

### `nothing<>`

Arguments - none

Behavior - this action does nothing and always passes, and is primarily intended for debugging.

## Quirks and Features 

- As a safety measure, an FA will NOT execute naturally if there are no filters setup. Add the `true()` filter to bypass this.