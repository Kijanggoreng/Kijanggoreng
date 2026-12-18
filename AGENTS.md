This is a GitHub Profile Repository (a personal profile page), not an application or software library. Before editing anything, read `LICENSE` (Apache 2.0) and `NOTICE`.

# AGENTS.md

Canonical instructions for any AI coding agent working in this repository. `CLAUDE.md` points here. If they ever disagree, this file wins.

## Purpose and identity

- Repository: `Kijanggoreng/Kijanggoreng`. Its `README.md` is the profile shown at github.com/Kijanggoreng.
- GitHub username: `Kijanggoreng` (one "r" in "goreng"). Never write the misspelling "Kijanggorreng".
- Copyright holder: `Kijanggoreng` (a username, not a legal name). Do not look for or add a real name.
- Everything is in English: README, alt text, SVG text, comments, docs, commit messages.

## File map

| Path | Purpose |
|---|---|
| `README.md` | The profile page |
| `LICENSE` | Apache License 2.0, unmodified |
| `NOTICE` | Copyright, license scope, third-party assets, trademarks |
| `AGENTS.md`, `CLAUDE.md` | Agent instructions |
| `CHANGELOG.md` | Short history of notable changes |
| `docs/design.md` | Design tokens, grid, type, motifs |
| `assets/banner/` | Banner SVGs, light and dark |
| `assets/icons/` | Technology icons (Simple Icons, CC0), light and dark |
| `assets/qr/` | Bitcoin donation QR code |

## Design rules

- Follow `docs/design.md`. Use only its tokens. One accent color.
- No rainbow or neon gradients, glowing orbs, fake terminals, badge walls, particles, AI-generated art, random emojis.
- SVGs load through `<img>` on GitHub: no scripts, no external resources, no web fonts. Use system font stacks.
- Assets come in light and dark pairs named `name-light.svg` and `name-dark.svg`, chosen with `<picture>` and `prefers-color-scheme`.
- No hotlinked images or third-party stats services. Everything the README shows lives in this repo.
- Every image needs alt text. If the image contains words, the alt text carries the same words.

## README writing style

- First person, plain, specific, short sentences. Aim for a 60 to 90 second read.
- Banned words: passionate, cutting-edge, ninja, rockstar, leverage, synergy, delve, tapestry, journey, unleash, and similar buzzwords. No stacks of three adjectives, no em-dash chains, no motivational closers, no emojis.
- Prefer a concrete detail over an adjective. A little dry humor is fine.
- Remove any sentence that could be pasted into anyone else's profile.

## Honesty rules

- Do not invent technologies, projects, employers, years of experience, degrees, certifications, titles, metrics, fleet sizes, uptime numbers or awards.
- Avoid "expert", "specialist", "senior", "X years", "certified", "enterprise-grade", "production-scale".
- Technology icons are only for technologies that appear in the owner's public repositories. Check before adding one.
- Focus areas are stated as direction, not proof of skill.
- No visible placeholders in the README. If a fact is unknown, leave the element out.

## Validation commands

```sh
# SVG is valid XML
xmllint --noout assets/*/*.svg

# No scripts or external references in SVGs (expect no output)
grep -nE '<script|xlink:href|https?://' assets/banner/*.svg assets/icons/*.svg | grep -v 'www.w3.org/2000/svg'

# Render SVGs and look at them (light, dark, 360px wide)
python3 -c "import cairosvg; cairosvg.svg2png(url='assets/banner/banner-light.svg', write_to='/tmp/b.png', output_width=360)"

# QR code decodes to the exact URI
python3 - <<'EOF'
import cairosvg, io, cv2, numpy as np
from PIL import Image
png = cairosvg.svg2png(url='assets/qr/bitcoin-donation.svg', output_width=600)
val, _, _ = cv2.QRCodeDetector().detectAndDecode(np.array(Image.open(io.BytesIO(png)).convert('RGB')))
print(val)
EOF

# Address is identical everywhere (expect the same single line)
grep -oh 'bc1q[0-9a-z]*' README.md assets/qr/bitcoin-donation.svg | sort -u

# Content audit (expect no output)
grep -niE 'passionate|cutting-edge|ninja|rockstar|leverage|synergy|delve|tapestry|journey|unleash|TODO|lorem|Kijanggorreng' README.md
```

## Git safety

- SSH only. Never use passwords or personal access tokens.
- No `git push --force`. No history rewriting.
- Work in a temporary clone. Review `git diff --cached` before every commit.
- Verify the remote (`git ls-remote origin <branch>` equals local `HEAD`) before deleting anything.

## Quality checklist

- [ ] README renders, uses only GitHub-safe HTML, and reads well on a phone.
- [ ] Banner and icons look right in light and dark mode.
- [ ] Every relative path resolves and every image has alt text.
- [ ] Bitcoin address, QR and `bitcoin:` link match exactly.
- [ ] `NOTICE` matches the assets actually in the repo.
- [ ] `AGENTS.md` and `CLAUDE.md` do not contradict each other.

## Never change without the owner's authorization

- The Bitcoin address and the QR code.
- The license and the copyright line.
- The AI-usage statement ("How I use AI").
- The claims in the focus-areas section.
- The model names in the shout-outs.
