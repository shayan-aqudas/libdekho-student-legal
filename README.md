# LibDekho student app: legal pages

Public pages for the student app (`com.libdekho.app`). The app opens them inside itself. The pages of the owner app are in `libdekho-legal`.

- Privacy Policy: https://shayan-aqudas.github.io/libdekho-student-legal/privacy-policy.html
- Terms of Use: https://shayan-aqudas.github.io/libdekho-student-legal/terms.html
- About: https://shayan-aqudas.github.io/libdekho-student-legal/about.html
- Delete My Data: https://shayan-aqudas.github.io/libdekho-student-legal/delete-data.html

Hosted with GitHub Pages from the `main` branch: a push updates the live pages. Change the "Last updated" date when the text changes.

The deletion form sends to the LibDekho server, which accepts it only from `https://shayan-aqudas.github.io`. Change that in `admin_panel/worker/index.ts` before moving these pages to another address.
