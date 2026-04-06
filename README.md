# fse-iroh

Kleines Rust-CLI-Projekt mit `iroh`, um einen `receiver` zu starten und von einem `sender` aus einen Ping zu schicken.

## Voraussetzungen

- Unix kompatible Shell
- Internetverbindung (fuer Crate-Download und iroh-Verbindung)
- `curl`

## Rust und Cargo installieren

Rust und Cargo werden am einfachsten mit `rustup` installiert:

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

Nach der Installation die Shell neu laden (oder ein neues Terminal oeffnen):

```bash
source "$HOME/.cargo/env"
```

Installation pruefen:

```bash
rustc --version
cargo --version
```

## Projekt-Abhaengigkeiten installieren

Im Projektordner `fse-iroh` ausfuehren:

```bash
cargo build
```

Damit werden alle Abhaengigkeiten aus `Cargo.toml` automatisch geladen und kompiliert.

## Anwendung starten

Die Anwendung kennt zwei Rollen:

- `receiver`: erstellt einen Endpoint und gibt ein Ticket aus
- `sender <TICKET>`: pingt den Receiver mit dem Ticket

### 1) Receiver starten (Terminal 1)

```bash
cargo run -- receiver
```

Erwartete Ausgabe enthaelt ein Ticket (lange Zeichenkette), z. B.:

```text
<DEIN_TICKET>
```

Dieses Ticket kopieren.

### 2) Sender starten (Terminal 2)

```bash
cargo run -- sender "<DEIN_TICKET>"
```

Erwartete Ausgabe:

```text
ping took: ... to complete
```
