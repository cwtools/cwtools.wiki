Admin:
* Add scope list from blackninja to wiki

Errors:
* Undefined but used variables
* Events: is_triggered_only + mean_time_to_happen
* Events: Scopes used in wrong scope
* Events: Triggers used in wrong scope
* Events: Effects used in wrong scope
* Events: event_target is not defined but is used in effect/trigger
* Parser: find multiple errors in same file
* LOcalisation: Don't raise an error for "[Root.GetName]", e.g. ignore single word or single set of brackets


Warnings:
* Events: (title, desc, picture, location, show_sound, diplomatic, picture_event_data) + hide_window
* Localisation: Key used but not defined (how do you know it's a key?)
* Localisation: Custom localisations (e.g. mandarin)
* Effects/Triggers: The same named event_target is used in two places
* Event: is_triggered_only = yes and never called
* Event: Dead code detection, events that are never called
* Event: This trigger should be a pretrigger

Info:
* Unused but defined variables
* Unncessary scopes (E.g. save_event_target_as inside a prev)

Performance improvements:
* never use any_planet or every_planet if you are not in system scope

Game errors to investigate:
* Component template key used multiple times: SMALL_ARMOR_2
* component SMALL_ARMOR_2 has no icon. file common/component_templates/ex_utilities_hull_reinforcement.txt

Extension:
* Show warning if no mod files are found

Blue sky ideas:
* Test docs
1. Parse all triggers 
2. Create an event which contains each scope
3. In each scope test every trigger that claims to support that scope
4. Run game and check they're not lying
* Add better effect/trigger scope calculation for *recursive* effects/triggers
* Generate list of all scopes used in each scope (to update wiki)
* Deal with file overwrite order

Notes:
* regarding armies - you might want to add a check that makes sure whatever new army types have been made are also defined under /country_types - the AI will not build new armies if they are not defined there, this is also true of new ships and the like. ALSO - the name list- these need to specify the new armies/ships to function.
* Locs: 00_map_modes.txt
* Exnihil: copy all ai_weights from ai mod to gratak
* Something else you could check (a niche error bit one I've made several times) is that what comes after picture ( = x or in a = { with a trigger) leads somewhere, i.e. to a sprite name in the interface file. Vanilla helpfully tells you if you have no entry, but not if you have a typo in it or some such
(And then it shows as blank obviously)
* I've been screwing around with building tags
It appears the game only loads 'em if they have white space above and below them. In this instance an empty line above the tags and another below them.
* Also, once you do define them properly the game generates 2 modifiers for each tag, and these require localisation.
Same for component tags
* Btw @Dayshine (cwtools) I can tell you that going from starbase to system scope produces errors
* The one I said with a few variations + I used add_modifier in a limit statement (and then copied it 6 times) (it was in an option)(edited)
I also referred to a non-existent scripted trigger in scripted_locs(edited)
And I said "controller = root" instead of "controller = { is_same_value = root }"(edited)
(In the main body of an event)
And I also forgot to define an event target :stuck_out_tongue:
...so a fairly impressive list :stuck_out_tongue:  But the event (or rather, the 5 events) was much more complex that I thought at first
* Blackninja: It is not safe to use "Tile" when already in "Tile", "this" is ok, but rarely needed.
* opening a file doesn't work
* Localisation: Add triggered_effect key
* Triggers: Detect always false blocks (eg has_authority is mutually exclusive)

-checking event targets (are they defined, is the scope right)
-in localisations, does the scope/event target of the localisation commands exist
-in locs, does the command exist
-also in locs, does the other localisation referenced to exist
-in scripting, check "target/who/country = scope" is correct
* add a warning for ROOT in a scopeless evvent
* Btw, for starbases, you can't add_modifier to a starbase in that scope (that's what I was testing, it works as a fleet or ship)
* Add file-level error ignores (vim modeline?)
* Add file-level autocomplete exclusion (folk to exclude internal scripted effects)
* Scripted effect description from comments
* @Dayshine (cwtools) count_tile requires a limit field (trigger docs omit this). Can you add a check for limit field for all such counts? E.g. count_pop, count_tile.
* its not only for them - a lot of things can use modifier = { factor/add = x <triggers> } are you checking these? random-list
* it would also be helpful, if you had a scripted effect that you invoked from different actions, that used FROM/PREV/PREVPREV/* and they had different values coming from different events
to be notified, like "hey idiot, from this event that refers to a ship, and from this event that's a planet, wtf dude"
* What about whenever your cursor is somewhere it highlights the relevant bit
Like, if you're inside the PREV, then every_country is highlighted(edited)
* So, for each option, take all effects in option (+ after).
Exclude custom_tooltip, hidden_tooltip, tooltip
Check each effect against a list of bad tooltip effects (event calls, tile scope effect, every_ scope effect for now), and show "info" message for them
Check max depth of scope changes, show message if it gets too deep
Check number of effects, if really high, show message?(edited)
* Thing that occured to me the other that might not occur to many - people should be warned if they use break = yes inside every_ scope
* Investigate using effects to generate custom_tooltips in trigger blocks
* Building tag loc and war goals loc
* seems the tool doesnt check if a tech being referenced in prerequisites or has_technology actually exists
* Ok, so I should raise a warning if you every put more than one thing in a NOT
Saying NOT should not be used with multiple children, please use NOR or NAND
* Localisation ins cripted triggers
* This is more for mod compilation makers, to find out if duplicate assets are in the same mod
ie say two mods overwrite the same building?
* Detect localisation keys in localisation strings without $$ (e.g. forgot to put $$ around key)
* Check create_leader sets traits of same type as leader type
* [00:03:51][opinion_modifier.cpp:488]: Failed to find opinion modifier "opinion_status_quo_not_accepted" in database.
* Check l_english at start of file
* Check generated modifier loc
* the condition field on terraforming links, apparently works like allow - to the extent it displays the triggers in it. It thus requires custom_tooltip to be displayed correctly.
* yup, you're not validating the key in categories for localisations.
* Dayshine you wouldn't be able to add an ability where its supposed to be NOR but is NOT instead to auto change them all?
* Validate scripted log files
* Check for duplicate events IDs (with letters: namespace.1 and namespace.1a are the same)
* If you want to write e.g. "add_opinion_modifier = { xxx }", it would be nice if it put in the obligatory stuff inside i.e. who = and modifier =
* Error on duplicate triggers (identical left and right)
* Update syntax highlighting to not call values string (this breaks completion in vscode)
* Refresh cache config rules types
* Detect added files for "filepath" validation
* Detect unnecessary AND inside top level 
* it seems that in almost all instances if you do a check on orbit = { without exists = orbit first it will throw an error. I recommend you add a check for exists = first, this will certainly improve codes and prevent all sorts of unexplained bugs
also - in the strategic_resources file. The prerequisite_for_visibility field requires an exists = this for checks on country scope not to throw errors. I have thoroughly tested this.
except stuff like always = yes or always = no ofc
* Warn about UI unfriendly triggers/effects being used in tooltip (this also applies to some common entity blocks)
* Localisation_synced only error on missing "NAME_" (But there are exceptions!)
* random_names validate the special localisation strings
* the first is if I trigger an event from another event with a time delay and then refer to from in the second event, ideally I should check that from still exists in that case (esp. for country events)
the second, which is actually very important for me, is a warning for if I refer to "from" and from is the same as root
I have done this a few times, because in my diplomatic events I basically have the event on the one side and then do "from = { country_event ... }" so I am jumping between froms
the problem is that it is easy to miss a from
and then huge nonsense happens, like recently when I had the country establish a relation flag with itself
anyway, I can't really think of a case when it would be desirable to do from when from is root, so a warning that this isn't good coding would be good
* I have noticed that completion is not working in modifiers to random lists (it checks stuff, it's just that the completion suggestions are haywire)
another thing  I have seen is that potentially missing event targets are flagged up, but when you click on it to investigate the error disappears
* Localisation check for “” ‘’ – and reject (special quotes and hyphen)
* scrollbarType validate button names inside
* validate.mod files
* config rule for matching shader keys
* completion adds extra =
* completion for effects should be ` = yes`
* cb loc
* on_game_start = x { doesn't error
* may you also add warning if scripted effect/trigger/event never used
* i have another suggestion, if event target saved in thing 0, and you call it in thing 1, you need check if it still exists depends how event chain distributed in time
if the next event have a year delay, it may also go wrong, if the fleet or country die
* did i requested check for trigger duplication? for example
every_country = {
            limit = {
                is_country_type = awakened_fallen_empire
                is_country_type = awakened_fallen_empire
            }
* whats about warning if seted flag never used?
* also can you add autocomplete suggestions sorting by frequency?
* Can you add a notification for if you use modifier in an mtth event saying something like "MTTH events with modifiers are polled every day for each object in the specified scope (country, planet, pop etc). This may affect performance. Use with caution."
* yeah each slot used once per section. Component slots unique named once each
* Is it possible to warn user if they have trigger block in anomaly event?
* Also probably "outcomes have more strict limits that category" but not entirely sure about rules and if it's really necessary. If outcomes are max_once_global, but parent event is not, there's a risk of all outcomes being snatched between spawning and investigation
*Think you can do a check for unused triggers, effects and events too?
* Follow program flow for clear event target followed by used event target
* Choose level of errors in user settings
* Unexpected node exists in every_fleet_in_system
[CW241] Unexpected node exists in every_fleet_in_system
[CW103] unknown effect exists used.

can you change error message to something like "used trigger in effect node"
* Autocomplete intelligently after dots
* Completion for "hidden_effect"
*every new pop category should have plural
like pop_cat_hfe_pop_cat_brainworm_reservation_plural
add warning pls
* So any trigger that isn't inside hidden or inside success/fail text for desc
* [GetDate_21510]
The numbers represent the number of days in the future

* Type extension setting
* Multiple paths for complex enum