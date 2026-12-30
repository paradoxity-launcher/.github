# Taking part

Thank you for wanting to. This page holds for all our projects.

## Reports and ideas

Look whether somebody was faster, then open an issue. One thing per issue. A picture or a short clip says more than a page of text, and "it happens every time after I …" is worth gold.

## Bring a port

**Anyone can, and you don't have to ask first.**

1. **Take the [kit](https://github.com/paradoxity-launcher/kit).** The guide, the header, the packing tool and a small sample game are in it. What your game takes from it is under the MIT licence, so your port keeps its own.
2. **Try it** in a debug build of the [launcher](https://github.com/paradoxity-launcher/launcher). That one also starts packs nobody signed.
3. **[Show it to us](https://github.com/paradoxity-launcher/kit/issues/new?template=port.yml)** when it runs: what it is, where its source is, and which parts are by others.
4. **We look through it,** build it ourselves and try it on devices. If we see a way to make it faster or cooler, you get it from us.
5. **We sign it,** and it appears in the launcher under your name. Every right to your work stays with you, and when you want it gone, it goes.

Why the fourth step? A port is a program that runs on other people's devices. The launcher that players have starts only what is signed, and there is no switch for that. So nothing gets a signature that we haven't seen from the inside.

What we look for: that it does what it says, writes only where the launcher lets it, loads no code from elsewhere, opens no connections of its own (playing together goes through the launcher), shows no ads, asks for no money, and sends nothing about players.

A port may have any licence that lets us hand it on, the GPL as well. The launcher is under the GPL itself, with a [written permission](https://github.com/paradoxity-launcher/launcher/blob/main/NOTICE.md#games-keep-their-own-licence) that games don't have to be.

## Changes

1. **Something small** (a typo, a clear mistake): just send a pull request.
2. **Something larger:** open an issue first and wait for a yes. We would hate to turn down a week of your work because it goes another way.
3. **Keep it small.** One change per pull request. Tidying up goes into one of its own.
4. **Try it.** The README of each project says how to build and test. Say what you tried it on.
5. **Leave the docs true.** If your change makes a sentence wrong, change the sentence too.

Code should read like the code around it. Comments say why, not what. Texts for players are short and in plain English: [Design](https://github.com/paradoxity-launcher/launcher/blob/main/docs/DESIGN.md).

## What we can't take

- Files of a commercial game, in any form: data, pictures, music, keys, or code copied out of it
- Code without a licence
- Code by others under the GPL, inside the launcher or the kit. Ours is GPL too, but with a permission for games that only the makers of a code can give. In a port of its own it is welcome
- Art, sounds and letters you didn't make and that have no free licence
- Anything that sends data about players somewhere, shows ads or asks for money

## Licence

What you send is yours, and you agree to hand it on under the licence of that project, with everything that stands in its NOTICE.md. If parts come from somebody else, name them and their licence in the pull request.
