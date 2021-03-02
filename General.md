# General

## Cleaning networks

The saved records from a bibliographic database can still contain some inconsistencies. Some of them are detected as results of the analyses. The simplest way to deal with them is to correct them in the saved database le and rerun the creation of the network les and analyses.

Check (in Pajek) the obtained networks for multiple links and remove them, if they exist. Remove also the loops from the citation network.

## Unit identification problem (Entity Resolution)

The main two problems with units (works, authors, journals, keywords, etc.) are equivalence (different words representing the same unit) and ambiguity (same word representing different terms).

### Synonymy:

Otfried Cheong (formerly Otfried Schwarzkopf): German computational geometer working in South Korea at KAIST.

Michel Marie Deza (formerly Mikhail Efimovich Tylkin): a Soviet and French mathematician, specializing in combinatorics, discrete geometry, and graph theory.

Borštnik, N. S. Mankoč; Mankoč Borštnik, N.; Mankoč-Borštnik, Norma; Mankoč Borštnik, Norma Susana; Mankoc-Borstnik, N.S.; and Mankoč Borštnik, N.S. belong to the same author.

NUCLEIC ACIDS RES, NUCL ACIDS RES, NUCLEIC ACIDS RES S, NUCLEIC ACIDS RES S2, NUCL ACID RES, NUCL ACIDS RES S2, NUCL ACIDS S SER, NUCL ACIDS RES S, NUCL AC RES, NUCLEIC ACIDS RES S1, Nucleic Acids Res, NUCL ACIDS RES S1.

### Homonymy (ambiguity):

Lorenzo Bartolini from Letters to Juliet. https://en.wikipedia.org/wiki/Letters_to_Juliet

Smith, John W. - publications of the author(s) with this name spanned from 1868 to 2007.

Chinese, 100 names - "three Zhang, four Li" (there are at least 623 different mathematicians with the name Zhang, Li in the MathSciNet Database)

张三李四 - (zhang san li si) - "Any Tom, Dick, or Harry" - This idiom is funny to me. Literally, it reads, "Zhang three, Li four." The idea behind this idiom is that Zhang and Li are probably the two most popular surnames in China. http://markschinablog.blogspot.com/2009/02/clinton-throwing-around-chinese-idioms.html ; https://en.wikipedia.org/wiki/List_of_common_Chinese_surnames

Solutions for names: ResearcherID, ORCID, AMS; for works: International Standard Serial Number ISSN, Digital Object Identier DOI, International Standard Book Number ISBN; for words: dictionaries, stemming, lemmatization.

## References

  * Valeria Pesce, John Fereira, Jon Corson-Rikert, Johannes Keizer: AgriVIVO A Global Ontology-Driven RDF Store Based on a Distributed Architecture. 2013 https://swib.org/swib13/slides/pesce_swib13_148.pdf
