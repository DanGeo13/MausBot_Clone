# OpenMausBot agent notes

Never verify mutations against the user's live app or data: always launch an
isolated fixture.

## Where to go

| Task | Read first |
| --- | --- |
| Writing or changing any code | [`CODE_COMMENTS.md`](CODE_COMMENTS.md) |
| Claiming a server or conversation change works | [`docs/verification/README.md`](docs/verification/README.md) |
| A UI change in `src/` | [`DESIGN.md`](DESIGN.md) |
| A built-in skill | `skills/<id>/`: `SKILL.md` is what the bot reads, `manifest.json` its trigger terms |
| How a feature behaves and why | `docs/<area>.md` |

## Where things live

| Folder | Holds |
| --- | --- |
| `server/` | The backend: engines, bots, memory, routines |
| `src/` | The desktop and web app UI |
| `electron/` | The desktop shell |
| `shared/` | Wire types used by both sides |
| `skills/` | Built-in skills mounted by keyword |
| `apps/docs/` | The docs site, with its own `AGENTS.md` |

More specific `AGENTS.md` files override this note within their directories.
