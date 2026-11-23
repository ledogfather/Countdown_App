# Graduate School Application Countdown

A minimalist, zero-dependency countdown web app and mobile Home Screen utility built to track key milestones leading up to a December 1st graduate school application deadline.

> **Live Demo:** `[Insert your GitHub Pages or Netlify URL here]`

## Overview
Originally built as a custom countdown screen saver exercise, this single-file application combines a live T-minus timer with an ordered submission checklist and an eye-strain-reducing interface designed for late-night work sessions.

## Key Features
* **Live T-Minus Countdown:** Automatically calculates and updates the remaining days, hours, and minutes (`T - DD HH MM`) until December 1st at midnight, rolling over automatically to the next cycle once passed.
* **Milestone Roadmap:** Displays key submission checkpoints in chronological order—from Statement of Purpose completion (Nov 23) and recommender follow-ups (Nov 24) through validation checks (Nov 28–29) and the final deadline (Dec 1).
* **Custom Animated SVG Hourglasses:** Features dual 3x-scaled vector hourglasses flanking the milestone timeline, using `<clipPath>` geometry and keyframe animations for draining sand, falling grains, and a rising bottom mound.
* **OLED & Blue-Light Filter ("Night Mode"):** Pure `#000000` background with low-glare cyan typography, paired with a warm amber blue-light filter that activates automatically between 8:00 PM and 6:00 AM or toggles manually via the top-right translucent switch (`F` or `D` keys).
* **Responsive & Installable:** Adapts cleanly across desktop monitors and mobile screens, and supports Safari/Chrome **Add to Home Screen** when served over `https://`.

## Tech Stack
* **HTML5 & Semantic SVG** (inline `<clipPath>` sand physics)
* **CSS3** (custom properties, responsive Flexbox layout, blend-mode blue-light filter, keyframe animations)
* **Vanilla JavaScript** (date-diff calculation, automatic time-window scheduling, keyboard/ARIA switch controls)

## How to Run
1. Clone or download this repository.
2. Open `countdown.html` directly in any modern desktop or mobile browser—no build tools or external packages required.
