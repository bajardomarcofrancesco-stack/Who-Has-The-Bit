# Who has the bit?

A multiplayer deduction game built on a quantum-information idea (generalised probabilistic theories, polygon systems).
Everyone gets a sealed device and a coloured table to match. All devices are polygons, except one: a classical bit.
Whoever holds the bit is the impostor. Find them before they blend in.

**Play:** open the page, press **Create room** and share the QR code (or the 5-letter code). Friends press **Scan QR code** or **Enter code**.
Three or more players are needed; bots can fill the room.

## How it works
- Single static page (`index.html`), no server of its own. Rooms are private: each one has a random code.
- Players talk through a public MQTT broker (HiveMQ, over WebSocket). The room creator's browser runs the game for everybody, so that tab must stay open.
- The creator chooses the polygon (n = 3…8). The table is drawn at random among the 24 tables of the t7 class; the impostor is random.
- Phases advance by themselves: strategy 3 min, "what next?" 2 min, vote 2 min (or sooner when everybody has answered).
- Only the score of each player is public.

## Notes
- Messages are not encrypted and the broker is public: do not put anything private in a player name.
- English only.
