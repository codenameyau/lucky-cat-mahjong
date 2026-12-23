# Play Mahjong background music

Tracks by Kevin MacLeod ([incompetech.com](https://incompetech.com)),
licensed under [Creative Commons: By Attribution 4.0](https://creativecommons.org/licenses/by/4.0/).
Each was levelled to -23 LUFS (ITU-R BS.1770 integrated loudness, as EBU R128),
so no track plays louder than another, then re-encoded from the original MP3 to 48 kbps
HE-AAC (`.m4a`, `afconvert -f m4af -d aach@44100 -b 48000 -s 0`) to keep the site and the offline
download small. Nothing else was changed, except in the First Christmas theme's tracks (below).
`scripts/loudness.js` measures them.

Which tracks the game plays is `TRACKS` in `js/mahjong-music.js`. They play shuffled:
every track once before any plays again, then reshuffled, and the music plays on from
one game to the next. Add one with `node scripts/add-music.js`
([docs/music.md](../../../docs/music.md)); it writes this file.

Credit, as shown on the play page:

> Music by Kevin MacLeod (incompetech.com), licensed under Creative Commons: By Attribution 4.0.

| File | Track | Instruments | Length | LUFS |
| --- | --- | --- | --- | --- |
| `ishikari-lore.m4a` | [Ishikari Lore](https://incompetech.com/music/royalty-free/index.html?isrc=USUAN1100192) | Koto, Flute, Percussion | 2:44 | -23.0 |
| `shenyang.m4a` | [Shenyang](https://incompetech.com/music/royalty-free/index.html?isrc=USUAN1600066) | Erhu, Pipa, Yangqin, Percussion | 2:31 | -23.0 |
| `eastern-thought.m4a` | [Eastern Thought](https://incompetech.com/music/royalty-free/index.html?isrc=USUAN1100682) | Strings, Metals, Percussion | 4:22 | -23.0 |
| `ripples.m4a` | [Ripples](https://incompetech.com/music/royalty-free/index.html?isrc=USUAN1100691) | Koto | 3:25 | -23.0 |
| `senbazuru.m4a` | [Senbazuru](https://incompetech.com/music/royalty-free/index.html?isrc=USUAN1100821) | Koto, Synth, Cello, Flute | 1:34 | -23.0 |
| `finding-movement.m4a` | [Finding Movement](https://incompetech.com/music/royalty-free/index.html?isrc=USUAN1100693) | Koto, String Ensemble | 1:56 | -23.0 |
| `guzheng-city.m4a` | [Guzheng City](https://incompetech.com/music/royalty-free/index.html?isrc=USUAN2100001) | Guzheng, Percussion (Dhol) | 1:54 | -23.0 |
| `mountain-emperor.m4a` | [Mountain Emperor](https://incompetech.com/music/royalty-free/index.html?isrc=USUAN1700012) | Taiko Drums, Gamelan | 3:20 | -23.0 |
| `river-fire.m4a` | [River Fire](https://incompetech.com/music/royalty-free/index.html?isrc=USUAN1700055) | Drums, Hang Drum, Bells, Flute | 6:40 | -23.0 |

## The First Christmas theme's tracks

Played instead of the others while the theme is on, more quietly (`THEME_MUSIC` in
`js/mahjong-music.js`). By the same composer, under the same license. Besides the levelling, their
quiet and loud passages were brought closer together, silence at the ends was trimmed and the last
2.5 seconds fade out.

| File | Track | Instruments | Length | LUFS |
| --- | --- | --- | --- | --- |
| `silent-night.m4a` | [Silent Night](https://incompetech.com/music/royalty-free/index.html?isrc=USUAN1100075) | Piano | 2:11 | -23.0 |
| `angels-we-have-heard-on-high.m4a` | [Angels We Have Heard on High](https://incompetech.com/music/royalty-free/index.html?isrc=USUAN1100329) | Clarinet, Horn, Strings | 2:26 | -23.0 |
| `it-came-upon-a-midnight-clear.m4a` | [It Came Upon a Midnight Clear](https://incompetech.com/music/royalty-free/index.html?isrc=USUAN1100191) | Piano, Violin, English Horn | 4:26 | -23.0 |
| `oh-little-town-of-bethlehem.m4a` | [Oh, Little Town of Bethlehem](https://incompetech.com/music/royalty-free/index.html?isrc=USUAN1100307) | Piano | 1:47 | -23.0 |
| `oh-holy-night.m4a` | [Oh Holy Night](https://incompetech.com/music/royalty-free/index.html?isrc=USUAN1100127) | Piano | 4:02 | -23.0 |
| `dance-of-the-sugar-plum-fairies.m4a` | [Dance of the Sugar Plum Fairies](https://incompetech.com/music/royalty-free/index.html?isrc=USUAN1100270) | Full Orchestra, Celesta | 1:46 | -23.0 |
