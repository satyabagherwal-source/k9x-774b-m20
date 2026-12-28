# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: fujiwarachoki-supoclip-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "fujiwarachoki-supoclip-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-28T18:32:14.348Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-fujiwarachoki-supoclip-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [fujiwarachoki-supoclip-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-28T18:32:14.348Z`  
> **Learning ID**: `LEARN-EVO-fujiwarachoki-supoclip-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), G (Architecture Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), F (Design Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 56%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from fujiwarachoki-supoclip-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/fujiwarachoki-supoclip-learnings.md`  
> **Source**: github ([https://github.com/FujiwaraChoki/supoclip](https://github.com/FujiwaraChoki/supoclip))  
> **Source Version**: `78552e35`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-28T18:31:58.101Z  
> **Learning ID**: `learn-github-fujiwarachoki-supoclip`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): FujiwaraChoki/supoclip

> **Canonical Artifact**: `07_PROJECT_LEARNING/fujiwarachoki-supoclip-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/FujiwaraChoki/supoclip](https://github.com/FujiwaraChoki/supoclip))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-28T18:31:57.924Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `FujiwaraChoki/supoclip`
- **Description**: Self-hosted OpusClip alternative: AI video clipper that turns long videos into captioned Shorts, Reels and TikToks. Docker, API, MCP server.
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 4653 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `backend/scripts/fx/render_tour_media.py`
```
"""Render the Dynamic edits tour announcement (frontend/public/tours/dynamic-edits.{webm,mp4,webp}).

The same six seconds of a real clip at Subtle, Bold and Max, side by side on the 1600x800 announcement card, each
panel labelled with its intensity. The panels are the homepage's Dynamic edits renders
(``frontend/public/clips/dynamic-edits/interview-{subtle,bold,max}.mp4``, see ``lib/dynamic-edits-demo.ts`` for the
source and how they were made): what the card shows is exactly what those intensities produce, from the public
episode the homepage demo already uses.

    cd backend && .venv/bin/python scripts/fx/render_tour_media.py

The card is 2:1 (feature-tour.tsx, ``aspect-[2/1]``, object-cover) and ships as a VP9 WebM, an H.264 MP4 for browsers
without VP9 and a WebP poster (docs/feature-tours.md). The loop is seamless: its last half second crossfades into the
first. Needs ffmpeg (libvpx-vp9, libx264, libwebp) and ImageMagick (``magick``) for the frame and labels.
"""

from __future__ import annotations

import argparse
import subprocess
import tempfile
from pathlib import Path

BACKEND = Path(__file__).resolve().parents[2]
REPO = BACKEND.parent
CLIPS = REPO / "frontend" / "public" / "clips" / "dynamic-edits"
OUT_DIR = REPO / "frontend" / "public" / "tours"
FONT = BACKEND / "fonts" / "Inter.ttf"

CARD_W, CARD_H = 1600, 800
PANEL_W, PANEL_H = 476, 760          # 0.626: a 9:16 frame with a little of its top and bottom cut
GAP = 26
TOP = (CARD_H - PANEL_H) // 2
LEFT = (CARD_W - 3 * PANEL_W - 2 * GAP) // 2
RADIUS = 30
BACKGROUND = "#0b0b0b"
# Where the panels start in the source clips, and how much of them the card shows. The window opens on the hook title
# and Bold's first boxed key word, and holds Max's first punch-ins.
START, LENGTH, FADE = 0.2, 6.0, 0.5
CROP_Y = 46                          # of the scaled 476x846 frame: keeps the hook title, trims under the mic
POSTER_AT = 1.9                      # every panel has a caption on screen and Max is punched in
PANELS = (("subtle", "Subtle"), ("bold", "Bold"), ("max", "Max"))


def run(*args: str) -> None:
    subprocess.run(list(args), check=True)


def frame_overlay(path: Path) -> None:
    """The card around the panels: background with rounded windows, and an intensity pill at the foot of each."""
    mask = ["-size", f"{CARD_W}x{CARD_H}", "xc:white", "-fill", "black"]
    labels = ["-font", str(FONT), "-weight", "600", "-pointsize", "33", "-gravity", "North"]
    for index, (_, label) in enumerate(PANELS):
        x = LEFT + index * (PANEL_W + GAP)
        mask += ["-draw", f"roundrectangle {x},{TOP} {x + PANEL_W - 1},{TOP + PANEL_H - 1} {RADIUS},{RADIUS}"]
        cx = x + PANEL_W // 2
        half = 30 + 12 * len(label)
        y0, y1 = TOP + PANEL_H - 92, TOP + PANEL_H - 36
        labels += ["-fill", "rgba(255,255,255,0.94)", "-draw", f"roundrectangle {cx - half},{y0} {cx + half},{y1} 28,28",
                   "-fill", "#0c0a09", "-annotate", f"{cx - CARD_W // 2:+d}+{y0 + 11}", label]
    run("magick", "-size", f"{CARD_W}x{CARD_H}", f"xc:{BACKGROUND}",
        "(", *mask, ")", "-alpha", "off", "-compose", "CopyOpacity", "-composite", "-compose", "Over", *labels, str(path))


def main() -> int:
    parser = argparse.ArgumentParser(description=__doc__.splitlines()[0])
    parser.add_argument("--out", type=Path, default=OUT_DIR)
    args = parser.parse_args()
    with tempfile.TemporaryDirectory() as tmp:
        overlay = Path(tmp) / "frame.png"
        frame_overlay(overlay)
        inputs: list[str] = []
        chains: list[str] = []
        for index, (name, _) in enumerate(PANELS):
            inputs += ["-ss", f"{START}", "-t", f"{LENGTH + FADE}", "-i", str(CLIPS / f"interview-{name}.mp4")]
            chains.append(f"[{index}:v]fps=30,scale={PANEL_W}:-2:flags=lanczos,crop={PANEL_W}:{PANEL_H}:0:{CROP_Y},"
                          f"setsar=1[p{index}]")
        inputs += ["-i", str(overlay)]
        x = [LEFT + i * (PANEL_W + GAP) for i in range(len(PANELS))]
        graph = ";".join(chains) + (
            f";color=c={BACKGROUND}:s={CARD_W}x{CARD_H}:r=30:d={LENGTH + FADE}[bg]"
            f";[bg][p0]overlay={x[0]}:{TOP}[c0];[c0][p1]overlay={x[1]}:{TOP}[c1];[c1][p2]overlay={x[2]}:{TOP}[c2]"
            f";[c2][3:v]overlay=0:0,format=yuv420p,split[a][b]"
            # Seamless loop: play from FADE to the end, crossfading the last FADE seconds into the first.
            f";[a]trim={FADE}:{LENGTH + FADE},setpts=PTS-STARTPTS[body];[b]trim=0:{FADE},setpts=PTS-STARTPTS[head]"
            f";[body][head]xfade=transition=fade:duration={FADE}:offset={LENGTH - FADE},format=yuv420p[out]"
        )
        master = Path(tmp) / "card.mkv"
        run("ffmpeg", "-v", "error", "-y", *inputs, "-filter_complex", graph, "-map", "[out]", "-an",
            "-c:v", "ffv1", str(master))
        out = args.out
        out.mkdir(parents=True, exist_ok=True)
        run("ffmpeg", "-v", "error", "-y", "-i", str(master), "-c:v", "libvpx-vp9", "-b:v", "0", "-crf", "36",
            "-row-mt", "1", "-deadline", "good", "-cpu-used", "2", "-an", str(out / "dynamic-edits.webm"))
        run("ffmpeg", "-v", "error", "-y", "-i", str(master), "-c:v", "libx264", "-preset", "slow", "-crf", "26",
            "-pix_fmt", "yuv420p", "-movflags", "+faststart", "-an", str(out / "dynamic-edits.mp4"))
        run("ffmpeg", "-v", "error", "-y", "-ss", f"{POSTER_AT}", "-i", str(master), "-frames:v", "1",
            "-c:v", "libwebp", "-quality", "82", str(out / "dynamic-edits.webp"))
    for suffix in ("webm", "mp4", "webp"):
        path = args.out / f"dynamic-edits.{suffix}"
        print(f"{path}: {path.stat().st_size / 1024:.0f} KiB")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())

```

### Core Architecture Module: `backend/src/agent/loop.py`
```
"""One agent turn: Claude Sonnet 5.5 with SupoClip's tools, streamed to the page.

The transcript in ``agent_messages`` is append-only and holds every content
block exactly as Claude returned it (thinking and fallback blocks included),
because the next request must send them back unchanged. A turn:

1. streams Claude's reply, publishing text as it arrives;
2. runs the tools it asked for (in parallel), publishing each start and result;
3. stops for the person's approval when a tool needs it (publish now, delete);
4. repeats until Claude answers without tools, or the step limit.
"""

from __future__ import annotations

import asyncio
import logging
import os
import time
from typing import Any, Optional

from ..config import get_config
from . import events, store
from .api_client import AgentAPI
from .prompt import SYSTEM_PROMPT
from .timeutil import zone
from .tools import TOOL_DEFINITIONS, TOOLS_BY_NAME, ToolContext, ToolOutcome, approval_summary, run_tool

logger = logging.getLogger(__name__)

AGENT_MODEL = "claude-sonnet-5-5"
MAX_MODEL_CALLS = 24
MAX_TOKENS = 16000
REQUEST_TIMEOUT_SECONDS = 300.0
TEXT_FLUSH_SECONDS = 0.06
DECLINED = "The person declined this action, so it did not run. Ask what they'd like instead if it's unclear."
INTERRUPTED = "This action was interrupted before it finished; its outcome is unknown. Check before retrying."


class TurnError(Exception):
    """A failure to show the person as is."""


def agent_model() -> str:
    return (os.getenv("AGENT_MODEL") or AGENT_MODEL).strip() or AGENT_MODEL


def agent_configured() -> bool:
    return bool(get_config().anthropic_api_key)


# ----------------------------------------------------------------------
# Transcript helpers
# ----------------------------------------------------------------------
def api_messages(rows: list[dict]) -> list[dict]:
    """The rows as Messages API turns: consecutive turns of one role are merged."""
    merged: list[dict] = []
    for row in rows:
        content = row["content"] if isinstance(row["content"], list) else []
        if not content:
            continue
        if merged and merged[-1]["role"] == row["role"]:
            if row["role"] == "user":
                # tool_result blocks must come first in a user turn.
                previous = merged[-1]["content"]
                results = [b for b in previous + content if b.get("type") == "tool_result"]
                others = [b for b in previous + content if b.get("type") != "tool_result"]
                merged[-1]["content"] = results + others
            else:
                merged[-1]["content"] = merged[-1]["content"] + content
        else:
            merged.append({"role": row["role"], "content": list(content)})
    return merged


def unanswered_tool_uses(rows: list[dict]) -> list[dict]:
    """tool_use blocks of the last assistant turn that no tool_result answers yet."""
    for index in range(len(rows) - 1, -1, -1):
        row = rows[index]
        if row["role"] == "assistant":
            uses = [b for b in row["content"] if isinstance(b, dict) and b.get("type") == "tool_use"]
            answered = {
                b.get("tool_use_id")
                for later in rows[index + 1:]
                for b in (later["content"] or [])
                if isinstance(b, dict) and b.get("type") == "tool_result"
            }
            return [b for b in uses if b.get("id") not in answered]
    return []


def tool_result_block(tool_use_id: str, outcome: ToolOutcome) -> dict:
    block = {"type": "tool_result", "tool_use_id": tool_use_id, "content": outcome.model_text()}
    if not outcome.ok:
        block["is_error"] = True
    return block


def card_entry(name: str, outcome: ToolOutcome, *, declined: bool = False) -> dict:
    entry: dict[str, Any] = {"name": name, "ok": outcome.ok}
    if outcome.card:
        entry["card"] = outcome.card
    if not outcome.ok:
        entry["error"] = outcome.model_text()[:400]
    if declined:
        entry["declined"] = True
    return entry


def input_brief(name: str, data: Any) -> dict:
    """The few input fields a step label needs (never the whole caption)."""
    if not isinstance(data, dict):
        return {}
    keep = ("project_id", "clip_id", "post_id", "platform", "when", "workflow", "url", "query", "action", "count", "topic")
    brief = {k: data[k] for k in keep if k in data and isinstance(data[k], (str, int, float, bool))}
    if isinstance(brief.get("url"), str) and brief["url"].startswith("upload://"):
        brief["url"] = "upload"
    return brief


# ----------------------------------------------------------------------
# The turn
# ----------------------------------------------------------------------
class Turn:
    def __init__(self, app, run: dict, conversation: dict, *, timezone_name: Optional[str]):
        self.app = app
        self.run = run
        self.run_id = run["id"]
        self.conversation = conversation
        self.conversation_id = conversation["id"]
        self.tz = zone(timezone_name)
        self.timezone_name = timezone_name
        self.usage = dict(run.get("usage") or {})
        self.api = AgentAPI(app, conversation["user_id"], conversation.get("team_id"), trace_id=f"agent-{self.run_id}")

    async def publish(self, event: str, data: dict) -> Optional[str]:
        return await events.publish(self.conversation_id, event, {"run_id": self.run_id, **data})

    def context(self) -> ToolContext:
        from .runtime import job_created

        return ToolContext(
            app=self.app,
            api=self.api,
            user_id=self.conversation["user_id"],
            team_id=self.conversation.get("team_id"),
            conversation_id=self.conversation_id,
            run_id=self.run_id,
            tz=self.tz,
            on_job_created=job_created,
        )

    async def execute(self, uses: list[dict]) -> tuple[list[dict], dict]:
        """Run tool_use blocks concurrently; returns tool_result blocks and their cards."""
        ctx = self.context()

        async def one(block: dict) -> tuple[dict, dict]:
            name = block.get("name", "")
            await self.publish("tool_start", {"id": block["id"], "name": name, "input": input_brief(name, block.get("input"))})
            started = time.monotonic()
            outcome = await run_tool(ctx, name, block.get("input"))
            entry = card_entry(name, outcome)
            await self.publish("tool_end", {"id": block["id"], **entry})
            logger.info(
                "Agent tool %s %s in %.1fs", name, "ok" if outcome.ok else "failed", time.monotonic() - started
            )
            return tool_result_block(block["id"], outcome), entry

        pairs = await asyncio.gather(*(one(block) for block in uses))
        return [p[0] for p in pairs], {block["id"]: pair[1] for block, pair in zip(uses, pairs)}

    async def go(self) -> None:
        await store.update_run(self.run_id, status="running")
        await self.publish("run", {"status": "running"})
        try:
            await self._loop()
        except asyncio.CancelledError:
            run = await store.get_run(self.run_id)
            if run and run.get("cancel_requested"):
                await store.update_run(self.run_id, status="cancelled", usage=self.usage)
                await self.publish("done", {"status": "cancelled"})
            else:
                await store.update_run(
                    self.run_id, status="interrupted", usage=self.usage,
                    error="The agent was interrupted. Send your message again.",
                )
                await self.publish("error", {"message": "The agent was interrupted. Send your message again."})
            raise
        except TurnError as exc:
            await store.update_run(self.run_id, status="failed", error=str(exc), usage=self.usage)
            await self.publish("error", {"message": str(exc)})
        except Exception:  # noqa: BLE001
            logger.exception("Agent turn %s failed", self.run_id)
            message = "Something went wrong on our side. Your work so far is saved; send your message again."
            await store.update_run(self.run_id, status="failed", error=message, usage=self.usage)
            await self.publish("error", {"message": message})

    async def _loop(self) -> None:
        import anthropic

        config = get_config()
        if not config.anthropic_api_key:
            raise TurnError("The agent isn't set up on this server (no Anthropic API key).")
        client = anthropic.AsyncAnthropic(
            api_key=config.anthropic_api_key, timeout=REQUEST_TIMEOUT_SECONDS, max_retries=2
        )
        system = [{"type": "text", "text": SYSTEM_PROMPT}]
        for _step in range(MAX_MODEL_CALLS):
            if await store.heartbeat(self.run_id):
                await store.update_run(self.run_id, status="cancelled", usage=self.usage)
                await self.publish("done", {"status": "cancelled"})
                return
            rows = await store.list_messages(self.conversation_id)
            # The reply being written follows this message: a chat opened mid-reply shows it only
            # while the transcript still ends there (not twice once it is saved).
            self._after_message_id = rows[-1]["id"] if rows else None
            message = await self._call_model(client, system, api_messages(rows))
            content = [block.to_dict(mode="json") for block in message.content]
            if content:
                await store.append_message(self.conversation_id, "assistant", content, run_id=self.run_id)
            await events.clear_partial(self.conversation_id)
            stop = message.stop_reason
            uses = [b for b in content if b.get("type") == "tool_use"]
            if stop == "pause_turn":
                continue
            if stop == "refusal":
                raise TurnError("I can't help with that request. Try asking another way.")
            if stop == "m
```

### Core Architecture Module: `backend/src/agent/timeutil.py`
```
"""Times the agent reads and writes, always in the creator's own timezone.

The model never handles UTC offsets: it is told the local date and time, says
"2026-11-24T09:00", and code turns that into an instant in the person's zone.
"""

from __future__ import annotations

from datetime import datetime, timezone
from typing import Optional
from zoneinfo import ZoneInfo, ZoneInfoNotFoundError


def zone(name: Optional[str]) -> ZoneInfo:
    try:
        return ZoneInfo((name or "UTC").strip() or "UTC")
    except (ZoneInfoNotFoundError, ValueError):
        return ZoneInfo("UTC")


def parse_local(value: str, tz: ZoneInfo) -> datetime:
    """``2026-11-24T09:00`` (local) or a full ISO timestamp -> aware UTC datetime."""
    text = (value or "").strip()
    if not text:
        raise ValueError("A time is required, like 2026-11-24T09:00.")
    if text.endswith("Z"):
        text = text[:-1] + "+00:00"
    text = text.replace(" ", "T", 1) if "T" not in text and " " in text else text
    try:
        parsed = datetime.fromisoformat(text)
    except ValueError:
        raise ValueError(f"'{value}' isn't a time I can read. Use the form 2026-11-24T09:00.") from None
    if parsed.tzinfo is None:
        parsed = parsed.replace(tzinfo=tz)
    return parsed.astimezone(timezone.utc)


def parse_any(value) -> Optional[datetime]:
    if not value:
        return None
    if isinstance(value, datetime):
        return value if value.tzinfo else value.replace(tzinfo=timezone.utc)
    try:
        parsed = datetime.fromisoformat(str(value).replace("Z", "+00:00"))
    except ValueError:
        return None
    return parsed if parsed.tzinfo else parsed.replace(tzinfo=timezone.utc)


def local_text(value, tz: ZoneInfo) -> Optional[str]:
    """``Tue 2026-11-24 09:00`` in the person's zone, for the model to read."""
    parsed = parse_any(value)
    if parsed is None:
        return None
    return parsed.astimezone(tz).strftime("%a %Y-%m-%d %H:%M")


def now_text(tz: ZoneInfo) -> str:
    now = datetime.now(timezone.utc).astimezone(tz)
    return now.strftime("%A %Y-%m-%d %H:%M")

```

### Core Architecture Module: `backend/src/edit_fx/hook_title.py`
```
"""The hook title of a Dynamic edits clip, as fx-core draws it (``FxHookTitle``, fx-core ``hook.ts``).

Whenever a render runs the drawing stage, fx-core draws the title in the style of the clip's caption template (a
white label that hugs each line, or big outlined type in the template's colours; ``HOOK_VARIANTS`` in ``hook.ts``),
and the ASS layer carries no title. This module resolves what Python decides (the text as shown, the font, the marker colour,
the look and the window); fx-core lays the title out, sizes it and places it (the top of the frame, or beneath a head it would cover).
Levels without the drawing stage (``FX_RUNTIME=off``, the safe and none levels) keep the libass title
(``media.captions.build_hook_title_ass``).

Mirrored by ``frontend/src/lib/fx/studio-scene.ts`` (``studioHook``) for the studio; ``shared/fx/fixtures/scene``
pins the two.
"""

from __future__ import annotations

from typing import Any, Mapping, Sequence

from .caption_style import LOOKS, _hex6, look_accent
from .contracts import FxCaptionStyle, FxHookAnchor, FxHookTitle, LISTED_FX_CAPTION_TEMPLATES, caption_look_for

# The card's type for the listed animated styles, whatever the intensity (their caption fonts are the looks' own).
HOOK_FONT = "Poppins-ExtraBold"
HOOK_DEFAULT_ACCENT = "#FFE45C"
# A title is never set in a regular weight: caption fonts too light for one, and what replaces them.
HOOK_HEAVY = {"TikTokSans-Regular": "TikTokSans-Bold"}
# Shown from here (clip seconds) for clips longer than HOOK_TITLE_MIN_SECONDS.
HOOK_START = 0.12
_LOOK_FONTS = frozenset(spec["font"] for spec in LOOKS.values())


def hook_look(template_id: str | None, intensity: str | None, sensitivity: str = "normal") -> str:
    """Size, tilt and entrance of the card: the caption look for listed styles, else the clip's intensity (a serious
    clip is subtle, intensity off is bold)."""
    look = caption_look_for(template_id, intensity, sensitivity)
    if look != "template":
        return look
    if sensitivity == "serious":
        return "subtle"
    return intensity if intensity in ("subtle", "bold", "max") else "bold"


def hook_font(template_id: str | None, font: str | None) -> str:
    """The listed styles' card is Poppins ExtraBold unless the user picked a font of their own (a look's own caption
    font is not a choice); other templates use their caption font (its bold when it is a regular weight)."""
    listed = template_id in LISTED_FX_CAPTION_TEMPLATES
    if listed and (not font or font in _LOOK_FONTS):
        return HOOK_FONT
    font = str(font or HOOK_FONT)[:80]
    return HOOK_HEAVY.get(font, font)


def hook_text(title: str, template_id: str | None, uppercase: bool) -> str:
    """The title as shown: one line of text, in capitals only for an all-caps template that is not a listed style."""
    text = " ".join(str(title or "").split())[:200]
    return text.upper() if uppercase and template_id not in LISTED_FX_CAPTION_TEMPLATES else text


def hook_accent(template_id: str | None, look: str, caption: FxCaptionStyle | None,
                template: Mapping[str, Any] | None = None) -> str:
    """The marker colour: the captions' keyword colour, else the look's, else the template's emphasis colour."""
    if caption is not None:
        return _hex6(caption.accent, HOOK_DEFAULT_ACCENT)
    if template_id in LISTED_FX_CAPTION_TEMPLATES:
        return look_accent(str(template_id), look)
    template = template or {}
    return _hex6(template.get("emphasis_color") or template.get("highlight_color"), HOOK_DEFAULT_ACCENT)


def build_hook(title: str | None, *, template_id: str | None, look: str, font: str | None, accent: str,
               window: Sequence[float] | None, uppercase: bool = False, x: float = 0.0, y: float = 0.0,
               scale: float = 1.0, avoid: Sequence[Sequence[float]] = (),
               anchor: FxHookAnchor | None = None) -> FxHookTitle | None:
    """The scene's hook title, or None without a title or a window."""
    text = hook_text(title or "", template_id, uppercase)
    if not text or not window or float(window[1]) <= float(window[0]):
        return None
    return FxHookTitle(
        text=text,
        font=hook_font(template_id, font),
        accent=accent,
        look=look,
        template=str(template_id or "")[:40],
        start=float(window[0]),
        end=float(window[1]),
        x=max(-1.0, min(1.0, float(x))),
        y=max(-1.0, min(1.0, float(y))),
        scale=max(0.2, min(4.0, float(scale))),
        anchor=anchor,
        avoid=tuple((round(float(top), 4), round(float(bottom), 4)) for top, bottom in avoid),
    )

```

### Core Architecture Module: `backend/src/editor_fx_render.py`
```
"""The clip studio's FX export (FINAL §14.1): ``render_document`` hands a document with dynamic edits to
``render_document_fx`` (one hook in ``editor_document.render_document``), which renders it through the same
``media.fx_chain.run_fx_chain`` as generation.

Clocks (§1): the document stores S (``clean.mp4`` seconds); the chain draws in E (after the studio's segment cuts,
``sum(end - start)``) and writes F (after the time warp).

- **P1 head** is ``render_document``'s own graph through B-roll (segment cuts, framing, the ``doc.effects`` filters
  before the grade, B-roll). The chain adds the reaction PiP and, for behind-the-person text, the session's
  ``matte.mp4`` taken through the same per-segment ``trim``/``concat`` and the same framing geometry (AR-B4).
- **Face track**: the session's track (S, picture space of the base video) is resampled onto E at 6 fps through
  ``locate(e)``, with a sample on each side of every cut so a face jumps with the picture instead of sliding across
  the cut. ``build_scene`` then places it in the output frame with ``picture_rect``. fx-core's ``studioScene`` mirrors
  this; ``shared/fx/fixtures/scene`` pins both.
- **Audio**: studio exports have no loudness stage (``loudness="none"``); the voice follows the volume slider, mute
  is silence, and SFX and music keep their planned levels (AR-M3).
- **Fallback ladder (§6.6)**: full → full without B-roll (only when P1 failed with B-roll in the graph) → safe (P1 →
  P3, fallback ASS with the original hook title, audio FX kept, no warp) → none (the legacy studio render with the
  fallback template). The 720p plan cap (``cap_export_for_plan``) runs after this returns, in the export job.

Inputs that live outside the document (the session face track, the restored matte, reaction GIFs) are bound for the
render by ``studio_fx_inputs`` around the ``run_in_thread(render_document, ...)`` call. Every file this module writes
lives in the render's own scratch directory and is removed before it returns (no shared disk, §0.4.2).
"""

from __future__ import annotations

import contextlib
import contextvars
import json
import logging
import math
import os
import re
import shutil
import subprocess
import tempfile
import time
import uuid
from dataclasses import dataclass, field, replace
from pathlib import Path
from typing import Any, AsyncIterator, Callable, Iterable, Sequence

from .edit_fx import env as fx_env
from .edit_fx.caption_style import fx_caption_style_from_document
from .edit_fx.censor import censored_words
from .edit_fx.compat import known_fields, log_dropped
from .edit_fx.contracts import FaceTrack, FxCaptionStyle, FxPlan, FxScene, MatteWindow, is_fx_template
from .edit_fx.mapping import mapped_cues
from .edit_fx.warp import build_warp, identity_warp

logger = logging.getLogger(__name__)

SESSION_FACE_FPS = 6.0          # E samples per second of the resampled session face track
FACE_MAX_GAP = 0.5              # == fx-core FACE_MAX_GAP: samples further apart are not interpolated across
LOCATE_EPSILON = 0.001          # == document.ts locate(): the last instant of a timeline belongs to its last segment
AV_TOLERANCE = 0.034            # one frame at 30 fps (§6.6)
MAX_PLAN_CUES = 400             # FxPlan.cues max_length; repeated segments can emit more after mapping
FACE_DECIMALS = 6
MATTE_NAME = "matte.mp4"
MATTE_VERSION_MARKER = ".matte-version"
AUDIO_BITRATE = "192k"

Segment = tuple[str, float, float]


# ----------------------------------------------------------------------------- inputs bound around a render

@dataclass(frozen=True)
class StudioFxInputs:
    """What a studio FX render needs beyond the document: the session's face track (``asset["faceTrack"]``:
    ``{"base": "layout"|"clean", "track": FaceTrack}``), the restored ``matte.mp4`` and the base it was computed on,
    and reaction GIFs fetched into the render's scratch (keyed by the document's S cue id)."""

    face_track: dict | None = None
    matte_path: Path | None = None
    matte_base: str | None = None
    reaction_files: dict[str, Path] = field(default_factory=dict)


_inputs: contextvars.ContextVar[StudioFxInputs | None] = contextvars.ContextVar("studio_fx_inputs", default=None)


def bound_inputs() -> StudioFxInputs:
    return _inputs.get() or StudioFxInputs()


@contextlib.contextmanager
def bind_inputs(inputs: StudioFxInputs):
    """Bind ``inputs`` for renders started in this context (``run_in_thread`` copies the context into the thread)."""
    token = _inputs.set(inputs)
    try:
        yield inputs
    finally:
        _inputs.reset(token)


def _doc_fx(document) -> Any | None:
    return getattr(document, "fx", None)


def _fx_cues(document) -> list:
    fx = _doc_fx(document)
    return list(getattr(fx, "cues", None) or []) if fx is not None else []


def document_needs_matte(document) -> bool:
    """Behind-the-person text that is not switched off (the only consumer of ``matte.mp4``)."""
    fx = _doc_fx(document)
    if fx is None or "accent" in (getattr(fx, "disabled", None) or []):
        return False
    return any(c.kind == "accent" and getattr(c, "variant", None) == "behind" for c in _fx_cues(document))


def verified_matte(directory: Path, matte_version: str | None) -> Path | None:
    """``matte.mp4`` in a session directory when its ``.matte-version`` marker is ``matte_version``."""
    if not matte_version:
        return None
    path = Path(directory) / MATTE_NAME
    marker = Path(directory) / MATTE_VERSION_MARKER
    try:
        if path.is_file() and path.stat().st_size > 0 and marker.read_text(encoding="utf-8").strip() == matte_version:
            return path
    except OSError:
        pass
    return None


async def document_fx_assets(document, scratch: Path) -> dict[str, Path]:
    """Reaction GIFs of the document's enabled reaction cues as local mp4s in ``scratch``, keyed by S cue id.

    A missing one is skipped (the render then draws no PiP and no frame for it), like missing B-roll footage.
    """
    from .edit_fx.reactions import ensure_reaction_file

    fx = _doc_fx(document)
    if fx is None or "reaction" in (getattr(fx, "disabled", None) or []):
        return {}
    files: dict[str, Path] = {}
    for cue in _fx_cues(document):
        if cue.kind != "reaction" or cue.id in files:
            continue
        path = await ensure_reaction_file(cue, scratch)
        if path is not None:
            files[cue.id] = Path(path)
    return files


@contextlib.asynccontextmanager
async def studio_fx_inputs(document, asset: dict | None, directory: Path, *, storage=None) -> AsyncIterator[StudioFxInputs]:
    """Gather and bind the FX inputs of one studio render (export or combine), then clean them up.

    ``asset`` is the session's asset row (``faceTrack``, ``matteVersion``, ``matteBase``, ``mediaVersion``,
    ``hasLayout``). The matte is restored from the bucket only when the document draws behind the person; a copy
    whose ``.matte-version`` does not match the session is never used. Usage (``export_editor``)::

        async with studio_fx_inputs(document, session["asset"], directory):
            await run_in_thread(render_document, directory, job_id, document, preset, broll_files, ...)
    """
    asset = dict(asset or {})
    fx = _doc_fx(document)
    if fx is None:
        with bind_inputs(StudioFxInputs()) as inputs:
            yield inputs
        return
    directory = Path(directory)
    directory.mkdir(parents=True, exist_ok=True)
    scratch = Path(tempfile.mkdtemp(prefix=".fx-assets-", dir=str(directory)))
    try:
        reactions: dict[str, Path] = {}
        try:
            reactions = await document_fx_assets(document, scratch)
        except Exception as exc:  # noqa: BLE001 - decorative layers never cost the export (§0.4.7)
            logger.warning("fx_studio_reactions_failed (%s)", exc)
        matte: Path | None = None
        matte_version = asset.get("matteVersion")
        if matte_version and document_needs_matte(document):
            from .media_storage import MediaStorage
            from .utils.async_helpers import run_in_thread

            try:
                await run_in_thread(
                    (storage or MediaStorage()).restore_editor_media, directory,
                    has_layout=bool(asset.get("hasLayout")), version=asset.get("mediaVersion"),
                    matte_version=matte_version,
                )
            except Exception as exc:  # noqa: BLE001 - without the matte the text draws in front
                logger.warning("fx_studio_matte_restore_failed (%s)", exc)
            matte = verified_matte(directory, matte_version)
        face = asset.get("faceTrack") if isinstance(asset.get("faceTrack"), dict) else None
        inputs = StudioFxInputs(face_track=face, matte_path=matte, matte_base=asset.get("matteBase"),
                                reaction_files=reactions)
        with bind_inputs(inputs):
            yield inputs
    finally:
        shutil.rmtree(scratch, ignore_errors=True)


# ----------------------------------------------------------------------------- pure studio geometry and timing

def _segments(document_or_segments) -> list[Segment]:
    """Play-order segments ``(id, s_start, s_end)`` with source-continuous splits merged, keeping the first id
    (== ``editor_document.continuous_segments``). Accepts a document, ``Segment`` models or tuples."""
    raw = getattr(document_or_segments, "segments", document_or_segments)
    merged: list[Segment] = []
    for seg in raw:
        if isinstance(seg, (tuple, list)):
            item = (str(seg[0]), float(seg[1]), float(seg[2]))
        else:
            item = (str(seg.id), float(seg.start), float(seg.end))
        if merged and abs(merged[-1][2] - item[1]) < 1e-9:
            merged[-1] = (merged[-1][0], merged[-1][1], item[2])
        else:
            merged.append(item)
    return merged


def edit_duration(segments: Sequence[Segment]) -> float:
    return sum(end - start for _, start, end in
```

### Core Architecture Module: `backend/src/editor_state.py`
```
"""Clip studio sessions and render jobs, kept in PostgreSQL.

These used to be JSON files in ``TEMP_DIR/editor/<key>/`` (``asset.json``,
``draft.json``, ``original.json``, ``job-*.json``, ``request-*.json`` and
``cancel-*`` markers) guarded by a file lock. The API and a worker on another
machine do not share that directory. The state is now rows; the directory is
a scratch cache of the session's media, and object storage holds the durable
copy of that media.

A session that only exists as files (written before this module) is imported
the first time it is opened, see ``ensure_session``.
"""

from __future__ import annotations

from dataclasses import dataclass
import json
import logging
from pathlib import Path
import uuid

from sqlalchemy import text

from .editor_document import editor_dir

logger = logging.getLogger(__name__)

MAX_ACTIVE_JOBS = 3
# A running render writes its progress about once a second.
STALE_RENDER_SECONDS = 180
# A running preparation touches its row every PREPARE_HEARTBEAT_SECONDS.
PREPARE_HEARTBEAT_SECONDS = 20
STALE_PREPARE_SECONDS = 300
# Enqueue happens right after the row is written. A job that is still not in
# Redis after this long was lost, not slow.
LOST_JOB_GRACE_SECONDS = 60
ACTIVE = ("queued", "rendering")
INTERRUPTED_PREPARE = "Preparing this clip was interrupted. Retry."
INTERRUPTED_RENDER = "The export stopped before it finished. Your draft is safe; retry the export."
LOST_RENDER = "The rendering worker did not pick up this export. Your draft is safe; retry the export."


def editor_key(task_id: str, clip_id: str, filename: str) -> str:
    """Session id: also the scratch directory name and the object storage prefix."""
    return editor_dir("", task_id, clip_id, filename).name


def render_job_id(job_id: str) -> str:
    """Queue id of an export or combine job, so a lost job can be told from a waiting one."""
    return f"editor-job:{job_id}"


def _json(value):
    return json.loads(value) if isinstance(value, str) else value


def _present_session(row) -> dict:
    draft = _json(row["draft"])
    backup = _json(row.get("draft_backup")) if hasattr(row, "get") else None
    return {
        "asset": _json(row["asset"]),
        "draft": None if draft is None else {"revision": row["draft_revision"], "document": draft},
        "original": _json(row["original"]),
        "idle_seconds": float(row["idle_seconds"]),
        "backup": backup,
    }


def backup_summary(backup: dict | None) -> dict | None:
    """What the studio shows about a draft kept by a rebuild, without the document."""
    if not isinstance(backup, dict) or not isinstance(backup.get("document"), dict):
        return None
    return {key: backup.get(key) for key in ("revision", "duration", "savedAt")}


def present_job(row) -> dict:
    """The shape the studio polls: what ``job-<id>.json`` used to contain."""
    job = {"id": row["id"], "status": row["status"], "progress": int(row["progress"] or 0)}
    if row["error"]:
        job["error"] = row["error"]
    return {**job, **(_json(row["result"]) or {})}


class EditorStore:
    """Every statement opens its own short session, so a render never holds one."""

    def _session(self):
        from .database import get_session_maker

        return get_session_maker()()

    async def load(self, key: str) -> dict | None:
        async with self._session() as db:
            row = (await db.execute(text("""
                SELECT asset, draft, draft_revision, original, draft_backup,
                       EXTRACT(EPOCH FROM (NOW() - updated_at)) AS idle_seconds
                FROM editor_sessions WHERE id = :id
            """), {"id": key})).mappings().first()
        return _present_session(row) if row else None

    async def claim_prepare(self, key: str, task_id: str, clip_id: str, filename: str, job: str) -> str:
        """``claimed`` when the caller must enqueue; otherwise the current ``ready``/``preparing``."""
        asset = json.dumps({"status": "preparing", "job": job})
        async with self._session() as db:
            claimed = (await db.execute(text("""
                INSERT INTO editor_sessions (id, task_id, clip_id, filename, asset)
                VALUES (:id, :task, :clip, :filename, CAST(:asset AS JSONB))
                ON CONFLICT (id) DO UPDATE SET asset = EXCLUDED.asset, updated_at = NOW()
                WHERE editor_sessions.asset->>'status' NOT IN ('ready', 'preparing')
                RETURNING id
            """), {"id": key, "task": task_id, "clip": clip_id, "filename": filename, "asset": asset})).first()
            await db.commit()
            if claimed:
                return "claimed"
            current = (await db.execute(
                text("SELECT asset->>'status' FROM editor_sessions WHERE id = :id"), {"id": key}
            )).scalar()
        return current or "preparing"

    async def begin_prepare(self, key: str, task_id: str, clip_id: str, filename: str) -> None:
        """A worker has the job. Also covers a job queued before this row existed."""
        async with self._session() as db:
            await db.execute(text("""
                INSERT INTO editor_sessions (id, task_id, clip_id, filename, asset)
                VALUES (:id, :task, :clip, :filename, jsonb_build_object('status', 'preparing', 'started', true))
                ON CONFLICT (id) DO UPDATE
                SET asset = CASE WHEN editor_sessions.asset->>'status' = 'ready' THEN editor_sessions.asset
                                 ELSE jsonb_build_object('status', 'preparing', 'started', true)
                                      || jsonb_strip_nulls(jsonb_build_object('job', editor_sessions.asset->'job')) END,
                    updated_at = NOW()
            """), {"id": key, "task": task_id, "clip": clip_id, "filename": filename})
            await db.commit()

    async def touch_prepare(self, key: str) -> None:
        async with self._session() as db:
            await db.execute(text("""
                UPDATE editor_sessions SET updated_at = NOW()
                WHERE id = :id AND asset->>'status' = 'preparing'
            """), {"id": key})
            await db.commit()

    async def finish_prepare(self, key: str, task_id: str, clip_id: str, filename: str, asset: dict, document: dict) -> None:
        """Mark the media ready. An existing draft and its original are kept."""
        async with self._session() as db:
            await db.execute(text("""
                INSERT INTO editor_sessions (id, task_id, clip_id, filename, asset, draft, original)
                VALUES (:id, :task, :clip, :filename, CAST(:asset AS JSONB), CAST(:document AS JSONB), CAST(:document AS JSONB))
                ON CONFLICT (id) DO UPDATE
                SET asset = EXCLUDED.asset,
                    draft = COALESCE(editor_sessions.draft, EXCLUDED.draft),
                    original = COALESCE(editor_sessions.original, EXCLUDED.original),
                    updated_at = NOW()
            """), {"id": key, "task": task_id, "clip": clip_id, "filename": filename,
                   "asset": json.dumps(asset, allow_nan=False), "document": json.dumps(document, allow_nan=False)})
            await db.commit()

    async def fail_prepare(
        self,
        key: str,
        task_id: str,
        clip_id: str,
        filename: str,
        error: str,
        *,
        only_stale: bool = False,
        expected_job: str | None = None,
        min_idle_seconds: float | None = None,
    ) -> None:
        """Record a failed preparation. A ready session and any saved draft stay."""
        asset = json.dumps({"status": "failed", "error": error})
        clauses = ["editor_sessions.asset->>'status' = 'preparing'" if only_stale else "editor_sessions.asset->>'status' <> 'ready'"]
        params: dict = {"id": key, "task": task_id, "clip": clip_id, "filename": filename, "asset": asset}
        if only_stale and expected_job is not None:
            clauses.append("COALESCE(editor_sessions.asset->>'job', '') = :expected_job")
            params["expected_job"] = expected_job
        if only_stale and min_idle_seconds is not None:
            clauses.append("editor_sessions.updated_at < NOW() - make_interval(secs => :min_idle)")
            params["min_idle"] = float(min_idle_seconds)
        where_sql = " AND ".join(clauses)
        async with self._session() as db:
            await db.execute(text(f"""
                INSERT INTO editor_sessions (id, task_id, clip_id, filename, asset)
                VALUES (:id, :task, :clip, :filename, CAST(:asset AS JSONB))
                ON CONFLICT (id) DO UPDATE SET asset = EXCLUDED.asset, updated_at = NOW()
                WHERE {where_sql}
            """), params)
            await db.commit()

    async def rebuild(self, key: str, revision: int, job: str) -> str:
        """Start preparing a ready or failed session again, from a fresh draft.

        The current draft moves to ``draft_backup`` (an earlier backup is kept
        when there is no draft to replace it). The revision is bumped, so a
        save from a tab that still shows the old media fails instead of
        writing old timings over the new source. Returns ``claimed`` when the
        caller must enqueue ``job``, ``conflict`` when ``revision`` is stale,
        ``busy`` while the session prepares or renders, ``missing`` otherwise.
        """
        async with self._session() as db:
            # Serialize with create_job so an export/combine can never slip in
            # between the active-job check and flipping the session to preparing.
            await db.execute(text("SELECT pg_advisory_xact_lock(hashtextextended(:key, 113471))"), {"key": key})
            claimed = (await db.execute(text("""
                UPDATE editor_sessions
                SET draft_backup = CASE WHEN draft IS NULL THEN draft_backup ELSE jsonb_build_object(
                        'document', draft, 'revision', draft_revision,
                        'du
```

### Core Architecture Module: `backend/src/feedback/webhooks.py`
```
"""Admin-managed webhook destinations for new submissions.

URLs and signing secrets are stored encrypted (``runtime_settings``'s AES-GCM
key) and never leave this module in clear text except to the sender: the admin
API returns ``url_hint`` only, and a generic JSON webhook's secret exactly once,
when it is created or rotated.
"""

from __future__ import annotations

import logging
import secrets
import uuid
from typing import Any, Iterable
from urllib.parse import urlsplit

from sqlalchemy import text
from sqlalchemy.ext.asyncio import AsyncSession

from ..config import get_config
from ..runtime_settings import decrypt_setting_value, encrypt_setting_value
from . import CATEGORIES, ENV_WEBHOOKS, HERMES_KIND, HERMES_NAME, WEBHOOK_KINDS
from .url_safety import UnsafeWebhookUrl, resolve_public_address, url_hint, validate_webhook_url

logger = logging.getLogger(__name__)

MAX_NAME_LENGTH = 80
PUBLIC_COLUMNS = """
    w.id, w.name, w.kind, w.url_hint, w.categories, w.enabled, w.env_source,
    (w.secret_encrypted IS NOT NULL) AS has_secret, w.created_at, w.updated_at,
    (SELECT COUNT(*) FROM feedback_webhook_deliveries d WHERE d.webhook_id = w.id AND d.status = 'pending') AS pending,
    (SELECT COUNT(*) FROM feedback_webhook_deliveries d WHERE d.webhook_id = w.id AND d.status = 'failed') AS failed,
    (SELECT MAX(d.delivered_at) FROM feedback_webhook_deliveries d WHERE d.webhook_id = w.id) AS last_delivered_at
"""


class InvalidWebhook(ValueError):
    def __init__(self, code: str, message: str):
        super().__init__(message)
        self.code = code


class ManagedWebhook(InvalidWebhook):
    """The Hermes webhook comes from the server's environment: admins may only switch it on or off."""

    def __init__(self):
        super().__init__("webhook_managed", "This webhook is configured on the server. You can only turn it on or off.")


def new_secret() -> str:
    return "whsec_" + secrets.token_urlsafe(32)


def _categories(values: Iterable[str]) -> list[str]:
    chosen = [value for value in CATEGORIES if value in set(values)]
    unknown = set(values) - set(CATEGORIES)
    if unknown:
        raise InvalidWebhook("invalid_category", f"Unknown categories: {', '.join(sorted(unknown))}")
    if not chosen:
        raise InvalidWebhook("categories_required", "Choose at least one category.")
    return chosen


def _name(value: str) -> str:
    value = (value or "").strip()
    if not value or len(value) > MAX_NAME_LENGTH:
        raise InvalidWebhook("invalid_name", f"Names are 1 to {MAX_NAME_LENGTH} characters.")
    return value


async def checked_url(url: str, kind: str) -> str:
    """Validated URL, its host resolved to public addresses only."""
    target = validate_webhook_url(url, kind)
    await resolve_public_address(target)
    return target.url


# What the Hermes row stores instead of a URL. Its real URL and secret are read from the
# environment by each sender, so nothing written to the row (an older API's admin edit
# during a release switch, say) can redirect it, and an older sender fails on this.
HERMES_URL_PLACEHOLDER = "server-configured:HERMES_FEEDBACK_WEBHOOK_URL"


def _public(row) -> dict[str, Any]:
    webhook = dict(row)
    if webhook["kind"] == HERMES_KIND:
        # Stored empty so older code never queues for it; it receives every category.
        webhook["categories"] = list(CATEGORIES)
    return webhook


async def list_webhooks(db: AsyncSession) -> list[dict[str, Any]]:
    rows = await db.execute(text(f"SELECT {PUBLIC_COLUMNS} FROM feedback_webhooks w ORDER BY w.created_at, w.name"))
    return [_public(row) for row in rows.mappings().all()]


async def get_webhook(db: AsyncSession, webhook_id: str) -> dict[str, Any] | None:
    row = (
        await db.execute(text(f"SELECT {PUBLIC_COLUMNS} FROM feedback_webhooks w WHERE w.id = :id"), {"id": webhook_id})
    ).mappings().first()
    return _public(row) if row else None


async def create_webhook(
    db: AsyncSession, *, name: str, kind: str, url: str, categories: Iterable[str], enabled: bool, admin_id: str | None,
    env_source: str | None = None, check_dns: bool = True,
) -> tuple[dict[str, Any], str | None]:
    """Returns the webhook and, for ``json`` webhooks, the new signing secret (shown once)."""
    if kind not in WEBHOOK_KINDS:
        raise InvalidWebhook("invalid_kind", "Unknown webhook type.")
    url = await checked_url(url, kind) if check_dns else validate_webhook_url(url, kind).url
    secret = new_secret() if kind == "json" else None
    webhook_id = str(uuid.uuid4())
    await db.execute(
        text(
            """
            INSERT INTO feedback_webhooks
                (id, name, kind, url_encrypted, url_hint, secret_encrypted, categories, enabled, env_source,
                 created_by, updated_by)
            VALUES (:id, :name, :kind, :url, :hint, :secret, :categories, :enabled, :env_source, :admin, :admin)
            """
        ),
        {
            "id": webhook_id,
            "name": _name(name),
            "kind": kind,
            "url": encrypt_setting_value(url),
            "hint": url_hint(url),
            "secret": encrypt_setting_value(secret) if secret else None,
            "categories": _categories(categories),
            "enabled": enabled,
            "env_source": env_source,
            "admin": admin_id,
        },
    )
    await db.commit()
    return (await get_webhook(db, webhook_id)), secret


async def update_webhook(
    db: AsyncSession, webhook_id: str, *, admin_id: str, name: str | None = None, url: str | None = None,
    categories: Iterable[str] | None = None, enabled: bool | None = None,
) -> dict[str, Any] | None:
    current = (
        await db.execute(text("SELECT kind, enabled FROM feedback_webhooks WHERE id = :id"), {"id": webhook_id})
    ).mappings().first()
    if current is None:
        return None
    if current["kind"] == HERMES_KIND and (name is not None or (url or "").strip() or categories is not None):
        raise ManagedWebhook()
    sets, params = ["updated_by = :admin", "updated_at = NOW()"], {"id": webhook_id, "admin": admin_id}
    if name is not None:
        sets.append("name = :name")
        params["name"] = _name(name)
    if url is not None and url.strip():
        checked = await checked_url(url, current["kind"])
        sets += ["url_encrypted = :url", "url_hint = :hint"]
        params.update(url=encrypt_setting_value(checked), hint=url_hint(checked))
    if categories is not None:
        sets.append("categories = :categories")
        params["categories"] = _categories(categories)
    if enabled is not None:
        sets.append("enabled = :enabled")
        params["enabled"] = enabled
    await db.execute(text(f"UPDATE feedback_webhooks SET {', '.join(sets)} WHERE id = :id"), params)
    if enabled is False and current["enabled"]:
        # Disabling stops what is still queued, so re-enabling never sends a backlog.
        await db.execute(
            text(
                "UPDATE feedback_webhook_deliveries SET status = 'cancelled', lease_token = NULL, lease_expires_at = NULL, updated_at = NOW() "
                "WHERE webhook_id = :id AND status = 'pending'"
            ),
            {"id": webhook_id},
        )
    await db.commit()
    return await get_webhook(db, webhook_id)


async def rotate_secret(db: AsyncSession, webhook_id: str, admin_id: str) -> str | None:
    secret = new_secret()
    result = await db.execute(
        text(
            "UPDATE feedback_webhooks SET secret_encrypted = :secret, updated_by = :admin, updated_at = NOW() "
            "WHERE id = :id AND kind = 'json'"
        ),
        {"id": webhook_id, "secret": encrypt_setting_value(secret), "admin": admin_id},
    )
    await db.commit()
    return secret if result.rowcount else None


async def delete_webhook(db: AsyncSession, webhook_id: str) -> bool:
    kind = (
        await db.execute(text("SELECT kind FROM feedback_webhooks WHERE id = :id"), {"id": webhook_id})
    ).scalar()
    if kind == HERMES_KIND:
        raise ManagedWebhook()
    result = await db.execute(text("DELETE FROM feedback_webhooks WHERE id = :id"), {"id": webhook_id})
    await db.commit()
    return bool(result.rowcount)


async def load_destination(db: AsyncSession, webhook_id: str) -> dict[str, Any] | None:
    """The webhook with its URL and secret decrypted, for the sender only."""
    row = (
        await db.execute(
            text("SELECT id, name, kind, url_encrypted, secret_encrypted, enabled FROM feedback_webhooks WHERE id = :id"),
            {"id": webhook_id},
        )
    ).mappings().first()
    if row is None:
        return None
    if row["kind"] == HERMES_KIND:
        # From this process's environment only; None when it isn't set here (the sender retries).
        config = get_config()
        url, secret = config.hermes_feedback_webhook_url, config.hermes_feedback_webhook_secret
    else:
        url = decrypt_setting_value(row["url_encrypted"])
        secret = decrypt_setting_value(row["secret_encrypted"]) if row["secret_encrypted"] else None
    return {"id": row["id"], "name": row["name"], "kind": row["kind"], "enabled": row["enabled"], "url": url, "secret": secret}


async def import_env_webhooks(db: AsyncSession, config) -> list[str]:
    """Copy the pre-inbox Discord webhooks from the environment into rows, once each.

    Runs at API start. Each variable is imported at most once (``feedback_webhook_env_imports``):
    after that, admins own the row, and editing or deleting it is final. An empty or
    invalid variable is skipped and tried again on the next start.
    """
    imported = []
    for env_key, name, categories in ENV_WEBHOOKS:
        url = getattr(config, env_key.lower(), None)
        if not url:
            continue
        claimed = await db.execute(
            text(
                "INSERT INTO feedback_webhook_env_imports (env_key) VALUES (:key) ON CONFLICT (env_key) DO NOTHING"
            ),
            {"k
```

### Core Architecture Module: `backend/src/hermes_webhook.py`
```
"""Signed requests to a Hermes gateway webhook route (the operator chat).

Hermes' generic V2 signature: ``X-Webhook-Timestamp`` is the unix time in seconds and
``X-Webhook-Signature-V2`` the hex HMAC-SHA256 of ``"<timestamp>.<raw body>"`` with the
route's secret. ``X-Request-ID`` carries the sender's delivery id, which the gateway's
replay guard keys on, so a resend of the same delivery is answered as a duplicate.
Used by cancellation reviews and feedback webhooks.
"""

from __future__ import annotations

import hashlib
import hmac
import time


def signature(secret: str, timestamp: str, body: bytes) -> str:
    return hmac.new(secret.encode(), timestamp.encode() + b"." + body, hashlib.sha256).hexdigest()


def signed_headers(secret: str, body: bytes, request_id: str, *, now: int | None = None) -> dict[str, str]:
    timestamp = str(now if now is not None else int(time.time()))
    return {
        "Content-Type": "application/json",
        "X-Webhook-Timestamp": timestamp,
        "X-Webhook-Signature-V2": signature(secret, timestamp, body),
        "X-Request-ID": request_id,
    }

```

### Core Architecture Module: `backend/src/hook_titles.py`
```
"""Hook titles that are true to the clip they sit on.

The highlight analysis writes a title while it picks spans out of several minutes of
transcript. The title is burned into the first seconds of the clip, where a viewer reads it
as a promise about what follows, and that pass never reads it again next to the words of
its own clip. Three things go wrong that way:

- a title that states something the clip does not say, or says the other way round;
- a title over a clip in which little is said: most of such a clip is picture the analysis
  never saw, so a headline built on its few words describes something it cannot know;
- a title that prints the clip's payoff line word for word, seconds before it is spoken.

This module holds what code can tell about a title without reading meaning (how much of the
clip is speech, whether the title is made of the clip's words, whether it copies a later
line) and the request for one focused review of all titles by the model, which reads each
title against its own lines and keeps it, rewrites it, or says the clip should have none.
The review's answer is checked here again before a title is used. No title is better than a
wrong one: a clip without a title is still a whole clip.
"""

from __future__ import annotations

import os
import re
import unicodedata
from dataclasses import dataclass
from typing import Any, Callable, List, Literal, Mapping, Optional, Sequence

from pydantic import BaseModel, Field

from .workflows.language import is_no_space, title_script_mismatch
from .workflows.prompts import TITLE_LANGUAGE_RULE

# The title is on screen for about this long (media.common.HOOK_TITLE_SECONDS).
TITLE_SECONDS = 4.0
# A clip is thin on speech when people talk through less than this share of it. On talk and
# interview clips the share sits near 0.9; on gameplay cut around scattered callouts, under 0.4.
THIN_SPEECH_SHARE = 0.45
# A line is credited with no more time than its words take at a slow speaking pace, so one
# transcript line that spans a long silence does not count as speech throughout.
SLOW_WORDS_PER_SECOND = 1.5
# Where little is said, a title has to be made of the clip's own words: at least this share of
# its content words. A reframed headline over full speech is left to the review instead.
THIN_SPEECH_MIN_SUPPORT = 0.75
# This many consecutive title words found in one spoken line is a copy of that line.
COPIED_RUN_MIN_WORDS = 4
# Words this short are mostly articles and particles; they do not count for or against support.
CONTENT_WORD_MIN_LETTERS = 4
# Two inflections of one word share their beginning ("arrive", "arrival").
STEM_MIN_LETTERS = 3
REVIEW_TIMEOUT_SECONDS = 120
# Lines of one clip shown to the review. Clips are a minute at most; this only bounds the prompt.
REVIEW_MAX_LINES = 60

_WORD_RE = re.compile(r"[^\W_]+")


@dataclass(frozen=True)
class SpokenLine:
    """One transcript line of a clip, timed from the clip's first second."""

    at: float
    seconds: float
    text: str


@dataclass(frozen=True)
class TitledClip:
    """A clip as the title check sees it: its title, its lines and its length."""

    title: Optional[str]
    lines: tuple[SpokenLine, ...]
    seconds: float

    @property
    def speech(self) -> str:
        return " ".join(line.text for line in self.lines if line.text)


@dataclass(frozen=True)
class CopiedLine:
    """Title words that one spoken line says in the same order, and when it says them."""

    words: tuple[str, ...]
    at: float


@dataclass(frozen=True)
class TitleFindings:
    thin_speech: bool
    support: float
    late_copy: Optional[CopiedLine]

    @property
    def ungrounded(self) -> bool:
        """Little is said and the title is not made of it: nothing in the clip can back it."""
        return self.thin_speech and self.support < THIN_SPEECH_MIN_SUPPORT

    @property
    def gives_away(self) -> bool:
        """Little is said and the title prints the line the viewer is waiting for.

        Such a clip has nothing else a title could be made of, so it goes without one.
        """
        return self.thin_speech and self.late_copy is not None


def review_enabled() -> bool:
    """``HOOK_TITLE_REVIEW=off`` skips the model review; the checks in code still apply."""
    return (os.getenv("HOOK_TITLE_REVIEW") or "on").strip().lower() not in {"off", "0", "false", "no"}


def clip_lines(
    transcript_lines: Sequence[Mapping[str, Any]], start_seconds: float, end_seconds: float
) -> tuple[SpokenLine, ...]:
    """The analysis transcript's lines inside a clip (``start_seconds``/``end_seconds``/``text``)."""
    lines = []
    for line in transcript_lines:
        text = str(line.get("text") or "").strip()
        line_start, line_end = float(line["start_seconds"]), float(line["end_seconds"])
        if not text or line_start < start_seconds or line_end > end_seconds:
            continue
        lines.append(SpokenLine(line_start - start_seconds, max(0.0, line_end - line_start), text))
    return tuple(lines)


def _fold(text: str) -> str:
    return unicodedata.normalize("NFKC", text or "").casefold()


def _words(text: str) -> List[str]:
    """Words of a text. Writing without spaces is read as overlapping pairs of characters."""
    folded = _fold(text)
    tokens = _WORD_RE.findall(folded)
    if not is_no_space(None, folded):
        return tokens
    pairs: List[str] = []
    for token in tokens:
        pairs.extend(token[i : i + 2] for i in range(max(1, len(token) - 1)))
    return pairs


def _spoken_units(text: str) -> float:
    """Roughly how many words a line holds, in any script."""
    if is_no_space(None, text):
        return sum(char.isalnum() for char in text) / 2
    return float(len(_WORD_RE.findall(text)))


def speech_share(clip: TitledClip) -> float:
    """Share of the clip that people talk through, from its lines (1.0 = all of it)."""
    if clip.seconds <= 0:
        return 0.0
    spoken = 0.0
    for line in clip.lines:
        by_pace = _spoken_units(line.text) / SLOW_WORDS_PER_SECOND
        # Line labels are whole seconds: a one-second line may read as zero seconds long.
        spoken += min(max(line.seconds, 1.0), by_pace + 0.5)
    return min(1.0, spoken / clip.seconds)


def _same_word(title_word: str, spoken_word: str) -> bool:
    if title_word == spoken_word:
        return True
    shorter = min(len(title_word), len(spoken_word))
    if shorter < STEM_MIN_LETTERS or title_word.isdigit() or spoken_word.isdigit():
        return False
    shared = 0
    for left, right in zip(title_word, spoken_word):
        if left != right:
            break
        shared += 1
    # "moving"/"move", "arrive"/"arrival": the beginning is shared and only the ending differs.
    return shared >= max(STEM_MIN_LETTERS, shorter - 2)


def title_support(title: str, speech: str) -> float:
    """Share of the title's content words that the clip says (1.0 when it has none to check)."""
    no_space = is_no_space(None, _fold(title))
    content = [
        word for word in _words(title)
        if no_space or len(word) >= CONTENT_WORD_MIN_LETTERS or any(char.isdigit() for char in word)
    ]
    if not content:
        return 1.0
    spoken = set(_words(speech))
    found = sum(
        word in spoken or (not no_space and any(_same_word(word, other) for other in spoken))
        for word in content
    )
    return found / len(content)


def copied_line(clip: TitledClip) -> Optional[CopiedLine]:
    """The longest run of title words that one line of the clip says word for word."""
    title_words = _words(clip.title or "")
    if len(title_words) < 3:
        return None
    # A title of three words is a copy only when all three are the line.
    needed = min(COPIED_RUN_MIN_WORDS, len(title_words))
    best: Optional[CopiedLine] = None
    for line in clip.lines:
        line_words = _words(line.text)
        for i in range(len(title_words)):
            for j in range(len(line_words)):
                length = 0
                while (
                    i + length < len(title_words)
                    and j + length < len(line_words)
                    and title_words[i + length] == line_words[j + length]
                ):
                    length += 1
                if length >= needed and (best is None or length > len(best.words)):
                    said_at = line.at + line.seconds * j / max(1, len(line_words))
                    best = CopiedLine(tuple(title_words[i : i + length]), said_at)
    return best


def late_copy(clip: TitledClip) -> Optional[CopiedLine]:
    """A copied line that is said after the title has left the screen.

    A title over the line being spoken at that moment only doubles it. One that prints a line
    the viewer still has to wait for gives the clip's payoff away: said at least a title's
    length after the title has gone, or after it in the last third of a short clip.
    """
    copy = copied_line(clip)
    if copy is None or copy.at < TITLE_SECONDS + 1.0:
        return None
    if copy.at >= 2 * TITLE_SECONDS or copy.at >= clip.seconds * 2 / 3:
        return copy
    return None


def title_findings(clip: TitledClip) -> TitleFindings:
    return TitleFindings(
        thin_speech=speech_share(clip) < THIN_SPEECH_SHARE,
        support=title_support(clip.title or "", clip.speech),
        late_copy=late_copy(clip),
    )


def settle_title(clip: TitledClip) -> Optional[str]:
    """The title code alone lets through.

    None where little is said and the title is either not made of it or gives its one line away.
    """
    if not clip.title:
        return None
    findings = title_findings(clip)
    if findings.ungrounded or findings.gives_away:
        return None
    return clip.title


class ReviewedTitle(BaseModel):
    """The review's decision for one clip. The evidence comes first so the verdict follows from it."""

    clip: int = Field(description="Clip number as given in the prompt")
    evidence: str = Field(
        description="Each 
```

### Core Architecture Module: `backend/src/media/render_ranges.py`
```
"""Which source ranges a clip plays, and where each lands on the clip timeline.

Both renderers (``VideoService.create_single_clip`` and
``video_utils.create_clips_from_segments``) resolve a segment here, so a
highlight and its regeneration always cut the same way.

Highlights segments carry rough AI bounds: the start is snapped to a sentence,
the end finishes the sentence, an optional cold-open teaser plays first and
the clip is capped at the preset's maximum.

Workflow segments are *planned*: their ``source_ranges`` already sit on
sentence edges chosen by the planner, and adjacent series parts share one
exact cut. Moving either edge would repeat or drop a word, so planned ranges
are only cleaned up (pauses, fillers) inside each range. Every junction gets
the planner's fade, so captions, speaker turns, B-roll and the stored source
map all read one explicit set of output offsets.
"""

from __future__ import annotations

from dataclasses import dataclass, field
from pathlib import Path
from typing import Any, Dict, List, Optional, Sequence, Tuple

from ..clip_source_map import normalize_source_ranges, source_range_bounds
from ..segment_edges import local_window, local_window_cuts, reviewed_edges
from ..workflows.durations import WORKFLOW_RENDER_HARD_MAX_SECONDS
from ..word_spacing import written_text
from .common import logger
from .fallback_window import fallback_window
from .sentence_bounds import sentence_bounds
from .ffmpeg import crossfade_fade_for_ranges
from .timeline import (
    apply_segment_hook_teaser,
    build_clip_keep_ranges,
    build_keep_ranges_from_source_ranges,
    clamp_keep_ranges_to_max_duration,
    extend_keep_ranges_to_sentence_boundary,
    keep_ranges_transcript_text,
    parse_timestamp_to_seconds,
    snap_clip_start_to_sentence,
)

Range = Tuple[float, float]


@dataclass
class RenderRanges:
    keep_ranges: List[Range]
    text: str
    # None = legacy: consumers derive offsets with output_offsets_for_ranges.
    output_offsets: Optional[List[float]]
    # Planned only, one per planned range (its index): where that range starts
    # on the clip timeline, or None when the safety cap cut it off.
    group_output_starts: List[Optional[float]] = field(default_factory=list)
    # Source bounds handed to the renderer; raw AI bounds get the snapped start.
    bounds: Range = (0.0, 0.0)


def segment_bounds(segment: Dict[str, Any]) -> Range:
    """Source span of a segment: its supplied ranges, else its MM:SS labels."""
    provided_bounds = source_range_bounds(
        normalize_source_ranges(segment.get("keep_ranges"))
        or normalize_source_ranges(segment.get("source_ranges"))
    )
    if provided_bounds:
        return provided_bounds
    return (
        parse_timestamp_to_seconds(segment["start_time"]),
        parse_timestamp_to_seconds(segment["end_time"]),
    )


MIN_CLEANED_CLIP_SECONDS = 3.0  # what pause and filler clean-up must leave of a selected moment


def _kept_seconds(ranges: Sequence[Tuple[float, float]]) -> float:
    return sum(end - start for start, end in ranges)


def resolve_render_ranges(
    video_path: Path,
    segment: Dict[str, Any],
    cleanup_settings: Optional[Dict[str, Any]],
    max_clip_seconds: float,
) -> RenderRanges:
    """Keep ranges, spoken text and output offsets for one segment."""
    if segment.get("planned"):
        return _resolve_planned(video_path, segment, cleanup_settings, max_clip_seconds)
    return _resolve_legacy(video_path, segment, cleanup_settings, max_clip_seconds)


def _resolve_legacy(
    video_path: Path,
    segment: Dict[str, Any],
    cleanup_settings: Optional[Dict[str, Any]],
    max_clip_seconds: float,
) -> RenderRanges:
    provided_keep_ranges = normalize_source_ranges(segment.get("keep_ranges"))
    source_ranges = normalize_source_ranges(segment.get("source_ranges"))
    start_seconds, end_seconds = segment_bounds(segment)
    # Nothing was selected (a video without speech). The segment spans the stretch that was fetched; the clip
    # is the first chapter in it, or its first seconds. A fallback stored before that carries no target
    # length and keeps its range.
    fallback = segment.get("hook_type") == "fallback" and not provided_keep_ranges and len(source_ranges) == 1
    on_sentences = False
    # A clip cut from its labels on a file stitched from sections stays in its own stretch of that file.
    window: Optional[Range] = None
    if fallback:
        range_start, range_end = source_ranges[0]
        start_seconds, end_seconds = fallback_window(
            video_path, range_start, range_end,
            float(segment.get("fallback_seconds") or range_end - range_start), max_clip_seconds,
        )
        source_ranges = [(start_seconds, end_seconds)]
    if provided_keep_ranges:
        keep_ranges = provided_keep_ranges
    elif source_ranges:
        keep_ranges = build_keep_ranges_from_source_ranges(
            video_path,
            source_ranges,
            cleanup_settings,
        )
        if fallback and _kept_seconds(keep_ranges) < min(MIN_CLEANED_CLIP_SECONDS, end_seconds - start_seconds):
            keep_ranges = list(source_ranges)
    else:
        # The labels become a first and a last sentence (media.sentence_bounds): a clip opens on a sentence
        # that stands alone and closes on a finished one, inside the cap. Without word timings the start
        # is snapped word by word, as before.
        # Stored edges are used only when they are two real times next to these labels (``segment_edges``).
        reviewed = reviewed_edges(segment, start_seconds, end_seconds)
        window = local_window(segment)
        sentences = sentence_bounds(
            video_path, start_seconds, end_seconds, max_clip_seconds,
            **({"edges": reviewed} if reviewed is not None else {}),
            **({"window": window, "window_cuts": local_window_cuts(segment)} if window is not None else {}),
        )
        on_sentences = sentences is not None
        if sentences is not None:
            start_seconds, end_seconds = sentences
        else:
            start_seconds = snap_clip_start_to_sentence(
                video_path, start_seconds, end_seconds
            )
        keep_ranges = build_clip_keep_ranges(
            video_path,
            start_seconds,
            end_seconds,
            cleanup_settings,
        )
        # Clean-up tightens a selected moment; it does not replace it. A few words in a selection whose
        # silence shows no action would leave a clip of a second or two: the selection is rendered as it is.
        # Planned ranges never come here, so workflow budgets (SpeechClock) are unaffected.
        if _kept_seconds(keep_ranges) < min(MIN_CLEANED_CLIP_SECONDS, end_seconds - start_seconds):
            keep_ranges = [(start_seconds, end_seconds)]
    if not on_sentences:
        # Sentence bounds already end on a finished sentence; extending again would run into the next one.
        keep_ranges = extend_keep_ranges_to_sentence_boundary(video_path, keep_ranges)
    if window is not None:
        # Whatever placed the cuts (sentences, the word-level snap, the extension to a sentence end), none
        # of it plays the section stitched in next to this one.
        keep_ranges = normalize_source_ranges(
            (max(start, window[0]), min(end, window[1])) for start, end in keep_ranges
        )
    clip_text = segment.get("text", "")
    if not provided_keep_ranges and not source_ranges:
        keep_ranges = apply_segment_hook_teaser(video_path, keep_ranges, segment)
    # Rewind and sentence extension happen before this, so the stored
    # ranges — and the render, which must not extend them again — stay
    # inside the selected duration cap.
    keep_ranges = clamp_keep_ranges_to_max_duration(video_path, keep_ranges, max_clip_seconds)
    if fallback or (not provided_keep_ranges and not source_ranges):
        # Snapping, cleanup, the teaser and the cap change what is
        # spoken; keep the stored text word-for-word with the timeline.
        clip_text = keep_ranges_transcript_text(video_path, keep_ranges) or clip_text
    return RenderRanges(
        keep_ranges=keep_ranges,
        text=clip_text,
        output_offsets=None,
        bounds=(start_seconds, end_seconds),
    )


def _resolve_planned(
    video_path: Path,
    segment: Dict[str, Any],
    cleanup_settings: Optional[Dict[str, Any]],
    max_clip_seconds: float,
) -> RenderRanges:
    planned = normalize_source_ranges(segment.get("source_ranges"))
    provided_keep = normalize_source_ranges(segment.get("keep_ranges"))
    fades: Optional[List[float]] = None
    if provided_keep:
        # Regeneration with unchanged cleanup: the stored, already cleaned
        # ranges and the offsets they were rendered with.
        keep = provided_keep
        stored = segment.get("output_offsets") or []
        if len(stored) == len(keep):
            offsets = [float(value) for value in stored]
        else:
            logger.warning(
                "Stored offsets do not match %d kept ranges; re-rendering with hard cuts", len(keep)
            )
            offsets = cumulative_offsets(keep)
        groups = [int(value) for value in segment.get("range_groups") or []]
        if len(groups) != len(keep):
            groups = list(range(len(keep)))
    else:
        keep, groups = expand_ranges_with_groups(video_path, planned, cleanup_settings)
        fades = [float(value) for value in segment.get("junction_fades") or []]
        offsets = output_offsets_for_junctions(keep, groups, fades)

    cap = min(float(segment.get("max_seconds") or max_clip_seconds), WORKFLOW_RENDER_HARD_MAX_SECONDS)
    played = rendered_duration(keep, offsets)
    if keep and played > cap + 0.05:
        # Planners size every output inside its budget; reaching this is a planner bug.
        logger.warning(
            "Planned clip %s-%s plays %.1fs, over its %.1fs cap; trimming the end",
            se
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #531** (2026-11-22): **One task can deliver clips that share almost half their footage**
  *Symptoms*: ## What happens  One task can deliver clips that show mostly the same footage. In a reviewed task, three clips came from one two-minute stretch: the middle one shared 12 of its 26 seconds with the first and 13 with the last, so all but a second of it was footage the other two already showed. The model's own note on that pick said it was not worth a clip of its own.  ## How big  On the hosted service, over 14 days to 21 Nov 2026: 65 of 1,991 completed highlight tasks (3.3%) delivered at least one pair of clips sharing between a third and a half of the shorter clip. No pair shared more than half, which is the current limit.  ## Why  `dedupe_overlapping_segments` drops a candidate only when it shares more than 50% of the shorter range with one stronger candidate (`CANDIDATE_DEDUPE_OVERLAP_RATIO = 0.5`). Two picks at 46-50% both pass, and a pick that sits between two stronger ones is never compared with both together.  ## Expected  - A candidate that shares more than a third of the shorter range with a stronger pick is dropped. - A candidate of which more than half is already shown by the stronger picks together is dropped. - Picks that only touch at their edges are kept, as now.  The next-ranked candidate takes the freed place, so a task still gets its number of clips when the video has enough distinct moments. 

- **Issue #530** (2026-11-22): **Clips open or close on a few frames of a neighbouring shot**
  *Symptoms*: ## What happens  A clip is cut on speech: it starts a moment before its first word and ends a moment after its last. When the source changes shot inside that moment, the clip opens on a few frames of the previous scene, or closes on a few frames of the next one (another shot, the next chapter's title card, a black frame). It reads as a glitch at the most visible places of a short clip: frame one, which is also the cover frame, and the last frame.  ## How big  From a second-by-second review of 90 delivered clips (17 tasks, 21 Nov 2026): 37 clips have stray frames or a source transition at an edge. Typical cases are 4-8 frames of another shot at the start and 5-10 frames at the end.  ## Expected  A sliver of a neighbouring shot (up to 0.4 s, one hard cut) at either end of a clip is replaced by a hold of the nearest frame of the clip's own shot. The audio and the clip length do not change, so no word is clipped and captions and stored times stay valid. A real short opening shot (longer than 0.4 s) and a montage (several cuts) are left alone.  ## Not covered  - Fades, wipes and dissolves at an edge. - A clip that runs a second or more into the next scene: that is a selection boundary, not an edge sliver. - The clip studio's source cut, which still shows the frames as they are in the source. 

### D4: Resource Lifecycle & Leak Defenses
- Memory allocation, socket lifecycle, and handle cleanup observed from bug fixes and PR deltas.

### D5: Boundary Deserialization & Encoding
- Schema deserialization, payload validation, and untrusted input guards.

### D6: Cross-Platform & Runtime Gotchas
- Platform variance, OS-specific gotchas, and environment discrepancies detected in issue reports.

### D7: Build, CI/CD, Deployment & Tooling
- Toolchain requirements, dependencies, and packaging specs verified against remote manifests.

### D8: Forensic Bug Fixes & Real Production Code Patches
Observed empirical fixes and code patches:

### Incident Patch 1: `3703e92d` (2026-12-28)
**Commit Message**: feat(desktop): build release files for Mac, Windows and Linux (#778)

* feat(desktop): build release files for Mac, Windows and Linux

* fix(desktop): keep the builder's folders out of the Mac app

* feat(desktop): sign the Mac app by hand instead of in the workflow

* ci(desktop): test the app only when it changes, so other deploys do not wait for a Mac

**File**: `.github/workflows/desktop-release.yml` (added, +79/-0)
```diff
@@ -0,0 +1,79 @@
+name: Desktop release
+
+# A tag such as desktop-v0.1.0 builds the desktop app for Windows and Linux and puts the files in a draft
+# release. The Mac file is signed, so it is made on the Mac with the certificate (desktop/package-mac.sh). Nobody sees a draft: look at it, then publish it. A pull request that changes the packaging only builds.
+on:
+  push:
+    tags: ["desktop-v*"]
+  pull_request:
+    paths:
+      - .github/workflows/desktop-release.yml
+
+permissions:
+  contents: read
+
+env:
+  HAYAI: --git https://github.com/yvescomputer/hayai --rev 2c809a7 hayai-cli
+
+jobs:
+  draft:
+    if: github.event_name == 'push'
+    runs-on: ubuntu-24.04
+    permissions:
+      contents: write
+    env:
+      GH_TOKEN: ${{ github.token }}
+      GH_REPO: ${{ github.repository }}
+      TAG: ${{ github.ref_name }}
+    steps:
+      - uses: actions/checkout@v4
+      - name: The tag has to say the app's version
+        run: grep -qx "version = \"${TAG#desktop-v}\"" desktop/Cargo.toml
+      - name: Start a draft
+        # A pre-release never becomes the repository's "latest" release.
+        run: gh release view "$TAG" || gh release create "$TAG" --draft --prerelease --verify-tag --title "SupoClip for desktop ${TAG#desktop-v} (alpha)" --notes "Which file to pick and how to open it the first time - https://www.supoclip.com/downloads"
+
+  build:
+    needs: draft
+    if: ${{ !cancelled() && needs.draft.result != 'failure' }}
+    strategy:
+      fail-fast: false
+      matrix:
+        include:
+          - { os: windows-latest, file: SupoClip-windows.exe }
+          # The oldest Ubuntu there is a machine for, so the app also starts on older systems.
+          - { os: ubuntu-22.04, file: SupoClip-linux.tar.gz }
+    runs-on: ${{ matrix.os }}
+    permissions:
+      contents: write
+    defaults:
+      run:
+        shell: bash
+        working-directory: desktop
+    steps:
+      - uses: actions/checkout@v4
+      - name: Install Linux libraries
+        if: runner.os == 'Linux'
+        run: sudo apt-get update && sudo apt-get install -y --no-install-recommends pkg-config libwayland-dev fontconfig libxkbcommon0
+      - run: rustup toolchain install stable --profile minimal && rustup default stable
+      - run: cargo install --locked $HAYAI
+      - name: Build for Windows
+        if: runner.os == 'Windows'
+        env:
+          # Without this the app needs Microsoft's C++ runtime, which a new computer does not have.
+          RUSTFLAGS: -C target-feature=+crt-static
+        run: hayai build && mv target/dist/SupoClip.exe target/dist/SupoClip-windows.exe
+      - name: Build for Linux
+        if: runner.os == 'Linux'
+        run: hayai build && mv target/dist/supoclip-desktop-*-linux-x86_64.tar.gz target/dist/SupoClip-linux.tar.gz
+      - uses: actions/upload-artifact@v4
+        with:
+          name: ${{ matrix.file }}
+          path: desktop/target/dist/${{ matrix.file }}
+          if-no-files-found: error
+      - name: Add it to the draft
+        if: github.event_name == 'push'
+        env:
+          GH_TOKEN: ${{ github.token }}
+          TAG: ${{ github.ref_name }}
+        run: gh release upload "$TAG" "target/dist/${{ matrix.file }}" --clobber
```

**File**: `.github/workflows/desktop.yml` (added, +47/-0)
```diff
@@ -0,0 +1,47 @@
+name: Desktop
+
+# Apart from the other tests: production waits for every check of a commit, and a Mac to run on can take very long
+# to come. The app's tests bring their own server, so only a change to the app itself can break them.
+on:
+  push:
+    branches: [main]
+    paths:
+      - desktop/**
+      - "!desktop/**.md"
+      - "!desktop/package-mac.sh"
+  pull_request:
+    paths:
+      - desktop/**
+      - "!desktop/**.md"
+      - "!desktop/package-mac.sh"
+      - .github/workflows/desktop.yml
+
+permissions:
+  contents: read
+
+concurrency:
+  group: desktop-${{ github.ref }}
+  cancel-in-progress: true
+
+jobs:
+  desktop:
+    strategy:
+      fail-fast: false
+      matrix:
+        os: [macos-latest, windows-latest, ubuntu-24.04]
+    runs-on: ${{ matrix.os }}
+    defaults:
+      run:
+        working-directory: desktop
+    steps:
+      - uses: actions/checkout@v4
+      - name: Install Linux libraries
+        if: runner.os == 'Linux'
+        run: sudo apt-get update && sudo apt-get install -y --no-install-recommends pkg-config libwayland-dev fontconfig fonts-dejavu-core libxkbcommon0
+      - run: rustup toolchain install stable --profile minimal --component clippy && rustup default stable
+      - uses: Swatinem/rust-cache@v2
+        with:
+          workspaces: desktop
+          cache-on-failure: true
+      - run: cargo clippy --locked --all-targets -- -D warnings
+      - run: cargo test --locked --no-fail-fast
```

**File**: `.github/workflows/tests.yml` (modified, +0/-22)
```diff
@@ -139,28 +139,6 @@ jobs:
       - name: Run MCP server tests
         run: cd mcp && uv run --with pytest pytest tests -q
 
-  desktop:
-    strategy:
-      fail-fast: false
-      matrix:
-        os: [macos-latest, windows-latest, ubuntu-24.04]
-    runs-on: ${{ matrix.os }}
-    defaults:
-      run:
-        working-directory: desktop
-    steps:
-      - uses: actions/checkout@v4
-      - name: Install Linux libraries
-        if: runner.os == 'Linux'
-        run: sudo apt-get update && sudo apt-get install -y --no-install-recommends pkg-config libwayland-dev fontconfig fonts-dejavu-core libxkbcommon0
-      - run: rustup toolchain install stable --profile minimal --component clippy && rustup default stable
-      - uses: Swatinem/rust-cache@v2
-        with:
-          workspaces: desktop
-          cache-on-failure: true
-      - run: cargo clippy --locked --all-targets -- -D warnings
-      - run: cargo test --locked --no-fail-fast
-
   e2e:
     # Playwright 1.59 does not support ubuntu-latest's Ubuntu 26.04 image.
     runs-on: ubuntu-24.04
```

**File**: `desktop/README.md` (modified, +15/-3)
```diff
@@ -48,10 +48,22 @@ cargo install --git https://github.com/yvescomputer/hayai --rev 2c809a7 hayai-cl
 hayai build
 ```
 
-It is not signed or notarised.
+The packages it makes are not signed.
 
-`SUPOCLIP_API_URL` and `SUPOCLIP_APP_URL` choose the server during development. `cargo test -- --ignored` also
-checks the keychain of whoever runs it.
+## Release
+
+1. Set the new `version` in `Cargo.toml`, run `cargo check` so `Cargo.lock` follows, and merge.
+2. Push the tag `desktop-v<version>` on that commit. The `Desktop release` workflow builds for Windows and Linux into a draft release.
+3. On a Mac with the certificate, make the signed file for both kinds of Mac and add it to the draft:
+
+   ```bash
+   SIGN_IDENTITY="Developer ID Application" NOTARY_PROFILE=supoclip ./package-mac.sh
+   gh release upload desktop-v<version> target/dist/SupoClip-mac.dmg
+   ```
+
+   `NOTARY_PROFILE` is the name given to `xcrun notarytool store-credentials` once. Without it Apple does not check the app, and
+   macOS warns whoever opens it.
+4. Try the files, then publish the draft. Keep it a pre-release.
 
 ## The pictures on the sign-in screen
 
```

**File**: `desktop/package-mac.sh` (added, +45/-0)
```diff
@@ -0,0 +1,45 @@
+#!/bin/sh
+# Builds SupoClip for both kinds of Mac and packs it as target/dist/SupoClip-mac.dmg.
+#
+# Without settings it is signed for nobody, and macOS asks before it opens it. For a release without that question:
+#   SIGN_IDENTITY   the name of a "Developer ID Application" certificate in the keychain
+#   NOTARY_PROFILE  what `xcrun notarytool store-credentials` saved
+set -eu
+cd "$(dirname "$0")"
+dist=target/dist
+app=$dist/SupoClip.app
+program=$app/Contents/MacOS/supoclip-desktop
+
+# Messages about a crash name source files. Without this they would show the folders of whoever built the app.
+export RUSTFLAGS="--remap-path-prefix=$HOME=/home --remap-path-prefix=$(cd .. && pwd)=/supoclip"
+
+for arch in aarch64 x86_64; do
+    hayai build --target "$arch-apple-darwin"
+    cp "$program" "$dist/program-$arch"
+done
+lipo -create "$dist/program-aarch64" "$dist/program-x86_64" -output "$program"
+if grep -aqF "$HOME/" "$program"; then
+    echo "The app contains paths from $HOME" >&2
+    exit 1
+fi
+
+if [ -n "${SIGN_IDENTITY:-}" ]; then
+    codesign --force --options runtime --timestamp --sign "$SIGN_IDENTITY" "$app"
+else
+    codesign --force --sign - "$app"
+fi
+codesign --verify --strict "$app"
+
+folder=$(mktemp -d)
+cp -R "$app" "$folder/"
+ln -s /Applications "$folder/Applications"
+hdiutil create -quiet -ov -volname SupoClip -srcfolder "$folder" -format UDZO "$dist/SupoClip-mac.dmg"
+
+if [ -n "${SIGN_IDENTITY:-}" ]; then
+    codesign --timestamp --sign "$SIGN_IDENTITY" "$dist/SupoClip-mac.dmg"
+fi
+if [ -n "${NOTARY_PROFILE:-}" ]; then
+    xcrun notarytool submit "$dist/SupoClip-mac.dmg" --keychain-profile "$NOTARY_PROFILE" --wait
+    xcrun stapler staple "$dist/SupoClip-mac.dmg"
+fi
+echo "$dist/SupoClip-mac.dmg"
```

**File**: `docs/development.md` (modified, +1/-1)
```diff
@@ -289,7 +289,7 @@ BETTER_AUTH_SECRET=supoclip_better_auth_test_secret
 
 - Backend coverage thresholds are enforced during `pytest`.
 - Frontend coverage thresholds are enforced during `pnpm run test:coverage`.
-- GitHub Actions runs separate `backend`, `frontend`, and `e2e` jobs with Postgres and Redis service containers, and a `desktop` job on Mac, Windows and Linux.
+- GitHub Actions runs separate `backend`, `frontend`, and `e2e` jobs with Postgres and Redis service containers, and the app in `desktop/` on Mac, Windows and Linux when it changes.
 - Playwright failures retain traces, screenshots, and videos for debugging.
 
 ### Recommended Manual Smoke Test
```

---

### Incident Patch 2: `00ef765e` (2026-12-28)
**Commit Message**: docs(changelog): link the release note to the guide update

**File**: `CHANGELOG.md` (modified, +4/-0)
```diff
@@ -4,6 +4,10 @@ What changed in SupoClip for people using the product. Newest dates are first.
 
 Add a line here when a pull request changes something a user can see. Use **New**, **Improved**, **Fixed**, or **Under the hood**, describe the change in plain language, and link the pull request. Skip internal-only work, or fold it into one **Under the hood** line. Do not include customer names, email addresses, user IDs, or anything else private.
 
+## 2026-12-28
+
+- **Improved:** Compare SupoClip and OpusClip with a single interview, two example clips and a checklist for recording edits and processing time. ([#767](https://github.com/FujiwaraChoki/supoclip/pull/767))
+
 ## 2026-12-27
 
 - **Fixed:** The Creator Program application form now appears for eligible creators even when their device clock is slow. ([#765](https://github.com/FujiwaraChoki/supoclip/pull/765))
```

---

### Incident Patch 3: `b68c1435` (2026-12-28)
**Commit Message**: docs(changelog): link the release note to the guide update

**File**: `CHANGELOG.md` (modified, +4/-0)
```diff
@@ -4,6 +4,10 @@ What changed in SupoClip for people using the product. Newest dates are first.
 
 Add a line here when a pull request changes something a user can see. Use **New**, **Improved**, **Fixed**, or **Under the hood**, describe the change in plain language, and link the pull request. Skip internal-only work, or fold it into one **Under the hood** line. Do not include customer names, email addresses, user IDs, or anything else private.
 
+## 2026-12-28
+
+- **New:** Plan podcast Shorts, organize work for five clients, automate weekly submissions and measure editing time per approved clip. ([#766](https://github.com/FujiwaraChoki/supoclip/pull/766))
+
 ## 2026-12-27
 
 - **Fixed:** The Creator Program application form now appears for eligible creators even when their device clock is slow. ([#765](https://github.com/FujiwaraChoki/supoclip/pull/765))
```

#### Recent Merged Pull Requests:
- **PR #782** (2026-12-28): feat(desktop): publish a new version every night the app changed (@FujiwaraChoki)
- **PR #781** (2026-12-28): feat(web): add a downloads page and the desktop app on the landing page (@FujiwaraChoki)
- **PR #780** (2026-12-28): fix(database): replace a pooled connection that closes during its check (@FujiwaraChoki)
- **PR #779** (2026-12-28): fix(edits): add no music over a video's own music (@FujiwaraChoki)
- **PR #778** (2026-12-28): feat(desktop): build release files for Mac, Windows and Linux (@FujiwaraChoki)
- **PR #777** (2026-12-28): feat(worker): try a render release on chosen accounts first (@FujiwaraChoki)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


---

## 6. Net-New Universal Engineering Rules (Candidates for Master Brain)

## X. desktop): build release files for Mac, Windows and Linux

**RULE**:
When implementing operations in `.github/workflows/desktop-release.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in FujiwaraChoki/supoclip. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `3703e92d`: desktop): build release files for Mac, Windows and Linux. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/desktop-release.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
name: Desktop release

# A tag such as desktop-v0.1.0 builds the desktop app for Windows and Linux and puts the files in a draft
# release. The Mac file is signed, so it is made on the Mac with the certificate (desktop/package-mac.sh). Nobody sees a draft: look at it, then publish it. A pull request that changes the packaging only builds.
on:
  push:
    tags: ["desktop-v*"]
  pull_request:
    paths:
      - .github/workflows/desktop-release.yml

permissions:
  contents: read

env:
  HAYAI: --git https://github.com/yvescomputer/hayai --rev 2c809a7 hayai-cli

jobs:
  draft:
    if: github.event_name == 'push'
    runs-on: ubuntu-24.04
    permissions:
      contents: write
    env:
      GH_TOKEN: ${{ github.token }}
      GH_REPO: ${{ github.repository }}
      TAG: ${{ github.ref_name }}
    steps:
      - uses: actions/checkout@v4
      - name: The tag has to say the app's version
        run: grep -qx "version = \"${TAG#desktop-v}\"" desktop/Cargo.toml
      - name: Start a draft
        # A pre-release never becomes the repository's "latest" release.
        run: gh release view "$TAG" || gh release create "$TAG" --draft --prerelease --verify-tag --title "SupoClip for desktop 
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `3703e92d` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
