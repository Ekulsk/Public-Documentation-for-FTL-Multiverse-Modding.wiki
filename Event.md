`<event/>` is the primary tag for creating events, the bread and butter of FTL content. 

# Attributes
Attributes are not always required. When an event is uniquely being called in the choice of another event, there is often no need for an attribute.

## Unique
`unique="true"` 

This attribute determines whether an event is allowed to load twice within the same sector. By default, it is set to false. It's good practice to set this to true at the beginning of an event unless the event is generic enough that it could happen multiple times. Avoid making an event unique unless it is the original event.

## Name
`name="[EVENT_NAME]"` 

From a top level perspective, each event-narrative will need a unique name. However, it's not required for every single choice-event to have a name, especially since most choice-events are unique to the event they are a part of. If multiple options have the exact same outcome, it's recommended to use a name instead of repeating the exact same text.

There are quite a few naming conventions. For instance, a nebula event's name should start with `NEBULA_`, and a clearing event's name should start with `CLEARING_`. A distress event should be preceded with `DISTRESS_`. Typically, in a faction's sector, use the faction's name within the event. 

## Load
`load="[EVENT_NAME]"`

Calls the event that is with the name attribute `[EVENT_NAME]`. Because the event elsewhere already has all the relevant information, you will never need any elements. In other words, you will always be writing `<event load="[EVENT_NAME]/>". Importantly, you **cannot** load an event this way within its own choice structure. This will crash the game. There are other ways to do this, see `<loadEvent/>` for more information.

Much of the time, this is used when event is loaded from a <choice/> tag. The other situation it's used in is within the `<eventList/>` tag. These serve the dual purpose of being loaded from `sector-data.xml` to pick which events the player will encounter, and they are used to give a random outcome from a list. More information will be at the eventLists page.

# Valid tags
Again, events do not technically require any other tags to avoid crashing the game, but it should be noted that an empty event will do absolutely nothing, unless you're loading another event as mentioned before.
* `<text>Event text</text>` : The text tag is not technically required. Most tags will work even if the text tag is empty. However, if no text is used, then the event box will not pop up and the choices will not load. Note that special characters will not load. Note that you can also load text, `<text load="[TEXT_NAME]"/>`, in case you want to pull from a `<textList/>`
* `<choice>` : As before, if the <text> tag is empty, they will not load. See the choice page for more detail.
* `<ship/>` 
* `<autoReward/>` 
* `<quest/>`
* `<weapon/>`,`<drone/>`,`<augment/>`
* `<remove/>`
* `<crewMember/>`
* `<boarders/>`
* `<removeCrew>`
* `<modifyPursuit/>`
* `<distressBeacon/>`
* `<reveal_map/>`
* `<system/>`
* `<upgrade/>`
* `<damage/>`
* `<status/>`
* `<enemyDamage/>`
* `<item_modify/>`
* `<img/>`
* `<fleet/>`
* `<status/>`
* There is a ton of stuff that Hyperspace offers that I will have to return to at a later date.