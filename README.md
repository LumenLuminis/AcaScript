# What is AcaScript
AcaScript is Markup Syntax designed to be more ergonomic than LaTeX while keeping its versatility. While LaTeX has earned its rightful place in academic writing, it can be quite slow to type compared to Markdown and derivatives like Myst, due to the explicit nature of LaTeX Formatting.

Besides making LaTeX like Syntax easier to type, we also want to add more functionality for other scientific disciplines like Chemistry (comparable to LaTeX packages), Computer Science (integrating notebook style REPLs), and general (easy to write diagram engine similar to Mermaid.js).

## How AcaScript works
While AcaScript is first and foremost a specification, implementable by anyone in whatever way they see fit, we will also develop our reference projects, like our primary [AcaScript to LaTeX parser](https://github.com/LumenLuminis/MDtoLTranspiler).
Beyond this we may publish tooling working around AcaScript, like dedicated Text Editors with live rendering etc. AcaScript itself will be forever open source

# AcaScript Specification

## LaTeX Syntax
LaTeX Symbol Commands should be unchanged. Environments and formatting options ore only within spec if they format the text, rather than the document. (i.e. Color and highlighting yes, anything that would be in a preamble no)
Furthermore, any formatting that has Markdown Syntax (Sections, Bold and Italic highlighting), is only required to be implemented as Markdown. (*text* should be correctly rendered, while \textit{text} is at the discretion of the developer)

## KaTeX Syntax
KaTeX has a subset of custom commands not in LaTeX. These must be implemented in all environments. (\rarr as \rightarrow etc)
KaTeX commands take precedence over plain LaTeX wherever conflicting

## Math Mode
Within Math Mode (started by $ for inline math or $$ for block math as specified in KaTeX), only AcaScript math features are to be implemented, and the rest shall be rendered as KaTeX would. 
AcaScript math features are, for example, general syntax changes to LaTeX commands, custom functions that are explicitly used in mathematical contexts and implicitly all KaTeX functionality. Within math mode the implementation shall not interpret any general text formatting commands (except those in LaTeX and KaTeX Syntax).

## Markdown Syntax, General Text Formatting
Excluding math mode, the general document formatting of the entire file should follow [Myst Markdown](https://mystmd.org/guide/quickstart-myst-markdown) and Logseq Markdown Syntax. This means that formatting is tightly following the layout of the source file, pertaining to Headings, Newlines etc.
Within Text Mode (everything not math mode or other command modes), any markdown commands in the CommonMark Specification should be implemented (highlighting, lists etc). 

## AcaScript Syntax
### Command Prefix
Besides the LaTeX `\`, AcaScript also allows use of `.`-prefixed Commands wherever unambiguous. These shall, like all other commands, first be checked against custom AcaScript commands, then KaTeX, then LaTeX. Specifically, dot-prefixed Commands may not be translated into LaTeX environments (.section, .textbf), but must follow all AcaScript implementations (.matrix), even if those are wrappers for LaTeX commands, since their Syntax is designed with dot-prefix in mind.
### Custom Syntax
AcaScript implements multiple LaTeX commands with syntax changes centered around whitespace. This aims to replace {} fenced arguments with whitespace separation wherever unambiguous. For example, `.sum_2+3x^.phi^2` shall be interpreted as `\sum_{2+3x}^{\phi^2}`. Arguments are delimited by whitespace or control characters like _ or ^. There should also be a "sane default" implementation with as little extra characters as possible. This should follow speaking order, such as "the sum from x to y" should be writeable as `.sum x y`. This specifically should try to group along whitespace so "the sum from i=0 to 3x^2+6" should be writeable as `.sum i=0 3x^2+6`.
Any implementation must implement all functions any syntax detailed in AcaSyntax.md (once finished). Within that file, optional syntax will be marked. Such syntax is recommended to be implemented.
### AcaScript Features
In the future, once the reference implementation moves away from LaTeX based rendering, custom features as specified in AcaFeatures.md shall be implemented. This mainly concerns non-standard features such as Chemistry Rendering, Executable Notebooks and diagram content. As far as possible, these should be implemented in every implementation.

# Licensing
This Project is licensed under the GNU GPLv3+. At the discretion of the core development team, this project can be licensed to specific entities under a different license, including, but not limited to, the ProsperityLicense.
Any contribution you make to this project is done under the explicit understanding that your work may be used in any project under any license when licensed from the core developers. However, the project, and your contribution, shall always be available under the GPLv3.
