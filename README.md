# Antigravity Frontend, Motion & LGPD Governance Skills

Personal curated collection of high-performance Agent Skills for **Antigravity App, IDE, and CLI** (`@PLantera06`), covering Apple WWDC fluid motion, 60fps GPU compositing, GSAP scrollytelling, studio UI craft, modern Chrome CSS/Web platform features, and LGPD pre-commit clean-room security.

## Included Skill Suites (20 Skills)
- **Apple Fluid Motion (`emilkowalski/skills`)**: `apple-design`, `animate`, `review-animations`, `find-animation-opportunities`, `gestures`
- **60fps GPU & Baseline UI (`ibelick/ui-skills`)**: `fixing-motion-performance`, `baseline-ui`, `fixing-accessibility`
- **Official GSAP Scrollytelling (`greensock/gsap-skills`)**: `gsap-core`, `gsap-scrolltrigger`, `gsap-react`, `gsap-performance`
- **Creative Direction & UX Polish (`pbakaus/impeccable`)**: `impeccable` (full reference playbooks)
- **Modern Web Platform (`GoogleChrome/modern-web-guidance`)**: `modern-web-guidance`
- **Studio Anti-AI-Slop Design**: `hallmark`, `design-taste-frontend`, `frontend-design`, `theme-factory`, `web-artifacts-builder`
- **Security & Privacy Gate**: `lgpd-github-guard`

## One-Command Restore on a New Machine

### Windows (PowerShell)
```powershell
New-Item -ItemType Directory -Force -Path "$HOME\.gemini\config" | Out-Null
git clone https://github.com/PLantera06/antigravity-frontend-skills.git "$HOME\.gemini\config\skills"
```

### macOS / Linux
```bash
mkdir -p ~/.gemini/config
git clone https://github.com/PLantera06/antigravity-frontend-skills.git ~/.gemini/config/skills
```
