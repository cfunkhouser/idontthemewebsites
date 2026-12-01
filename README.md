# I Don't Theme Websites

A [Hugo](https://gohugo.io) theme for
[idontfixcomputers.com](https://www.idontfixcomputers.com/). Requires Hugo
0.146.0 or newer.

## Usage

The theme is a Hugo module. In the site's `hugo.toml`:

```toml
[module]
  [[module.imports]]
    path = "github.com/cfunkhouser/idontthemewebsites"
```

### Parameters

| Param         | Purpose                                              |
| ------------- | ---------------------------------------------------- |
| `description` | Site description, used on the home page and as a fallback for pages without one |
| `whoami`      | Name shown in the header ("I am …") and footer       |
| `dateFormat`  | Go date layout for post dates (default `January 02, 2006`) |
| `listDateFormat` | Go date layout for the date column in lists, which are grouped by year (default `Jan 02`) |
| `favicon`     | Path to a favicon                                    |
| `css`         | List of extra stylesheet paths to include            |

The site's `main` menu appears in the masthead on inner pages and in the "I do
Code and Things." line on the home page.

### Front matter

Beyond Hugo's standard fields, pages can set:

| Field      | Purpose                                                        |
| ---------- | -------------------------------------------------------------- |
| `subtitle` | Shown under the page title, on posts and list pages. Inline Markdown works. |

### Markdown

Each page's title is its only `<h1>`, so start post sections at `##`. Code
blocks are highlighted by Hugo's built-in Chroma; set `markup.highlight.style`
to change the style.

## Development

Tool versions are pinned with [mise](https://mise.jdx.dev): run `mise install`.
To work on the theme against a site, point the site at this checkout with
`HUGO_MODULE_REPLACEMENTS="github.com/cfunkhouser/idontthemewebsites -> /path/to/idontthemewebsites"`.
