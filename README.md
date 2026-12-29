# How to edit my website on GitHub

Live site: https://nguyenvuongminh.github.io/minhnguyen_portfolio_web_rev2/

## Change text
1. Open [`_data/content.yml`](_data/content.yml). All the words on the site are in this file.
2. Click the pencil icon (top right).
3. Edit the text between the quotation marks.
4. Click **Commit changes**, then **Commit changes** again.
5. Wait a minute or two, then refresh the site with Ctrl+F5 (Mac: Cmd+Shift+R).

## Add or replace a photo
1. Use a landscape photo about 1300 px wide (1600 px at most).
2. **Remove its location data first.** This repo is public. On Windows: right-click the file, Properties, Details, "Remove Properties and Personal Information".
3. On the repo's main page: **Add file > Upload files**, drop the photo in, then **Commit changes**.
4. In `content.yml`, type the file name in the project's `photo:` line. Capital letters must match (`Photo.JPG` is not `photo.jpg`).
5. `focus:` sets what stays visible when the photo is cropped. `"50% 50%"` is the center. The first number is left to right, the second is top to bottom.

## Add a project
1. In `content.yml`, under `projects:`, copy a whole project, from its `- id:` line to just before the next one.
2. Paste it where you want it to appear.
3. Change `id` (short, no spaces, not used by another project), `title` and the rest.
4. Set `overview: true` to show it on the homepage, or `false` for the Projects page only.
5. No photo? Use `photo: ""` and write a `photo_note`.

## Other changes
- **Jobs and skills appear twice:** `overview_jobs` and `overview_skills` (homepage), and `resume` and `resume_skills` (Resume page). Update both.
- **Resume PDF:** it does not update from `content.yml`. Upload the new one with the same name, `Minh-Nguyen-Resume.pdf`.
- **Email:** fill in `email:` to show it on the Contact page.
- **About text:** see the example above `about:` in `content.yml`.

## YAML rules
- Keep the spaces at the start of each line. Use spaces, not Tab.
- Keep the quotation marks. For a quote inside text, write `\"`.

## If the site doesn't update
1. Open the **Actions** tab. A red X means the last change broke something.
2. Usually it is a missing quotation mark or wrong spacing in `content.yml`. The old site stays up until you fix it.
3. To undo: open the file, click **History**, copy the last working version and paste it back. Or ask Claude.

## Don't publish
- Photos, CAD, drawings or cost figures from client work.
- Phone number or GPA.
