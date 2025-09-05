This is a description of filters such as the ones used by ApparelRestrictions and filters to block hediffs or genes.

There are 5 types of filter lists which are all written the same but have slightly different behaviour and priority.

Starting from the lowest priority to the higher...

## Acceptlist
Acceptlist declares that an item is "accepted". This does nothing unless the default behaviour is to not be accepted.

For example eating the "chemfuel" diet is not permitted by default.

You can think of it as a whitelist that doesn't prevent unlisted entries.

## Whitelist
A whitelist will permit the listed items and forbid anything not listed.

Whitelisting chocolate and ambrosia in a pawn's diet would mean that they can now eat nothing but chocolate and ambrosia.

## Blacklist
A blacklist will forbid anything not listed. This includes whitelisted items.

## Allowlist
Anything listed will be "force-allowed" even if otherwise excluded by blacklists/whitelists.

This is often used to add "exceptions". For example a character who cannot wear anything... except for a visage mask and crown!

## Banlist
Identical to blacklists, but has priority over an allowlist.

Use this when you definitely want something to be filtered away.