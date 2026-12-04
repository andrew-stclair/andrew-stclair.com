# Site Configuration

Site-wide configuration is managed in the following files:

- `src/_data/site.json`: Contains the site name, URL, and keywords. Example:

  ```json
  {
    "name": "Your Name",
    "url": "https://example.com",
    "keywords": ["Cloud", "Engineer"]
  }
  ```

- `src/.eleventy.js`: The Eleventy configuration file. Use this to customize input/output directories, add filters, shortcodes, collections, and plugins.
- `src/_includes/index.liquid`: The home page content, metadata, navigation, and profile links.

To update site metadata, edit `src/_data/site.json`. To change build behavior or add custom logic, edit `src/.eleventy.js`.
