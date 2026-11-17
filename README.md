# Aurélle Events — ChiChi Event Planning

An event-planner website with a curated vendor marketplace: clients browse vendors, add them to a selection (cart), describe their event to get vendor suggestions, and submit a booking request with their name and WhatsApp number. The "Planner's view" section shows how submitted requests appear to the planner.

## Run it

```bash
npm install
npm run dev
```

This starts a live dev server on **http://localhost:5173** and opens the site in your browser. Every time you save a file in VS Code, the browser reloads automatically.

## Project notes

- Everything lives in `index.html` (styles, markup and scripts in one file).
- All names, prices and contact details are **placeholders in [brackets]** — replace them with the client's real info.
- Photos are hotlinked from Unsplash as placeholders; swap them for the planner's and vendors' real photos before launch.
- Submitted requests are stored in the browser's localStorage (demo only). For real use, connect the form to a backend or a WhatsApp deep link.
