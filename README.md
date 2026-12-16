# Menta Nail Studio — Standard nail salon template

Spanish website template for a nail salon in Bogotá. A clean white-and-teal design, four essential services, a short studio introduction, a map link, hours, and quick WhatsApp appointment requests.

Both the public website and the photo manager are included. **Live photo uploads are functional when the Node.js server is running.** New photographs and edits are shared with visitors through a live gallery connection.

Business details, staff, prices in COP, opening hours, and initial photos are examples. Customize them before use with real customers.

## Start locally

Requires Node.js 22 or newer. There are no third-party packages to install.

1. Extract this folder and open it in Visual Studio Code.
2. Copy `.env.example` to `.env` in the same folder as `server.mjs`.
3. Set `ADMIN_PASSWORD` to your own password of at least 12 characters.
4. In a terminal opened in this project folder, run:

   ```sh
   node server.mjs
   ```

5. Website: [http://127.0.0.1:4182](http://127.0.0.1:4182).
6. Photo manager: [http://127.0.0.1:4182/admin.html](http://127.0.0.1:4182/admin.html).

Keep the terminal open while using the site. Stop the server with Ctrl+C. Gallery images and metadata stay in `data/` across restarts; administrator sessions end when the server restarts.

You can also open `public/index.html` for a design preview. The manager and shared gallery require the server. Administrator access stays disabled until a password is configured.

## Photo manager

Log in, select one or several JPG, PNG, or WebP photos, and add a title and screen-reader description. Choose **Publicar fotos** to publish them. Use **Guardar cambios**, **Subir**, and **Bajar** to edit or reorder. **Retirar** hides a photo; restore it from **Fotos retiradas**.

Images are optimized in the browser before upload. Source files can be up to 10 MB; optimized uploads can be up to 4 MB. This version supports 24 published photos and 100 total library records, including withdrawn photos. Square gallery frames are used on phones, tablets, and desktop screens. Framing can be set to top, center, or bottom.

The gallery starts with three stock examples. Withdraw them after adding the salon's own photographs. The seed file is used only when a fresh gallery database is created.

## Appointment requests

Appointments are requested through WhatsApp and confirmed by the salon. This project does not maintain a shared appointment calendar, accept payments, or confirm availability automatically. The visitor can request a specific service or send a general availability enquiry.

Names, date preferences, and messages are not stored in the gallery database. WhatsApp actions stay in preview mode until a real business number is configured.

## Customize

| File | Contents |
| --- | --- |
| `public/config.js` | Public name, city, address, WhatsApp, social/contact links, hours, services and prices |
| `public/index.html` | Visible branding, headings, presentation, about text and page structure |
| `public/styles.css` | Public website colors, layout, and responsive rules |
| `public/assets/logo.svg` | Local sample logo |
| `public/gallery-seed.js` | Stock gallery examples for a fresh installation |
| `public/admin.css` | Photo manager styling |
| `public/GUIA.html` | Spanish guide for the salon administrator |

Enter WhatsApp as country code plus number using digits only, without spaces or a plus sign. Use full HTTPS links for maps and social profiles. The visible brand uses the first word of `name` unless you add `brandShort` to the configuration. Update team names and presentation text in the HTML as well as configuration where needed.

Set `exampleMode` to `false` only after replacing the sample business information. Review the privacy text and business terms for the actual salon.

## Production hosting

Deploy to a Node.js host with HTTPS and a persistent disk. GitHub can hold the source, but GitHub Pages alone cannot run this upload backend. Nothing has been uploaded to GitHub for you.

| Setting | Value |
| --- | --- |
| Start command | `node server.mjs` or `npm start` |
| `ADMIN_PASSWORD` | Your private password, at least 12 characters |
| `DATA_DIR` | Absolute directory on the host's persistent disk |
| `PUBLIC_ORIGIN` | Exact production origin, such as `https://your-domain.example` |
| `NODE_ENV` | `production` |
| `SECURE_COOKIES` | `true` |
| `PORT` | The hosting service's assigned port |

Run one application instance at the domain root. Allow streaming responses without proxy buffering for `/api/gallery/events`. Back up the entire data directory with the app stopped to keep images and metadata consistent. Without a persistent disk, uploaded photos may be lost during redeployment.

The server protects administrator actions with a password, HttpOnly/SameSite session cookies, request validation, and a session token. Password attempts are rate limited; file formats and sizes are checked. Sessions last eight hours. Concurrent edits use gallery versions so a stale request cannot silently overwrite newer changes.

Keep `.env`, runtime uploads, and private credentials out of source control. The supplied `.gitignore` excludes them. Never place secrets in `public/config.js`.

## Accessibility and verification

Spanish language metadata, semantic headings, skip links, labels, visible focus, keyboard dialogs, image descriptions, status announcements, reduced-motion support, forced-color styles, and a text-size control are included. Administrators must describe new photos.

Backend integration tests cover login, protected files, request validation, upload rejection, live updates, shared images, stale edits, reordering, withdrawal/restoration, and storage after restart. JavaScript syntax and HTML references are also checked. Visual checks on devices and testing with NVDA, VoiceOver, or TalkBack remain necessary. No WCAG certification is claimed.

Run backend checks with:

```sh
node --test tests/server.test.mjs
```

## Example photo credits

The examples load from Pexels. They are stock photographs, not work claimed to belong to the fictional salon.

- Gabriel Puyén — [manicure with red polish](https://www.pexels.com/photo/woman-getting-manicure-in-salon-6135695/).
- Yan Krukau — [hands with dark manicured nails](https://www.pexels.com/photo/photo-of-a-person-with-nail-polish-touching-her-arm-7020090/).
- cottonbro studio — [colorful nail art](https://www.pexels.com/photo/close-up-shot-of-hands-with-colorful-nail-polish-5871825/).
- Kaboompics — [application of clear nail polish](https://www.pexels.com/photo/hands-doing-manicure-5238012/).

For a client site, use authorized photographs of the salon's own work and write accurate image descriptions.

Created for Marcel Wilson with AI assistance. No project reuse license has been selected; add a LICENSE file if desired. Third-party assets retain their own terms.
