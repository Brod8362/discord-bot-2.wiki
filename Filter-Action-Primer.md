# Filter Action Primer

All you need to know about using Filter Actions to their fullest 

### Sections 
* [What are 'Filter Actions'?](#what-are-filter-actions)
* [Usage](#usage)
* [Examples](#examples)
* [Command list](#command-list)
* [Filter list](#filter-list)
* [Action list](#action-list)
* [Quirks and features](#quirks-and-features)

## What are 'Filter Actions'?

Filter actions are a powerful way to moderate your server. They're fully customizable, meaning you can adjust them to your heart's content to do exactly what you want. Basically, they apply a set of filters to every single message sent in your server. If they meet all of those filters (which you define), then it performs all actions you define. Everything is fully customizable to your liking.

Throughout this guide, Filter actions will be referred to as FAs for the sake of brevity.

## Usage

FAs are controlled by the `filteraction` command, invoked by `[filteraction` (or `[fa` for short.)

There are 7 main subcommands you need to know about. `add`, `remove`, `test`, `trash`, `aa`, `af`, and `list`.

In a nutshell:

`test` allows you to test an FA against your own message, and get detailed information about what filters passed and which didn't.

`add` (alias: `a`) allows you to add new actions or filters to a new or existing FA.

`remove` (alias: `r`) allows you to remove actions or filters from an existing FA.

`trash` allows you to entirely remove an FA.

`availableActions` (alias: `aa`) allows you to see all of the available actions, and the parameters they need. More detail is included in the [action list](#action-list)

`availableFilters` (alias: `af`) allows you to see all of the available filters, and they parameters they need. More detail is included in the [filter list](#filter-list)

`list` allows you to see all of the FAs active on your server and some quick details about them. You may optionally provide the name of a specific FA to see only it's details.

`multiadd` is like add, but you can add several filters/actions at once. This is strictly incompatible with spaces, making it mostly unsuitable for filters like `matchesRegex()` or actions like `reply<>`

To add the filter `isAdmin()` to the FA `myFirstFA`, run this command:

`[fa add myFirstFA isAdmin()`

The FA `myFirstFA` will be created automatically, and is instantly live. All actions run on every message sent, so you should adjust your FAs accordingly.

Note that filters can be inverted, using `!`. For example, if you want to match when someone is NOT an admin, you would use `!isAdmin()` instead of `isAdmin()`. This is only applicable to filters.

Now, let's add an action to our FA. 

`[fa add myFirstFA pin<>`

Now, we've added the `pin<>` action to our FA. Now that we have both a filter and an action, our FA is now live. If a person with the ADMINISTRATOR permission sends a message in any channel, the bot will pin that message.

Let's say we want to change our action to reply instead of pin. The first step is removing the pin action, like so:

`[fa remove myFirstFA pin` 

Notice how we do NOT need `<>` here. When removing, you don't need to specify the arguments or even if it's a filter or action, you just need to complete the name. Let's make our FA instead reply, like this:

`[fa add myFirstFA reply<hello, you are an admin!>`

Now, if an admin sends a message, they will get a reply saying `hello, you are an admin!`. If we want to entirely get rid of our FA because we think it's silly, then we can just do this:

`[fa trash myFirstFA`

As you can see, the `reply<>` action has something inside of it. This is called an `argument`, and it can change how the filter or action behaves. Not all filters or actions have arguments, but when they do they're required. More detail can be found in the [filter list](#filter-list) and [action list](#action-list).

If you make a cool FA and want to test it, you can use the `test` subcommand. For example, if we wanted to test our action `myFirstFA`, you'd just run:

`[fa test myFirstFA`

and it would give you a detailed printout of everything about your FA, including which filters passed, which didn't, and which actions succeeded (assuming all filters passed). This is useful for testing more complicated FAs.

## Examples
__A filter that kicks a user if their message contains over 20 pings.__

`[fa multiadd pingAutoKick hasPings(20) kick<>`

`[fa list pingAutoKick`

> `pingAutoKick: filters [hasPings(20)], actions [kick<>]`

__A filter that bans anyone who says "potato"__

`[fa multiadd potatoBan matchesRegex(.*potato.*) ban<0>`

`[fa list potatoBan`

> `potatoBan: filters [matchesRegex(.*potato.*)], actions [ban<0>]`

__The Thanos filter: it bans everyone who sends a message__

`[fa multiadd thanosSnap matchesRegex(.*) ban<0>`

`[fa list thanosSnap`

> `thanosSnap: filters [matchesRegex(.*)], actions [ban<0>]`

## Command list

`<> = required arguments, [] = optional arguments, ... = infinite arguments (space delimited)`

### add \<faName\> \<filterOrAction\>

> Aliases: `a`

> Description: Add a new filter or action

### multiadd \<faName\> \<filterOrAction\> [moreFiltersOrActions]...

> Aliases: `ma`

> Description: Like add, but for multiple filters or actions. Incompatible with spaces, making it unsuitable for actions with string inputs.

### remove \<faName\> \<filterOrAction\>

> Aliases: `r`

> Description: Remove a filter or action

### test \<faName\> [extra content]

> Aliases: none

> Description: Test a given FA on your message, with verbose results.

### list [faName]

> Aliases: `l`

> Description: List all FAs on the server, or see the config of a specific one.

### trash \<faName\>

> Aliases: `t`

> Description: Delete an entire FA.

### availableFilters

> Aliases: `af`

> Description: See available filters.

### availableActions

> Aliases: `aa`

> Description: See available actions.

## Filter list

### `isAdmin()`

> Arguments - none

> Behavior - filter passes when message author has the ADMINISTRATOR permission.

### `hasPings(count)`

> Arguments - count (number)

> Behavior - filter passes when message has `count` or more user pings.

### `hasRolePings(count)`

> Arguments - count (number)

> Behavior - filter passes when message has `count` or more role pings.

### `hasInvite()`

> Arguments - none

> Behavior - filter passes when message has one or more discord invite in it.

### `hereFor(minutes)`

> Arguments - minutes (number)

> Behavior - filter passes when user has been in the server for LESS than `minutes` minutes.

### `hasRole(roleid)`

> Arguments - roleid (role id)

> Behavior - filter passes when user has role with ID `roleid`

### `matchesRegex(pattern)`

> Arguments - pattern (string)

> Behavior - filter passes when message contents match regex pattern `pattern`. Only requires a partial match.

### `msgLength(chars)`

> Arguments - chars (number)

> Behavior - filter passes when message length is longer than `chars`.

### `true()`

> Arguments - none

> Behavior - filter always passes. Useful for bypassing the safety measure.

### `contains(content)`

> Arguments - content (string)

> Behavior - filter passes when message contains `content`

### `mentionsRole(roleId)`

> Arguments - roleId (role id)

> Behavior - filter passes when message contains a mention to role with id `roleId`

### `pingsEveryone()`

> Arguments - none

> Behavior - filter passes when message contains a ping to @everyone.

### `inChannel(channelId)`

> Arguments - channelId (channel id)

> Behavior - filter passes when message was sent in the channel with ID `channelId`

## Action list

### `assignRole<roleId>`

> Arguments - roleId (role id)

> Behavior - assign the message author the role with ID `roleId`

### `ban<days>`

> Arguments - days (number)

> Behavior - Ban the user and delete `days` worth of messages.

### `delete<>`

> Arguments - none

> Behavior - delete the message. Will fail if MANAGE_MESSAGES permission is not granted.

### `kick<>`

> Arguments - none

> Behavior - kick the author of the message. Will fail if KICK_MEMBERS permission is not granted.

### `pin<>`

> Arguments - none

> Behavior - pin the message to the current channel. Will fail if MANAGE_MESSAGES permission is not granted, or if the pins are full (50).

### `reply<content>`

> Arguments - content (string)

> Behavior - reply to the message with the content `content`. 

### `sendPM<content>`

> Arguments - content (string)

> Behavior - send a private message to the user with content `content`. Useful in conjunction with `delete<>` as you cannot reply to a deleted message.

### `nothing<>`

> Arguments - none

> Behavior - this action does nothing and always passes, and is primarily intended for debugging.

### `send<channelID, content>`

> Arguments - channelID (text channel ID>, content (string)

> Behavior - sends a message `content` to channel with id `channelId`

### `removeRole<roleId>`

> Arguments - roleId (role id)

> Behavior - remove the role with ID `roleID` from the message author


## Quirks and Features 

- As a safety measure, an FA will NOT execute naturally if there are no filters setup. Add the `true()` filter to bypass this. 
- Filters are represented with () and actions are represented with \<>. This makes it easy to tell them apart at a glance.
- The multiadd subcommand is handy for making quick, basic filters, simplifying things down to just one command.