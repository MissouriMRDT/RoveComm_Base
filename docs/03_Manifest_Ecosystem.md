---
layout: default
title: "03. The Manifest Ecosystem & Automated CI Pipeline"
---

# Chapter 03: The Manifest Ecosystem & Automated CI Pipeline

Across MRDT, engineers write RoveComm nodes in C++, C#, Python, TypeScript, Swift, and Arduino. Maintaining packet IDs by hand across those repositories causes definitions to drift.

To keep every implementation aligned, **`RoveComm_Base`** acts as the single source of truth. Every board IP, command, telemetry packet, error code, and enum lives in `manifest.json`. When `manifest.json` changes on `master`, GitHub Actions regenerates `README.md`, a webhook relay notifies downstream language repositories to open submodule-sync pull requests, and `RoveComm_CPP` regenerates its C++ header automatically.

---

## 1. Anatomy of `manifest.json`

The root of `manifest.json` defines protocol-wide constants, primitive types, and system packets:

```json
{
    "ManifestSpecVersion": 3,
    "DataTypes": {
        "INT8_T": 0,
        "UINT8_T": 1,
        "INT16_T": 2,
        "UINT16_T": 3,
        "INT32_T": 4,
        "UINT32_T": 5,
        "FLOAT_T": 6,
        "DOUBLE_T": 7,
        "CHAR": 8
    },
    "dataSizes": [1, 1, 2, 2, 4, 4, 4, 8, 1],
    "SystemPackets": {
        "PING": 1,
        "PING_REPLY": 2,
        "SUBSCRIBE": 3,
        "UNSUBSCRIBE": 4,
        "INVALID_VERSION": 5,
        "NO_DATA": 6
    },
    "updateRate": 100,
    "ethernetUDPPort": 11000,
    "ethernetTCPPort": 12000,
    "MACaddressPrefix": [222, 173],
    "headerLength": 6,
    "RovecommManifest": { ... }
}
```

### Board Declaration Schema

Under `RovecommManifest`, each physical board or simulator declares its static IP address, commands, telemetry, errors, and enums:

```json
"Core": {
    "Ip": "192.168.2.110",
    "Commands": {
        "DriveLeftRight": {
            "dataId": 3000,
            "dataType": "FLOAT_T",
            "dataCount": 2,
            "comments": "[LeftSpeed, RightSpeed] (-1 - 1) -> (-100% - 100%)"
        },
        "StateDisplay": {
            "dataId": 3010,
            "dataType": "UINT8_T",
            "dataCount": 1,
            "comments": "[State] (DisplayState)"
        }
    },
    "Telemetry": {
        "MotorSpeeds": {
            "dataId": 3100,
            "dataType": "FLOAT_T",
            "dataCount": 6,
            "comments": "[FL, ML, BL, FR, MR, BR] (-1 - 1) -> (-100% - 100%)"
        }
    },
    "Error": {
        "VESCFault": {
            "dataId": 3200,
            "dataType": "UINT8_T",
            "dataCount": 2,
            "comments": "[MotorID, FaultCode]"
        }
    },
    "enums": {
        "DisplayState": [
            "TELEOP",
            "AUTONOMY",
            "REACHED_GOAL"
        ]
    }
}
```

### Comment Formatting Conventions

Keep `comments` strings in the following format so generated tables and readers see units and array order immediately:
`"[Param1, Param2, ...] (Unit1, Unit2, ...) Description"`

- Parameter names go in brackets `[...]` matching payload array indices.
- Units or enum names go in parentheses `(...)`, such as `(deg, m/s, A, V, mm)` or `(DisplayState)`. Normalized ranges use `(-1 - 1) -> (-100% - 100%)`.
- Any extra text explains physical behavior or safety limits.

---

## 2. Automated README Generation

Inside `RoveComm_Base`, `.github/workflows/readme-generate.yml` runs on every push to `master`:

1. Checks out `master` with full history.
2. Runs `python .github/scripts/readme-generate.py --json ./manifest.json --output ./README.md`.
3. Commits and pushes `README.md` directly to `master` with `[Automated] Human Readable Manifest Update` if the output changed.
4. Sends a `repository_dispatch` event (`"event_type": "rovecomm_sync"`) to `MissouriMRDT/RoveComm_CPP` using `secrets.RC_PAT_TOKEN`.

---

## 3. The Webhook Dispatch Pipeline

Multi-repo synchronization does not come from an organization-level GitHub webhook. Instead, `MissouriMRDT/RoveComm_Base` has a repository-level push webhook pointing to `https://rovecomm-sync-c13be8d177bc.herokuapp.com/webhook`.

That endpoint runs an instance of `Byrdman32/github-action-on-webhook` (`server.py`). On each push event, the Flask app:

1. Verifies the `X-Hub-Signature-256` HMAC signature against `WEBHOOK_SECRET`.
2. Checks that `ref` is `refs/heads/master` and `"manifest.json"` is listed in `head_commit.modified`.
3. Iterates over the comma-separated `REPOS` environment variable configured on Heroku and sends a `repository_dispatch` (`event_type: rovecomm_sync`) to each listed repository.

### End-to-End Synchronization Architecture

```text
[Push to RoveComm_Base:master]
       |
       +---------------------------------------+
       |                                       |
       v                                       v
[readme-generate.yml]              [RoveComm_Base Repo Webhook]
  1. Updates README.md               -> Heroku (github-action-on-webhook)
  2. Dispatches rovecomm_sync        -> If manifest.json changed on master:
     to RoveComm_CPP                    Dispatches rovecomm_sync to REPOS
       |                                       |
       +-------------------+-------------------+
                           |
                           v
      [sync-rovecomm.yml in downstream repos]
      (CPP, Swift, TypeScript, Python, Arduino, STM32_Ethernet)
        1. git submodule update --remote
        2. Creates branch sync/rovecomm-YYYYMMDD-HHMMSS
        3. Opens PR (reviewer: MissouriMRDT/rovecomm-review)
                           |
                           v
      [RoveComm_CPP only: manifest.yml]
        1. Triggers on PRs to development touching data/RoveComm
        2. Runs tools/RoveComm/parser.py -> src/RoveComm/RoveCommManifest.h
        3. Force-pushes "** Automated - Manifest Update **" to PR branch
```

### Downstream Repository Sync Coverage

| Repository | Sync Workflow | Target Branch | Submodule Path | Automated Codegen |
| :--- | :--- | :--- | :--- | :--- |
| `RoveComm_CPP` | `sync-rovecomm.yml` | `development` | `data/RoveComm` | Yes (`manifest.yml` runs `tools/RoveComm/parser.py`) |
| `RoveComm_Arduino` | `sync-rovecomm.yml` | `dev` | `manifest` | No (manual `src/manifest_parser.py`) |
| `RoveComm_Python` | `sync-rovecomm.yml` | `dev` | `manifest` | None required |
| `RoveComm_TypeScript` | `sync-rovecomm.yml` | `main` | `manifest` | None required |
| `RoveComm_Swift` | `sync-rovecomm.yml` | `development` | `Sources/RoveComm_Swift/Resources/Manifest` | None required |
| `RoveComm_STM32_Ethernet` | `sync-rovecomm.yml` | `master` | `manifest` | None required |
| `RoveComm_CSharp` | None | `development` | `data/RoveComm` | No (manual `tools/parser.py`) |

All `sync-rovecomm.yml` workflows authenticate `gh pr create` with `secrets.RC_PAT_TOKEN` (a personal access token owned by `Byrdman32`, which is why automated sync PRs appear authored by `Byrdman32`) and request review from `MissouriMRDT/rovecomm-review`.

---

## 4. Downstream Code Binding Generators

### C++ Code Generation (`RoveComm_CPP`)

In `MissouriMRDT/RoveComm_CPP`, `.github/workflows/manifest.yml` triggers on pull requests targeting `development` whenever `data/RoveComm`, `tools/RoveComm/parser.py`, or `.github/workflows/manifest.yml` changes. It runs `python parser.py` from `tools/RoveComm/` to regenerate `src/RoveComm/RoveCommManifest.h`, commits `** Automated - Manifest Update **`, and force-pushes back to the PR head branch.

`CMakeLists.txt` compiles the committed `src/RoveComm/RoveCommManifest.h` directly and does not run `parser.py` at CMake configure or build time.

### C# and Arduino Code Generation

- **`RoveComm_CSharp`**: Does not have `sync-rovecomm.yml` or an automated manifest action. Update the submodule and regenerate bindings manually:

  ```bash
  git submodule update --recursive --remote
  python ./tools/parser.py
  ```

- **`RoveComm_Arduino`**: Receives `sync-rovecomm.yml` submodule PRs, but `src/manifest_parser.py` (which writes `src/RoveCommManifest.h`) is not wired to a GitHub Action and must be run manually when updating the header.

---

## 5. How to Add a New Packet to `RoveComm_Base`

1. Clone `RoveComm_Base` and create a feature branch:

   ```bash
   git clone https://github.com/MissouriMRDT/RoveComm_Base.git
   cd RoveComm_Base
   git checkout -b feature/<sensor-name>-packet
   ```

2. Edit `manifest.json` under the target board. Pick an unused `dataId` in that board's 1000-block (commands use `+000`, telemetry uses `+100`, errors use `+200`, and `dataId` must fit in `uint16_t` <= 65535):

   ```json
   "GPSVelocity": {
       "dataId": 11105,
       "dataType": "FLOAT_T",
       "dataCount": 3,
       "comments": "[VelX, VelY, VelZ] (m/s) Doppler GPS ground velocity vector in NED frame"
   }
   ```

3. Verify the JSON and generated Markdown locally:

   ```bash
   python .github/scripts/readme-generate.py --json manifest.json --output README.md
   git diff README.md
   ```

4. Open a pull request targeting `master`. Once merged, the pipeline regenerates `README.md` and triggers downstream `sync/rovecomm-*` PRs.

---

## 6. How to Onboard a New Language Repository (e.g., `RoveComm_CAN`)

Copying `sync-rovecomm.yml` into a new repository is not enough on its own, because the Heroku webhook relay only dispatches to repositories explicitly listed in its `REPOS` environment variable.

1. Add `RoveComm_Base` as a git submodule (typically at `manifest`):

   ```bash
   git submodule add https://github.com/MissouriMRDT/RoveComm_Base.git manifest
   ```

2. Copy `.github/workflows/sync-rovecomm.yml` from an existing implementation (such as `RoveComm_Arduino`), and update the submodule path and `--base` branch name to match the new repository.
3. Ensure the repository can access `secrets.RC_PAT_TOKEN` (organization secret or repo secret).
4. Register the new repository with the dispatcher: either ask a maintainer with access to the Heroku app (`rovecomm-sync-c13be8d177bc.herokuapp.com`) to append `MissouriMRDT/<new-repo>` to `REPOS`, or add a dispatch step/matrix directly in `RoveComm_Base/.github/workflows/readme-generate.yml`.

---

## 7. Handling Automated Sync PRs and Downstream Submodules

### Reviewing and Merging Sync PRs

- **Multiple open `sync/rovecomm-*` PRs**: Each `manifest.json` push opens a new PR. Review and merge only the newest PR, and close older superseded PRs without merging.
- **`action_required` on `RoveComm_CPP` PRs**: `manifest.yml` force-pushes `** Automated - Manifest Update **` using `GITHUB_TOKEN` (`github-actions[bot]`) onto a PR opened by `RC_PAT_TOKEN`. GitHub may hold the resulting `synchronize` CI run in `action_required`. Open the Actions tab, approve and re-run the workflow on the latest commit, then approve and merge the PR.
- **Reviewer team**: Ensure active software leads are members of `MissouriMRDT/rovecomm-review` so review requests reach current maintainers.

### Updating RoveComm in Downstream Projects (`Autonomy_Software`)

Downstream C++ projects such as `Autonomy_Software` consume `RoveComm_CPP` as a git submodule (at `external/rovecomm`) and build its committed `RoveCommManifest.h`.

```bash
git submodule update --remote -- external/rovecomm
git add external/rovecomm
git commit -m "Update external/rovecomm submodule"
```

Always build and run tests after bumping `external/rovecomm`, since `RoveComm_CPP` library changes (for example, packet struct or callback API updates) can require matching updates in downstream callers.
