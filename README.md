<img src="app/icon.png" width="96" alt="">

# Plex (for astraOS)

The films, series and music of your [Plex](https://www.plex.tv) Media Server on
[astraOS](https://github.com/tnuproject/astraos), in an app written in Lyra and drawn by the system
itself, with **Bubble Motion**, its springs.

> **Not affiliated with Plex.** This is not an official app. Plex, Inc. neither made, approves nor
> supports it. "Plex" and its logo are trademarks of Plex, Inc.; they are used here only to say which
> server the app connects to.

## How it looks

The arrangement follows Plex's new apps: the window takes the four colours of the film under the pointer, its
picture goes over into them, the title stands large (with its own lettering, if the server has it), and Home,
Libraries, Search and the Watchlist are in one bar at the top. It is drawn anew in Lyra; no code and no
pictures of Plex are in it.

## What it does

- Signs in with a short code at [plex.tv/link](https://plex.tv/link): the app never sees the password.
  Or straight to a server in the same network, by its address.
- Changes between the users of your Plex Home, with their PIN: each has their own list, and sees what they
  may see. The app remembers the last one, or asks each time it opens.
- Continue watching, what is new, search; each library with what the server recommends, all of it by genre,
  order and "not seen yet", and its collections.
- Your Watchlist: the bookmark on a film or a series, and a page with all of them.
- Films, seasons and episodes, with marks for what has been seen; the server learns where you stopped.
- Its own player: languages, subtitles (also those beside the film), skip the intro and the credits, the
  next episode, a small window that stays on top, and a quality for home and one for elsewhere.
- Music: artists, albums and tracks, with a bar at the bottom.

Photos, live television, downloads, and the free films and series of Plex itself are only in Plex's own
apps.

## What it is made with

- The interface that Plex describes for apps at [developer.plex.tv](https://developer.plex.tv). No code
  of Plex is in the app.
- [mpv](https://mpv.io), by its contributors (GPL 2 or later): the player that comes with astraOS shows
  the films. It is part of the system, not of this package.

## On phones

The phone version is written in Lyra too (`app/phone/src`): the same way to the server (`app/src/line.lyra`), with pages laid
out for a phone, the users of the server, going on where one stopped, and a player that turns with the phone.
There [ExoPlayer](https://developer.android.com/media/media3) (AndroidX Media3, Apache-2.0) plays, as part of the player that astraOS
puts around the app.

## Building

The app has no program of its own: `app/` is all of it.

    apkg check app
    apkg pack app -k KEY -o plex-for-astraos.apkg

`apkg` is in the repository of [astraOS](https://github.com/tnuproject/astraos).

## Licence

GNU GPL, version 3 or later. The icon belongs to Plex, Inc. and is not covered by it.
