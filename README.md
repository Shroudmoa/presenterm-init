# presenterm-init

A tiny [presenterm](https://github.com/mfontanini/presenterm) slide deck for learning.

> `presenterm` lets you build and present slides in your terminal from Markdown.

## Dependencies

- [`presenterm`](https://github.com/mfontanini/presenterm) (required)
- Optional (only if your slides use them):
  - [`d2`](https://github.com/terrastruct/d2) — for `d2 +render` diagrams
  - [`mermaid-cli` (`mmdc`)](https://github.com/mermaid-js/mermaid-cli) — for `mermaid +render` diagrams

## Structure

```text
.
├── config.yaml   # presentation config (theme, transitions, defaults)
├── demo.md       # the slides (Markdown)
└── assets/       # images used in the slides
```

## Run

```bash
presenterm demo.md
```

With an explicit config:

```bash
presenterm -c config.yaml demo.md
```

## Make your own

1. Create a Markdown file (e.g. `slides.md`).
2. Add front matter at the top:

   ```markdown
   ---
   title: "My Talk"
   sub_title: "A short subtitle"
   author: "Your Name"
   ---
   ```

3. Write slides in Markdown and separate them with:

   ```markdown
   <!-- end_slide -->
   ```

4. (Optional) Add a `config.yaml` for theme/transitions:

   ```yaml
   defaults:
     theme: dark

   transition:
     duration_millis: 500
     frames: 30
     animation:
       style: fade
   ```

5. Add images, code blocks, or diagrams as needed, then present:

   ```bash
   presenterm slides.md
   ```

## Useful bits used in this demo

- `<!-- pause -->` — reveal content step by step
- `<!-- column_layout: [1, 1] -->` / `<!-- column: 0 -->` — split a slide into columns
- `<!-- jump_to_middle -->` — center content vertically
- `![image:width:60%](assets/pic.jpg)` — include images
- ```` ```mermaid +render ```` / ```` ```d2 +render ```` / ```` ```latex +render ```` — render diagrams/math

See the real project for full docs and features: https://github.com/mfontanini/presenterm
