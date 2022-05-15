# File Storage and Sharing
The Technion provides access to [Microsoft OneDrive Cloud Storage](https://www.microsoft.com/en-ww/microsoft-365/onedrive/online-cloud-storage) accounts. These may be used for sharing files and collaborative development.
While Microsoft does not directly support a Linux client, [installation instructions](https://github.com/abraunegg/onedrive/blob/master/docs/INSTALL.md) and [usage instructions](https://github.com/abraunegg/onedrive/blob/master/docs/USAGE.md) are available for a [FOSS client](https://github.com/abraunegg/onedrive).

# Writing Papers and Manuscripts
Drafting and formalizing research papers may be accomplished using similar tools and workflows to software development.
One of the very popular approaches is to write and typeset scientific documents and papers using [LaTeX](https://www.latex-project.org/), which allows you to write in plain text and specify formatting, inserted figures, etc. as kinds of markup and links, making it easy to build and update documents.

## Editors
Supported for LaTeX may be integrated into many general-purpose IDEs (like [VS Codium](https://vscodium.com/) or [atom](https://atom.io/)), but a dedicated editor can be easier to use and will contain many more features, e.g. Fuller's favorites [TeXstudio](https://www.texstudio.org/) and [Kile](https://kile.sourceforge.io/).
For those wholly new to writing in LaTeX, [LyX](https://www.lyx.org/) is an easy-to-use intermediate between traditional word processors and LaTeX editors.

Just like with writing code, we need a TeX base distribution to which we can add packages that we can import (to reuse code written by others) and we have a choice of compilers to assemble our (PDF) documents from our source code.

Just ask to learn more about getting set-up.

## More than just papers
While LaTeX provides typesetting for articles and reports (or theses), it's extensible nature lends itself to producing slide presentations and posters for conferences, as well as a CV when applying for that next job.

Some group templates for posters and slide decks and under development on [github](https://github.com/mefuller/LaTeX_Presentations) and Fuller is one of the maintainers for the [moderncv](https://github.com/moderncv/moderncv) LaTeX class.

# Bibliographies and citation management
A really powerful and delightful feature of writing in LaTeX is bibliography creation.
With the program [BibTeX](http://www.bibtex.org), we can have files of citation information that we may reference in our main LaTeX documents with simple keys, e.g. `\cite{Fuller.2021}` which will then cause the appropriate entry in the BibTeX database to be added to the paper bibliography at compile time and with the correct foot- or endnotes.

Just like with writing in LaTeX, managing a BibTeX citation file may be done manually, but is most easily accomplished with a dedicated program.
To easily create, edit, and manage a bibliography file, Fuller's program of choice is [JabRef](https://www.jabref.org/), which can import full entries from [DOIs](https://www.doi.org/), which are now assigned to virtually all scholarly research.

To manage libraries of downloaded papers and their reference information, the [Zotero](https://www.zotero.org/) reference manager is a good and popular choice.
It is extensible with plugins, like [ZotFile](http://zotfile.com/), for renaming and linking downloaded articles to database entries.
Zotero and similar programs can also output BibTeX files, but these are not necessarily as easy to manipulate or customize as in JabRef.
An alternative to Zotero is the proprietary [Mendeley](https://www.mendeley.com/download-reference-manager/): Technion users are presently offered significant free online personal and shared storage space by Mendeley.
Both may be used to build and search a personal database of research articles and create bibliographies.