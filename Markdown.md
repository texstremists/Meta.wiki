[Markdown](https://en.wikipedia.org/wiki/Markdown) is a markup language (like HTML) that is used on GitHub and Gitter to easily format text files. It is associated with the `.md` extension that you will find in all repositories `README` files. This wiki also uses it.

Visit [GitHub's guide](https://guides.github.com/features/mastering-markdown/) to get an idea. For more details (basic syntax, extensions, code editors, etc.), check out [this guide](https://www.markdownguide.org/).

Since Markdown is not yet standardized, several "flavors" exist. This is why different implementations include features not present in other implementations.

Although another markup language, it is worth to mention [reStructuredText](https://en.wikipedia.org/wiki/ReStructuredText) (having the extension `.rst`) as some Markdown editors can parse it. Its detailed relation to Markdown can be read [here](https://gist.github.com/dupuy/1855764). Github also displays Readme files written in reStructuredText (example [here](https://raw.githubusercontent.com/manodeep/Corrfunc/master/README.rst)).

## Editors

Although Markdown can be edited in a minimalistic text editor, there exist specialized editors for typesetting and reading Markdown documents. We found the following editors outstanding:

- [Typora](https://typora.io/): Cross-platform, single panel editor with customizable themes, LaTeX support and other yummy things. It is under continuous development. Probably this editor has the richest features. *Typora* can export to many different formats. Check its website for more description.
- [Remarkable](https://remarkableapp.github.io/) Cross-platform (Linux, Windows), double pane editor with customizable themes, LaTeX support. As opposed to *typora*, *Remarkable* is open-source, [hosted on Github](https://github.com/jamiemcg/remarkable).

## GFM Tips

### Make a table of contents
There is no embedded syntax to generate tables of contents in Github flavored Markdown (yet). It can be done manually but the process is boring.
In order to fix that on Linux based systems, you can use [gh-md-toc](https://github.com/ekalinin/github-markdown-toc) to gather the information of a given file and output it as a ready-to-paste code.

1. Edit and save your `file.md`
2. From your terminal, execute `gh-md-toc file.md`
3. Paste the output at the beginning of your file

This is an independent bash script, no installation is needed.
For windows, the author suggests proposed the golang based [cross-platform version](https://github.com/ekalinin/github-markdown-toc.go).

### Display mathematical formulas
Github does not yet support formula rendering. Apart from moving to Gitlab, which [does support](https://gitlab.com/gitlab-org/gitlab/blob/master/doc/user/markdown.md#math), [some tricks](https://stackoverflow.com/questions/35498525/latex-rendering-in-readme-md-on-github/) are available for Github as well.
- [TeXify](https://github.com/agurodriguez/github-texify) is a Github extension that automatically converts *.tex.md files to *.md files with SVG images included upon a push event.
- Include formulas as raster images using an external LaTeX renderer service, such as CodeCogs. This is cumbersome, makes the source file less readable and results in uglier documents as the image size does not fit to the text height in general.
- Equations in Jupyter notebooks are rendered by Github. The problem is that Jupyter notebooks are harder to version control and that another README file needs to provide a link to the notebook.

### Include footnotes
The basic Markdown syntax does not define footnotes. There are [multiple solutions](https://stackoverflow.com/questions/25579868/how-to-add-footnotes-to-github-flavoured-markdown) to simulate footnotes. The simple solutions are human-readable, while the solutions with cross-references lose their readability property as they include HTML code. Moreover, due to the many flavors of Markdown, it depends on the renderer what you will actually see. A detailed solution can be seen [here](https://github.com/seamusdemora/seamusdemora.github.io/blob/master/GFM_FootnotesWithReturnFeature.md).
