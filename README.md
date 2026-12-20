# Creative Cubs Learning Academy LLC
A five-page React website with a static production build, supplied-logo recreation, responsive layout and editable JSON content.

## Run in VS Code
Install Node.js 18 or newer. Extract the ZIP, open the directory containing package.json and run:
```sh
npm install
npm run dev
```
The terminal displays the localhost URL (usually http://localhost:5173/) and local network IPv4 URLs. Open the Network URL on a phone or another device connected to the same trusted Wi-Fi/LAN. Keep the server running. If the operating system asks for firewall access, allow private networks only. If IP detection is unavailable on Windows, run `ipconfig` and use the active adapter's IPv4 address with port 5173. Ctrl+C stops the server. Restart after editing files. No public internet preview is created by this command.

## Build and deploy
```sh
npm run build
npm run preview
```
React renders five static HTML routes into dist at build time; navigation and FAQ disclosures work without JavaScript on the client. A prebuilt dist folder is included. Vercel configuration is provided. Upload the extracted repository contents, choose the folder containing package.json as root, framework Other, build command npm run build, output directory dist. Cloudflare Pages can use the same build and output settings.

## Editing
- content/business.json — address, hours, contact information and Facebook URL.
- content/programs.json and content/faqs.json — editable content.
- src/site.mjs — React components including FacebookLink.
- public/styles.css — design and responsive layout.
- public/logo.webp — clean recreation of user-provided logo; public/favicon.png — derived favicon.

The premium Facebook link is implemented as a React component using text/CSS, not SVG. No Facebook URL has been verified; the link remains hidden instead of pointing to an unrelated page. Set the verified page URL in business.json's facebook property and rebuild. It will appear in every footer.

Review the supplied logo recreation and all business details with the owner before publishing. Draft noindex/nofollow and robots.txt restrictions remain until owner approval and domain confirmation. See AUDIT.md.
