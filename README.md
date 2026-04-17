# mega-bonk

Claude Code plugin that bonks the user on the head when they propose a dumb idea. Pushes back on anti-patterns, overengineering, security foot-guns, scope creep, and reinventing wheels before Claude writes a single line.

Ships with:

- `bonk` skill — auto-triggers on user proposals
- `/bonk` slash command — switch tone or force-check a request
- Three tone levels: `normal`, `critic`, `savage`

## Install

Add the marketplace and install the plugin inside Claude Code:

```
/plugin marketplace add pasantru/mega-bonk
/plugin install bonk@mega-bonk
```

Verify:

```
/plugin list
```

You should see `bonk` under installed plugins.

### Update

```
/plugin marketplace update mega-bonk
/plugin install bonk@mega-bonk
```

### Uninstall

```
/plugin uninstall bonk@mega-bonk
/plugin marketplace remove mega-bonk
```

## Configure

### Tone levels

| Level    | Behavior                                                      |
| -------- | ------------------------------------------------------------- |
| `normal` | Firm, respectful, concrete. Default.                          |
| `critic` | Blunt, no sugar, direct.                                      |
| `savage` | Brutal, mocking, no mercy. Still technically accurate.        |

Switch mid-session:

```
/bonk savage
```

Tone persists until changed again or session ends.

### Force-check current request

```
/bonk
```

or

```
/bonk check
```

Runs bonk heuristics against your most recent proposal. If dumb: BONK. If sound: "No bonk. Idea fine."

### Override a bonk

When bonked but you want to proceed anyway:

```
bonk aside
```

Claude builds it, notes concern once, moves on. No lecture.

### Disable for the session

```
stop bonk
```

or

```
no bonk
```

Re-enable by invoking `/bonk` again.

## What triggers a bonk

Bonk fires on user **proposals** (build X, refactor Y, add Z, rewrite, new feature, architecture change). It does NOT fire on:

- Pure questions ("how does X work", "what is Y")
- Info lookup ("find file", "run tests")
- Small obvious fixes
- Requests where you already acknowledged the trade-off

Full heuristic list: overengineering, reinventing the wheel, premature optimization, silent error swallow, SQL injection vectors, roll-your-own crypto, god functions, scope creep, backwards-compat shims for zero users, microservices for 2 endpoints, rewrite-from-scratch, deploy-Friday-5pm, skip-tests-just-this-once. See `bonk/skills/bonk/SKILL.md` for the complete list.

## Repo layout

```
.claude-plugin/marketplace.json   # marketplace manifest
bonk/
  .claude-plugin/plugin.json      # plugin manifest
  commands/bonk.toml              # /bonk slash command
  skills/bonk/SKILL.md            # bonk skill
```

## License

MIT
