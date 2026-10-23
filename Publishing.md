# Publishing

Plugins in the [NtfyBar-Plugins](https://github.com/roypadina/NtfyBar-Plugins) repository show up in every NtfyBar under **Settings › Plugins › Available**. Canonical text: [docs/publishing.md](https://github.com/roypadina/NtfyBar-Plugins/blob/main/docs/publishing.md).

1. Fork the repository.
2. Add your plugin as `plugins/<your plugin id>/` (folder name = `id` in `plugin.json`).
3. Add an entry to `marketplace.json`:

   ```json
   {
     "id": "com.example.my-plugin",
     "name": "My Plugin",
     "version": "1.0.0",
     "description": "Same text as in plugin.json.",
     "permissions": ["ui"],
     "source": {
       "type": "github",
       "repo": "roypadina/NtfyBar-Plugins",
       "ref": "main",
       "path": "plugins/com.example.my-plugin"
     },
     "files": {}
   }
   ```

4. Fill in the checksums and validate:

   ```sh
   python3 scripts/validate.py --update-hashes
   python3 scripts/validate.py
   ```

5. Try it in NtfyBar from a local folder (see [Authoring](Authoring)).
6. Open a pull request. CI runs `scripts/validate.py`; a maintainer reviews the code.

## How installs are verified

NtfyBar downloads exactly the files listed in your entry, checks each against its SHA-256 from `marketplace.json`, checks that the manifest matches the entry (same id, files and permissions), and only then asks the user for consent and writes the plugin. If any file differs, nothing is installed and an existing version stays as it was.

## Review rules

A plugin is accepted when:

- it asks for the fewest permissions it needs, and each reason says honestly why
- the code is readable: no minified or obfuscated JavaScript, no encoded payloads
- it does not try to get around the sandbox or to impersonate NtfyBar's own popups or settings
- it does what its name and description say, and nothing else

## Updates

Bump `version` in `plugin.json` and `marketplace.json`, then run `scripts/validate.py --update-hashes`. An update that adds a permission makes every user confirm it again.

## Your own marketplace

A marketplace is any `marketplace.json` reachable over https in this format, with your own `repo`. Users add it under **Settings › Plugins › Sources › Marketplaces**. Its plugins are marked **Unverified source**.

See also [CONTRIBUTING.md](https://github.com/roypadina/NtfyBar-Plugins/blob/main/CONTRIBUTING.md) and, for security problems, [SECURITY.md](https://github.com/roypadina/NtfyBar-Plugins/blob/main/SECURITY.md).
