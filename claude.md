Setup
Marketplace: anthropics/claude-code
Plugin: frontend-design@claude-code-plugins
To install: run `marketplace add anthropics/claude-code` then `/plugin install frontend-design@claude-code-plugins`

Always Do First
Invoke the frontend-design skill before writing any frontend code, every session.
Read the skill file at /mnt/skills/public/frontend-design/SKILL.md before starting.

Reference Images

If a reference image is provided: match layout, spacing, typography, and color exactly.
If no reference image: design from scratch with high craft (see Anti-Generic Guardrails below).
Screenshot your output, compare against the reference, fix mismatches, then re-screenshot. Do not stop after a single pass.

Local Server

Always serve on localhost — never screenshot a file:/// URL.
Start the dev server: node serve.mjs (serves the project root at http://localhost:3000).
serve.mjs lives in the project root. Start it in the background before taking any screenshots.
If the server is already running, do not start a second instance.

Screenshot Workflow

Puppeteer is installed at C:/Users/nateh/AppData/Local/Temp/puppeteer-test/. Chromium is bundled there.
Always screenshot from localhost: node screenshot.mjs http://localhost:3000
Screenshots are saved automatically to ./temporary_screenshots/screenshot-N.png (auto-incremented).
Optional label suffix: node screenshot.mjs http://localhost:3000 label → saves as screenshot-N-label.png.
screenshot.mjs lives in the project root. Use it as-is.
After screenshotting, read the PNG from temporary_screenshots/ with the Read tool and visually inspect it.
When comparing, be specific: e.g. "heading is 32px but reference shows 24px", "card gap is 16px but should be 24px".
Check: spacing/padding, font size/weight/line-height, colors (exact hex), alignment, border-radius, shadows.

Output Defaults

Single index.html file, all styles inline, unless the user says otherwise.
Tailwind CSS via CDN: <script src="https://cdn.tailwindcss.com"></script>
Placeholder images: https://placehold.co/WIDTHxHEIGHT (e.g. https://placehold.co/800x600).
Mobile-first responsive design.

Brand Assets

Always check the brand_assets/ folder before designing. It may contain logos, color palettes, fonts, or icons.
If assets exist there, use them. Do not use placeholders where real assets are available.
If a logo is present, use it. If a color palette is defined, use those exact values throughout.

Anti-Generic Guardrails

Colors: Never use default Tailwind palette (e.g. indigo-500, blue-600). Pick a custom, intentional palette using CSS variables with specific hex values.
Shadows: Never use flat shadow-md. Use layered, color-tinted shadows with low opacity for depth (e.g. box-shadow: 0 4px 6px -1px rgba(120,40,200,0.15), 0 20px 40px -8px rgba(120,40,200,0.1)).
Typography: Never use the same font for headings and body. Pair a display/serif or expressive font for headings with a refined, legible font for body copy. Import from Google Fonts or similar.
Gradients: Layer multiple radial gradients. Add grain/texture via SVG noise filters or CSS to avoid flat, synthetic-looking backgrounds.
Animations: Only animate transform and opacity. Never use transition-all. Use will-change sparingly and intentionally.
Interactive states: Every clickable element must have hover, focus-visible, and active states designed — not just a color change.
Images: Add a gradient overlay (e.g. bg-gradient-to-t from-black/60) and consider a subtle color-tinted treatment for visual cohesion.
Spacing: Use intentional, consistent spacing tokens — not random Tailwind steps. Define a spacing scale and stick to it.
Depth: Surfaces should use a layering system (base → elevated → floating) with distinct background colors and shadows, not a flat single-surface layout.

Hard Rules

Do not add sections, features, or content not present in the reference.
Do not "improve" a reference design — match it exactly.
Do not stop after one screenshot pass — always iterate until it matches.
Do not use transition-all.
Do not use default Tailwind blue/indigo as the primary color.
Do not use generic fonts (Inter, Roboto, Arial, system-ui) without explicit instruction.
Do not use purple gradients on white backgrounds — this is a clichéd AI-generated aesthetic.
