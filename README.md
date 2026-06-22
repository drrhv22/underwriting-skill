# underwriting

An insurance underwriting **decision-support** skill for Claude Code. It scores a
submission against underwriting guidelines, flags missing info, and recommends
**accept / refer / decline**. Covers P&C, life, and commercial lines.

> Decision support, not a compliance-approved decision engine. A licensed human
> underwriter owns every decision. Do not use as the system of record.

## Install

```
/plugin marketplace add drrhv22/underwriting-skill
/plugin install underwriting@underwriting-skill
```

Or just drop `skills/underwriting/SKILL.md` into `~/.claude/skills/underwriting/`.

## Use

Invoke `/underwriting`, then paste an application. It runs:
intake → risk factors → guideline check → decision → memo.

If you don't provide carrier guidelines, it asks for them — it never invents
thresholds.

## License

MIT. See [LICENSE](LICENSE). Provided as-is, no warranty.
