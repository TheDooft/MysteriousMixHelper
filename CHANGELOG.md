# Changelog

## v1.1.1

- Updated for World of Warcraft 12.1.7. No functional change: the quest, the achievement and its ten criteria are the same in this build.

## v1.1.0

- The window no longer slams shut the moment you hand the mix in. Turning the
  quest in takes it out of your log, which used to fail the "are you on the
  quest" test and close the window on the exact frame the new tick was about to
  appear. It now holds its ground, and stays available at Ofi for the rest of
  the day to say the mix is already spent.
- A row credited while you are watching gets a flourish: a green wash swells
  and fades, and the tick lands oversized and settles.
- Ingredient tooltips say which treasure to look for — Cracked Canopic Jar,
  Venom-Clotted Bauble, Singing Shell — one per ingredient.
- French corrections: the quest is *Mixture mystère*, the achievement
  *Mystérieuse maîtrise des mixtures*, and the zone *Île Annelée*. All three
  were names this addon had invented rather than looked up.

## v1.0.0

First release.

At Ofi the Sly, during the Mixing Mysteries daily on The Coiled Isle:

- All ten ingredient combinations, laid out against what is actually in your
  bags — a bank is no use standing in front of her.
- The ones the **Mysterious Mix Master** achievement already has are ticked off
  and dimmed, so there is nothing to cross-reference.
- One mix is suggested: of the ones you can afford today, the one that leaves
  the most of the others still within reach.
- The footer totals what your remaining combinations still need, which is what
  you actually want to know before going treasure hunting.
- On a character that cannot take the daily yet, it says what is left to do
  first — campaign progress is per character even though the isle is not.
- It also says when today's mix has already been spent, including when another
  character in your warband spent it.
- Offering names come from the achievement's own criteria, so they arrive in
  your language. Interface strings are in English and French.
- Ofi's cauldron simmers away behind the table. `/mmh bubbles` if you would
  rather it did not.

`/mmh` to open the window anywhere, `/mmh help` for the options.

The table of combinations is Lazey's work, from their comment on the Wowhead
achievement page. Thank you.
