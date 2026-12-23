BAYO ANALYTICS - UTME PORTAL: how to put it online (Netlify)

1. Unzip this folder. You should see: index.html, sw.js, manifest.webmanifest and the icons folder.
2. Go to app.netlify.com -> your site -> Deploys -> drag the WHOLE folder (not only index.html) into the deploy box.
3. Open your site on the https address Netlify gives you.
4. Run both SQL files in Supabase first (schema, then addons) if you have not already.

Each school's link looks like:  https://YOUR-SITE.netlify.app/#/s/school-link-name
Students open that link once, then tap "Install" (Android/laptop) or Share > Add to Home Screen (iPhone).
The icon then opens that school's portal directly.
