📘 Developer Guide

This section explains how the site works internally so future maintainers can extend it.
✅ Project Structure
<img width="790" height="263" alt="image" src="https://github.com/user-attachments/assets/bf0f1f2a-6398-42a7-ab91-ea2d7d9d0c21" />

✅ How Data Loads

    JavaScript fetches both JSON files.

    It parses them into arrays.

    It merges them into one combined list.

    It assigns a type field (official or contributed).

    It renders cards into the container.

✅ Search Logic

    Filters by name

    Filters by description

    Filters by tags

    Case‑insensitive matching.

✅ Adding New Features

You can extend the site by adding:

    Tag filtering UI

    Sorting options

    Category pages

    User submission form

✅ Local Testing

Because GitHub Pages caches aggressively:

    Use ?v=2 to force refresh

    Use a local server like: python3 -m http.server