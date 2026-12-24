# CSV Viewer

A small web app for viewing and editing CSV and TSV files in the browser.

![Screenshot of CSV Viewer](img/bibliography.png)

## Features

- Open `.csv`, `.tsv` and `.txt` files up to 10 MB by dropping them on the page
- Sort, filter, and click a cell to edit it
- Drag rows and columns to reorder them, then renumber a rank column to match
- Resize, rename, hide or delete columns
- Check rows off, then show or delete only the checked ones
- Save files on the server, with auto-save, notes and search across saved files
- Export to CSV

## Run it

Requires Node.js 20 or later.

```bash
git clone https://github.com/whileseated/node_csv_viewer.git
cd node_csv_viewer
npm install
npm start
```

Open http://localhost:3000. To use another port, run `PORT=8080 npm start`.

For development, `npm run dev` restarts the server when files change.

Saved files are stored in `saved_csvs/`, which is created automatically and ignored by git.

## Hosting

Host this on a private network only. There is no login, so anyone who can reach the server can read, change or delete the saved files.

## License

[MIT](LICENSE)
