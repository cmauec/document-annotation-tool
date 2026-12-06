# document-annotation-tool

## Development

Obsidian doesn't read the `.ts` files, only `main.js`, `manifest.json` and `styles.css` from the plugin folder. To see a change, you need to build and then reload the plugin.

### 1. Build

- **While developing:** keep this running in a terminal:

  ```sh
  npm run dev
  ```

  It regenerates `main.js` every time you save. It doesn't type-check.
- **Before committing:** run `npm run build`. It type-checks with `tsc` and generates the production `main.js`.
- If you only change `styles.css`, there's no need to build.

### 2. Reload the plugin in Obsidian (Develop-Plugins vault)

Pick one:

- **Manual:** in *Settings → Community plugins*, disable and re-enable *Document Annotation Tool*.
- **Quick:** open the command palette (`Cmd+P`) and run *Reload app without saving*, or press `Cmd+R`. This reloads the whole window.
- **Automatic:** install the **Hot Reload** community plugin (by pjeby) in that vault. It only reloads plugins whose folder contains `.git`, and this one does. With `npm run dev` running, every time you save you'll see the change in Obsidian within a couple of seconds, without doing anything.
