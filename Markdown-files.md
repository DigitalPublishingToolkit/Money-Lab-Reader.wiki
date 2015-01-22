# to do             
* convert to markdown using template (with metadata)
* fix markdown
* fill markdown with missing metadata


# issues
## Author name in h1
Author's name is in h1. It will mean it will create a chapter.

It maybe should **move to p or h3**


In some of the manuscripts (.docx), after the pandoc conversion to markdown the file has numbered headings
E.g.
<pre>
1.  # Playability and the Search for an Open Source Economy

# Douglas Rushkoff

> You can’t compete with a monopoly by playing the game by the
> monopolist’s rules. The monopoly has the resources, the distribution
> channels, the R&D resources; in short, they just have too many                                                                                                                                                 
> strengths. You compete with a monopoly by changing the rules of the
> game into a set that favors your strengths.[^1]
>
> – John R. Young, founder of SourceForge, the world’s largest provider
> of hosting for Open Source development projects.
</pre>


# questions
* How will be references be organized? At the end of the book or end of article ?



# Code
## pandoc docx -> md

pandoc -f docx -t markdown -s --atx-headers input.docx -o output.md

Create custom **template. Use metadata section as part of template.**

