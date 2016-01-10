Before Slack there was IRC. There still is IRC, but Slack is more popular. What can we do to create a better integration of the two in the new app? Or do we not need to do that? Please discuss.

* http://whatthefuck.computer/blog/2015/11/01/on-the-balkinization-of-my-chat-communities/

##### Saving relevant quotes from #comminuty-development before there are lost to the aether (ok, it's pretty much just @seancorfield at the moment):

@seancorfield "A couple of Slacks I'm on have tried full-on IRC bridges and they're an ugly experience (for both sides) since they have to fake the to/from accounts in bridged messages and they don't will any of the rich formatting or multimedia on the Slack side."

@seancorfield "#clojure on freenode is much smaller then this Slack community and there's a huge overlap in the actual participants
... I'd say there's probably only a small number of folks who are IRC-only (compared to 4,400 here, rather than 700? on IRC)."

@seancorfield "it must have the low barrier of entry that Slack provides (which is why IRC has never grown to the level that Slack has).

IRC is great as a plain text communications tool for communities but it’s a pretty sucky UI/UX, even with the nicest clients. And even with those clients, you’re still confronted with servers and ports and a bunch of IRC mumbo-jumbo that is irrelevant to "having and growing a community".

If you want to bolt file uploading, code snippets, formatting, pasting images inline, sharing links that auto-expand and a whole bunch of features on top of IRC, you’ve got to also consider how all that affects the users of the underlying IRC rooms. You also need to consider community administration: Slack allows an administration team to manage user accounts, permissions, integrations and so on.

Even on a closely controlled IRC server, maintaining decorum in a community is nigh-on impossible: have you seen the drive-by trolling and abuse that happens on Mozilla’s IRC servers in the Rust community, for example?

I gave up on the Rust IRC community because they seemed unable to prevent spamming to a level that was making rooms unusable. *On their own servers*

...

"I would be interested in seeing why people have latched onto Slack vs. IRC." — mostly because of the issues with IRC I listed above, which Slack does not suffer."

@shaun-manhood "Yeah, that's my main reason as well - I kept thinking of going on the IRC channel but never wanted to put in the effort."

# IRC Bridge

Just because one implementation of a bridge does not handle multimedia integration very well does not mean that all possible bridge implementations would suffer the same.

​Also, "fake handles" might not be an issue: why not just clone whichever handle the person is using on whichever side to the other side (unless there is a collision and then just append _N)?

And, regarding the potential for abuse/trolls from the IRC side polluting the "nice UX" side-- I would expect that the IRC channels themselves are already moderated/supervised so this wouldn't be an issue any more so than it already is for the IRC folks.

# IRC vs something else

Discussion from HN here: https://news.ycombinator.com/item?id=10494224

See also: https://twitter.com/patio11/status/660931499680657409
