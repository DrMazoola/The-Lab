# Music Player Daemon

Used as a media player in Home Assistant.  There are two instances running on the server.  The first is used to play music, primarily internet radio streams.  The second instance is used to make announcements.  Both are controlled by Home Assistant.  This configuration allows a Home Assistant script to dip (or pause the Shairport player) the music MPD player and make a TTS announcement at full volume.

Features that are important:
* Home Assistant integration is available
* Able to run on a headless system
* Supports playing internet streaming radio
* Supports smb drive location for media folder
* Able to run multiple instances

### Soma.fm playlist updates
Soma.fm periodically changes url of stream address, but provide a static playlist (.m3u) link. A cron job is used to re-download the stream playlist every night.

#### Cron
/etc/crontab

```30 1 * * * sh /usr/local/bin/somafm_playlist_update.sh```

#### Update script
```
#! /bin/bash
wget https://somafm.com/m3u/insound130.m3u -O /var/lib/mpd/playlists/insound130.tmp && mv /var/lib/mpd/playlists/insound130.tmp /var/lib/mpd/playlists/"SomaFM - The In-Sound.m3u"
wget https://somafm.com/m3u/bossa130.m3u -O /var/lib/mpd/playlists/ibossa130.tmp && mv /var/lib/mpd/playlists/ibossa130.tmp /var/lib/mpd/playlists/"SomaFM - Bossa Beyond.m3u"
wget https://somafm.com/m3u/illstreet130.m3u -O /var/lib/mpd/playlists/illstreet130.tmp && mv /var/lib/mpd/playlists/illstreet130.tmp /var/lib/mpd/playlists/"SomaFM - Illinois Street Lounge.m3u"
wget https://somafm.com/m3u/seventies130.m3u -O /var/lib/mpd/playlists/seventies130.tmp && mv /var/lib/mpd/playlists/seventies130.tmp /var/lib/mpd/playlists/"SomaFM - Left Coast 70s.m3u"
wget https://somafm.com/m3u/u80s130.m3u -O /var/lib/mpd/playlists/u80s130.tmp && mv /var/lib/mpd/playlists/u80s130.tmp /var/lib/mpd/playlists/"SomaFM - Underground 80s.m3u"
wget https://somafm.com/m3u/secretagent130.m3u -O /var/lib/mpd/playlists/secretagent130.tmp && mv /var/lib/mpd/playlists/secretagent130.tmp /var/lib/mpd/playlists/"SomaFM - Secret Agent.m3u"
wget https://somafm.com/m3u/tikitime130.m3u -O /var/lib/mpd/playlists/tikitime130.tmp && mv /var/lib/mpd/playlists/tikitime130.tmp /var/lib/mpd/playlists/"SomaFM - Tiki Time (Special).m3u"
wget https://somafm.com/m3u/groovesalad130.m3u -O /var/lib/mpd/playlists/groovesalad130.tmp && mv /var/lib/mpd/playlists/groovesalad130.tmp /var/lib/mpd/playlists/"SomaFM - Groove Salad.m3u"
wget https://somafm.com/m3u/deptstore130.m3u -O /var/lib/mpd/playlists/deptstore130.tmp && mv /var/lib/mpd/playlists/deptstore130.tmp /var/lib/mpd/playlists/"SomaFM - Department Store Christmas (Special).m3u"
wget https://somafm.com/m3u/christmas.m3u -O /var/lib/mpd/playlists/christmas.tmp && mv /var/lib/mpd/playlists/christmas.tmp /var/lib/mpd/playlists/"SomaFM - Christmas Lounge.m3u"
```
