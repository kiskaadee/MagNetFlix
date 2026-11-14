# M2.1: Two-Tier Media Sanitizer (`sanitizer.py`)

*   **Author:** kiskaadee
*   **Status:** Proposed
*   **Date:** 2026-11-14

--------------------------------------------------------------------------------

## Overview

`services/worker/src/worker/sanitizer.py` is the security boundary between untrusted BitTorrent downloads in `/data/staging/<job_id>/` and the rest of the MagNetFlix worker pipeline.

Its design rests on two core security mental models:
1.  **Fail-Closed Security Tier Before Content Filtering:** Security checks inspect every entry in the staging tree *before* any sample-discard or clutter-ignore rules run. A dangerous executable or symlink hidden inside a `Sample/` subfolder must still abort the job rather than being silently skipped.
2.  **Default-Deny Allowlist Extraction:** Only explicitly allowlisted video extensions (`.mkv`, `.mp4`, `.avi`, `.webm`) and subtitle extensions (`.srt`, `.vtt`, `.sub`, `.ass`) can survive into the returned `SanitizedPayload`. Everything else is either a hard-fail threat or ignored clutter.

## The Problem

Torrent payloads downloaded by Transmission are untrusted, multi-file directory trees. Without a dedicated sanitizer boundary before relocation:
*   **Filesystem breakout risks:** Symlinks, hard links (`st_nlink > 1`), `..` segments, or special device/FIFO nodes can point outside `/data/staging/<job_id>/` or expose host files to the relocator.
*   **Malicious payload disguise:** Executables, scripts, or archives (`.exe`, `.sh`, `.ps1`, `.zip`, `.iso`, etc.) may ride alongside media files or hide inside `Sample/` directories.
*   **False-positive media selection:** Torrents routinely include `.nfo`, `.txt`, `.jpg` clutter and short preview clips (`sample` videos under `100 MB`) that must not be promoted as the primary movie, while legitimate small subtitle files must never be dropped by a video size threshold.

`scan_staging_dir()` solves this as a pure filesystem-inspection module with no network or database side effects, returning either a validated `SanitizedPayload(primary_video, subtitles)` or raising an explicit domain error (`SecurityRejectionError` or `NoMediaFoundError`).

## Goals

*   **Fail-closed tree validation:** Reject symlinked staging roots, child symlinks, special files (FIFO/socket/device), regular-file hard links (`st_nlink > 1`), path escapes, and dangerous extensions anywhere under `staging_dir`.
*   **Deterministic media selection:** Select the single largest qualifying video file and all allowlisted subtitle files sorted deterministically by relative path.
*   **Subtitle preservation:** Keep all allowlisted subtitles regardless of byte size, unless they live inside a `Sample` directory or carry a standalone `sample` token.
*   **Configurable threshold for testing:** Read `MIN_VIDEO_BYTES` (default `100_000_000` decimal bytes) with an optional function argument override for fast, exact unit testing.

## Non-Goals

*   **No file copying, moving, or deletion:** The sanitizer is read-only. Cleanup and atomic relocation belong to `pipeline.py` and `relocator.py` (`M2.2`/`M2.3`).
*   **No filename-vs-TMDB metadata matching:** Comparing the selected video filename against TMDB `(title, year)` is Stage 2 metadata verification (`M3.2`), not sanitization.
*   **No subtitle language or `.forced` tag parsing:** Extracting ISO-639 tags belongs to `M3.3`.
*   **No deep binary/codec inspection (e.g. `ffprobe`):** Validation in `M2.1` relies on filesystem metadata (`lstat`) and extension allowlists/blocklists.

## Open Questions

*   **Root directory symlink & missing-path handling:** Resolved in Technical Plan (`SecurityRejectionError` if `staging_dir` is a symlink; `NoMediaFoundError` if missing or not a directory).
*   **Literal `"Sample"` movie titles:** Case-insensitive `\bsample\b` stem matching discards `Movie.2024.SAMPLE.mkv` while keeping `Sampled.2024.mkv`, but would also discard a real movie titled `Sample (2024).mkv`. Accepted trade-off for `M2.1`.

## Critical User Journeys (CUJs)

### CUJ 1: Clean Movie Torrent with Clutter and Sample Clip
*   **Given:** `/data/staging/<job_id>/` contains a `1.5 GB` `.mkv` feature film, a `40 KB` `.en.srt` subtitle, a `35 MB` `Sample/sample.mkv` preview, and `.nfo`/`.jpg` clutter.
*   **When:** The worker calls `scan_staging_dir(staging_dir)`.
*   **Then:** The `.nfo`/`.jpg` files are ignored, `Sample/sample.mkv` is discarded, and `SanitizedPayload` returns the `1.5 GB` `.mkv` as `primary_video` and the `.en.srt` in `subtitles`.

### CUJ 2: Malicious Payload Hidden Inside a Sample Directory
*   **Given:** `/data/staging/<job_id>/Sample/codec_installer.exe` exists alongside a valid `2 GB` `.mp4` film.
*   **When:** The worker calls `scan_staging_dir(staging_dir)`.
*   **Then:** Tier 1 security inspection detects `.exe` before sample discard and raises `SecurityRejectionError`, aborting the job to `FAILED`.

### CUJ 3: Symlink Escape or Hard Link Attempt
*   **Given:** A torrent unpacks a symlink pointing to `/etc/passwd`, a directory symlink, or a regular file with `st_nlink > 1`.
*   **When:** The worker calls `scan_staging_dir(staging_dir)`.
*   **Then:** `os.lstat` detects the symlink or regular-file hard link without following links and raises `SecurityRejectionError`.

--------------------------------------------------------------------------------

## Technical Plan (Architecture)

### 1. Public Contract & Component Relationships

Planned implementation target: [sanitizer.py](../../services/worker/src/worker/sanitizer.py) (with tests in [test_sanitizer.py](../../tests/test_sanitizer.py)).

```mermaid
classDiagram
    class scan_staging_dir {
        <<boundary function>>
        +scan_staging_dir(staging_dir: Path, min_video_bytes: int | None) SanitizedPayload
    }
    class SanitizedPayload {
        <<frozen value object>>
        +Path primary_video
        +tuple~Path~ subtitles
    }
    class SanitizerError {
        <<Exception>>
    }
    class SecurityRejectionError {
        <<Tier 1 Hard-Fail>>
    }
    class NoMediaFoundError {
        <<Tier 2 Empty/Missing>>
    }

    scan_staging_dir --> SanitizedPayload : returns
    scan_staging_dir ..> SecurityRejectionError : raises on Tier 1 threat
    scan_staging_dir ..> NoMediaFoundError : raises when unusable
    SanitizerError <|-- SecurityRejectionError
    SanitizerError <|-- NoMediaFoundError
```

| Symbol | Role | Key Contract Details |
| :--- | :--- | :--- |
| `scan_staging_dir(staging_dir, min_video_bytes=None)` | Read-only entry boundary | Resolves `min_video_bytes` from `MIN_VIDEO_BYTES` (default `100_000_000`); rejects negative values with `ValueError`. |
| `SanitizedPayload` | Immutable output | Holds `primary_video: Path` and `subtitles: tuple[Path, ...]` so callers cannot mutate validated results. |
| `SanitizerError` | Base domain exception | Lets `pipeline.py` catch all sanitizer rejections uniformly to mark a job `FAILED`. |
| `SecurityRejectionError` | Tier 1 abort | Raised for any symlink, hard link, special file, path escape, or dangerous extension. |
| `NoMediaFoundError` | Tier 2 failure | Raised when `staging_dir` is missing/not a directory, or zero qualifying videos remain after filtering. |

### 2. Core Patterns & Mental Models

1.  **Policy vs. Mechanism Separation:**
    The pipeline contract specifies *what* must be rejected (any symlink, multi-linked regular file, special node, path escape, or dangerous extension) without tying the design to a single Python API. Any implementation mechanism (such as non-dereferencing directory traversal and `lstat` metadata inspection) must satisfy two invariants:
    *   **No link following:** Inspect link entries themselves rather than resolving targets, because resolving links can hide escapes or jump outside `staging_dir`.
    *   **Regular-file-only hard-link check:** On POSIX filesystems, directories naturally have link counts `>= 2` (`.`, `..`, subdirectories), so hard-link rejection applies only to regular files.
2.  **Security-First Evaluation Order (No Early Sample Skip):**
    Even though `Sample/` files are discarded in Tier 2, Tier 1 security checks inspect **every** directory and file first. A malicious `.exe` or symlink inside `Sample/` triggers `SecurityRejectionError` rather than being ignored as a sample.
3.  **Uniform `SanitizerError` Hierarchy:**
    Splitting `SecurityRejectionError` and `NoMediaFoundError` under `SanitizerError` lets the coordinator fail any rejected job uniformly while preserving security vs. empty-payload diagnostics in logs and tests.

### 3. Traversal & Decision Flow (Policy Level)

```mermaid
flowchart TD
    A["Receive staging_dir and min_video_bytes"] --> B{"Does staging_dir exist?"}
    B -- No --> ERR1["Reject: NoMediaFoundError"]
    B -- Yes --> C{"Is staging_dir itself a symbolic link?"}
    C -- Yes --> ERR2["Reject: SecurityRejectionError"]
    C -- No --> D{"Is staging_dir a directory?"}
    D -- No --> ERR1
    D -- Yes --> E["Traverse staging tree without following links"]
    E --> F["Evaluate every entry against Tier 1 and Tier 2 policies"]
    F --> G{"At least one qualifying video found?"}
    G -- No --> ERR1
    G -- Yes --> H["Select largest video; sort subtitles deterministically"]
    H --> I["Return immutable SanitizedPayload"]
```

Each discovered directory and file passes through this policy decision flow:

```mermaid
flowchart TD
    N["Inspect entry (file or directory)"] --> P{"Does path escape staging root or contain '..'?"}
    P -- Yes --> SEC["Reject: SecurityRejectionError"]
    P -- No --> L{"Is it a symbolic link?"}
    L -- Yes --> SEC
    L -- No --> K{"Is it a directory?"}
    K -- Yes --> SD{"Is it a valid directory entry?"}
    SD -- No --> SEC
    SD -- Yes --> NEXT["Continue traversal (subdirectories allowed)"]
    K -- No --> REG{"Is it a standard regular file?"}
    REG -- No --> SEC
    REG -- Yes --> HL{"Does the file have multiple hard links?"}
    HL -- Yes --> SEC
    HL -- No --> EXT{"Does it have a dangerous extension (.exe, .sh, etc.)?"}
    EXT -- Yes --> SEC
    EXT -- No --> SMP{"Is it inside a Sample directory or named sample?"}
    SMP -- Yes --> DROP["Discard sample file"]
    SMP -- No --> WL{"Evaluate extension type"}
    WL -- "Video (.mkv, .mp4, .avi, .webm)" --> SZ{"Meets minimum size threshold (>= 100 MB)?"}
    SZ -- No --> DROP
    SZ -- Yes --> VID["Keep as primary video candidate"]
    WL -- "Subtitle (.srt, .vtt, .sub, .ass)" --> SUB["Keep subtitle (exempt from size rules)"]
    WL -- "Clutter (.nfo, .jpg, .sfv, etc.)" --> IGN["Safely ignore clutter"]
```

### 4. Policy Rules & Tie-Breaking

*   **Dangerous extensions** (case-insensitive): `.exe`, `.bat`, `.cmd`, `.sh`, `.scr`, `.vbs`, `.ps1`, `.lnk`, `.iso`, `.zip`, `.rar`, `.7z`.
*   **Allowlisted video extensions**: `.mkv`, `.mp4`, `.avi`, `.webm`.
*   **Allowlisted subtitle extensions**: `.srt`, `.vtt`, `.sub`, `.ass`.
*   **Sample identification:**
    *   Directory match: any relative parent directory named `sample` or `samples` (case-insensitive).
    *   Filename match: standalone `sample` token in the filename stem (case-insensitive word boundary, catching `Movie.SAMPLE.mkv` while keeping `Sampled.mkv`).
*   **Deterministic tie-breaking:** If two qualifying videos have identical byte sizes, break ties deterministically by relative path so selection never depends on directory iteration order. Subtitles are sorted by relative path ascending.

--------------------------------------------------------------------------------

## Alternatives Considered

### Alternative A: Skip or Quarantine Dangerous Files Instead of Hard-Failing
*   **Pros:** A torrent containing a harmless `.exe` crack or `.zip` extra alongside a valid `.mkv` could still complete.
*   **Cons:** Silently ignoring executable or symlink payloads masks deceptive torrents and weakens the security boundary if an undetected companion file slips through.
*   **Reason for Rejection:** Rejected by author (`DEC-3`): any Tier 1 violation must immediately abort the job (`SecurityRejectionError` $\rightarrow$ `FAILED`) rather than continuing partial extraction.

### Alternative B: Blocklist-Only Filtering Without a Media Allowlist
*   **Pros:** Never drops unusual video or subtitle container formats.
*   **Cons:** Any newly encountered executable, script, or archive extension not explicitly listed in the blocklist would pass through to relocation.
*   **Reason for Rejection:** Rejected by author (`DEC-3`): combining a dangerous-extension hard-fail blocklist with a strict media allowlist (`VIDEO_EXTENSIONS` + `SUBTITLE_EXTENSIONS`) enforces default-deny extraction.

### Alternative C: Prune `Sample/` Directories Before Running Security Checks
*   **Pros:** Slightly fewer `lstat` calls when a torrent has a large `Sample/` subtree.
*   **Cons:** Creates a trivial bypass where symlinks, hard links, or executables placed inside `Sample/` are never inspected.
*   **Reason for Rejection:** Rejected by author (Issue `#14` reproducibility audit): Tier 1 security checks must inspect every directory and file in `staging_dir` before Tier 2 sample discard.

### Alternative D: Run `ffprobe` Media Inspection Inside the Sanitizer
*   **Pros:** Verifies that `.mkv`/`.mp4` files actually contain valid video streams rather than spoofed extensions.
*   **Cons:** Requires installing `ffmpeg`/`ffprobe` in `services/worker/Dockerfile`, expanding container size and introducing external subprocess management into a pure filesystem boundary.
*   **Reason for Rejection:** Deferred out of `M2.1`: `services/worker/Dockerfile` is a slim Python runtime without `ffmpeg`; extension + size validation combined with Stage 2 TMDB filename verification (`M3.2`) meets MVP safety without container bloat.

--------------------------------------------------------------------------------

## Detailed Implementation

### 1. Files Created or Updated

1.  **`services/worker/src/worker/sanitizer.py` (Create)**
    *   **Why:** Implements the `DEC-3` read-only two-tier security and media selection boundary for `/data/staging/<job_id>/` using Python standard library modules (`os`, `re`, `stat`, `dataclasses`, `pathlib`) with zero new package dependencies.
    *   **What changes:**
        *   Define constants: `DEFAULT_MIN_VIDEO_BYTES = 100_000_000`, `DANGEROUS_EXTENSIONS`, `VIDEO_EXTENSIONS`, `SUBTITLE_EXTENSIONS`, and compiled regex `SAMPLE_TOKEN_RE = re.compile(r"\bsample\b", re.IGNORECASE)`.
        *   Define `SanitizedPayload(primary_video: Path, subtitles: tuple[Path, ...])` (`@dataclass(frozen=True, slots=True)`), `SanitizerError(Exception)`, `SecurityRejectionError(SanitizerError)`, and `NoMediaFoundError(SanitizerError)`.
        *   Implement `_resolve_min_video_bytes(min_video_bytes: int | None) -> int`: if `None`, read `os.getenv("MIN_VIDEO_BYTES")`; parse integer and raise `ValueError` if non-integer or `< 0`.
        *   Implement `_validate_root(staging_dir: Path) -> Path`: call `os.lstat(staging_dir)` (converting `FileNotFoundError` to `NoMediaFoundError`), reject `stat.S_ISLNK` with `SecurityRejectionError`, and reject non-directories (`not stat.S_ISDIR`) with `NoMediaFoundError`. Return `staging_dir.resolve(strict=True)` as the containment anchor.
        *   Implement `scan_staging_dir(staging_dir: Path, min_video_bytes: int | None = None) -> SanitizedPayload`:
            1.  Resolve `threshold` and validate `staging_dir` root.
            2.  Walk `staging_dir` with `os.walk(staging_dir, topdown=True, followlinks=False, onerror=_raise_walk_error)` where `_raise_walk_error` raises `SecurityRejectionError` so unreadable directories are never silently skipped.
            3.  For each visited `dirpath` and every child name in `dirnames` and `filenames`:
                *   Verify relative path parts from `staging_dir` contain no `".."` and resolve inside the containment root (`relative_to` check).
                *   Inspect entry metadata via `os.lstat(entry_path)`.
                *   Reject `S_ISLNK` immediately with `SecurityRejectionError`.
                *   For directory entries: require `S_ISDIR`; skip `st_nlink` checks on directories.
                *   For non-directory entries: require `S_ISREG` (rejecting FIFOs, sockets, device nodes), reject `st_nlink > 1` (hard links), and reject `suffix.lower() in DANGEROUS_EXTENSIONS` — all **before** checking sample rules.
            4.  For safe regular files passing Tier 1:
                *   Discard if any relative parent folder name `.lower() in {"sample", "samples"}` or `SAMPLE_TOKEN_RE.search(path.stem)` matches.
                *   If `suffix.lower() in VIDEO_EXTENSIONS`: keep as `(st_size, rel_posix, path)` only when `st_size >= threshold`.
                *   Else if `suffix.lower() in SUBTITLE_EXTENSIONS`: keep as `(rel_posix, path)` regardless of byte size.
                *   Else: ignore clutter.
            5.  If no qualifying video remains, raise `NoMediaFoundError`. Otherwise select the video maximizing `(st_size,)` (breaking ties deterministically by `rel_posix` ascending) and sort subtitles by `rel_posix` ascending.

2.  **`tests/test_sanitizer.py` (Create)**
    *   **Why:** Verifies all Tier 1 security rejections, Tier 2 allowlist/sample rules, environment configuration, and deterministic selection without network or container dependencies.
    *   **What changes:** Add unit tests using pytest `tmp_path` and sparse files (`f.truncate(bytes)`) covering:
        *   Root validation: missing path (`NoMediaFoundError`), regular file passed as root (`NoMediaFoundError`), symlinked root (`SecurityRejectionError`).
        *   Tier 1 rejections: file symlink, directory symlink, regular-file hard link (`os.link`), FIFO/special node (where supported or mocked `lstat`), `..` traversal/escape, unreadable directory (`onerror` -> `SecurityRejectionError`), and every dangerous extension (`.exe`, `.bat`, `.cmd`, `.sh`, `.scr`, `.vbs`, `.ps1`, `.lnk`, `.iso`, `.zip`, `.rar`, `.7z`) case-insensitively both at root and nested inside `Sample/`.
        *   Tier 2 filtering: `.nfo`/`.txt`/`.jpg`/`.sfv` clutter ignored; `Sample/` and `samples/` directories discarded; `\bsample\b` stem tokens discarded (`Movie.SAMPLE.mkv`) while `Sampled.2024.mkv` is retained; video `< 100_000_000` bytes discarded while `>= 100_000_000` bytes kept (via sparse `truncate`); small subtitles (e.g., `200` bytes) retained.
        *   Selection & configuration: largest video chosen among multiple qualifying videos; deterministic tie-break on equal size; deterministic subtitle sorting; `MIN_VIDEO_BYTES` env var override and negative-value `ValueError`; empty/clutter-only/sample-only folder raising `NoMediaFoundError`.

3.  **`todo.txt` and `docs/roadmap.md` (Update after code verification)**
    *   **Why:** Per `AGENTS.md` §2.5, keep immediate checklist and roadmap synchronized once `M2.1` passes all checks (`tuxedo do <N>` and `[x] M2.1`).

### 2. Verification Plan

1.  `uv run ruff check .`
2.  `uv run pyright`
3.  `uv run pytest tests/test_sanitizer.py`
4.  Full workspace suite: `uv run pytest`
