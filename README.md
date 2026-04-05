# Glossary Tooltip

**Glossary Tooltip** is a custom Drupal module that automatically scans nodes (Article, Page, etc.) for specific words and highlights them, displaying their definitions in an elegant, custom-styled CSS popup tooltip upon hovering. 

The module is engineered to run seamlessly alongside Drupal's caching system, natively integrating semantics and robust Regex logic for high performance.

## 🚀 Features

- **Automated Vocabulary**: Installs and creates the `"Glossary"` taxonomy vocabulary structure out of the box (`hook_install`).
- **Smart Highlighting**: Automatically parses content nodes matching exact, case-insensitive whole words (`regex \b...\b`). It avoids breaking HTML DOM logic (ignores tags and `<p>` nested limitations by wrapping with semantical HTML5 `<span>`).
- **Text Truncation**: Automatically limits description lengths mapping inside the tooltips to 100 characters.
- **Read More**: Appends a dynamic "Read more" anchor button to truncated descriptions, routing users cleanly to the canonical taxonomy term page.
- **Modern Security**: Avoids procedural render callbacks (preventing the modern Drupal `UntrustedCallbackException` WSOD) using anonymous closures.
- **Cache Friendly**: Implements `#post_render` on `hook_node_view` coupled with caching dependencies (`#cache['tags']`). It guarantees maximum page rendering performance—avoiding cache-killing hacks—so anonymous users can see tooltips directly from Internal Page Cache (IPC).

## 🗂 Requirements
- Drupal 8.8, 9, 10 or higher.
- `Taxonomy` core module enabled.

## ⚙️ Installation

1. Copy the `glossary_tooltip` folder to your `modules/custom` directory.
2. Enable the module from the UI at `/admin/modules` or using Drush:
   ```bash
   drush en glossary_tooltip -y
   ```
3. A new taxonomy vocabulary named **"Glossary"** will be created automatically.

## 🎨 How to Use

1. Go to `Structure` -> `Taxonomy` -> `Glossary`.
2. Add a new term.
   - **Name**: The exact word you want to be highlighted.
   - **Description**: The meaning of the word (will display in the tooltip).
3. Check the **Published** status. (Unpublished terms are ignored by the scanner).
4. Create an Article or Page containing the word.
5. Save the page and view it. The word will be natively highlighted with the custom styles, opening a beautiful tooltip on hover!

## 📦 File Mapping
- `glossary_tooltip.module`: Replaces matching terms, truncates bounds, and attaches tooltip DOM on `hook_node_view`.
- `glossary_tooltip.install`: Holds the API installer `hook_install()` for automatically bootstrapping the vocabulary database.
- `glossary_tooltip.libraries.yml`: The Drupal Library definer carrying the module's aesthetics.
- `glossary_tooltip.css`: The Figma-generated CSS translation handling interaction, dimension, and DOM floating states.

## 🔒 Best Practices applied
- Entity API fallback routing
- TrustedCallback anonymous render injections.
- Safe `htmlspecialchars()` combined with raw `<mark>` insertions.
