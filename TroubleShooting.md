📘 Troubleshooting
✅ JSON Parse Errors

    Usually caused by missing brackets

    Or empty JSON files

    Or trailing commas

Fix: Validate with JSONLint.
✅ 404 Errors

    Caused by wrong file paths

    Or capitalization mismatches

    Or script.js not in root

✅ Script Not Loading

    Check <script src="scripts.js"></script>

    Ensure filename matches exactly

    Remove invisible characters

✅ Caching Issues

GitHub Pages caches JSON aggressively.

Fix:

    Add ?v=2 to URL

    Hard refresh (Ctrl+Shift+R)

✅ Cards Not Rendering

    JSON failed to load

    Script failed to load

    Combined list is empty

    Tags field missing or not an array

