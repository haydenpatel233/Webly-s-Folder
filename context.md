# Webly: Project Context

## Purpose
Webly is the marketing website for a small web design and development studio. The site's job is to turn visitors into clients. It says what Webly offers, what it costs, how long it takes, and how to get in touch. Its tagline is "Websites that work as hard as you do."

The main audience is small and local businesses that want an affordable, fast, custom website. The pricing is built to be easy to say yes to:
- **Website build:** $200
- **Google Maps listing:** extra $30
- **Turnaround:** about 2 weeks from first meeting to launch

The only call to action is email: weblyservices.14@gmail.com. There is no form or backend.

## Tech stack
- Plain static site: `index.html` (one page) and `style.css`. No JavaScript, no framework, no build step.
- Font: Google Fonts "Caveat" (600), used for the handwritten look.
- Hosting: Netlify. `netlify.toml` publishes the repo root (`publish = "."`) with an empty build command.
- Git repo on `main`.

## Project history
1. **First commit (Nov 29, 2026):** created `index.html` and `style.css`, which is the whole site.
2. **Second commit:** added `netlify.toml` so the site deploys as a static site.
3. **Staged, not yet committed:** a "joyful" redesign across `index.html` and `style.css`. Two design screenshots from Nov 29 and a `.DS_Store` are also staged. The screenshots show as deleted in the working tree, and `.DS_Store` should probably be gitignored.

4. **Fiery recolor (Dec 19, 2026, uncommitted):** the palette changed from pink, teal and purple to red, orange, yellow and white. The stylesheet link is now `style.css?v=fire1` to bust caches. Details are in "Design system" below.

## Page structure (`index.html`)
1. **Floating cubes background.** 12 decorative, `aria-hidden` cubes are fixed behind the page. Each has its own size, position, color (red, orange, yellow), drift duration and delay, set through inline CSS variables. They animate with a `drift` keyframe.
2. **Sticky nav.** The "Webly." logo, links to Services and Process, and a yellow "Get a quote" button.
3. **Hero.** Eyebrow "Web design & development studio", headline "Websites that look incredible. Built to turn visitors into customers.", a short pitch, and two buttons: "Start your project" and "Our services". A soft glow sits behind it.
4. **Stats and pricing strip.** Three blocks: the 2-week average build time (yellow card), the $200 website build, and the $30 Google Maps add-on.
5. **Services** (`#services`). Six numbered cards, each with a hand-drawn SVG doodle icon:
   - Custom design
   - Development
   - Online stores
   - SEO & growth
   - Care plans
   - Branding
6. **Process** (`#process`). Four steps: Discover, Design, Build, Launch.
7. **Contact** (`#contact`). A closing call to action promising a reply within one business day, with an email button.
8. **Footer.** © 2026 Webly.

## Design system (`style.css`)
- **Look:** playful and "joyful", with a neo-brutalist, sketchbook feel. The current palette is the **fiery theme**: red (`#e53935`), orange (`#ff7a1a`), yellow (`#ffc414`) and amber (`#f5a50b`) accents on white and cream, with dark warm-brown ink (`#2b0d08`). The earlier pink, teal and purple palette is replaced.
- **Background:** a light checkerboard of faint orange squares (80px, via `conic-gradient`) over a fixed cream, white and blush gradient.
- **Fiery theme implementation:** it is a block at the end of `style.css` ("FIERY THEME") that redefines the color variables in `:root` and overrides the earlier rules. The old `--pink`, `--teal`, `--purple` and `--sky` variables now hold red, orange, amber and deep red. The names are legacy, so the variable names no longer match the colors. The floating cubes' inline colors in `index.html` were changed to red, orange and yellow.
- **Fiery details:** red primary buttons, a yellow nav button and eyebrow tag, a red-to-orange-to-amber gradient on heading accent text, a yellow "2 weeks" card, red, orange and amber card shadows, and a yellow, orange and red contact box.
- **Brutalist details:** thick 2px ink borders, hard offset shadows (for example `6px 6px 0` on the time card), and sticker-like buttons.
- **Cards:** colored variants (`c-b`, `c-g`, `c-p`) with numbered badges and doodle icons.
- **Responsive:**
  - Services grid: 3 columns, then 2 below 960px, then 1 below 600px.
  - Stats strip: stacks below 800px.
  - Extra hero padding on phones below 640px.
- **Structure note:** the stylesheet was built in layers. A base theme comes first, then override blocks (from about line 196) for the cubes, services grid, stats and the joyful redesign. Some early rules, such as `.icon` and `.project`, are probably unused leftovers.

## Previewing
Run `python3 -m http.server 8000` in the project folder and open http://localhost:8000. There is no public URL until the site is committed, pushed and deployed on Netlify.

## Possible next steps
- Commit the staged redesign and push it so Netlify deploys it.
- Add a `.gitignore` for `.DS_Store` and screenshots.
- Clean up unused CSS from the earlier designs, and rename the legacy color variables.
- Consider a contact form, a portfolio or examples section, and Open Graph/favicon tags.
