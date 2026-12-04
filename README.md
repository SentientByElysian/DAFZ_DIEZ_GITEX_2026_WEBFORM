# Dubai Airport Freezone GITEX 2026 webform

The bilingual lead form uses the supplied DAFZ logo, circular wireframe, and inquiry topics. The wireframe rotates when the visitor allows motion.

Run `python -m http.server 8000` from this folder and open `http://localhost:8000/` to preview the form. Open `/thanks/` to preview the confirmation page.

- Add `?lang=ar` to start in Arabic.
- Add `?intent=community`, `?intent=advantage`, `?intent=setup`, or `?intent=support` to preselect an inquiry. Use `&` to combine parameters.
- The form’s Back button, browser Back, and Android Back return to the previous step. Escape works between steps and leaves editing controls available for their native shortcuts. At the first step, browser Back returns to the previous page as usual.

Publish this folder as the Netlify site root with form detection enabled. In the site's Forms dashboard, look for `dafz-gitex-leads` and verify that a test inquiry is recorded and redirects to `/thanks/`.
