[[🇬🇧 EN]](GUI) | [[🇷🇺 RU]](GUI-RU) · [Home](Home)

# Graphical interface

1. Run `packstacker-gui`. Pick a source folder in the left panel.
2. Drag packs between the available list and the stack, or use the left/right arrows. To change priority, drag a row within the stack or use the up/down arrows. The **top** pack has highest priority. Returning a pack to the available list does not delete it from disk.
3. Set the target pack format. If left blank, the GUI takes it from the top pack when that pack identifies a single format. When its declared range is ambiguous, enter the target yourself.
4. In the output settings, select ZIP or directory, a new path, and a description. Suggested names are `combined-pack.zip` and `combined-pack` in the source folder; the suggested description comes from the top pack. Once you edit the path or description, automatic defaults no longer replace that value.
5. Select **Resources** or **Data** and start the merge. If a pack in the stack does not match the selected type or contains both resources and data, the GUI warns you and blocks the merge. Catalog scanning and export run in the background and can be cancelled.

## Override the default merge behavior

Open **Rules…**. Add, remove or reorder rules, or import a rules JSON file. The editor works on a draft: **Apply** changes the active rules, **Cancel** leaves them unchanged. Export writes the draft to a **new** JSON file, without applying it. This file saves rules only, not the stack or output settings.

See [Merge rules](Merge-Rules) for masks, examples and supported strategies.

The interface follows the system theme and chooses Russian or English based on system language preferences, with English as fallback. Core and operating-system errors may appear in English or the OS language.
