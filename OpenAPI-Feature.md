# Hutch-ALTTPR Tracker — Items API

The tracker can expose its live item and dungeon state over a small local HTTP
API so external tools (stream overlays, dashboards, bots) can read it. This
document covers everything you need to integrate with **GET** and **POST**.

> The API is **read-only**. The Item Tracker window owns the state; the API
> mirrors it. `GET` returns the current values; `POST` is accepted but ignored
> (see [POST](#post--itemsitem)). There is also a separate broadcast-only
> WebSocket for overlays — see [Overlay WebSocket](#overlay-websocket).

---

## 1. Enabling the API

In the launcher, open **App Settings** (the ⚙ button) → **Items API**:
 - <img width="681" height="235" alt="image" src="https://github.com/user-attachments/assets/a6225beb-9529-4d7d-a050-4f9ed6b86757" />
Enable the checkbox
 - <img width="320" height="537" alt="image" src="https://github.com/user-attachments/assets/add8647d-97b4-4d2d-a1c4-535000c35f60" />


| Setting          | Default       | Notes                                                        |
| ---------------- | ------------- | ------------------------------------------------------------ |
| Enable           | off           | Turns the REST API and overlay WebSocket on.                 |
| IP Address       | `127.0.0.1`   | Bind address. Use `0.0.0.0` to allow other devices on your LAN. |
| Port             | `8720`        | REST API port.                                               |
| Overlay WS Port  | `8201`        | WebSocket port (see [Overlay WebSocket](#overlay-websocket)).|

Settings are **applied on launch**. After enabling, (re)launch the Item Tracker
so the server starts and has data to serve. It also auto-starts from your saved
settings the next time you open the app.

**Base URL:** `http://<IP>:<Port>` — e.g. `http://127.0.0.1:8720`

CORS is open (`Access-Control-Allow-Origin: *`), so browser-based overlays can
call it directly.

---

## 2. Endpoints

| Method | Path                    | Description                                  |
| ------ | ----------------------- | -------------------------------------------- |
| GET    | `/`                     | Simple HTML index page.                      |
| GET    | `/items`                | All item levels as one JSON object.          |
| GET    | `/items/{item}`         | One item's level.                            |
| POST   | `/items/{item}`         | Accepted but **ignored** (read-only).        |
| GET    | `/dungeons`             | All dungeon states.                          |
| GET    | `/dungeons/{dungeon}`   | One dungeon's state.                         |
| POST   | `/dungeons/{dungeon}`   | Accepted but **ignored** (read-only).        |
| GET    | `/openapi.json`         | OpenAPI 3.0 spec (one path per item/dungeon).|

Unknown item/dungeon names return `404`. Other HTTP methods return `405`.

---

## 3. Items

Every value is a **number** matching the tracker's internal state (0 = not
obtained). Progressive items use tiers; most items are simple `0` / `1`.

### `GET /items`

```json
{
  "bow": 2, "boomerang": 0, "hookshot": 1, "bomb": 1, "mushroom": 0,
  "powder": 0, "firerod": 1, "icerod": 0, "bombos": 0, "ether": 0, "quake": 0,
  "lamp": 1, "hammer": 1, "shovel": 0, "flute": 0, "net": 0, "book": 0,
  "bottle": 2, "somaria": 0, "byrna": 0, "cape": 0, "mirror": 1, "halfmagic": 0,
  "boots": 1, "gloves": 2, "flippers": 1, "moonpearl": 1, "sword": 3,
  "shield": 0, "tunic": 0, "agahnim": 0, "crystals": 5,
  "mmMedallion": 1, "trMedallion": 2
}
```

### `GET /items/{item}`

```json
{ "item": "sword", "value": 3, "max": 4 }
```

### Item reference

| Item                                   | Range | Meaning                                          |
| -------------------------------------- | ----- | ------------------------------------------------ |
| `sword`                                | 0–4   | 0 none, 1 fighter, 2 master, 3 tempered, 4 gold  |
| `shield`                               | 0–3   | 0 none … 3 mirror shield                         |
| `tunic`                                | 0–2   | 0 green, 1 blue, 2 red                            |
| `gloves`                               | 0–2   | 0 none, 1 power glove, 2 titan's mitt            |
| `bow`                                  | 0–3   | 0 none, 1 bow, 2 +wood arrows, 3 +silver         |
| `boomerang`                            | 0–3   | 0 none, 1 blue, 2 red, 3 both                     |
| `bottle`                               | 0–4   | number of bottles                                 |
| `flute`                                | 0–2   | 0 none, 1 have, 2 activated                        |
| `crystals`                             | 0–7   | crystal count                                      |
| `mmMedallion`, `trMedallion`           | 0–3   | 0 none, 1 bombos, 2 ether, 3 quake                |
| everything else                        | 0–1   | 0 don't have, 1 have                              |

Full item list: `bow, boomerang, hookshot, bomb, mushroom, powder, firerod,
icerod, bombos, ether, quake, lamp, hammer, shovel, flute, net, book, bottle,
somaria, byrna, cape, mirror, halfmagic, boots, gloves, flippers, moonpearl,
sword, shield, tunic, agahnim, crystals, mmMedallion, trMedallion`.

---

## 4. Dungeons

### `GET /dungeons/{dungeon}`

Dungeon ids: `ep, dp, toh, pod, sp, sw, tt, ip, mm, tr, gt`.

```json
{
  "dungeon": "ip",
  "name": "Ice Palace",
  "prize": "crystal",
  "prizeObtained": true,
  "chests": 2,
  "maxChests": 3,
  "smallKeys": 1,
  "maxSmallKeys": 2,
  "bigKey": 1,
  "map": 0,
  "compass": 1,
  "bossState": 0,
  "bossOk": true
}
```

| Field           | Type    | Meaning                                                       |
| --------------- | ------- | ------------------------------------------------------------- |
| `prize`         | string  | `crystal`, `pendant`, `greenpendant`, `redcrystal`, `unknown` |
| `prizeObtained` | boolean | prize/boss collected                                          |
| `chests`        | number  | item chests **collected**                                     |
| `maxChests`     | number  | total item chests                                             |
| `smallKeys`     | number  | small keys held                                               |
| `maxSmallKeys`  | number  | max small keys                                                |
| `bigKey`        | number  | 0/1                                                           |
| `map`           | number  | 0/1                                                           |
| `compass`       | number  | 0/1                                                           |
| `bossState`     | number  | selected boss id (0 = unknown / vanilla)                      |
| `bossOk`        | boolean | boss's item requirement currently met                        |

---
### `GET /location` (v1.1.20)

Where the player is right now, read from the game (`$7E040C`) about once a second. `dungeon` is `null` on the overworld and in ordinary caves; it also covers Hyrule Castle (`hc`) and Agahnim's Tower (`ct`), which have no `/dungeons` entry.

```json
{ "dungeon": "ip", "name": "Ice Palace" }
```

---

## 5. GET — reading state

### curl

```bash
curl http://127.0.0.1:8720/items/sword
# {"item":"sword","value":3,"max":4}

curl http://127.0.0.1:8720/dungeons/ip
```

### JavaScript (browser or Node 18+)

```js
const BASE = "http://127.0.0.1:8720";

// One item
const res = await fetch(`${BASE}/items/sword`);
const { value } = await res.json();
console.log("sword level:", value);

// Everything, then poll every 2s
async function poll() {
  const items = await (await fetch(`${BASE}/items`)).json();
  render(items);            // your update function
}
setInterval(poll, 2000);
```

### Python

```python
import requests

BASE = "http://127.0.0.1:8720"

sword = requests.get(f"{BASE}/items/sword").json()
print("sword level:", sword["value"])

items = requests.get(f"{BASE}/items").json()
dungeons = requests.get(f"{BASE}/dungeons").json()
```

There is no push for the REST API — poll `GET /items` / `GET /dungeons` on an
interval (every 1–5s is plenty). For push updates, use the
[Overlay WebSocket](#overlay-websocket).

---

## 6. POST — /items/{item}

The API is a **read-only mirror**: the Item Tracker is the source of truth.
`POST` endpoints exist and return `200`, but they **do not change** anything —
the request body is ignored and the current (unchanged) value is returned.

### curl

```bash
curl -X POST http://127.0.0.1:8720/items/sword \
  -H "Content-Type: application/json" \
  -d '{"value":1}'
```

```json
{
  "item": "sword",
  "value": 3,
  "max": 4,
  "readOnly": true,
  "message": "Ignored — item state is owned by the ItemTracker."
}
```

The same applies to `POST /dungeons/{dungeon}`.

> Want `POST` to actually drive the tracker (set item states remotely)? That's
> not enabled by default, but it's a straightforward change — ask and it can be
> turned on.

---

## 7. OpenAPI

`GET /openapi.json` returns a full OpenAPI 3.0 document with an explicit path for
every item and dungeon. Point Swagger UI, Postman, or a client generator at it:

```bash
curl http://127.0.0.1:8720/openapi.json
```

---

## Overlay WebSocket

When the API is enabled, the tracker also runs a **broadcast-only WebSocket** on
the **Overlay WS Port** (default `8201`):

```
ws://127.0.0.1:8201
```

It pushes state in a `{ "type": ..., "data": ... }` envelope: a `full-state`
snapshot on connect, then live `sni:item-update`, `sni:dungeon-update`,
`tracker:medallions`, `tracker:prize-change`, `tracker:medallion-change`, and
`tracker:seed-reset` messages. This mirrors the common overlay format, so
overlays built for that protocol work here. Connect, listen, and re-render from
the last message — the server never reads what you send it.

Minimal client:

```js
const ws = new WebSocket("ws://127.0.0.1:8201");
const state = {};
ws.onmessage = (e) => {
  const msg = JSON.parse(e.data);
  if (msg.type === "full-state") Object.assign(state, msg.data);
  else if (msg.type === "tracker:seed-reset") for (const k in state) delete state[k];
  else state[msg.type] = msg.data;
  render(state);
};
```
## Examples
Here is a racing overlay that works with HoellTracker and this tracker.

[Racing_Overlay.zip](https://github.com/user-attachments/files/31961010/Racing_Overlay.zip)

### Example overlay.html 
  Copy and paste to overlay.html.  This is a super basic code that will show a couple items.
```
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8" />
  <style>
    body { margin: 0; font-family: sans-serif; color: #000; background: transparent; }
    #status { padding: 6px 10px; font-size: 13px; }
    .connected { color: #4ade80; } .disconnected { color: #f87171; }
    #items { padding: 10px; }
    .have { opacity: 1; } .missing { opacity: 0.25; }
  </style>
</head>
<body>
  <div id="status" class="disconnected">connecting…</div>
  <div id="items"></div>

  <script>
    // Point this at the tracker's Overlay WS Port (launcher → Items API).
    const WS_URL = 'ws://127.0.0.1:8201';

    const state = {};
    let connected = false;

    function render() {
      const statusEl = document.getElementById('status');
      // This tracker's server does NOT emit 'sni:connection-status', so derive
      // connection state from the socket itself (see onopen/onclose below).
      const conn = state['sni:connection-status'];
      if (conn) {
        statusEl.textContent = `${conn.status} (${conn.backend || '—'})`;
        statusEl.className = conn.status === 'connected' ? 'connected' : 'disconnected';
      } else {
        statusEl.textContent = connected ? 'connected' : 'disconnected';
        statusEl.className = connected ? 'connected' : 'disconnected';
      }

      const items = state['sni:item-update'];
      if (items) {
        const show = ['hookshot','hammer','bow','firerod','icerod','lantern','moonpearl','flippers'];
        document.getElementById('items').innerHTML = show.map(name => {
          const v = items[name];
          const have = typeof v === 'number' ? v > 0 : !!v;
          return `<span class="${have ? 'have' : 'missing'}">${name}</span>`;
        }).join(' · ');
      }
    }

    function connect() {
      console.log('[overlay] connecting to', WS_URL);
      const ws = new WebSocket(WS_URL);

      ws.onopen = () => {
        console.log('[overlay] WebSocket OPEN');
        connected = true;
        render();
      };

      ws.onmessage = (e) => {
        let msg;
        try { msg = JSON.parse(e.data); } catch (err) { console.warn('[overlay] bad JSON', e.data); return; }
        console.log('[overlay] message:', msg.type, msg.data);   // <-- watch this in DevTools
        if (msg.type === 'full-state') {
          Object.assign(state, msg.data);
        } else if (msg.type === 'tracker:seed-reset') {
          for (const k of Object.keys(state)) delete state[k];
        } else {
          state[msg.type] = msg.data;
        }
        render();
      };

      ws.onclose = () => {
        console.log('[overlay] WebSocket CLOSED — retrying in 1.5s');
        connected = false;
        render();
        setTimeout(connect, 1500);
      };
      ws.onerror = (err) => { console.warn('[overlay] WebSocket ERROR', err); ws.close(); };
    }

    connect();
  </script>
</body>
</html>
```

---

## Troubleshooting

- **Connection refused** — enable the API in settings and (re)launch the Item
  Tracker; the server only runs while the app is open.
- **All zeros / empty** — the Item Tracker window feeds the data. Open it and the
  values populate on the next update.
- **Access from another device** — set IP Address to `0.0.0.0` and use the host
  machine's LAN IP (e.g. `http://192.168.1.50:8720`).


The overlay WebSocket broadcast server is built and verified. 

Summary:

What it does — when the API is enabled (your existing "Enable" checkbox), the tracker runs a WebSocket server (default ws://127.0.0.1:8201, matching the doc) in addition to the REST API. Any overlay built against the HoellTracker format connects and receives:

full-state snapshot on connect sni:item-update — items mapped to that schema (numeric tiers for bow/sword/shield/glove/bottle/flute; lantern=your lamp, glove=gloves; booleans for the rest) sni:dungeon-update — per dungeon: chestsCollected/maxChests, small keys, big key, map, compass, boss/prize, prizeType tracker:medallions (in the snapshot) plus live tracker:prize-change / tracker:medallion-change tracker:seed-reset when you trigger a new game

Implemented with no new dependencies (hand-rolled WS handshake + framing, broadcast-only). It's fed by the same ItemTracker snapshot that drives the REST API, so no extra renderer plumbing.

Settings — new "Overlay WS Port" field (default 8201) in the API section of the launcher settings, gated on the same Enable toggle, persisted alongside the REST settings. Applies on launch.

A few notes worth knowing when you test with your overlay:
 - sni:location-update, sni:game-state, and sni:connection-status aren't sent (per your "items + dungeons + prizes/medallions" choice) 
 — the overlay's defensive coding treats them as "unknown." 
 - Two tier mappings are best-effort guesses at your tracker's encoding: tunic and flute (→ 2=have / 3=activated). 
 - The WS server only has data to send while the Item Tracker window is open (it's the source), same as the REST API.

An example:
[Racing_Overlay.zip](https://github.com/user-attachments/files/31961010/Racing_Overlay.zip)
