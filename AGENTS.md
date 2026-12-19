# Profile card

Build a responsive personal profile card that lets visitors quickly identify the engineer, their role, and their technical skills.

## Assignment requirements

- Display the engineer’s name, professional role, and three technical skills.
- Provide a working light and dark theme toggle.
- Keep the card readable and easy to use on mobile and desktop.
- Include one additional interactive feature. Define what a visitor can do with it and how they can tell it worked.

## Implementation guidelines

- Start with semantic HTML, CSS, and plain JavaScript in `index.html`. Keep the page deployable to GitHub Pages without a build step. Use relative paths for local assets.
- Use native controls with accessible names and visible keyboard focus. Make the current theme clear to screen reader users.
- Define theme colors with CSS custom properties. Check text, controls, and focus indicators against their backgrounds in both themes.
- Keep changes focused. Explain any new dependency and the problem it solves.

## Responsive design

- Start with a single-column layout for phones. Use a fluid card width with consistent side margins and a maximum width for tablets and desktops.
- Let the content determine the card’s height. Allow skill labels and controls to wrap without clipping or horizontal scrolling.
- Adjust spacing and alignment when the content needs more room. Keep controls easy to tap in both portrait and landscape orientations.

## Git conventions

- Use Conventional Commits. Choose `feat`, `fix`, `docs`, `style`, `refactor`, `test`, or `chore` to match the change.
- Write a concise subject in the imperative mood, such as `feat: add a theme toggle`.
- Keep each commit focused on one logical change that can be reviewed and reverted independently.
- Review `git status` and `git diff --staged` before committing. Exclude unrelated changes, temporary files, and sensitive information.
- Commit or push only when explicitly authorized. Permission to commit does not include permission to push.

## Browser checks

Serve the repository locally with `python3 -m http.server 5500 --bind 127.0.0.1` and open `http://127.0.0.1:5500/`.

1. Check the layout at 320, 768, and 1440 CSS pixels wide. Resize between those widths and check both orientations on mobile. Verify that content stays visible without overlap or horizontal scrolling.
2. Switch themes in both directions. Verify that all text and controls remain legible.
3. Navigate with Tab and Shift+Tab. Confirm that focus follows a logical order and each control works from the keyboard.
4. Exercise the additional feature in both themes. Check its success state and any relevant failure or cancellation behavior.
5. Check the browser console for errors and the network panel for missing assets. After a fix, repeat the steps that exposed the issue.

Summarize what changed, which checks ran, and what remains unverified. Report a check as passed only after observing the expected behavior.