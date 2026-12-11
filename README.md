# Wavlake NIPs

Wavlake's music events today are kind **36787** (a track) and kind **34139** (a release when it carries `["t","album"]`, a playlist when it does not). The earlier music drafts in this repository's history are superseded and no longer used.

- Every kind Wavlake uses, with its tag rules: https://wavlake.com/nostr-kinds.json
- The agent guide, short and full: https://wavlake.com/llms.txt and https://wavlake.com/llms-full.txt
- The developer site: https://dev.wavlake.com

| Kind | What it is |
|---|---|
| 36787 | track |
| 34139 + `["t","album"]` | release |
| 34139 without that tag | playlist |
| 9444 | receipt |

Channels are plain [NIP-29](https://github.com/nostr-protocol/nips/blob/master/29.md) groups on Wavlake's relay.

## Fetch a track in 3 steps

1. Ask the relay for tracks, in a terminal:

   ```sh
   nak req -k 36787 -l 5 wss://relay.wavlake.com
   ```

   In a script or an agent's shell, where standard input is not a terminal, nak reads the filter from standard input, so pipe it in:

   ```sh
   echo '{"kinds":[36787],"#t":["music"],"limit":5}' | nak req wss://relay.wavlake.com
   ```

   Or send `["REQ","t1",{"kinds":[36787],"#t":["music"],"limit":5}]` over a websocket to `wss://relay.wavlake.com`.
2. Read `title`, `artist`, `url` and `audio` from each event's tags.
3. `GET` the `url` to play it: the whole song on a free track, a free preview on a paid one. `GET` the `audio` URL for the whole song; a `402 PAYMENT_REQUIRED` answer means the play has to be paid for (see https://wavlake.com/llms-full.txt, section 7).

Releases work the same way: `nak req -k 34139 -t t=album -l 5 wss://relay.wavlake.com` (piped: `echo '{"kinds":[34139],"#t":["album"],"limit":5}' | nak req wss://relay.wavlake.com`), or `["REQ","r1",{"kinds":[34139],"#t":["album"],"limit":5}]`. A release's `a` tags list its tracks in order.

Wavlake's NIP drafts for these kinds will be published here.

## Related NIPs

- [NIP-01](https://github.com/nostr-protocol/nips/blob/master/01.md) - Basic protocol, including addressable events
- [NIP-29](https://github.com/nostr-protocol/nips/blob/master/29.md) - Relay-based groups

## License

Public domain (CC0)
