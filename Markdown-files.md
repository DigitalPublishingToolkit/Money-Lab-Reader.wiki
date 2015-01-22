# to do             
* convert to markdown using template (with metadata)
* fix markdown
* fill markdown with missing metadata



# Questions: 
* sections titles are all-caps or like normal title, e.g. "This is a Title" ? (This is relative to 0_1-colophon_ML.md)

# TO DO - Andre
## unlink URL hyperlinks - leaving only [name] - **via script**
  
* hyperlinlks' URLs are in most (all?) cases wrong.
e.g. 1_5-Ross.md
`[^1]: Thomas Piketty, *Capital in the Twenty-First Century,*  [http://elsa.berkeley.edu/\~saez/saez-UStopincomes-2012.pdf](../customXml/item1.xml)`   



# TO DO - Miriam & Patricia
## All articles
* place Author name, article title, keywords and abstract on metadata section

* remove hyperlinks in Footnotes - hyperlinlks' URLs are in most (all?) cases wrong.
e.g. 1_5-Ross.md: `[^1]: Thomas Piketty, *Capital in the Twenty-First Century,*  [http://elsa.berkeley.edu/\~saez/saez-UStopincomes-2012.pdf](../customXml/item1.xml)`   

../customXml/item1.xml is not a online resources


### 0_1-colophon_ML.md
This file needs to be structured
* Add headings 2 to the file, at sections, such as CONTENTS, Author Biographies, Author Biographies, etc

### 0_2-Sassen.md
* What is this BYLINE at the end? is it meant as a footnote?

## Be Aware: I am changing the author name syntax from: `# Saskia Sassen` to `### Saskia Sassen {.author}` 
Leave it like that please 


# issues
## 2_1-Primavera.md - 
                                                                 
* empty figure captions [Fig: ... ];                                                                                                                                 
* empty table: [Table 1: ...]                                                                                                          * Formula not formating well: Total number of sabirs (Maya) = 125 \* $\frac{SV(WP)}{12,500}$ + 200 \*    $\frac{SV(CC)}{5,000}$ = 15 + 40 = 55 sabirs   

Might need MathML 

Missing image                                                                                                                                                           
[Fig. 1: Reversal of Fortune: Garden of Virtual Kinship. Photo credit: Shasti O’Leary Soudant.]                                                                                     
[Fig. 2: Reversal of Fortune: Desiring Subjects, Desiring Plants.]  

## Change Author Name Syntax
Current (wrong) author name syntax: `# Saskia Sassen` 

Correct author name syntax: `### Saskia Sassen {.author}` 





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

