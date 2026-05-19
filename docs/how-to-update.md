# How to Update This Site

This project is built like a ReadTheDocs documentation site using MkDocs.

## 1. Add or edit content

All pages are inside the `docs/` folder. Each page is a Markdown file ending in `.md`.

Example:

```text
docs/marriage-promises/prayer-and-declarations.md
```

Open the file, edit the text, and save it.

## 2. Add a new sermon page

Create a file such as:

```text
docs/sermons/2026-05-19-covenant-love.md
```

Then add it to `mkdocs.yml` under the `nav:` section.

Example:

```yaml
- Sermons:
    - Sermon Library: sermons/index.md
    - Covenant Love: sermons/2026-05-19-covenant-love.md
```

## 3. Preview locally

From the project folder, run:

```bash
mkdocs serve
```

Then open:

```text
http://127.0.0.1:8000/
```

## 4. Build the final website

```bash
mkdocs build
```

The output will appear in the `site/` folder.

## 5. Suggested naming system

Use dates for sermons and reflections:

```text
2026-05-19-topic-name.md
```

Use clear names for study pages:

```text
covenant-faithfulness.md
love-and-respect.md
identity-in-christ.md
```
