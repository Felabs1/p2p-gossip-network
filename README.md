# p2p-gossip-network

A peer-to-peer chat network in async Rust. Every node is both a server and a client: it accepts incoming TCP connections, can dial another peer, and **gossips** each message it receives on to all of its other peers, so a message spreads across the whole network without a central server.

## Architecture

```
            ┌──────────── node (one process) ─────────────┐
 stdin ───► │ input loop ──► broadcast to every peer's tx │
            │                                             │
 TCP in ──► │ listener ──► spawn handle_connection()      │
 TCP out ─► │ dial peer ──► spawn handle_connection()     │
            │                                             │
            │ PeerMap: Arc<Mutex<HashMap<SocketAddr, Tx>>>│
            └─────────────────────────────────────────────┘
```

- **One Tokio task per connection.** `handle_connection` wraps the socket in a `LinesCodec` frame and runs a `tokio::select!` loop over two sources:
  - a line arriving from the network → print it and **forward it to every other peer** (the gossip step, skipping the sender);
  - a message arriving on this peer's `mpsc` channel → write it to the socket.
- **Shared peer table.** `PeerMap` maps each peer's address to the sending half of its channel. Tasks never write to each other's sockets directly; they send to the channel, and the owning task does the I/O.
- **Cleanup.** When a connection closes, the peer is removed from the table.

## Run it

Open three terminals:

```bash
cargo run -- 8080                     # node A
cargo run -- 8081 127.0.0.1:8080      # node B, connects to A
cargo run -- 8082 127.0.0.1:8081      # node C, connects to B
```

Type in node C: the message reaches B directly and A via B's gossip.

## Stack

Rust 2024 · Tokio (TCP, tasks, `mpsc`, `select!`) · `tokio-util` codecs · `futures`

## Limitations / next steps

- **No de-duplication.** In a network with a cycle (A–B–C–A) a message would be forwarded forever. Fix: give every message a unique ID and keep a seen-set (or a TTL / hop count).
- `std::sync::Mutex` is held only for short, non-`await` sections, which is safe here; a larger system might use `DashMap` or a dedicated peer-manager task.
- No peer discovery; nodes only know who they dialled or who dialled them.
- Binds to `127.0.0.1` only, and the protocol is plain text with no authentication or encryption.
