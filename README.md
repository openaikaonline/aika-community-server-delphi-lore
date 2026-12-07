# Aika Lore Community - server

Aika server written in **Delphi 12 (Object Pascal)**: VCL, FireDAC (MySQL 8),
Winsock2 and Indy. Compatible client: **Aika Global** with `Client/SL.bin`.

| Path | Contents |
| --- | --- |
| `Server/Src` | Source code (`AikaServer.dproj` opens in RAD Studio 12) |
| `Server/Database` | `aika_db4` schema and AikaEmu account import |
| `Server/Tools/AikaProxy` | .NET proxy that avoids packet loss with the current binary |
| `Client` | `SL.bin` for the Aika Global client |
| `Scripts` | Helper installer (Python) |
| `GoServer` | **Go port of the server** (in progress) - see below |
| `Data` | Server data loaded at runtime |
| `AikaServer.ini.example`, `config.ini.example` | Configuration templates |

What was fixed and why: [`Server/ALTERACOES.md`](Server/ALTERACOES.md).
The original Portuguese text is preserved as
[`README.pt-BR.md`](README.pt-BR.md).

## Go port (`GoServer/`)

The server is being rewritten in Go, in the same repository, keeping binary
compatibility with the Aika Global client: same cipher, same packet framing and
same record layout (a test compares `binary.Size` with the `sizeof()` of each
Delphi record).

Working today: login, channel, movement, visibility, player combat, mobs with
AI, skills, party, guild, mail, auction, dungeon, drops, inventory, warehouse,
guild chest, item use, premium inventory and an administration console. The
full state, phase by phase, is in [`GoServer/PORTE.md`](GoServer/PORTE.md) -
which also documents **every divergence from the Delphi version and the
reason**, including the defects in the original that the port fixes.

```bash
cd GoServer
go build ./...
go test ./... -race
```

To start without a database, just to see the server up:

```bash
cp ../AikaServer.ini.example /tmp/AikaServer.ini
go run ./cmd/aikaserver -no-db -ini /tmp/AikaServer.ini -data ../Data
```

With a database, first run the schema for the tables the port adds:

```bash
mysql -u root -p aika_db4 < GoServer/SCHEMA.sql
```

The administration console (port 5555) only opens if the `AIKA_CONSOLE_TOKEN`
environment variable is set; without it the server warns and continues without
the console.

## Contributing

The repository is public and accepts contributions by *fork* and *pull
request*:

1. Click **Fork** on GitHub and clone your fork.
2. Create a branch for your change.
3. In `GoServer`, before opening the PR: `gofmt -l .` (no output),
   `go build ./...`, `go vet ./...` and `go test ./... -race`.
4. Open the pull request describing what changes and why. If the change
   diverges from the Delphi behaviour, say so in the PR and in
   `GoServer/PORTE.md`.

Code comments and commit messages are in Portuguese, like the rest of the
repository.

## Setting up on a new machine

Passwords, tokens and certificates are **not** in the repository. Recreate them
from the templates:

1. `AikaServer.ini.example` -> `AikaServer.ini` (fill in the MySQL
   `Password`/`PasswordGM` and, if you use payments, `[ASAAS_TOKEN]`).
2. `config.ini.example` -> `config.ini`.
3. HTTPS admin certificate (port 9571), in the repository root:
   ```
   openssl req -x509 -newkey rsa:2048 -nodes -days 3650 -subj "/CN=localhost" -keyout mycert.pem -out mycert.pem
   ```
4. Database: `mysql -uroot -p < Server/Database/aika_db4.sql`
   (and, if you want the AikaEmu accounts,
   `Server/Database/import_aikaemu_accounts.sql`).
   Use `sql_mode = NO_ENGINE_SUBSTITUTION` (see `ALTERACOES.md`).
5. Proxy: `dotnet publish Server/Tools/AikaProxy -c Release`.
6. Start with `Iniciar_Servidor.bat`.

## Not in the repository (large or generated)

Logs, `PacotesItemList.bin.txt` (227 MB, above the GitHub limit), build output
(`Win64`, `DCUs`, `lib`, `*.rsm`) and Delphi history (`__history`,
`__recovery`). Full list in `.gitignore`.

## Build

The server runs on Windows. To produce an `AikaServer.exe` with the `Src`
fixes, build `Server/AikaServer.dproj` (Win64, Release) in RAD Studio 12; the
code can be edited anywhere, but building requires Delphi.

## Large files (Git LFS)

`Data/Dialog.bin`, the large `Data/*.bin` files and
`Scripts/AikaSetupStation.exe` are stored with Git LFS. Run `git lfs install`
before cloning.

## License and notices

- The original code in this repository (GoServer, Scripts and documentation) is
  MIT - see [LICENSE](LICENSE).
- Third-party parts (the Delphi server in `Server/Src`, the backup in
  `Server/_backup_original`, data in `Data/`, client in `Client/` and the
  binaries) remain the property of their original authors, with no license
  granted - see [NOTICE.md](NOTICE.md).
- The `*.exe` executables are third-party binaries. Read
  `CAUTION - USE SANDBOX.txt` before running them.
