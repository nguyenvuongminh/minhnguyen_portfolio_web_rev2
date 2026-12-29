# Minh Nguyen's portfolio site

Jekyll site built by GitHub Pages. Pushing to `main` publishes it.

## Where things are
- `_data/content.yml`: every word on the site (projects, jobs, skills, resume, timeline, contact). Most changes happen only here.
- Photos: in the repo root, named in `content.yml`.
- `_layouts/`, `_includes/`, root `*.html`: page layout. `style.css`: the look. `doodles/`: Minh's drawings.
- `Minh-Nguyen-Resume.pdf`: the Resume download. It does not update from `content.yml`.

## Text and photo changes (keep them cheap)
- Read only `_data/content.yml`. Open other files only if the change needs layout or style.
- No preview pages or screenshots. No redesigning.
- Change only what was asked. Never invent facts; ask if one is missing.
- New project: copy a project block. `overview: true` only for the 3 or 4 best.
- Jobs and skills are listed twice: `overview_*` and `resume*`.
- Photos: landscape, at most 1600 px wide, with EXIF/GPS data removed (the repo is public).
- Before pushing: `ruby -ryaml -e 'YAML.load_file("_data/content.yml")'`. A broken file stops the site updating.

## Publishing
- Tell Minh what will change and wait for their OK, unless they say to push without a preview.

## Never publish
- Photos, CAD, drawings or cost figures from client work, including the syringe gun.
- Phone number or GPA.
