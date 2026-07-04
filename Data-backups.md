# Restoring data from a backup

Backups let you move LoliSnatcher data between installs, devices, and app versions. You may have more than one backup file, such as `settings.json`, `boorus.json`, and `store.db`, because different parts of the app are currently saved separately.

## Creating a backup from a previous version

Before installing a new version or moving to another build, open the previous app version and go to **Settings > Backup and restore**.

If you have not already done so, choose the folder where backups will be created and read from.

Create fresh backups for:

- Settings
- Boorus
- Local database

Keep the backup files in a folder that will not be deleted when the app is updated or removed. On Android, a new folder inside **Downloads**, or another folder you created yourself, is usually easier to find later.

[<>]
<!-- Screenshot idea: Backup and restore page with backup actions visible. -->

## Recommended restore order

[<>]
<!-- Screenshot idea: Backup and restore page showing the restore settings and restore boorus actions. -->

1. Restore **Settings** (`settings.json`) first. This brings back app settings, themes, interface preferences, and other app-wide options.
2. Restore **Boorus** (`boorus.json`) next. This brings back your boorus list.
3. Restore **Database data** (`store.db`) next. This restores favourites, downloads, history, tabs, and other local data.
4. After restoring the database, the app will restart automatically to load the updated settings and data.

## Migrating from a previous version

If you used an older app version, restore settings and booru configs before restoring the database. This gives the app the best chance to match old tabs with the right boorus.

If your previous setup had custom values or booru options, restoring settings and boorus first helps the new install keep those choices before loading database data and tabs.

## Android folder access

On Android, keep backup files in a folder you can find again. If Android asks for folder access, allow it for the backup folder.

If the folder was moved, renamed, or deleted, choose the backup folder again in **Settings > Backup and restore**.

## What to do if restore looks incomplete

- Check that the backup file is in the selected backup folder.
- Restore settings and boorus before restoring the database.
- Make sure tabs restored from the database still have matching boorus in the booru list.
- Restart the app after restoring several files.
- If a booru needs an account or API key, open that booru config and check its login fields.

## Keep fresh backups

Before updating the app or moving devices, create fresh backups for settings, boorus, database, with local data you care about. Store them somewhere that will not be deleted with the app.

## Questions?

If you are not sure how to create backups/restore data or something does not look right, ask in our Discord server: https://discord.gg/r9E4HDx9dz
