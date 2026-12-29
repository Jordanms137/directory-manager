# directory-manager

A single Python 3 command-line script that finds duplicate files or folders (by name) under a directory and reports, moves, deletes or consolidates them.
No dependencies beyond the Python standard library.

## Where things live

| Path | What's in it | Note to read |
|---|---|---|
| `directory-manager.py` | The whole tool: help text, argument parsing (`main()`), scan, report, move, delete, empty-folder and `.txt` consolidate functions | — |
| `README.md` | Title only | — |

## Start here for common jobs

- Change a command or option → `main()` and `print_help()` in `directory-manager.py` (keep the module docstring in step).
- Fix duplicate detection → `scan_files()` / `scan_folders()`.
- Fix a report → `generate_report()` / `generate_empty_dir_report()`.
- Fix move or delete behaviour → `move_duplicates()`, `move_all_items()`, `delete_all_items()`, `delete_empty_directories_recursive()`.

## Build and test

No build step and no tests in the repo. Show usage with:

```
python3 directory-manager.py --help
```

The script's docstring and help text call it `duplicate_processor.py`; the real file name is `directory-manager.py`.

The delete and move commands change files on disk: try them only on throwaway data.

## Keep these maps current

Any change that adds, moves, renames or removes a file or folder updates this table and the AGENTS.md note in that folder in the same pull request. If a note is wrong, fix it in the same PR. Read this file first, then only the note for the folder you are working in.
