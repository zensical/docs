---
tags:
  - Compatibility
  - MkDocs
  - Material for MkDocs
---

# MkDocs

Zensical is built by the team behind [Material for MkDocs]. Compatibility is a
core priority.

Zensical can build existing MkDocs projects without requiring changes: It
supports `mkdocs.yml`, preserves the standard project layout, renders Python
Markdown content, and recognizes the configuration of supported MkDocs plugins.

!!! info "Planning your organization’s transition"

    Zensical Spark gives your organization a closer working relationship with
    our team, with membership options for migration planning, ongoing support,
    and collaboration. [Learn more about Zensical Spark.](https://zensical.org/spark/)

## Compatibility

- [x] **Configuration and structure:** your existing `mkdocs.yml` configuration
  and [almost all settings], including `nav`, `theme`, `extra`, `plugins`, are
  supported without changes.
- [x] **Markdown:** [Python Markdown], [Python Markdown Extensions], and the most
  popular third-party Markdown extensions can be used without changes.
- [x] **Material for MkDocs:** Zensical supports its theme settings and
  provides a [`classic` theme][classic theme] variant that preserves the look
  of Material for MkDocs.
- [x] **Customization:** [additional CSS] and [JavaScript] work without changes when using the `classic` theme. Template overrides [rarely need changes].
- [x] **MkDocs plugins:** The Zensical team works on providing a growing list of
  [plugin replacements] for the most popular MkDocs and Material for MkDocs plugins.
- [x] **Commands:** Zensical uses the same shape as MkDocs with its
  [`build`][build] and [`serve`][serve] commands, with a small number of differences.

## Differences from MkDocs

The comparison below is based on MkDocs 1.6.1. Differences in generated pages, configuration, build failures, and preview behavior are described, together with migration guidance.

### Configuration files and value handling

Both `mkdocs.yml` and `mkdocs.yaml` are supported. In Zensical, `zensical.toml` is preferred when multiple configuration files are present. A particular file can be selected with `--config-file`.

In `zensical.toml`, settings are placed under `[project]`. In `mkdocs.yml`, the same settings are placed at the top level. TOML tables are used for nested settings, such as `[project.theme]` and `[project.validation]`.

| Configuration feature | MkDocs | Zensical |
| --- | --- | --- |
| `INHERIT` | Parent YAML mappings are merged recursively; lists are replaced by child lists. | Parent YAML mappings are merged recursively; child lists are appended to parent lists. |
| `!ENV` | Environment variables, fallback variables, and default values are supported. | The same YAML forms and scalar type conversion are supported. |
| `!relative` | Configuration, documentation, or current-page directories can be referenced. | Not supported; parsing is aborted when the tag is encountered. |
| Python YAML tags | Python objects and callables can be supplied where supported by an option. | Callables are supported for options such as Markdown extension formatters. Custom template data must use supported data types; templates cannot call arbitrary Python functions. |
| Material extension namespaces | The configured Python module names are loaded. | `material.extensions` and the legacy `materialx` namespace are remapped to `zensical.extensions` when YAML is loaded. |
| Unknown top-level settings | A configuration warning is emitted. | Unrecognized settings can be ignored without a warning. Their values are unavailable in templates. |
| Scalar types | Values with an incorrect type are rejected. | Some incorrect types are accepted with unexpected results; see the boolean example below. |

For example, inherited `extra_css: [base.css]` and child `extra_css: [custom.css]` are combined as `[base.css, custom.css]` in Zensical. Only `[custom.css]` is retained in MkDocs. An inherited list cannot be cleared with an empty child list in Zensical. This also affects `nav`, `plugins`, `markdown_extensions`, `watch`, and theme feature lists.

Boolean values must be written as YAML booleans, such as `false`, or TOML booleans. In Zensical, the nonempty string `"false"` is converted to `true` for core settings such as `strict` and `use_directory_urls`. In MkDocs, that string is rejected.

For many core settings, an explicit YAML `null` is treated as an omitted value in Zensical. This is not a general rule: `extra: null` is rejected, and neither `nav: null` nor `theme: null` is supported. Omission or `nav: []` can be used for automatic navigation in both builders.

### Complete MkDocs settings inventory

Every public [MkDocs configuration setting][MkDocs configuration] is included below, including deprecated and removed settings. Default values are shown where applicable. Detailed differences are described in the following sections.

| Setting | MkDocs | Zensical |
| --- | --- | --- |
| `site_name` | Required string. | Required string. |
| `site_url` | Optional; a trailing `/` is added. | Optional; stored without that normalization. See [site information](#site-information). |
| `site_description` | Optional string. | Supported with the same purpose. |
| `site_author` | Optional string. | Supported with the same purpose. |
| `copyright` | Optional string or HTML fragment. | Supported with the same purpose. |
| `docs_dir` | `docs`; paths outside the project are permitted. | `docs`; a relative path within the project root is required. See [directories](#directories-and-file-selection). |
| `site_dir` | `site`; paths outside the project are permitted. | `site`; the resolved path must remain within the project root. |
| `use_directory_urls` | `true`. | `true`; the same page URL styles are supported. |
| `nav` | Omitted or empty: inferred navigation. | The same standard list forms are supported; see [navigation](#navigation). |
| `exclude_docs` | No user patterns; hidden files and root `templates/` are excluded by default. | The same defaults and multiline pattern syntax are supported. |
| `draft_docs` | No patterns; matches are built only during preview. | The same build/preview distinction is supported. |
| `not_in_nav` | No patterns; matches are omitted from inferred navigation and omitted-page diagnostics. | Matches are omitted from inferred navigation. Omitted-page diagnostics are not implemented. |
| `theme` | Built-in `mkdocs` theme. | Built-in Zensical theme with `variant: modern`; see [themes](#themes). |
| `repo_url` | Optional repository URL. | Supported; invalid URLs can be accepted without a warning. |
| `repo_name` | Derived from `repo_url` when omitted. | Also derived; the GitLab default is `Gitlab` instead of `GitLab`. |
| `edit_uri` | Host-dependent default ending in `docs/`. | Host-dependent default using the configured `docs_dir`; see [repository and edit links](#repository-and-edit-links). |
| `edit_uri_template` | Edit links are generated from the template. | Accepted but not used to generate edit links. |
| `extra_css` | `[]`; stylesheet paths and URLs. | Supported with the same purpose. |
| `extra_javascript` | `[]`; paths, URLs, or script mappings. | Supported; module-script detection differs for mappings and uppercase extensions. |
| `extra_templates` | `[]`; templates from `docs_dir`. | Supported with template compatibility and path restrictions; see [additional files and template data](#additional-files-and-template-data). |
| `extra` | Arbitrary template data; empty mapping by default. | Supported for serializable data; nested `null` values are changed to empty strings. |
| `markdown_extensions` | Built-in `toc`, `tables`, and `fenced_code`. | A larger preset is used when omitted; different built-ins are retained when explicitly configured. |
| `plugins` | `search` by default; `[]` disables all plugins. | Compatibility replacements are used; search remains enabled with `[]`. |
| `hooks` | Python plugin event handlers are loaded from files. | Ignored; hook files are not imported or executed. |
| `strict` | `false`; warnings cause build failure when enabled. | `false`; supported for `build`, disabled for `serve`. Diagnostic coverage differs. |
| `dev_addr` | `127.0.0.1:8000`. | `localhost:8000`; see [preview and deployment](#preview-and-deployment). |
| `watch` | `[]`; additional existing paths to watch. | Additional paths are supported; existing files are collected when configuration is loaded. |
| `remote_branch` | `gh-pages`; used by `mkdocs gh-deploy`. | No deployment is performed through this setting. |
| `remote_name` | `origin`; used by `mkdocs gh-deploy`. | No deployment is performed through this setting. |
| `validation` | Diagnostic levels under `nav` and `links`. | Partially mapped to boolean checks; see [validation](#validation). |
| `google_analytics` | Deprecated two-item configuration; behavior depends on the theme. | No built-in compatibility behavior. Analytics can be configured through [`extra.analytics`][site analytics]. |
| `pages` | Removed; configuration is rejected in favor of `nav`. | Ignored; no navigation is generated from this key. `nav` must be used instead. |

### Site information

The same purposes are retained for `site_name`, `site_description`, `site_author`, and `copyright`. Their final placement is determined by the theme. HTML in `copyright` is supported by the built-in Zensical theme.

An absolute deployment URL should be supplied for `site_url`. Invalid values are rejected by MkDocs, but can be accepted by Zensical and produce incorrect canonical links. For ordinary deployment URLs, the same canonical links are generated with or without a trailing slash. In custom templates, `config.site_url` is given a trailing slash by MkDocs, while the configured value is retained by Zensical.

The pathname from `site_url` is also used as the preview server's base path in Zensical. For example, `https://example.com/manual/` is previewed under `/manual/`.

### Directories and file selection

Relative `docs_dir` and `site_dir` paths are resolved from the configuration file's directory in both builders. In Zensical, a symbolic link to the configuration file is resolved first, so paths are anchored to its target directory.

In Zensical, empty paths, paths outside the project root, and equal source and output directories are rejected. A source directory must already exist. Paths containing `..` and symbolic links are checked after resolution, so a path that escapes the project is rejected. MkDocs permits external source and output directories, but rejects source and output directories that contain one another. That additional nesting check is not reproduced by Zensical; separate source and output directories should be retained.

An absolute `docs_dir` causes a Zensical build to fail, even when the directory is within the project. A relative path to a dedicated documentation subdirectory must be used. An absolute `site_dir` within the project is supported.

In both builders, `.gitignore` patterns are accepted as multiline strings for `exclude_docs`, `draft_docs`, and `not_in_nav`. Paths are matched relative to `docs_dir`. Lists of patterns are not accepted. Hidden files and the root `templates/` directory are excluded by default; these defaults can be reversed with negated `exclude_docs` patterns. Details are provided in the [file pattern reference][file patterns].

- Files matched by `exclude_docs` are omitted from builds and previews.
- Files matched by `draft_docs` are omitted from production builds and included during preview. Draft pages are marked in their preview HTML.
- Pages matched by `not_in_nav` are still published. They are omitted from inferred navigation, but can be included explicitly through `nav`.

Exclusion takes precedence over drafts and navigation selection. Drafts are not added to inferred navigation during preview in either builder. In Zensical, `not_in_nav` is not applied to navigation generated by [`awesome-nav`][awesome-nav].

Source file extensions also differ. MkDocs recognizes `.md`, `.markdown`, `.mdown`, `.mkdn`, and `.mkd` as Markdown pages. In Zensical, `.md` must be used for documentation pages. Files with other extensions can be copied without being rendered as pages.

With `use_directory_urls: true`, ordinary pages are written as `page/index.html` and linked as `page/`. With `false`, `page.html` is used. Index pages retain `index.html` in both builders. An enabled [offline plugin][offline plugin] overrides this setting to `false` in Zensical.

### Navigation

The standard MkDocs `nav` list syntax is supported: source paths, titled paths, titled sections containing lists, and external links. The same source filenames should be retained, such as `guide/page.md`, rather than output URLs.

When `nav` is omitted or set to `[]`, navigation is inferred from included pages. Page sorting is based on the MkDocs source-path ordering, with index pages placed first. Pages omitted from an explicit `nav` are still built in both builders.

There are several differences in configuration handling:

- `nav: null` is accepted as automatic navigation in MkDocs; it is not supported in Zensical.
- Navigation entries with multiple mapping keys are rejected by MkDocs. In Zensical, only the first entry is retained. A single key must be used per mapping.
- Legacy navigation sections written as mappings are accepted with a warning by MkDocs, but rejected by Zensical. Section children must be written as lists.
- Missing or excluded page targets are retained as unresolved navigation URLs in Zensical. MkDocs navigation diagnostics are not emitted; see [validation](#validation).
- Documentation-root resolution is not enabled for navigation by `validation.nav.absolute_links: relative_to_docs` in Zensical.

Navigation can also be supplied by compatible plugins. Their selection and ordering rules are described in the [plugin comparison][MkDocs plugins].

### Repository and edit links

Repository links are configured through `repo_url` and `repo_name` in both builders. For GitHub and Bitbucket, the same default display names are used. For GitLab, `GitLab` is used by MkDocs and `Gitlab` by Zensical. For other hosts, the first hostname component is capitalized. An explicit `repo_name` avoids this difference.

Default edit paths differ when `docs_dir` is changed. With `docs_dir: documentation`, the GitHub default is `edit/master/docs/` in MkDocs and `edit/master/documentation` in Zensical. GitLab is handled similarly. For Bitbucket, `src/default/` is used instead of `edit/master/`. The branch name is not detected automatically by either builder.

`edit_uri_template` is supported by MkDocs, including `{path}`, `{path_noext}`, and `!q` URL quoting. In Zensical, edit links are unaffected by this setting. An explicit `edit_uri` must be supplied when the default edit location is unsuitable.

There are additional differences in `edit_uri` handling:

| Configuration | MkDocs | Zensical |
| --- | --- | --- |
| `edit_uri: ""` | Edit links are disabled. | An edit link can still be generated from `repo_url` and the source path. |
| Absolute `https://` edit URI | Used independently of the repository URL. | Used as the edit base, but `repo_url` must also be set. |
| Absolute `http://` or root-relative edit URI | Resolved using URL joining. | Treated as a relative edit path and appended to `repo_url`. |
| Repository URL ending in `/` | Separators are normalized during URL joining. | An additional `/` can be retained when the edit URL is concatenated. |

An explicit edit base without a trailing slash is the most predictable form in Zensical. If edit actions must be hidden, the `content.action.edit` and `content.action.view` features can be omitted from `theme.features`.

### Themes

The built-in MkDocs `mkdocs` theme is selected by default in MkDocs. The Zensical theme is selected by default in Zensical, with `theme.variant: modern`. Both `theme.name: material` and `theme.name: zensical` are mapped to the built-in Zensical theme. The installed Material theme package is not selected by `name: material`.

Other installed MkDocs themes can be selected by name, but their templates may require changes. Names such as `mkdocs` and `readthedocs` are not aliases for Zensical; the corresponding theme must be installed. The `classic` variant can be selected for compatibility with Material styling, as described in the [migration guide][classic theme].

The MkDocs theme settings have the following differences:

| Theme setting | Behavior in Zensical |
| --- | --- |
| `name` | The theme can be selected through a `theme` string or a `theme.name` mapping entry. The built-in theme is selected when omitted. |
| `custom_dir` | An existing override directory is supported, relative to the configuration file or absolute. It is searched before the base theme. |
| `static_templates` | Replaced with `404.html` and `sitemap.xml`, regardless of the configured or inherited list. Additional static template names are not retained. |
| `locale` | The generated interface language is unaffected by this setting. For the built-in theme, `theme.language` must be used instead. Custom themes requiring MkDocs' translation functions must be adapted. |
| Other theme keys | The settings below are supported. Other custom values under `theme` are unavailable in templates; custom template data should be placed under `extra`. |

In Zensical, `mkdocs_theme.yml` is loaded from `custom_dir`, including an `extends` declaration and inherited theme defaults. In MkDocs, that file is loaded for installed themes, rather than for `custom_dir` itself. When a custom directory declares `extends`, that inheritance chain is used by Zensical. Otherwise, the configured named theme is used as its base. A standalone custom theme can be configured with `name: null` and `custom_dir`.

The following additional theme fields are supported by Zensical. These are theme-specific settings, rather than MkDocs core settings. Equivalent Material settings can generally be retained; settings from other themes are not automatically translated.

| Fields | Defaults and purpose in Zensical |
| --- | --- |
| `variant` | `modern`; `classic` is also provided. Appearance, default fonts, and default icons are selected by this setting. |
| `language`, `direction` | `en` and automatic direction. Interface translations and text direction are selected by these settings. |
| `features` | `[]`; theme features are enabled by name. |
| `font.text`, `font.code` | `Inter` and `JetBrains Mono` in `modern`; `Roboto` and `Roboto Mono` in `classic`. System fonts can be selected with `font: false`. |
| `favicon`, `logo` | `assets/images/favicon.png` and no explicit logo image. |
| `palette` | No explicit entries; a single mapping or list of mappings is accepted. |
| `palette[].media`, `scheme`, `primary`, `accent` | Optional media query, color scheme, and colors. |
| `palette[].toggle.icon`, `name` | Optional palette toggle icon and accessible label. |
| `icon.logo`, `edit`, `view`, `top`, `share`, `menu`, `alternate`, `search`, `close`, `previous`, `next` | Default interface icons are selected by the variant; explicit icon names can be supplied. |
| `icon.repo`, `icon.annotation` | No explicit defaults; repository and annotation icons can be overridden. |
| `icon.admonition`, `icon.tag` | Mappings from admonition or tag names to icon names. |
| `icon.blog.back`, `date`, `date_updated`, `categories`, `readtime` | Variant-dependent blog interface icons. |

Additional template data should be placed under `extra`, where custom keys are retained. Custom template compatibility is described in the [template migration guide][rarely need changes].

### Additional files and template data

Stylesheet paths and URLs are supported in `extra_css` by both builders. Local assets must be placed under `docs_dir` or supplied by the theme; an arbitrary project file is not copied merely because it is listed.

Strings and mappings with `path`, `type`, `async`, and `defer` are supported in `extra_javascript`. A string ending in `.mjs` is included as a module script in both builders.

In Zensical, module scripts are also detected for mappings with a `.mjs` path and strings ending in `.MJS`. In MkDocs, these forms require an explicit `type: module`. The following form can be shared between both builders:

``` yaml
extra_javascript:
  - path: assets/custom.mjs
    type: module
```

The additional Zensical setting `extra.polyfills` defaults to `[]` and accepts the same script forms. It is used for shims required by [offline usage][offline plugin].

`extra_templates` are loaded from `docs_dir` in both builders. In Zensical, theme filters and template includes can also be used in these templates. Arbitrary Python function calls are not supported; affected templates must be adapted as described in the [template migration guide][rarely need changes].

Nested extra template paths can fail to build or overwrite files at the root of the generated site in Zensical. Templates at the root of `docs_dir` should be used.

Other standalone template results differ:

| Case | MkDocs | Zensical |
| --- | --- | --- |
| A configured extra template is missing. | A warning is emitted; a strict build fails. | The template can be omitted without a warning. |
| An extra template has a syntax error. | A warning is emitted; a non-strict build can continue. | The build fails. |
| An extra template renders to empty content. | The copied template source can remain in the output. | An empty file is written. |
| A sitemap is generated. | `sitemap.xml` and compressed `sitemap.xml.gz` are written. | Only `sitemap.xml` is written. |

For `extra`, mappings, lists, strings, booleans, numbers, and nested values are supported. YAML `null` values are recursively changed to `""` in Zensical. Tests such as `config.extra.key is none` can therefore produce different results. Python objects cannot be used as arbitrary template data.

The following `extra` keys are interpreted by the built-in Zensical theme. They are not MkDocs core settings; their meaning in a MkDocs build is determined by its selected theme and plugins. Material configurations can generally be retained, subject to plugin-specific differences.

| Key | Purpose and reference |
| --- | --- |
| `alternate` | Language-selector entries with `name`, `link`, and `lang`; see [language configuration][language configuration]. |
| `analytics` | Analytics `provider`, `property`, and `feedback` settings; see [site analytics]. |
| `annotate` | Syntax-token selectors for code annotations; see [code annotations][code annotations]. |
| `consent` | Cookie consent `title`, `description`, `actions`, and `cookies`; see [data privacy][data privacy]. |
| `generator` | The generator notice is shown unless `false` is supplied; see [footer configuration][footer configuration]. |
| `homepage` | The logo's link target is overridden. Otherwise, the navigation homepage is used. |
| `polyfills` | Additional shim scripts; see [offline usage][offline plugin]. The default is `[]`. |
| `scope` | The browser-storage URL scope is overridden. Otherwise, the generated base URL is used. |
| `social` | Social links with `icon`, `link`, and optional `name`; see [footer configuration][footer configuration]. |
| `status` | Page status identifiers are mapped to labels; see [front matter][front matter]. |
| `tags` | Tag names are mapped to identifiers for icons; see [tag configuration][tag configuration]. |
| `version` | Version-selector and outdated-version settings; see [Mike compatibility][Mike compatibility]. |

Other custom `extra` keys can be used in templates. Strings, booleans, numbers, lists, and mappings can be supplied.

### Markdown extensions

Both list and mapping forms of `markdown_extensions` are supported, including per-extension options. Python Markdown is used by both builders, but different extensions are enabled implicitly.

In MkDocs, `toc`, `tables`, and `fenced_code` are always included. In Zensical, `toc` and `tables` are always included. `pymdownx.superfences` is also added when it is not explicitly configured, including with `markdown_extensions: []`. The MkDocs `fenced_code` built-in is not added automatically.

When `markdown_extensions` is omitted, the following preset is additionally used by Zensical:

| Extension | Preset options |
| --- | --- |
| `abbr`, `admonition`, `attr_list`, `def_list`, `footnotes`, `md_in_html` | Extension defaults. |
| `toc` | `permalink: true`. |
| `pymdownx.arithmatex` | `generic: true`. |
| `pymdownx.betterem`, `caret`, `details`, `inlinehilite`, `keys`, `magiclink`, `mark`, `smartsymbols`, `tilde` | Extension defaults; the `pymdownx.` prefix is required for each name. |
| `pymdownx.emoji` | Zensical's Twemoji index and SVG generator. |
| `pymdownx.highlight` | `anchor_linenums: true`, `line_spans: __span`, `pygments_lang_class: true`. |
| `pymdownx.superfences` | A `mermaid` custom fence. |
| `pymdownx.tabbed` | `alternate_style: true`, `combine_header_slug: true`. |
| `pymdownx.tasklist` | `custom_checkbox: true`. |

An explicit list or mapping replaces this preset; it is not merged with the preset. Only the mandatory Zensical extensions and explicitly configured extensions are retained. Thus, an existing MkDocs extension list does not automatically acquire all Zensical preset options.

For TOML, dotted extension names can be represented by nested tables. Several callable options, including emoji generators, slugifiers, and custom fence formatters, can also be supplied as import strings. These are resolved by Zensical for supported options. This is not a general replacement for Python YAML tags or arbitrary Python objects.

Extension-specific behavior is covered in the [Python Markdown] and [Python Markdown Extensions] references. Supported plugin replacements can also add extensions during configuration.

Custom MkDocs templates that inspect extension options through `config.mdx_configs` must be adjusted. Only `config.mdx_configs.toc.title` is available in Zensical templates.

### Plugins and hooks

Only [supported MkDocs plugins][MkDocs plugins] have an effect in Zensical. Installation of an arbitrary MkDocs plugin is insufficient to enable its functionality. Custom extensions must be provided through the supported customization options.

Both list and mapping forms of `plugins` are supported. Unsupported plugins are ignored without a warning, including uninstalled plugins. Supported plugins have their own validation and compatibility rules. Material's `material/` prefix is accepted for supported replacements. Duplicate instances are supported only by specific replacements; with other repeated entries, only the last configuration can take effect.

Search is enabled by default in both builders. An explicit plugin list replaces the default list in MkDocs, so `plugins: []` disables search. In Zensical, search remains enabled even when the setting is empty or only other plugins are listed. It can be disabled explicitly:

``` yaml
plugins:
  search:
    enabled: false
```

This form is also supported by MkDocs 1.6.1 through its generic plugin-disabling mechanism. It can therefore be retained in a configuration shared by both builders.

`hooks` is ignored in Zensical. No warning is guaranteed for a configured hook, and the referenced Python files are not executed. Required transformations must be provided through supported replacements or extensions. Available replacements, their options, and their limitations are covered in the [plugin comparison][MkDocs plugins].

### Preview and deployment

The default preview bind address differs: `127.0.0.1:8000` in MkDocs and `localhost:8000` in Zensical. An explicit `dev_addr` can be retained. An invalid address is rejected during configuration loading by MkDocs; it may only be reported when preview is started in Zensical.

MkDocs previews are built in a temporary directory. In Zensical, the configured `site_dir` is used and its existing output is replaced. Draft pages can therefore be added to that output during preview. Canonical links point to the preview address in MkDocs; the configured deployment URL is retained in Zensical.

Additional `watch` paths are resolved from the configuration directory. Nonexistent paths are rejected by MkDocs, but are ignored by Zensical. In MkDocs, additions to watched directories trigger rebuilds. In Zensical, edits to existing watched files trigger full rebuilds, but additions can require a preview restart before they are watched. The documentation, theme, and several extension input directories are watched automatically, as described in the [watch reference][watch reference].

In Zensical, strict mode is enabled for builds by either `strict: true` or `--strict`. During `serve`, strict mode is disabled, including when it is enabled in the configuration. MkDocs diagnostics and their levels are not reproduced completely; ignored settings and unknown plugins are not made effective by strict mode. The validation differences below also apply.

No `gh-deploy` command is provided by Zensical. No deployment is configured by `remote_branch` or `remote_name` alone. Versioning is described in the [Mike compatibility guide][Mike compatibility], and other deployment methods are described in the [publishing guide][publishing guide].

### Validation

Only part of MkDocs' [`validation` configuration][MkDocs validation] is supported. The differences below are based on MkDocs 1.6.1.

#### MkDocs settings

The nested `validation.links` settings and their top-level shorthand forms are accepted. For example, `validation.links.anchors` and `validation.anchors` are mapped to the same Zensical setting.

| MkDocs setting | Behavior in Zensical |
| --- | --- |
| `validation.links.not_found` | Mapped to `validation.invalid_links`: `warn` and `info` become `true`; `ignore` becomes `false`. |
| `validation.links.anchors` | Mapped to `validation.invalid_link_anchors`: `warn` and `info` become `true`; `ignore` becomes `false`. |
| `validation.links.absolute_links` | With `relative_to_docs`, links starting with `/` are resolved relative to `docs_dir`. With `warn`, `info`, or `ignore`, this resolution is disabled; the requested diagnostic level is not applied. |
| `validation.links.unrecognized_links` | Ignored. No equivalent configurable diagnostic is provided. |
| `validation.nav.omitted_files` | Ignored. Pages omitted from an explicit `nav` are not reported by this check. |
| `validation.nav.not_found` | Ignored. Missing or excluded targets in `nav` are not reported by this check. |
| `validation.nav.absolute_links` | Ignored, including `relative_to_docs`. Neither diagnostics nor documentation-root resolution are enabled for navigation entries by this setting. |

The top-level `validation.omitted_files` shorthand is also ignored. Other shorthand settings affect only the supported link checks; navigation validation is not enabled by them.

**Diagnostic levels are not preserved.** All enabled Zensical validation checks are reported as warnings. In MkDocs, `info` messages are permitted in strict mode. In Zensical, these messages are converted to warnings, and the build is aborted when `strict: true` or `--strict` is used.

Missing pages and anchors are both reported as warnings by default in Zensical. In MkDocs 1.6.1, missing pages are reported at `warn`, but missing anchors are reported at `info`. Consequently, a strict build can be aborted because of missing anchors after migration even without an explicit `validation` configuration.

The settings are applied in this order:

1. Top-level MkDocs shorthand values are applied.
2. Those values are overridden by explicit `validation.links` values.
3. The mapped values are overridden by explicit Zensical boolean settings, such as `validation.invalid_links`.

For example, the MkDocs values are overridden by the Zensical booleans in this configuration:

``` yaml
validation:
  links:
    not_found: warn
    anchors: ignore
  invalid_links: false
  invalid_link_anchors: true
```

The two boolean settings are specific to Zensical; they are not supported by MkDocs itself.

#### Absolute links and validation coverage

Documentation-root links can be enabled with the same configuration in both builders:

``` yaml
validation:
  links:
    absolute_links: relative_to_docs
```

For example, `/guide/page.md#heading` is resolved from `docs_dir`, and the page and anchor are checked. Supported Markdown links are also rewritten to relative output URLs.

In Zensical, this behavior can alternatively be enabled with `validation.absolute_links_relative_to_docs: true`. It is disabled by default. An explicit boolean value is given precedence over the MkDocs setting.

With other `absolute_links` values, MkDocs' behavior is not fully reproduced. In particular, `/page.md` can still be reported as missing by Zensical's `invalid_links` check, even with `absolute_links: ignore`. Documentation-root resolution must be enabled for such Markdown paths to be resolved correctly.

The scope of `not_found` is also narrower in Zensical. Markdown page targets and their anchors are checked, including same-page fragments such as `#heading`. Missing assets such as `missing.png`, output URLs such as `page.html`, and directory links such as `guide/` are not checked by `invalid_links`. In MkDocs, missing source assets are covered by `links.not_found`, while unrecognized relative links can be reported through `links.unrecognized_links`.

#### Additional Zensical settings

Boolean settings are provided by Zensical under `validation` in `mkdocs.yml`, or `[project.validation]` in `zensical.toml`:

| Setting | Default | Purpose |
| --- | --- | --- |
| `invalid_links` | `true` | Warnings are enabled for missing Markdown page targets and unresolved autorefs. |
| `invalid_link_anchors` | `true` | Warnings are enabled for missing anchors in Markdown pages. |
| `absolute_links_relative_to_docs` | `false` | Markdown links starting with `/` are resolved relative to `docs_dir`. No additional check is enabled by this setting alone. |
| `unresolved_references` | `false` | Link or image references without matching definitions are reported. |
| `unresolved_footnotes` | `false` | Footnote references without matching definitions are reported. |
| `unused_definitions` | `false` | Link definitions that are never referenced are reported. |
| `unused_footnotes` | `false` | Footnote definitions that are never referenced are reported. |
| `shadowed_definitions` | `false` | Duplicate link definitions are reported. |
| `shadowed_footnotes` | `false` | Duplicate footnote definitions are reported. |

Unresolved autorefs are controlled by `invalid_links`, independently of `unresolved_references`. The six reference and footnote checks are deprecated in their current form, as described in the [validation reference][validation reference].

A boolean can also be supplied for the whole `validation` setting in Zensical. With `validation: false`, all validation checks are disabled. With `validation: true`, only `invalid_links` and `invalid_link_anchors` are enabled; the six additional checks and documentation-root resolution remain disabled. These boolean forms are not supported by MkDocs.

## Try Zensical

Moving an existing MkDocs project generally requires little or no configuration
changes. Use these guides to check compatibility and verify your site before
switching to Zensical:

<div class="grid cards" markdown>

-   :lucide-route: &nbsp; [Migrate from MkDocs]

    ---

    Review the configuration, command-line, theme, and template differences
    that matter when moving an existing project.

-   :lucide-blocks: &nbsp; [MkDocs plugin support][MkDocs plugins]

    ---

    Find supported plugin replacements, installation requirements, and
    Zensical-specific caveats.

-   :lucide-package: &nbsp; [Python Markdown][Python Markdown]

    ---

    Consult the complete Python Markdown reference to learn about the supported syntax, extensions, and settings.

-   :lucide-hammer: &nbsp; [Build your site][build]

    ---

    Build and review a prototype or copy of your site before switching to Zensical in production.

</div>

[additional CSS]: ../../customization.md#additional-css
[almost all settings]: #complete-mkdocs-settings-inventory
[awesome-nav]: plugins.md#awesome-nav
[build]: ../../usage/build.md
[classic theme]: migration.md#theme-variant
[code annotations]: ../../authoring/code-blocks.md#custom-selectors
[data privacy]: ../../setup/data-privacy.md
[file patterns]: ../../setup/basics.md#file-patterns
[footer configuration]: ../../setup/footer.md
[front matter]: ../../authoring/frontmatter.md#page-status
[JavaScript]: ../../customization.md#additional-javascript
[language configuration]: ../../setup/language.md
[Material for MkDocs]: https://squidfunk.github.io/mkdocs-material/
[Migrate from MkDocs]: migration.md
[Mike compatibility]: mike.md
[MkDocs configuration]: https://www.mkdocs.org/user-guide/configuration/
[MkDocs validation]: https://www.mkdocs.org/user-guide/configuration/#validation
[MkDocs plugins]: plugins.md
[offline plugin]: ../../setup/offline.md
[plugin replacements]: plugins.md
[publishing guide]: ../../publish-your-site.md
[Python Markdown]: ../markdown/python-markdown.md
[Python Markdown Extensions]: ../markdown/python-markdown-extensions.md
[rarely need changes]: migration.md#templates-and-overrides
[serve]: ../../usage/preview.md
[site analytics]: ../../setup/analytics.md
[tag configuration]: ../../setup/tags.md
[validation reference]: ../../setup/validation.md
[watch reference]: ../../setup/basics.md#watch
