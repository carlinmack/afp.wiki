# Entries are in reverse chronological order, please [start here](#20200318---pitch-for-being-able-to-work-on-the-project)

### 2020.09.24 

**0.28 - Reviewing last years paper**

After reading last years paper, I better understand the current system. The implementation is ambitious and looks very nice. I wish that there was more detail, including reflection on what could be improved upon. I think it would be good to try recreate some aspects of this project, like the ability to edit the entries in the browser and the dependency graph.

### 2020.09.23

**17.45 - Other pages**

Implemented other pages with markup such as 

content/search.md
```
---
title: Search the Archive
---

Use Google to search the archive. It will look in entry descriptions as well as in the Isabelle theories and PDF proof documents

{{< search >}}

Google may take some time to index new pages. Very new Submissions might be missed.
```

![image](https://user-images.githubusercontent.com/6676843/94043342-cb8c9380-fd9a-11ea-94c6-d6ee539c6929.png)

The only pages not implemented from the menu are the index page and the statistics page. I think the index page will be fairly easy, but need to understand how the current mapping works. The statistics page will need a bit of thought but shouldn't be too difficult.

40 mins

**16.19 - Reviewing the current repository**

I decided to checkout how the current generation works. I'm happy that the entries are stored in a toml file, this will be very easy to convert into json documents. It was surprising to see that the current solution is all hand made, this is a commendable achievement. Sadly, I don't think it's worth competing against a larger project like Hugo. In terms of the templates used, I think they are well developed and will be easy to convert into Hugo syntax.

*Why Hugo?*

I hope I have demonstrated how powerful and quick Hugo is to work with. Additionally, it removes the need for time spent improving the mechanics of site generation and focus can be directed at improving the site itself. Finally, this implementation already has more features than the current site with author pages. It would be trivial to add dependency pages which show all the theorems which are dependant on a theorem.

**0.10**

Added links to the pages and links to the author pages

content/entries/Syntax_Independent_Logic.md
```json
{
    "title": "Syntax-Independent Logic Infrastructure",
    "date": "2020-09-16T00:00:00.000Z",
    "draft": false,
    "authors": [
        "Andrei Popescu",
        "Dmitriy Traytel"
    ],
    "abstract": "We formalize a notion of logic whose terms and formulas are kept abstract. In particular, logical connectives, substitution, free variables, and provability are not defined, but characterized by their general properties as locale assumptions. Based on this abstract characterization, we develop further reusable reasoning infrastructure. For example, we define parallel substitution (along with proving its characterizing theorems) from single-point substitution. Similarly, we develop a natural deduction style proof system starting from the abstract Hilbert-style one. These one-time efforts benefit different concrete logics satisfying our locales' assumptions. We instantiate the syntax-independent logic infrastructure to Robinson arithmetic (also known as Q) in the AFP entry [Robinson_Arithmetic](https://www.isa-afp.org/entries/Robinson_Arithmetic.html) and to hereditarily finite set theory in the AFP entries [Goedel_HFSet_Semantic](https://www.isa-afp.org/entries/Goedel_HFSet_Semantic.html) and [Goedel_HFSet_Semanticless](https://www.isa-afp.org/entries/Goedel_HFSet_Semanticless.html), which are part of our formalization of Gödel's Incompleteness Theorems described in our CADE-27 paper [A Formally Verified Abstract Account of Gödel's Incompleteness Theorems](https://dx.doi.org/10.1007/978-3-030-29436-6_26).",
    "bibtex": "@article{Syntax_Independent_Logic-AFP,\n  author  = {Andrei Popescu and Dmitriy Traytel},\n  title   = {Syntax-Independent Logic Infrastructure},\n  journal = {Archive of Formal Proofs},\n  month   = sep,\n  year    = 2020,\n  note    = {\\url{http://isa-afp.org/entries/Syntax_Independent_Logic.html},\n            Formal proof development},\n  ISSN    = {2150-914x},\n}",
    "license": "[BSD License](http://isa-afp.org/LICENSE)",
    "usedBy": ["[Goedel_Incompleteness](https://www.isa-afp.org/entries/Goedel_Incompleteness.html)", "[Robinson_Arithmetic](https://www.isa-afp.org/entries/Robinson_Arithmetic.html)"]
}
```

![image](https://user-images.githubusercontent.com/6676843/93946409-3096a980-fd07-11ea-896b-9ee7326d1e1a.png)

~ 1 hour

### 2020.09.22 

**17.56 - Author Pages**

From the data file 

data/authors.json
```json
{
    "Andrei Popescu": {
        "website": "https://www.andreipopescu.uk/"
    },
    "Manuel Eberl": {
        "website": "https://www21.in.tum.de/~eberlm"
    },
    "Dmitriy Traytel": {
        "website": "https://traytel.bitbucket.io/"
    }
}
```
![image](https://user-images.githubusercontent.com/6676843/93913295-ded42c00-fcd2-11ea-84cd-d768d62c38b0.png)

~1.25 hours

**16.12 - Improvement of entry pages**

The `data/` files have now been deprecated and the website is now generated from 

/content/entries/Zeta_3_Irrational.md
```json
{
    "title": "The Irrationality of ζ(3)",
    "date": "2019-12-27T00:00:00.000Z",
    "draft": false,
    "authors": [
        "Manuel Eberl"
    ],
    "olderReleases": [["Isabelle 2019", "afp-Zeta_3_Irrational-2019-12-28.tar.gz"]],
    "abstract": "This article provides a formalisation of Beukers's straightforward analytic proof that ζ(3) is irrational. This was first proven by Apéry (which is why this result is also often called ‘Apéry's Theorem’) using a more algebraic approach. This formalisation follows Filaseta's presentation of Beukers's proof.",
    "bibtex": "@article{Zeta_3_Irrational-AFP,\n  author  = {Manuel Eberl},\n  title   = {The Irrationality of ζ(3)},\n  journal = {Archive of Formal Proofs},\n  month   = dec,\n  year    = 2019,\n  note    = {\\url{http://isa-afp.org/entries/Zeta_3_Irrational.html},\n            Formal proof development},\n  ISSN    = {2150-914x}}",
    "license": "BSD License",
    "dependsOn": ["E_Transcendental", "Prime_Distribution_Elementary", "Prime_Number_Theorem"]
}
```

![image](https://user-images.githubusercontent.com/6676843/93901315-67979b80-fcc4-11ea-89e9-e4ee1188be03.png)

~30 mins

**0.56 - Creation of entry pages**

Initial implementation with data in the form (abstract shortened):
data/Syntax_Independent_Logic.json
```json
{
    "Title": "Syntax-Independent Logic Infrastructure",
    "Authors": "Andrei Popescu and Dmitriy Traytel",
    "Submission date": "2020-09-16",
    "Abstract": "We formalize a notion of ... Incompleteness Theorems.",
    "BibTeX": "@article{Syntax_Independent_Logic-AFP,\n  author  = {Andrei Popescu and Dmitriy Traytel},\n  title   = {Syntax-Independent Logic Infrastructure},\n  journal = {Archive of Formal Proofs},\n  month   = sep,\n  year    = 2020,\n  note    = {\\url{http://isa-afp.org/entries/Syntax_Independent_Logic.html},\n            Formal proof development},\n  ISSN    = {2150-914x},\n}",
    "License": "BSD License",
    "Used by": "Goedel_Incompleteness, Robinson_Arithmetic"
}
```

![image](https://user-images.githubusercontent.com/6676843/93832719-8d7d5b80-fc44-11ea-837a-547c1c0ab8ca.png)

Will change to using the frontmatter instead as it's not worth splitting each pages data like this

~1 hour

### 2020.09.21

**22.38 - Initial Implementation**

I thought I'd have a go at recreating the current website in Hugo and it's pretty succesful

![image](https://user-images.githubusercontent.com/6676843/93824403-69644f00-fc31-11ea-920c-e9468e298405.png)

Hugo is on the right and created from the directory structure of:

/content/entries/Syntax_Independent_Logic.md
```yaml
---
title: "Syntax-Independent Logic Infrastructure"
date: 2020-09-16
draft: false
authors: ["Andrei Popescu", "Dmitriy Traytel"]
---
```
/content/entries/Zeta_3_Irrational.md
```yaml
---
title: "Zeta 3 Irrational"
date: 2019-12-27
draft: false
authors: ["Manuel Eberl"]
---
```

In all it took around 2.5 hours to get to this stage

**18.35 - First thoughts on restructuring the project**

I've briefly scanned over the previous report and see that they chose to re-implement the site in Django. This is an interesting choice and I will revisit this when I later read the paper in full.

Due to my previous experience with it, and due to that site being static, my mind immediately goes to [Hugo](https://gohugo.io). Hugo is a static site generator which allows for reusable components, functions, unlimited content types and support for generating pages from json or similar. 

As the number of different content types is relatively small, it wouldn't be too difficult to create an MVP implementation. In terms of integrating with the current dataset, there are a couple ways we could generate the site. We could have Hugo read from a JSON file that's generated from the backend, or we could have an intermediate stage that creates markdown files for all the articles and authors. This wouldn't be too complex as the markdown file would probably be very short like

```toml
date = "2012-04-06"
description = "very complicated proof."
tags = ["euler", "complicated"]
title = "a euler proof"
```

A benefit of this approach is that we don't need to change the database, etc to Django.

### 2020.09.17 - Create Wiki

### 2020.09.16 - Create repo with basic structure

### 2020.09.15 - Second Teams Call
- Introduced to James who will be assisting with the project

### 2020.06.10 - First Teams Call
- Casual meeting to familiarise ourselves with the project and each other

### 2020.03.18 - Pitch for being able to work on the project

1. I  am primarily interested in improving systems so that they are useful and accessible. I hate interfaces which are confusing and inconsistent and I would aim to improve both of these qualities of the AFP. Before this can be done an extensive survey will have to be completed to understand the needs of the users of the service. Once this is completed I imagine I could make improvements such as the following: 
    1. Due to it’s simplicity the current AFP does well with consistency, but suffers in the area of discovery. I would move the search bar so that it is available on all pages to aid this. The search could be optimised to not rely on Google and have Google search as a backup option on the results page.
    1. I think the page for each theorem could be greatly improved, lots of the information that is written can instead be implied by the structure of the page. You don’t need to say “Title: “ if the sentence is large and at the top of the page. Additionally, the theories could be inlined on the page in collapsible boxes so that users don’t need to navigate away to view the theorems themselves.
    1. In terms of functionality, it would be nice to have author pages for all the theorems that each author has contributed. Currently authors link directly to their personal website which is nice, but should be included as a link on their author page.