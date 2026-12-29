---
icon: lucide/blocks
tags:
  - Compatibility
  - MkDocs
  - Plugins
---

# MkDocs plugins

Zensical provides native implementations of the MkDocs plugins listed below,
meaning they continue to work with your existing configuration and project
structure. In most cases, no additional packages are required as our
implementations are behavior-preserving rewrites.

We aim to match their behavior as closely as possible and document the remaining
differences. See the [compatibility roadmap] for work in progress and planned
support.

## Configuration

Most existing `mkdocs.yml` plugin configuration can remain unchanged. Review the differences below before migration. For example:

``` yaml
plugins:
  - tags
  - minify:
      minify_html: true
```

If your project already uses `zensical.toml`:

``` toml
[project.plugins.tags]

[project.plugins.minify]
minify_html = true
```

### Multiple instances

Multiple instances can be configured for plugins such as [`blog`](#blog) and [`optimize`](#optimize). Each instance is configured separately. For example, two blogs can be configured with different directories:

=== "`zensical.toml`"

    ``` toml
    [[project.plugins]]
    blog = { blog_dir = "blog1" }

    [[project.plugins]]
    blog = { blog_dir = "blog2" }
    ```

=== "`mkdocs.yml`"

    ``` yaml
    plugins:
      - blog:
          blog_dir: blog1
      - blog:
          blog_dir: blog2
    ```

In TOML, `plugins` must be defined as an array because duplicate keys are not allowed in a table. An array item is defined by each `[[project.plugins]]` entry. Other plugins must also be included in this array, instead of being configured under `[project.plugins.<name>]`.

Alternatively, the same array can be defined inline under `[project]`:

``` toml
[project]
plugins = [
  { blog = { blog_dir = "blog1" } },
  { blog = { blog_dir = "blog2" } },
]
```

### Validation and ignored settings

- **Unsupported plugins:** Configuration for plugins not listed under
  [Supported plugins](#supported-plugins) is silently ignored. Zensical does
  not import or run them.
- **Ignored settings:** Settings marked as ignored in a plugin's differences
  are silently ignored, without value validation or warnings.
- **Unknown settings:** Supported plugins reject other unknown settings
  with a configuration error.

Review each plugin's differences before migrating. Ignored settings can remain
in a shared MkDocs configuration, but have no effect in Zensical.

The tables below cover common settings; follow the documentation links for
details. [Zensical Studio] provides completions and validation for supported
plugins in both `zensical.toml` and `mkdocs.yml`.

## Supported plugins

Plugins are listed alphabetically. Most implementations require no additional
installation. Each entry summarizes common settings, links to further
documentation, and links to the Zensical release in which support was added.

!!! question "The plugin I need isn't listed. What can I do?"

    Check our [compatibility roadmap] and public [backlog] to see whether support
    is already planned. If it isn't, [create a change request] for the missing
    plugin in Zensical's issue tracker.

!!! question "Can I develop a custom plugin?"

    Zensical does not currently run arbitrary MkDocs plugins or expose the
    MkDocs plugin API. We're working on a separate
    [Module API](https://zensical.org/roadmap/#module-api) so the community can
    build native Zensical extensions, including replacements for MkDocs plugins.
    It will first be available for early access through
    [Zensical Spark] before its public release.

<div class="mdx-plugins" markdown>

!!! info "Report issues to Zensical"

    Zensical reimplements MkDocs plugin behavior natively or integrates the original
    package where installation is required. If you encounter an issue when
    using these plugins with Zensical, [report it to us][report an issue].

### `api-autonav`

_Since [0.0.66]_

Generate API reference pages and navigation for Python modules with
[`mkdocstrings`](#mkdocstrings).

<div class="mdx-plugin-settings" markdown>

| Setting               | Default         | Description                                                                 |
| --------------------- | --------------- | --------------------------------------------------------------------------- |
| `enabled`             | `true`          | Enable API reference generation.                                            |
| `modules`             | `[]`            | Python files or package directories, relative to the project root.          |
| `module_options`      | `{}`            | Handler options for modules matched by regular expressions.                 |
| `exclude`             | `[]`            | Module names or patterns to exclude; prefix regular expressions with `re:`. |
| `nav_section_title`   | `API Reference` | Title of the generated navigation section.                                  |
| `api_root_uri`        | `reference`     | Directory for generated API reference pages.                                |
| `exclude_private`     | `true`          | Exclude modules whose names start with an underscore.                       |
| `show_full_namespace` | `false`         | Show full module names in navigation.                                       |

</div>

**Differences**:

- `api_root_uri` must name a nonempty relative subdirectory. Empty strings, `.`, `./api`, absolute paths, and paths with `..` components are not supported.
- Source discovery skips child symlinks. It always excludes `.git`, `.venv`, `venv`, `__pycache__`, and the output and cache directories, regardless of include settings.

For more information, see the [plugin documentation][api-autonav].

---

### `audio`

!!! note "The plugin must be configured as `mkdocs-audio`."

_Since [0.0.68]_

Embed audio files with native browser playback controls. Configure the plugin as
`mkdocs-audio`:

=== "`zensical.toml`"

    ``` toml
    [project.plugins.mkdocs-audio]
    ```

=== "`mkdocs.yml`"

    ``` yaml
    plugins:
      - mkdocs-audio
    ```

Use the configured marker as the image's alternative text:

``` markdown
![type:audio](assets/audio.mp3)
```

<div class="mdx-plugin-settings" markdown>

| Setting          | Default             | Description                                              |
| ---------------- | ------------------- | -------------------------------------------------------- |
| `enabled`        | `true`              | Enable audio embeds.                                     |
| `mark`           | `type:audio`        | Image alternative text that identifies an audio embed.   |
| `audio_type`     | `mp3`               | Audio MIME subtype, such as `mp3`, `wav`, or `ogg`.      |
| `audio_controls` | `true`              | Show playback controls.                                  |
| `audio_autoplay` | `false`             | Request automatic playback, subject to browser policies. |
| `audio_loop`     | `false`             | Repeat playback.                                         |
| `css_style`      | `{"width": "100%"}` | CSS properties applied to the audio element.             |

</div>

For more information, see the [plugin documentation][audio].

---

### `autoapi`

!!! note "The plugin must be configured as `mkdocs-autoapi`."

_Since [0.0.66]_

Discover source files and generate API reference pages with
[`mkdocstrings`](#mkdocstrings).

<div class="mdx-plugin-settings" markdown>

| Setting                     | Default             | Description                                                         |
| --------------------------- | ------------------- | ------------------------------------------------------------------- |
| `enabled`                   | `true`              | Enable automatic API documentation.                                 |
| `autoapi_dir`               | `.`                 | Source directory, relative to the project root.                     |
| `autoapi_file_patterns`     | `["*.py", "*.pyi"]` | File patterns to include.                                           |
| `autoapi_ignore`            | `[]`                | File patterns to exclude.                                           |
| `autoapi_root`              | `autoapi`           | Directory for generated API reference pages.                        |
| `autoapi_add_nav_entry`     | `true`              | Add generated pages to navigation; a string sets the section title. |
| `autoapi_generate_api_docs` | `true`              | Generate API reference pages.                                       |
| `autoapi_keep_files`        | `false`             | Keep generated Markdown files in the documentation directory.       |

</div>

**Differences**:

- `autoapi_root` must name a nonempty relative subdirectory. Empty strings, `.`, `./api`, absolute paths, and paths with `..` components are not supported.
- Source discovery skips child symlinks. It always excludes `.git`, `.venv`, `venv`, `__pycache__`, and the output and cache directories, regardless of include settings.

For more information, see the [plugin documentation][autoapi].

---

### `autorefs`

_Since [0.0.22]_

Link to headings and API objects across pages with `[text][identifier]`.

<div class="mdx-plugin-settings" markdown>

| Setting            | Default | Description                                                                                                                                                                |
| ------------------ | ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `enabled`          | `true`  | Enable automatic cross-references.                                                                                                                                         |
| `resolve_closest`  | `false` | Resolve duplicate identifiers to the closest page.                                                                                                                         |
| `link_titles`      | `auto`  | Link tooltips: `true`, `false`, `external`, or `auto`. With `auto`, only external links get tooltips when `navigation.instant.preview` is enabled; otherwise all links do. |
| `strip_title_tags` | `auto`  | Strip HTML from tooltips: `true`, `false`, or `auto`. With `auto`, HTML is preserved when `content.tooltips` is enabled and stripped otherwise.                            |

</div>

For more information, see the [plugin documentation][autorefs].

---

### `awesome-nav`

_Since [0.0.58]_

Customize navigation with a `.nav.yml` file in each documentation directory.

<div class="mdx-plugin-settings" markdown>

| Setting             | Default    | Description                                                                                    |
| ------------------- | ---------- | ---------------------------------------------------------------------------------------------- |
| `enabled`           | `true`     | Enable directory-based navigation.                                                             |
| `filename`          | `.nav.yml` | Name of the navigation configuration files.                                                    |
| `logs`              | `{}`       | Override message levels: `info`, `warning`, or `error`. Dotted settings below are nested here. |
| `logs.nav_override` | `warning`  | Message when generated navigation replaces `nav`.                                              |
| `logs.root_title`   | `warning`  | Message when `title` is set in the root navigation file.                                       |
| `logs.root_hide`    | `warning`  | Message when `hide` is set in the root navigation file.                                        |
| `logs.no_matches`   | `warning`  | Message when a glob pattern matches nothing.                                                   |

</div>

**Differences**:

- Extglob expressions are not supported; regular [glob patterns] are supported.
- The [`not_in_nav`][not_in_nav] setting is not applied to navigation generated by `awesome-nav`. Page visibility must be configured in `.nav.yml`.

For more information, see the [plugin documentation][awesome-nav].

---

### `blog`

_Since [0.0.64]_

Publish posts with archives, categories, author profiles, and pagination.
See [Blog] for setup and post metadata.

<div class="mdx-plugin-settings" markdown>

| Setting                  | Default         | Description                                                      |
| ------------------------ | --------------- | ---------------------------------------------------------------- |
| `enabled`                | `true`          | Enable the blog.                                                 |
| `blog_dir`               | `blog`          | Blog directory, relative to `docs_dir`.                          |
| `post_dir`               | `{blog}/posts`  | Posts directory, relative to `docs_dir`.                         |
| `post_url_format`        | `{date}/{slug}` | Post URL template: `{date}`, `{slug}`, `{categories}`, `{file}`. |
| `post_excerpt_separator` | `<!-- more -->` | Marker separating the excerpt from the rest of a post.           |
| `authors_profiles`       | `false`         | Generate author profile pages.                                   |
| `pagination_per_page`    | `10`            | Posts per page.                                                  |
| `draft_on_serve`         | `true`          | Include drafts during preview.                                   |

</div>

**Differences**:

- Custom Python callables aren't supported; built-in strategies are.

For more information, see the [plugin documentation][blog plugin].

---

### `callouts`

_Since [0.0.62]_

Render Obsidian-style callouts as admonitions.

<div class="mdx-plugin-settings" markdown>

| Setting   | Default | Description      |
| --------- | ------- | ---------------- |
| `enabled` | `true`  | Enable callouts. |

</div>

**Differences**:

- The plugin entry enables [`pymdownx.quotes`][pymdownx quotes] with `callouts: true`.
- Zensical ignores all three plugin settings: `aliases`, `breakless_lists`, and `title_from_first_bold`.

For more information, see [plugin documentation][callouts].

---

### `exclude`

_Since [0.0.67]_

Exclude files from the generated site by path pattern.

Patterns match source paths relative to `docs_dir`. Exclusion also applies to generated API pages and theme assets. Regular expressions match from the start of each path.

<div class="mdx-plugin-settings" markdown>

| Setting   | Default | Description                               |
| --------- | ------- | ----------------------------------------- |
| `enabled` | `true`  | Enable file exclusion.                    |
| `glob`    | `[]`    | Glob patterns for paths to exclude.       |
| `regex`   | `[]`    | Regular expressions for paths to exclude. |

</div>

**Differences**:

- Globs use [glob patterns] syntax, as in `awesome-nav`. `**` matches directories recursively, and `{a,b}` selects alternatives. As in the original exclude plugin, `*` also matches directory separators.
- Backslashes escape glob characters. Use `/` as the directory separator.
- Invalid glob patterns are rejected.

For more information, see [plugin documentation][exclude].

---

### `gh-admonitions`

_Since [0.0.67]_

Render GitHub-style alerts as admonitions. See [GitHub callouts] for the supported syntax.

<div class="mdx-plugin-settings" markdown>

| Setting   | Default | Description                      |
| --------- | ------- | -------------------------------- |
| `enabled` | `true`  | Enable GitHub-style admonitions. |

</div>

**Differences**:

- The plugin entry enables [`pymdownx.quotes`][pymdownx quotes] with `callouts: true`.
- `important` and `caution` use the default admonition style. See [GitHub callouts] for custom styling.

For more information, see [plugin documentation][gh-admonitions].

---

### `git-authors`

_Since [0.1.5]_

Page and site authors are listed from surviving source lines with `git blame`.

In Markdown, HTML summaries are inserted with `{{ git_page_authors }}` and `{{ git_site_authors }}`. The same summaries and structured `git_info` data are also provided as template variables.

<div class="mdx-plugin-settings" markdown>

| Setting | Default | Description |
| ------- | ------- | ----------- |
| `enabled` | `true` | Whether Git authorship is added to pages. |
| `enabled_on_serve` | `true` | Whether authorship is processed during `zensical serve`. |
| `show_contribution` | `false` | Whether contribution percentages are shown; page percentages are omitted for a single author. |
| `show_line_count` | `false` | Whether line counts are shown in the site-author summary. |
| `show_email_address` | `true` | Whether author names are linked with the configured `href`. |
| `href` | `mailto:{email}` | Author link format, with `{email}` and `{name}` fields. |
| `add_co_authors` | `false` | Whether commit co-authors are included. |
| `count_empty_lines` | `true` | Whether empty source lines are counted toward contributions. |
| `sort_authors_by` | `name` | Sort order: `name` or descending `contribution`; contribution or line-count displays also select contribution order. |
| `authorship_threshold_percent` | `0` | Percentage above which page authors are retained; `0` disables filtering and single authors are always retained. |
| `ignore_authors` | `[]` | Email addresses excluded from contribution counts. |
| `ignore_commits` | `""` | File containing commits ignored by blame, relative to the configuration directory. |
| `exclude` | `[]` | Source paths or glob patterns excluded from authorship processing, relative to `docs_dir`. |
| `fallback_to_empty` | `false` | Whether missing repositories or Git are replaced with empty summaries. |
| `strict` | `true` | Fallback diagnostics are emitted as warnings; with `false`, informational messages are used. |

</div>

**Differences**:

- **Author links:** Only `{email}` and `{name}` fields and escaped braces are supported in `href`. Format specifications and conversions are rejected. Rendered author names and link attributes are HTML-escaped.
- **Sorting:** Contribution sorting is always descending for page and site authors, including when `sort_authors_by: contribution` is set without contribution displays.
- **Co-authors:** Mailmap identities are also applied to co-authors. Repeated co-author trailers and aliases of the commit author are counted once.
- **Exclusion patterns:** Glob matching is performed with [glob patterns], as in [`exclude`](#exclude). Invalid patterns are rejected.
- **Source repositories:** Each physical source's repository is used, including linked worktrees and sources reached through symlinks. Generated pages are given empty page-author lists; site-author summaries remain available.
- **Shallow clones:** Available history is used with a warning, and authorship may be incomplete. Full history must be fetched through the checkout configuration.
- **Preview:** Git state is refreshed on the next content rebuild during `zensical serve`; Git metadata is not watched separately.

For more information, see the [plugin documentation][git-authors].

---

### `git-revision-date-localized`

_Since [0.1.3]_

Display localized revision and creation dates from Git history.

<div class="mdx-plugin-settings" markdown>

| Setting | Default | Description |
| ------- | ------- | ----------- |
| `enabled` | `true` | Whether Git dates are added to pages. |
| `type` | `date` | Display format: `date`, `datetime`, `iso_date`, `iso_datetime`, `timeago`, or `custom`. |
| `locale` | `null` | Locale used when no page-level `locale` is set; the theme language is used when omitted. |
| `timezone` | `UTC` | IANA time zone used for date display. |
| `custom_format` | `%d. %B %Y` | Localized strftime pattern used by `type: custom`. |
| `enable_creation_date` | `false` | Whether the original creation date is included. |
| `enable_git_follow` | `true` | Whether file history is followed across renames and moves. |
| `ignored_commits_file` | `null` | File containing revision commits to ignore, relative to the configuration directory; creation history is preserved. |
| `exclude` | `[]` | Source paths or glob patterns excluded from date processing, relative to `docs_dir`. |
| `fallback_to_build_date` | `false` | Whether Git errors are replaced with the build timestamp. |
| `strict` | `true` | Fallback diagnostics are emitted as warnings; with `false`, informational messages are used. |
| `enable_parallel_processing` | `true` | Whether per-page history queries are run concurrently. |

</div>

**Differences**:

- **Localization:** ICU is used instead of Babel. Small differences in localized wording, punctuation, and custom formats are possible.
- **Relative dates:** Browser-relative dates are formatted with `Intl.RelativeTimeFormat` instead of timeago.js. Relative wording and rounding can differ. An ISO date is provided for printing.
- **Shallow clones:** Available history is used with a warning. Revision and creation dates may be incomplete. Full history must be fetched through the checkout configuration; repositories are never fetched or modified by Zensical.
- **Fallback timestamps:** One build timestamp is shared by creation and revision fallbacks. Warnings caused by separate fallback clock reads upstream are avoided.
- **Caching and preview:** Raw history results are cached between builds. Git state is refreshed on the next content rebuild during `zensical serve`; Git metadata is not watched separately.
- **Parallel processing:** History queries are bounded by the available CPU count, with at most ten concurrent queries. With `enable_parallel_processing: false`, queries are run serially.

For more information, see the [plugin documentation][git-revision-date-localized].

---

### `glightbox`

_Since [0.0.35]_

Open images in a lightbox.

<div class="mdx-plugin-settings" markdown>

| Setting            | Default  | Description                                                             |
| ------------------ | -------- | ----------------------------------------------------------------------- |
| `enabled`          | `true`   | Enable the lightbox.                                                    |
| `auto`             | `true`   | Enable the lightbox for images automatically.                           |
| `manual`           | `null`   | When `true`, only enable images marked with `on-glb`; overrides `auto`. |
| `auto_themed`      | `false`  | Group images by their light or dark theme variant.                      |
| `auto_caption`     | `false`  | Use image alt text as the caption.                                      |
| `caption_position` | `bottom` | Caption position: `bottom`, `top`, `left`, or `right`.                  |
| `skip_classes`     | `[]`     | Additional image classes to exclude from the lightbox.                  |

</div>

**Differences**:

- Zensical ignores `touchNavigation`, `loop`, `effect`, `slide_effect`, `zoomable`, `draggable`, `background`, and `shadow`.

For more information, see [plugin documentation][glightbox].

---

### `include-markdown`

_Since [0.0.71]_

Include Markdown files and other text content in your documentation.

The `{% include-markdown "file.md" %}` and `{% include "file.txt" %}` tags are converted to [Snippets][PyMdown Snippets] directives before Markdown processing. Tags must be placed on their own lines; multiline tags and tags inside fenced code blocks are supported.

<div class="mdx-plugin-settings" markdown>

| Setting | Default | Description |
| ------- | ------- | ----------- |
| `enabled` | `true` | Whether include tags are processed. |
| `opening_tag` / `closing_tag` | `{%` / `%}` | Delimiters used around include tags. |
| `directives` | `{}` | Directive names can be changed through the `include` and `include-markdown` keys. |
| `encoding` | `utf-8` | Encoding used for included files. |
| `include_from_url` | `true` | Whether content can be included from HTTP and HTTPS URLs. |
| `preserve_includer_indent` | `true` | Whether included content is indented to match its tag. |
| `dedent` | `false` | Whether common leading whitespace is removed from included content. |

</div>

**Differences**:

- **Per-inclusion settings:** Per-inclusion arguments are accepted but ignored. Supported defaults must be configured globally under `plugins.include-markdown` or `markdown_extensions.pymdownx.snippets`.
- **Snippets configuration:** Snippets is enabled automatically. Explicit Snippets settings are given precedence over mapped plugin settings, including path restrictions, encoding, dedenting, URL downloads, and missing-file handling.
- **Paths and recursion:** Paths are resolved relative to `docs_dir`; paths beginning with `./` or `../` are resolved relative to the including file. Absolute paths and recursive includes are supported. Repeated files in an inclusion chain are skipped. Glob patterns are not supported, and `exclude`, `order`, and `recursive` are ignored. Relative paths in remote includes are resolved against the including URL.
- **Content selection:** The `start` and `end` settings and arguments are ignored. Content sections and line ranges can be selected with native [Snippets notation][PyMdown Snippets].
- **Content transformations:** Links are resolved relative to the including page, and heading levels are preserved. The `rewrite_relative_urls`, `heading_offset`, `comments`, and `trailing_newlines` settings are ignored. Include comments are not inserted, and trailing newlines are preserved by Snippets.
- **Downloads and rebuilds:** The `cache` and `cache_dir` settings are ignored; downloads are cached by Snippets for each Markdown conversion. Included files outside `docs_dir` must be added to [`watch`](../../setup/basics.md#watch) for live rebuilding.

For more information, see the [plugin documentation][include-markdown] and [PyMdown Snippets].

---

### `jupyter`

!!! note "The plugin must be configured as `mkdocs-jupyter`."

_Since [0.1.7]_

Render Jupyter notebooks, with saved outputs, attachments, page metadata, and a table of contents. Python scripts and Markdown notebooks are also supported through Jupytext.

The notebook runtime must be installed separately:

``` sh
pip install "nbconvert>=7.2.9,<8" "jupytext>=1.13.8,<2"
```

For Python notebook execution, `ipykernel` must also be installed:

``` sh
pip install "ipykernel>=6,<8"
```

=== "`zensical.toml`"

    ``` toml
    [project.plugins.mkdocs-jupyter]
    include_source = true
    ```

=== "`mkdocs.yml`"

    ``` yaml
    plugins:
      - mkdocs-jupyter:
          include_source: true
    ```

<div class="mdx-plugin-settings" markdown>

| Setting | Default | Description |
| ------- | ------- | ----------- |
| `enabled` | `true` | Whether notebook processing is enabled. |
| `include` | `["*.py", "*.ipynb", "*.md"]` | Source patterns selected for notebook processing. Markdown files must declare a Python kernel in Jupytext metadata. |
| `ignore` | `[]` | Source patterns excluded from notebook processing. |
| `execute` | `false` | Whether notebooks are executed before conversion. Only trusted notebooks should be executed. |
| `execute_ignore` | `[]` | Source patterns excluded from execution; saved outputs are retained. |
| `kernel_name` | `""` | Execution kernel override; otherwise the notebook's kernel is used. |
| `allow_errors` | `true` | Whether execution errors are retained as notebook output instead of aborting the build. |
| `markdown_cell_processor` | `jupyter` | Markdown cells are processed by nbconvert; with `mkdocs`, site Markdown extensions are applied instead. |
| `include_source` | `false` | Whether the notebook source is published beside its page and exposed through `page.nb_url`. |
| `ignore_h1_titles` | `false` | Whether notebook H1 headings are excluded from page-title selection. Headings remain in page content and the table of contents. |
| `show_input` | `true` | Whether code inputs are shown. |
| `no_input` | `false` | Whether code inputs and input/output prompts are hidden. |
| `no_prompt` | `false` | Whether input/output prompts are hidden while cell content is retained. |
| `remove_tag_config` | `{}` | Tag-removal options: `remove_cell_tags`, `remove_input_tags`, `remove_all_outputs_tags`, and `remove_single_output_tags`. |
| `toc_depth` | `6` | Maximum heading level retained in the table of contents. |
| `theme` | `""` | Notebook colors follow the site's color scheme; `light` or `dark` fixes the notebook theme. |
| `dark_scheme` | `slate` | Site color scheme identified as dark when the notebook theme is automatic. |
| `dark_selector` | `null` | Optional CSS selector matched against the notebook or its ancestors; matching selects dark colors. |
| `highlight_extra_classes` | `""` | Additional classes applied to highlighted code and output containers. |
| `include_requirejs` | `false` | Whether RequireJS is loaded for outputs such as widgets and Plotly. |
| `mathjax_version` | `4` | MathJax major version: `2`, `3`, or `4`. |
| `custom_mathjax_url` | `""` | URL of the selected MathJax component; otherwise a version-specific CDN URL is used. |
| `custom_template` | `null` | Custom nbconvert template, relative to the project root. |
| `html_exporter_options` | `{}` | Additional configurable nbconvert `HTMLExporter` traits, such as `embed_images` and `sanitize_html`. |
| `data_files` | `{}` | Notebook source paths mapped to lists of project-relative files published beside the rendered page. |
| `cache` | `true` | Whether converted notebooks are cached between builds. |
| `cache_dir` | `.cache/mkdocs-jupyter` | Directory used for notebook conversion caches. |

</div>

**Differences**:

- `page.nb_url` is exposed only when `include_source: true`. Download filenames are percent-encoded.
- Jupytext format metadata is not exposed as page metadata; page settings must be placed in the first Markdown cell.
- Only notebook sources inside `docs_dir` are supported. External `notebook_dirs` mounts are rejected.
- `execute_include` is not supported. Execution exclusions can be configured through `execute_ignore`.
- Unknown settings and invalid exporter options are rejected. Exporter templates, filters, and preprocessing are managed by the notebook pipeline; dedicated plugin settings must be used instead.
- Only the first tag in each tag-removal list is applied, matching the upstream plugin. Empty lists are accepted.
- During `zensical serve`, rebuilds are not triggered by changes to embedded images or custom notebook templates alone.

For more information, see the [plugin documentation][jupyter].

---

### `literate-nav`

_Since [0.0.58]_

Define navigation with Markdown lists of links.

<div class="mdx-plugin-settings" markdown>

| Setting               | Default      | Description                                                  |
| --------------------- | ------------ | ------------------------------------------------------------ |
| `enabled`             | `true`       | Enable Markdown-based navigation.                            |
| `nav_file`            | `SUMMARY.md` | Name of the navigation file.                                 |
| `implicit_index`      | `false`      | Include each directory's index page automatically.           |
| `tab_length`          | `4`          | Spaces per indentation level in navigation lists.            |
| `markdown_extensions` | `[]`         | Additional Markdown extensions for parsing navigation files. |

</div>

For more information, see [plugin documentation][literate-nav].

---

### `llmstxt`

_Since [0.0.67]_

An `llms.txt` index and Markdown copies of selected pages are generated.

<div class="mdx-plugin-settings" markdown>

| Setting                | Default    | Description                                                                       |
| ---------------------- | ---------- | --------------------------------------------------------------------------------- |
| `enabled`              | `true`     | Enable `llms.txt` generation.                                                     |
| `sections`             | Required   | Named sections and source pages to include; page paths can contain glob patterns. |
| `markdown_description` | `null`     | Markdown description added after the site description.                            |
| `base_url`             | `site_url` | Base URL used for links to generated Markdown pages.                              |
| `full_output`          | `null`     | Path of an optional file containing the full text of selected pages.              |
| `autoclean`            | `true`     | Clean generated HTML before conversion to Markdown.                               |
| `preprocess`           | `null`     | Python function called before HTML is converted to Markdown.                      |

</div>

**Differences**:

- With `content.action.copy` in the theme's `features` list, a "Copy as Markdown" button is shown on pages with a Markdown equivalent.
- An HTML string is passed to `preprocess` instead of a `BeautifulSoup` instance. Any HTML manipulation library, such as `beautifulsoup4` or `lxml`, must be added to the project's dependencies and used within the function.
- mkdocstrings source listings and empty code elements are omitted, even with `autoclean: false`.
- `full_output` must be a relative file path inside `site_dir`, different from `llms.txt`. Absolute paths and empty, `.` or `..` path components are rejected.

For more information, see [plugin documentation][llmstxt].

---

### `macros`

_Since [0.0.40]_

Jinja variables, filters, and Python macros are supported in Markdown.

<div class="mdx-plugin-settings" markdown>

| Setting              | Default | Description                                                                                                                                                                                                                  |
| -------------------- | ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `enabled`            | `true`  | Enable macros.                                                                                                                                                                                                               |
| `module_name`        | `main`  | Local Python module, loaded after `modules`. Its definitions are given precedence.                                                                                                                                           |
| `modules`            | `[]`    | Importable packages, loaded in order. Failed imports are reported as errors.                                                                                                                                                 |
| `include_yaml`       | `[]`    | YAML files providing variables.                                                                                                                                                                                              |
| `include_dir`        | `""`    | Directory for Jinja includes and imports, relative to the project root. If empty, `docs_dir` is used.                                                                                                                        |
| `render_by_default`  | `true`  | Render Jinja on all pages unless their metadata overrides it.                                                                                                                                                                |
| `force_render_paths` | `""`    | Additional pages selected for Jinja rendering with multiline [file patterns], relative to `docs_dir`. Page metadata takes precedence.                                                                                        |
| `on_error_fail`      | `false` | With `true`, the build is stopped on rendering errors. With `false`, error diagnostics are inserted into the page.                                                                                                           |
| `on_undefined`       | `keep`  | With `keep`, simple undefined expressions are preserved. With `silent`, undefined values are rendered as empty strings. With `strict`, errors are raised. With `lax`, missing attributes are also rendered as empty strings. |

</div>

**Differences**:

- **Environment lifetime:** A new macro environment is created for each page rendered, and `define_env(env)` is called for that page. Updates to `env.variables` are not carried over to another page. Counters initialized in `define_env` are reset for the next rendered page. In MkDocs Macros, the environment is initialized once per build.
- **Macro context:** Limited page objects are provided through `env.page` and the Jinja `page` variable, with `url`, `path`, `title`, and `meta`. MkDocs attributes such as `page.file` are not provided. Plain dictionaries are supplied through `env.conf` and `env.config`. Empty lists are supplied for `navigation` and `files`.
- **Module hooks and APIs:** Only `define_env` is called automatically. `on_pre_page_macros`, `on_post_page_macros`, and `on_post_build` are not called. APIs such as `env.markdown`, `env.render()`, `env.env`, and `env.register_variables()` are not provided.
- **Generated navigation titles:** Titles assigned by [`awesome-nav`](#awesome-nav), [`literate-nav`](#literate-nav), or [`autoapi`](#autoapi) are resolved after macros. During macro rendering, `env.page.title` is derived from metadata, the source heading, or the filename.
- **External files:** Local Python modules are resolved from the project directory. Included YAML files must be inside that directory and contain a mapping. Missing YAML files are silently ignored.
- **YAML variables:** A list of file paths or a mapping such as `{data: data.yaml}` is accepted for `include_yaml`. MkDocs Macros' list entries such as `- data: data.yaml` are not accepted. Existing keys are replaced without recursive merging. Page-level `include_yaml` is also supported.

For more information, see [plugin documentation][macros].

---

### `markdown-exec`

_Since [0.0.47]_

Execute fenced code blocks and embed their output.

Install with:

``` sh
pip install "markdown-exec[ansi]"
```

<div class="mdx-plugin-settings" markdown>

| Setting     | Default | Description                                                                                                      |
| ----------- | ------- | ---------------------------------------------------------------------------------------------------------------- |
| `enabled`   | `true`  | Enable code block execution.                                                                                     |
| `ansi`      | `false` | ANSI output support: `true`, `false`, `auto`, `off`, or `required`; enabled modes require `pygments-ansi-color`. |
| `languages` | `null`  | Languages to execute; unset enables all supported languages, `[]` disables execution.                            |

</div>

For more information, see [plugin documentation][markdown-exec].

---

### `markdownextradata`

_Since [0.0.69]_

Jinja templates are rendered in Markdown and page titles with project settings and `extra` variables.

<div class="mdx-plugin-settings" markdown>

| Setting         | Default | Description                                                                                                                       |
| --------------- | ------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `enabled`       | `true`  | Jinja rendering and data loading are enabled.                                                                                     |
| `data`          | `null`  | Comma-separated data directories, relative to the project root. When unset or empty, `_data` and `<docs_dir>/_data` are searched. |
| `jinja_options` | `{}`    | Options passed to the Jinja environment, including template delimiters.                                                           |

</div>

**Differences**:

- Data directories and files that resolve outside the project root are silently skipped, including symlink targets.
- YAML data is loaded with `SafeLoader`. Python-specific tags such as `!!python/name` and `!!python/tuple` are rejected.
- YAML dates are converted to strings for theme templates. Their original Python types are retained during Markdown rendering.

For more information, see [plugin documentation][markdownextradata].

---

### `meta`

_Since [0.0.58]_

Apply shared front matter to pages in a directory and its subdirectories.

<div class="mdx-plugin-settings" markdown>

| Setting     | Default     | Description             |
| ----------- | ----------- | ----------------------- |
| `enabled`   | `true`      | Enable shared metadata. |
| `meta_file` | `.meta.yml` | Metadata file name.     |

</div>

**Differences**:

- Custom YAML tags are not supported in metadata files.

For more information, see [plugin documentation][meta].

---

### `meta-descriptions`

_Since [0.1.1]_

Page descriptions are generated from the first introductory paragraph before any level 2–6 heading. Explicit descriptions, including inherited metadata, are preserved.

<div class="mdx-plugin-settings" markdown>

| Setting | Default | Description |
| ------- | ------- | ----------- |
| `enabled` | `true` | Whether automatic description generation is enabled. |
| `export_csv` | `false` | Rendered descriptions are exported to `<site_dir>/meta-descriptions.csv`. |
| `quiet` | `false` | Informational messages are suppressed. |
| `enable_checks` | `false` | Warnings are emitted for missing descriptions and length violations. |
| `min_length` | `50` | Minimum character count used by `enable_checks` and `fallback_if_short`. |
| `max_length` | `160` | Maximum character count used by `enable_checks` and `trim`. |
| `trim` | `false` | Generated descriptions are shortened to `max_length`; whitespace is collapsed. |
| `fallback_if_short` | `false` | When a paragraph is shorter than `min_length`, `site_description` is used. |

</div>

**Differences**:

- `min_length` and `max_length` must be non-negative integers. With `trim: true`, `max_length` must be positive.
- CSV rows are ordered by source path.

For more information, see the [plugin documentation][meta-descriptions].

---

### `mike`

_Since [0.0.30]_

Publish and switch between documentation versions.

<div class="mdx-plugin-settings" markdown>

| Setting             | Default   | Description                                   |
| ------------------- | --------- | --------------------------------------------- |
| `enabled`           | `true`    | Enable mike integration.                      |
| `version_selector`  | `true`    | Show the version selector.                    |
| `alias_type`        | `symlink` | Alias type: `symlink`, `redirect`, or `copy`. |
| `deploy_prefix`     | `""`      | Directory prefix for versioned deployments.   |
| `canonical_version` | `null`    | Version used for canonical URLs.              |
| `redirect_template` | `null`    | Custom template for redirect aliases.         |

</div>

**Differences**:

- Zensical requires the compatible fork described in the versioning guide.
- Zensical ignores `css_dir` and `javascript_dir` because it provides the version selector assets.

For more information, see [Versioning with mike] for installation and usage.

---

### `minify`

_Since [0.0.58]_

Reduce the size of generated HTML, JavaScript, and CSS.

<div class="mdx-plugin-settings" markdown>

| Setting             | Default | Description                                   |
| ------------------- | ------- | --------------------------------------------- |
| `enabled`           | `true`  | Enable minification.                          |
| `minify_html`       | `false` | Minify generated HTML.                        |
| `minify_js`         | `false` | Minify files listed in `js_files`.            |
| `minify_css`        | `false` | Minify files listed in `css_files`.           |
| `js_files`          | `[]`    | JavaScript files to minify.                   |
| `css_files`         | `[]`    | CSS files to minify.                          |
| `minify_inline_js`  | `false` | Minify JavaScript inside `<script>` elements. |
| `minify_inline_css` | `false` | Minify CSS inside `<style>` elements.         |

</div>

**Differences**:

- Assets that cannot be parsed retain their original content instead of crashing
  the build.
- `minify_inline_js` and `minify_inline_css` are Zensical-only options. They minify JavaScript in `<script>` elements and CSS in `<style>` elements.

For more information, see [plugin documentation][minify].

---

### `mkdocstrings`

_Since [0.0.11]_

Generate API documentation from source code.

Install the Python handler with:

``` sh
pip install mkdocstrings-python
```

<div class="mdx-plugin-settings" markdown>

| Setting            | Default  | Description                                                             |
| ------------------ | -------- | ----------------------------------------------------------------------- |
| `enabled`          | `true`   | Enable API documentation.                                               |
| `default_handler`  | `python` | Handler used when a directive does not specify one.                     |
| `handlers`         | `{}`     | Handler configuration.                                                  |
| `custom_templates` | `null`   | Directory containing custom handler templates.                          |
| `enable_inventory` | `null`   | Generate `objects.inv`; unset follows the handlers' inventory settings. |
| `locale`           | `en`     | Language used by handlers.                                              |

</div>

**Differences**:

- Sources outside the project directory are not watched during preview.
- Zensical ignores `watch`.

For more information, see [plugin documentation][mkdocstrings].

---

### `nav-weight`

!!! note "The plugin must be configured as `mkdocs-nav-weight`."

_Since [0.0.69]_

Navigation order, section titles, and visibility are controlled through page metadata.

<div class="mdx-plugin-settings" markdown>

| Setting               | Default | Description                                                                  |
| --------------------- | ------- | ---------------------------------------------------------------------------- |
| `enabled`             | `true`  | Weighted navigation is enabled.                                              |
| `section_renamed`     | `false` | Section names are replaced with their index page titles.                     |
| `index_weight`        | `-10`   | Weight assigned to index pages within their section.                         |
| `default_page_weight` | `0`     | Weight assigned to pages with missing or invalid `weight` metadata.          |
| `reverse`             | `false` | Items are sorted from highest to lowest weight.                              |
| `headless_included`   | `false` | Hidden pages are included in `nav.pages`. Empty index pages remain excluded. |
| `warning`             | `true`  | Warnings are emitted for invalid metadata values.                            |

</div>

**Differences**:

- Weights are applied after other navigation plugins, regardless of their order in `plugins`.
- Resolved page metadata is used, including values inherited through [`meta`](#meta) and changes made during Markdown rendering.
- Previous and next page links within hidden sections are rebuilt after hidden children are removed.

For more information, see [plugin documentation][mkdocs-nav-weight].

---

### `offline`

_Since [0.0.3]_

Make the site searchable when opened directly from the file system.

<div class="mdx-plugin-settings" markdown>

| Setting   | Default | Description                    |
| --------- | ------- | ------------------------------ |
| `enabled` | `true`  | Enable offline search support. |

</div>

For more information, see [plugin documentation][offline].

---

### `optimize`

_Since [0.0.74]_

Optimize PNG and JPEG images during builds, including unreferenced local images and assets downloaded by [`privacy`](#privacy). Image URLs are preserved.

The plugin can be configured as `optimize` or `material/optimize`. JPEG images are optimized natively. For PNG optimization, `pngquant` must be installed and available on `PATH`.

<div class="mdx-plugin-settings" markdown>

| Setting | Default | Description |
| ------- | ------- | ----------- |
| `enabled` | `true` | Image optimization is enabled. |
| `optimize` | `true` | Images are processed; with `false`, original bytes are copied. |
| `optimize_png` | `true` | PNG images are optimized. |
| `optimize_png_speed` | `3` | PNG encoding speed, from `1` (slowest) to `10` (fastest). |
| `optimize_png_strip` | `true` | Optional PNG metadata is removed. |
| `optimize_jpg` | `true` | JPEG images are optimized. |
| `optimize_jpg_quality` | `60` | JPEG quality, from `0` to `100`. |
| `optimize_jpg_progressive` | `true` | Progressive JPEG encoding is used. |
| `optimize_include` | `[]` | Image path patterns selecting optimization; precedence is given over `optimize_exclude`. |
| `optimize_exclude` | `[]` | Image path patterns excluding optimization when `optimize_include` is empty. |
| `cache` | `true` | Optimized images are cached between builds. |
| `cache_dir` | `.cache/plugin/optimize` | Cache directory; relative paths are resolved from the project directory. |
| `concurrency` | Available CPUs − 1, minimum `1` | Maximum number of concurrent image encoders per instance. |
| `print_gain` | `true` | Savings are reported for each image. |
| `print_gain_summary` | `true` | Total savings are reported after the build. |

</div>

Image path patterns, such as `images/*`, are matched using Python's `fnmatch` rules. With multiple plugin instances, each image is processed by the first matching instance.

**Differences**:

- JPEG encoding: native codecs are used instead of Pillow. Identical encoded bytes and compression ratios are not guaranteed at the same settings.
- File size: original image bytes are retained when optimization would not reduce the file size.
- Cache format: cached images are keyed by source bytes and encoder settings. Existing Material caches are not reused.
- File extensions: uppercase image file extensions are also recognized.

For more information, see the [plugin documentation][optimize].

---

### `privacy`

_Since [0.0.72]_

Automatically self-host external assets and annotate external links.

<div class="mdx-plugin-settings" markdown>

| Setting | Default | Description |
| ------- | ------- | ----------- |
| `enabled` | `true` | Privacy processing is enabled. |
| `assets` | `true` | External assets are processed. |
| `assets_fetch` | `true` | External assets are downloaded; with `false`, warnings are emitted instead. |
| `assets_fetch_dir` | `assets/external` | Site directory for downloaded assets. |
| `assets_include` | `[]` | Asset path patterns selecting downloads; precedence is given over `assets_exclude` and `assets_fetch`. |
| `assets_exclude` | `[]` | Asset path patterns excluding downloads when `assets_include` is empty. |
| `links` | `true` | Absolute HTTP and HTTPS links are annotated, including protocol-relative links. |
| `links_attr_map` | `{}` | Additional HTML attributes applied to those links. |
| `links_noopener` | `true` | `rel="noopener"` is added to links with `target="_blank"`. |
| `cache` | `true` | Downloaded assets are cached between builds. |
| `cache_dir` | `.cache/plugin/privacy` | Project directory for cached downloads. |
| `concurrency` | Available CPUs − 1, minimum `1` | Maximum number of concurrent downloads per instance. |

</div>

Asset patterns are matched against the hostname and path without the scheme, such as `example.com/*`, using Python's `fnmatch` rules.

**Differences**:

- Cache format: in Material for MkDocs, symbolic links are used when a file extension is added based on the content type. In Zensical, JSON metadata is used instead. Existing Material caches are not reused; assets are downloaded again on the first build.
- Output directory: in Material for MkDocs, `assets_fetch_dir` is accepted as a string. In Zensical, a nonempty path relative to `site_dir` is required. Absolute paths and empty, `.` or `..` path components are rejected.
- Logging: in Material for MkDocs, log settings are shared between plugin instances. In Zensical, `log` and `log_level` are applied separately to each instance.

For more information, see the [plugin documentation][privacy].

---

### `redirects`

_Since [0.0.58]_

Keep old links working when pages or sections move.

<div class="mdx-plugin-settings" markdown>

| Setting         | Default | Description                         |
| --------------- | ------- | ----------------------------------- |
| `enabled`       | `true`  | Enable redirects.                   |
| `redirect_maps` | `{}`    | Map old paths to new paths or URLs. |

</div>

**Differences**:

- Zensical supports anchor-based redirects for moving sections and splitting
  pages.

For more information, see [Redirects] for examples.

---

### `rss`

_Since [0.0.65]_

Generate RSS and JSON feeds for new and updated pages.

<div class="mdx-plugin-settings" markdown>

| Setting                | Default     | Description                                                |
| ---------------------- | ----------- | ---------------------------------------------------------- |
| `enabled`              | `true`      | Enable feed generation.                                    |
| `feed_title`           | `site_name` | Feed title; defaults to the site name.                     |
| `length`               | `20`        | Maximum entries in each feed.                              |
| `match_path`           | `.*`        | Regular expression selecting page paths to include.        |
| `abstract_chars_count` | `160`       | Maximum summary length; `-1` includes the full content.    |
| `date_from_meta`       | Git dates   | Metadata fields and formats for creation and update dates. |

</div>

**Differences**:

- For `match_path`, the [Rust regex syntax](https://docs.rs/regex/latest/regex/#syntax) is used. Lookahead, lookbehind and backreferences are unsupported.
- Zensical ignores `cache_dir` and does not fetch remote images for RSS
  enclosures.
- Zensical ignores `use_material_social_cards`; generated social cards are not
  used.

For more information, see [plugin documentation][rss].

---

### `social`

_Since [0.0.67]_

Generate social cards and Open Graph metadata for pages. Set `site_url` to link
the generated cards in page metadata. Page front matter can override `cards`,
`cards_layout`, and `cards_layout_options` under `social`.

<div class="mdx-plugin-settings" markdown>

| Setting                | Default                | Description                                      |
| ---------------------- | ---------------------- | ------------------------------------------------ |
| `enabled`              | `true`                 | Enable social card generation.                   |
| `cards`                | `true`                 | Generate cards for pages by default.             |
| `cards_dir`            | `assets/images/social` | Site directory for generated cards.              |
| `cards_layout`         | `default`              | Card layout to render.                           |
| `cards_layout_dir`     | `layouts`              | Project directory for custom layouts.            |
| `cards_layout_options` | `{}`                   | Values passed to card layouts.                   |
| `cards_include`        | `[]`                   | Source path patterns selecting pages for cards.  |
| `cards_exclude`        | `[]`                   | Source path patterns excluding pages from cards. |
| `cache`                | `true`                 | Cache generated cards between builds.            |
| `cache_dir`            | `.cache/plugin/social` | Project directory for cached cards.              |

</div>

For more information, see [plugin documentation][social].

---

### `search`

_Since [0.0.3]_

Add full-text search to your documentation.

<div class="mdx-plugin-settings" markdown>

| Setting     | Default          | Description                                                      |
| ----------- | ---------------- | ---------------------------------------------------------------- |
| `enabled`   | `true`           | Enable search.                                                   |
| `separator` | Built-in pattern | Regular expression splitting text at whitespace and punctuation. |

</div>

**Differences**:

- Search is enabled by default, even when it isn't listed under `plugins`.
- `enabled` and `separator` are the only plugin settings that affect Zensical search.
- Zensical ignores `lang`. It takes the search language from [`theme.language`][site language].
- Zensical ignores `pipeline`. It has no equivalent because Zensical's search engine does not use the Lunr pipeline.
- Zensical ignores `fields`, `indexing`, `jieba_dict`, `jieba_dict_user`, `min_search_length`, and `prebuild_index`.

For more information, see [site search].

---

### `section-index`

_Since [0.0.3]_

Zensical provides section-index behavior natively. You can keep the `section-index` plugin entry in a shared configuration, but Zensical ignores the entry.

<div class="mdx-plugin-settings" markdown>

| Setting       | Default | Description                      |
| ------------- | ------- | -------------------------------- |
| Configuration | —       | No plugin settings are required. |

</div>

For more information, see [Section index pages].

---

### `table-reader`

_Since [0.0.41]_

Embed data files as Markdown tables with reader calls such as
`{{ read_csv('table.csv') }}`.

<div class="mdx-plugin-settings" markdown>

| Setting               | Default               | Description                                     |
| --------------------- | --------------------- | ----------------------------------------------- |
| `enabled`             | `true`                | Enable table readers.                           |
| `data_path`           | `.`                   | Base directory for data files.                  |
| `allow_missing_files` | `false`               | Continue building when a table file is missing. |
| `select_readers`      | All supported readers | Readers to enable.                              |

</div>

**Differences**:

- `data_path` and all table files must be inside the project directory.
- Reader call arguments must be Python literals. Names, expressions, and `**kwargs` expansion are not supported.

For more information, see [plugin documentation][table-reader].

---

### `tags`

_Since [0.0.58]_

Categorize pages and generate tag listings.

<div class="mdx-plugin-settings" markdown>

| Setting            | Default      | Description                                                 |
| ------------------ | ------------ | ----------------------------------------------------------- |
| `enabled`          | `true`       | Enable tags.                                                |
| `tags`             | `true`       | Show tags on pages.                                         |
| `tags_allowed`     | `[]`         | Allowed tags; an empty list allows all.                     |
| `tags_hierarchy`   | `false`      | Enable hierarchical tags.                                   |
| `tags_sort_by`     | `tag_name`   | Tag sorting strategy.                                       |
| `listings`         | `true`       | Generate listings where `<!-- material/tags -->` is placed. |
| `listings_sort_by` | `item_title` | Sort pages within listings.                                 |
| `listings_toc`     | `true`       | Add listing tags to the table of contents.                  |

</div>

**Differences**:

Zensical silently ignores the legacy settings below. Rename or replace them so that their behavior applies to a Zensical build.

| Ignored setting              | Migration                                                              |
| ---------------------------- | ---------------------------------------------------------------------- |
| `tags_compare`               | Use [`tags_sort_by`][Tags configuration].                              |
| `tags_compare_reverse`       | Use [`tags_sort_reverse`][Tags configuration].                         |
| `tags_pages_compare`         | Use [`listings_sort_by`][Tags configuration].                          |
| `tags_pages_compare_reverse` | Use [`listings_sort_reverse`][Tags configuration].                     |
| `tags_file`                  | Add `<!-- material/tags -->` to the tag index page.                    |
| `tags_extra_files`           | Add a `<!-- material/tags -->` directive to each extra tag index page. |
| `export`                     | No replacement. Native tags do not export JSON.                        |
| `export_file`                | No replacement. Native tags do not export JSON.                        |
| `export_only`                | No replacement. Native tags do not export JSON.                        |

Custom Python callables for `tags_slugify`, `tags_sort_by`, `listings_sort_by`, and `listings_tags_sort_by` are not supported. Use one of the built-in callables documented by Material for MkDocs.

For more information, see [Tags configuration] and the [plugin documentation][tags].

---

### `video`

!!! note "The plugin must be configured as `mkdocs-video`."

_Since [0.0.68]_

Embed remote players using an iframe or video files with native browser playback
controls. Configure the plugin as `mkdocs-video`; set `is_video` to `true` for
native video playback:

=== "`zensical.toml`"

    ``` toml
    [project.plugins.mkdocs-video]
    is_video = true
    ```

=== "`mkdocs.yml`"

    ``` yaml
    plugins:
      - mkdocs-video:
          is_video: true
    ```

Use the configured marker as the image's alternative text:

``` markdown
![type:video](assets/video.mp4)
```

<div class="mdx-plugin-settings" markdown>

| Setting          | Default                                                           | Description                                                           |
| ---------------- | ----------------------------------------------------------------- | --------------------------------------------------------------------- |
| `enabled`        | `true`                                                            | Enable video embeds.                                                  |
| `mark`           | `type:video`                                                      | Image alternative text that identifies a video embed.                 |
| `is_video`       | `false`                                                           | Use a native video element instead of an iframe.                      |
| `video_type`     | `mp4`                                                             | Native video MIME subtype, such as `mp4`, `webm`, or `ogg`.           |
| `video_controls` | `true`                                                            | Show native video playback controls.                                  |
| `video_autoplay` | `false`                                                           | Request automatic native video playback, subject to browser policies. |
| `video_loop`     | `false`                                                           | Repeat native video playback.                                         |
| `video_muted`    | `false`                                                           | Mute native video playback.                                           |
| `css_style`      | `{"position": "relative", "width": "100%", "height": "22.172vw"}` | CSS properties applied to the iframe or video element.                |

</div>

For more information, see the [plugin documentation][video].

</div>

## Unsupported plugins

### `gen-files`

Zensical does not currently support [`gen-files`][gen-files].

To create API reference pages automatically, use [`autoapi`](#autoapi) or [`api-autonav`](#api-autonav). Both generate API reference pages and navigation with `mkdocstrings`.

For other uses, run the generation scripts separately from the Zensical build. You can run them once or regularly. Track the generated files in version control.

You do not need to add `mkdocs-gen-files` to your project dependencies. Use
`uvx` to run a script:

``` sh
uvx --with mkdocs-gen-files python scripts/gen_ref_pages.py
```

This method requires a `mkdocs.yml` file. It does not work with `zensical.toml`.

### `open-in-new-tab`

The [`open-in-new-tab`][open-in-new-tab] plugin is not supported by Zensical.

Its [JavaScript code][open-in-new-tab JavaScript] can simply be added to your project with [`extra_javascript`][Additional JavaScript].

## Compatibility roadmap

We are closing the remaining compatibility gaps for widely used MkDocs and
Material for MkDocs plugins. These statuses reflect our current priorities and
do not imply release dates.

### Planned

- [ ] [`git-committers`][git-committers]

_Review our public [backlog] for additional plugins we may support later._

## Acknowledgements

We thank all plugin authors and contributors for building and maintaining the
MkDocs plugin ecosystem. Where Zensical provides native implementations, they
are bottom-up rewrites that reproduce the plugins' configuration and behavior
without using their original codebases.

[0.0.11]: https://github.com/zensical/zensical/releases/tag/v0.0.11
[0.0.22]: https://github.com/zensical/zensical/releases/tag/v0.0.22
[0.0.3]: https://github.com/zensical/zensical/releases/tag/v0.0.3
[0.0.30]: https://github.com/zensical/zensical/releases/tag/v0.0.30
[0.0.35]: https://github.com/zensical/zensical/releases/tag/v0.0.35
[0.0.40]: https://github.com/zensical/zensical/releases/tag/v0.0.40
[0.0.41]: https://github.com/zensical/zensical/releases/tag/v0.0.41
[0.0.47]: https://github.com/zensical/zensical/releases/tag/v0.0.47
[0.0.58]: https://github.com/zensical/zensical/releases/tag/v0.0.58
[0.0.62]: https://github.com/zensical/zensical/releases/tag/v0.0.62
[0.0.64]: https://github.com/zensical/zensical/releases/tag/v0.0.64
[0.0.65]: https://github.com/zensical/zensical/releases/tag/v0.0.65
[0.0.66]: https://github.com/zensical/zensical/releases/tag/v0.0.66
[0.0.67]: https://github.com/zensical/zensical/releases/tag/v0.0.67
[0.0.68]: https://github.com/zensical/zensical/releases/tag/v0.0.68
[0.0.69]: https://github.com/zensical/zensical/releases/tag/v0.0.69
[0.0.71]: https://github.com/zensical/zensical/releases/tag/v0.0.71
[0.0.72]: https://github.com/zensical/zensical/releases/tag/v0.0.72
[0.0.74]: https://github.com/zensical/zensical/releases/tag/v0.0.74
[0.1.1]: https://github.com/zensical/zensical/releases/tag/v0.1.1
[0.1.3]: https://github.com/zensical/zensical/releases/tag/v0.1.3
[0.1.4]: https://github.com/zensical/zensical/releases/tag/v0.1.4
[0.1.5]: https://github.com/zensical/zensical/releases/tag/v0.1.5
[0.1.7]: https://github.com/zensical/zensical/releases/tag/v0.1.7
[Additional JavaScript]: ../../customization.md#additional-javascript
[api-autonav]: https://github.com/tlambert03/mkdocs-api-autonav#configuration
[audio]: https://github.com/jfcmontmorency/mkdocs-audio
[autoapi]: https://mkdocs-autoapi.readthedocs.io/en/latest/usage/
[autorefs]: https://mkdocstrings.github.io/autorefs/
[awesome-nav]: https://lukasgeiter.github.io/mkdocs-awesome-nav/
[backlog]: https://github.com/orgs/zensical/projects/2/views/1
[blog plugin]: https://squidfunk.github.io/mkdocs-material/plugins/blog/
[Blog]: ../../setup/blog.md
[callouts]: https://github.com/sondregronas/mkdocs-callouts
[compatibility roadmap]: #compatibility-roadmap
[create a change request]: https://github.com/zensical/zensical/issues/new/choose
[exclude]: https://github.com/apenwarr/mkdocs-exclude
[file patterns]: ../../setup/basics.md#file-patterns
[gen-files]: https://oprypin.github.io/mkdocs-gen-files/
[gh-admonitions]: https://pypi.org/project/mkdocs-github-admonitions-plugin/
[git-authors]: https://timvink.github.io/mkdocs-git-authors-plugin/
[git-committers]: https://github.com/byrnereese/mkdocs-git-committers-plugin
[git-revision-date-localized]: https://timvink.github.io/mkdocs-git-revision-date-localized-plugin/
[GitHub callouts]: ../../authoring/admonitions.md#github-callouts
[glightbox]: https://blueswen.github.io/mkdocs-glightbox/
[glob patterns]: https://docs.rs/globset/latest/globset/#syntax
[include-markdown]: https://pypi.org/project/mkdocs-include-markdown-plugin/7.3.0/
[jupyter]: https://github.com/danielfrg/mkdocs-jupyter
[literate-nav]: https://oprypin.github.io/mkdocs-literate-nav/
[llmstxt]: https://pawamoy.github.io/mkdocs-llmstxt/
[macros]: https://mkdocs-macros-plugin.readthedocs.io/en/latest/
[markdown-exec]: https://github.com/pawamoy/markdown-exec
[markdownextradata]: https://github.com/rosscdh/mkdocs-markdownextradata-plugin
[meta]: https://squidfunk.github.io/mkdocs-material/plugins/meta/
[meta-descriptions]: https://pypi.org/project/mkdocs-meta-descriptions-plugin/
[minify]: https://github.com/byrnereese/mkdocs-minify-plugin
[mkdocs-nav-weight]: https://github.com/shu307/mkdocs-nav-weight
[mkdocstrings]: https://mkdocstrings.github.io/
[not_in_nav]: ../../setup/basics.md#not_in_nav
[offline]: https://squidfunk.github.io/mkdocs-material/plugins/offline/
[open-in-new-tab]: https://pypi.org/project/mkdocs-open-in-new-tab/
[open-in-new-tab JavaScript]: https://github.com/JakubAndrysek/mkdocs-open-in-new-tab/blob/main/open_in_new_tab/js/open_in_new_tab.js
[optimize]: https://squidfunk.github.io/mkdocs-material/plugins/optimize/
[privacy]: https://squidfunk.github.io/mkdocs-material/plugins/privacy/
[PyMdown Snippets]: https://facelessuser.github.io/pymdown-extensions/extensions/snippets/
[pymdownx quotes]: https://facelessuser.github.io/pymdown-extensions/extensions/quotes/
[Redirects]: ../../setup/redirects.md
[report an issue]: https://zensical.org/contributing/bug-reports/
[rss]: https://guts.github.io/mkdocs-rss-plugin/
[Section index pages]: ../../setup/navigation.md#section-index-pages
[site language]: ../../setup/language.md#site-language
[site search]: ../../setup/search.md
[social]: https://squidfunk.github.io/mkdocs-material/plugins/social/
[table-reader]: https://timvink.github.io/mkdocs-table-reader-plugin/
[tags]: https://squidfunk.github.io/mkdocs-material/plugins/tags/
[Tags configuration]: ../../setup/tags.md#configuration
[Versioning with mike]: mike.md
[video]: https://github.com/soulless-viewer/mkdocs-video
[Zensical Studio]: https://zensical.org/studio/
[Zensical Spark]: https://zensical.org/spark/
