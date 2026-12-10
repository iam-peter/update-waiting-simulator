# Update: Waiting Simulator

A browser game about the part before the game. You sat down to play, and
the game wants a 98.6 GB update first: 40 real hours of downloading,
verifying and installing. Pass the time in a softly lit 3D room by
drinking sparkling water, scrolling on your phone, or staring into
oblivion. Progress keeps going while the tab is closed. There are
trophies, some of them secret, and you can share your trophy cabinet as
a link.

**Play:** https://iam-peter.github.io/update-waiting-simulator/

## Origin

Based on the comic
[“squad up”](https://www.instagram.com/p/DI7ui1CJ-jr/) by
[Andy Babbitz](https://www.instagram.com/andybabbitz/), posted in
April 2025. Its fake game box, *UPDATE: Waiting Simulator*, gave this
game its name and its three activities: drink a sparkling water, scroll
on your phone, stare into oblivion.

The hands on the activity cards are from Microsoft's
[Fluent Emoji](https://github.com/microsoft/fluentui-emoji) (MIT), and
the cat in the room is the low-poly
[Cat](https://poly.pizza/m/qKICY6xla2) by
[Quaternius](https://quaternius.com/) (CC0), embedded in the page.

## Running it

It is one self-contained `index.html`. Open it straight from disk or
serve the folder with any static server. The 3D room loads three.js from
jsDelivr; without it, the game still runs, just without the room.

Saves live in the browser's localStorage under `uws.v1`.
