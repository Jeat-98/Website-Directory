# Project overview

This project is **My Personal Collection Gallery**, a personal website for managing and reviewing my collections.

The main purposes are to:
- Upload and manage images of collected items.
- Record and organise collection details.
- Browse, search, filter and review saved items whenever needed.
- Keep collection information accessible over time.

This website is intended for my own use only.

The website should be accessible through:
- VS Code Live Server during local development.
- Opening `index.html` directly in a browser.
- GitHub Pages, so I can access the website from other devices.

The project uses:
- HTML
- CSS
- JavaScript
- Supabase JavaScript client v2 for backend communication.

# Build and test commands

There is currently no specified build process or automated test command.

The website can be run locally by:
- Opening `index.html` directly in a browser.
- Using VS Code Live Server.

The website is also published through GitHub Pages.

Do not introduce a build system or additional development tools unless explicitly approved.

**Build command:** Not applicable / not specified.

**Test command:** Manual browser testing.

# Code style

- Keep the existing HTML, CSS and JavaScript structure understandable and maintainable.
- Use clear, descriptive variable and function names.
- Keep related code organised into logical sections.
- Preserve the existing section comments and coding conventions where practical.
- Improve or refactor existing code when there is a clear benefit.
- Prefer small, focused changes over rewriting entire files.
- Avoid unnecessary dependencies, libraries and frameworks.
- Do not introduce React, Vue, Angular or other frameworks unless explicitly approved.
- Keep the website's existing appearance and behaviour consistent unless a change is requested.

Price, location and collection date are normal item attributes. Do not treat price as the main focus or prioritise price-related features over general collection management.

# Testing instructions

Testing is performed manually in a browser.

After making changes:
- Check that the website loads without obvious errors.
- Check the affected features in the browser.
- Confirm that existing collection items can still be viewed.
- Check relevant search, filtering, sorting and collection-management features.
- Check image upload and display behaviour when image-related code is changed.
- Check that existing item details are preserved when editing or updating items.
- Check both local usage and GitHub Pages when the changes could affect either environment.

Do not assume that a change works simply because the code has been updated. Verify the affected functionality manually.

Preserve existing features and avoid introducing regressions.

# Security considerations

This is a personal-use collection website. Do not prioritise unnecessary user-security features, user sign-in systems, account management or authentication settings.

Treat existing credentials and configuration as sensitive:
- Never expose secret keys or Supabase service-role keys.
- Do not add secret credentials to frontend code.
- Do not replace existing credentials or configuration without permission.
- Keep existing Supabase connection settings unchanged unless explicitly instructed.

**Supabase modification boundaries:**

Agents may modify the Supabase-related JavaScript code inside `script.js` when necessary to improve or fix website functionality.

However, do not directly modify Supabase or other external services unless explicitly requested. This includes:
- Database tables, columns, schemas or records.
- Existing collection data.
- Storage buckets, stored images or files.
- Authentication and access policies.
- Supabase project settings.
- Other external service settings.

**File modification boundaries:**

The normal working scope is limited to:
- `index.html`
- `script.js`
- `style.css`

Do not modify other project files, deployment settings, GitHub repository settings or external services unless I explicitly ask you to.

When a requested change requires modifying something outside this scope, ask for permission first.

Always preserve existing collection data, website functionality and configuration when making changes.
