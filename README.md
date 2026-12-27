# Shivani × Kshitij wedding invitation

Static deployment package. No build command required. Upload all files and folders to the repository root. In Netlify, select the main branch, leave build command blank and set publish directory to `.`. Enable form detection and redeploy for RSVP submissions.

Local preview: run `python -m http.server 8000` in this directory and open http://localhost:8000. Live RSVP requires Netlify.

`app.js` is the compiled React bundle, not the original editable React component source. CSS and media are separate.
