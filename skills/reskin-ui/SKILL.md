---
name: reskin-ui
description: Build web UI that does not look like a default component-library page. Pull real components from shadcn/ui, beui.dev or rareui.com, then re-skin every token against a one-page style.md written from three non-web references, and loop on screenshots until no default tells remain. Use for ANY request to design, build, restyle or polish a website, landing page, app screen, dashboard or UI component, even when the user did not mention style.
---

# reskin-ui

Borrow the parts, own the look. Components come from public libraries. The look comes from a one-page `style.md` the human wrote from three references outside the web. Agents re-skin well once they hold the component code and a rule to re-skin it against.

Method credit: Ronin (@DeRonin_ on X), post of 29 Nov 2026.

## 0. Get style.md first

Look for `style.md` in the project root. If it is missing, stop and ask the human for it. Do not invent the references.

The human picks three references from outside the web (a book cover, a poster, a record sleeve, a type specimen, a building) using fontsinuse.com, are.na or siteinspire.com, and describes them in words. You never see the references, only the description.

Template to hand them:

```markdown
# style.md

## References
1. <name>: <one line on what it is>
2. ...
3. ...

## Space (5 lines)
## Type (5 lines)
## Contrast (5 lines)

## Tokens
font-display:  font-body:
accent:        ink:        paper:
radius:        shadow:     spacing scale:

## Banned
- more than one typeface
- more than one accent colour
- card grids
- a hero section with two buttons
```

## 1. Fetch, then read

Pull the actual source for button, input, card, nav and dialog from shadcn/ui (ui.shadcn.com), beui.dev or rareui.com. Then read `style.md` end to end.

## 2. Replace every default token before placing anything

Font, colour, radius, shadow, spacing. Every one, at the token or CSS variable level, so no component ships with a library default. If `style.md` is silent on a token, derive it from the Space/Type/Contrast lines and note the choice.

## 3. Words, then build, then screenshot

Write the layout spec in plain words first: sections in order, what each one does, where the eye lands. Then build it. Then take a screenshot (Playwright, deviceScaleFactor 1 for your own checks).

## 4. The default-page audit loop

Look at the screenshot and list five things a default shadcn page also has. Fix each. Screenshot again. Repeat until you cannot name one.

Common tells to check:
- Inter or system sans everywhere, one weight jump between heading and body
- zinc/slate greys with a single blue or violet accent
- `rounded-lg` plus soft `shadow-sm` on every surface
- centred hero, headline, subline, two buttons side by side
- three or four equal cards in a grid with an icon on top
- even `gap-4`/`p-6` spacing with no rhythm change between sections
- 1px `border` outlines doing the work contrast should do
- a sticky top nav with logo left, links centre, button right

Any item from the Banned list counts as a failure, even if the page looks good.

## Before showing the human

Ship only after a pass of step 4 comes back empty. Show the final screenshot, the five-tell lists from each round, and which `style.md` line drove each fix.
