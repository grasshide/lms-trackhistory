# TrackHistory (Lyrion Music Server plugin)

TrackHistory records played tracks into LMS' persistent SQLite database (`persist.db`) in a `track_history` table (TrackStat-compatible), including the **client id** which played the track.

## Features

- Records a play once a track has been played long enough (configurable threshold)
- Optional recording of remote/radio tracks (disabled by default)
- Stores plays in `persist.db` (attached by LMS as `persistentdb`)
- Keeps TrackStat-style columns, plus `client_id`

## Database schema

The plugin ensures the table exists and will **add the `client_id` column if it is missing**.

```sql
CREATE TABLE persistentdb.track_history (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  url text NOT NULL,
  musicbrainz_id varchar(40),
  played int(10),
  rating int(10),
  urlmd5 char(32) NOT NULL default '0',
  client_id text
);
CREATE INDEX persistentdb.tshurlIndex on track_history (url);
CREATE INDEX persistentdb.tshmusicbrainzIndex on track_history (musicbrainz_id);
```

## Installation

This repository is laid out like other LMS plugins (eg. RatingsLight).

- Download the repository as a zip (or clone it).
- Copy the `TrackHistory/` folder into your LMS plugins folder (eg. `Plugins/TrackHistory/` in the LMS preferences directory).
- Restart LMS.
- Enable the plugin in `LMS > Settings > Manage Plugins`.

## Settings

`LMS > Settings > Advanced > Track History`

- Enable/disable recording
- Minimum track duration (seconds)
- Played threshold (%)
- Include remote/radio tracks

## CLI: report a play

Plays that never reach an LMS player (eg. tracks streamed by a Subsonic API plugin) can be reported by the plugin that served them:

```
[<playerid>] trackhistory reportplayback <trackid|url> [client_id:<id>] [played:<epoch>] [percent:<0-100>] [rating:<0-100>]
```

| Parameter | Default | Meaning |
|---|---|---|
| `<trackid\|url>` | – | LMS track id or track URL (`file:///…`) |
| `client_id:` | the request's player id | stored in `client_id`, eg. `slimping:symfonium` |
| `played:` | now | when the play happened (Unix seconds); more than 60 s in the future is rejected |
| `percent:` | – | how much was played; if given, it must reach the *Played threshold* setting |
| `rating:` | the track's current rating | rating at playback start |

The caller decides when a play counts. *Enable recording*, *Minimum track duration* and *Include remote/radio tracks* apply as for player playback. A report for the same track and `client_id` within the played threshold of the previous one is dropped as a duplicate. While the scanner runs, the row is queued and written afterwards.

Result: `recorded` (1/0), `status` (`recorded`, `queued`, `skipped`, `error`) and, when skipped, `reason` (`disabled`, `unknown_track`, `remote`, `too_short`, `below_threshold`, `in_future`, `duplicate`). Malformed parameters return *Bad params*.

From Perl inside LMS:

```perl
Slim::Control::Request::executeRequest(undef,
	['trackhistory', 'reportplayback', $trackId, "client_id:$clientId", "played:$time"]);
```

Via JSON-RPC:

```bash
curl -s http://lms:9000/jsonrpc.js -d '{"id":1,"method":"slim.request","params":["",["trackhistory","reportplayback","123","client_id:test"]]}'
```

## Dev

Create a release:
```bash
VERSION="1.2"
rm TrackHistory-*
zip -r "TrackHistory-${VERSION}.zip" TrackHistory -x '*.DS_Store'
shasum -a 1 "TrackHistory-${VERSION}.zip"
```


## License

GPL-3.0 (see `LICENSE`).