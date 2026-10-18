[[Home|Português]] · **English** · [[DE-Home|Deutsch]] · [[ES-Home|Español]]

# Decisions and history

## Content decisions

- Default language: the browser's (pt, de or es), with English as the fallback; the manual choice persists.
- SENAI case: links to the public `TCC` repository; the text stays generic so as not to expose internal details
  of SENAI or ZEISS.
- The contact email uses `mailto:`, a conscious decision by the site owner.
- Visual identity: modern western and professional; no pixel art, illustration or humor, nothing copied from the
  GitHub overview.
- Default theme: dark. Anyone who already chose a theme keeps their choice.
- Skills: only technology that makes sense in the group and that the owner actually uses is added.
- Logo: GVN "Lasso Dial V", chosen from several concepts; the project marks follow cattle brand jargon
  (left untranslated).

## Timeline

| When | What happened |
|---|---|
| Jul/2026 | Complete site overhaul (redesign in 11 tasks), real content and résumé in the timeline |
| Jul/2026 | Scroll storytelling with GSAP, interactive effects and mobile effects; 3D tilt and gyroscope tested and removed |
| Jul/2026 | Repository renamed to `GabrielVianaNunes.github.io` and GitHub Pages live |
| Jul/2026 | Favicon and og-image generated (they were empty) |
| Oct/2026 | Projects updated: SENAI points to `TCC` and Developer Black Box is added |
| Oct/2026 | Black Box and Docker skills and removal of em dashes |
| Oct/2026 | "Modern western" redesign (Ranch Noir), dark theme as default, new favicon and og-image |
| Oct/2026 | Iron brand marks with fire branding, daylight, dividers with a star and the name in the header |
| Oct/2026 | GVN "Lasso Dial V" logo in the header, footer, favicon and sharing image |
| Oct/2026 | Git flow with protected `main` and `develop`; README, `PROJECT_STATUS.md`, graph and this wiki updated |

## Bugs already fixed (so they are not repeated)

- `.tags li` tied to `prefers-color-scheme` instead of `data-theme`.
- Language selector items without keyboard support.
- Angular icon invisible in the light theme (devicon defines it as white).
- "Other competencies" grid misaligning icons.
- Canonical URL and `og:url` pointing to the wrong domain.
- Button with `[hidden]` not hiding due to a specificity tie.

## Known pending items

- Prior-art search at INPI and a consultation with an industrial property agent before registering the logo.
- Replace `assets/img/profile.jpg` with a more professional photo (layout already prepared, no code changes needed).
- Review the Ultralino card as the robot evolves.
- Confirm the graduation forecast (end of 2026) close to the date.
- Test the real link preview on WhatsApp and LinkedIn after the next deploy.
