# Feature complete

- [x] Entries would be need to be converted from toml in metadata/metadata to json files in content/entries.
    * Time estimate: 2 hours
- [x] Dependency generation would need to be examined and a plan created.
    * Time estimate: 2-6 hours. It's hard to say as I'm not sure what the scala outputs, but hopefully it can be modified to add/append to an array in the json
- [x] Previous release in entries would also need to be looked into
    * Time estimate: 2-6 hours. Also difficult to say here, but hopefully a similar approach can be used
- [x] Statistics will need to be converted from jinja2 to hugo.
    * Time estimate: 1-3 hours.
- [x] The topics index will need to be generated.
    * Time estimate: 1-3 hours. I think I'll need to write a script to add the topic to each entries json file, and then creating the page will be fairly easy
- [x] Create the submission form here https://ci.isabelle.systems/afp-submission/
    * Time estimate: 30 mins. Didn't realise this was a page as it's not on the same domain.
- [x] Update the logic in the entry page
    * Time estimate: 1 hour. I did a basic implementation to suit the two pages chosen, but there is good logic that can be taken from the jinja2 template
- [ ] The entries/release and entries/browser_info directories (which stores the pdfs, html directories and tar/zips of the proofs) would need to be added as static files
    * Time estimate: 1 hour. They would need to be exported/copied to the static directory 

# Fundamental steps

- [ ] Make sure all the pages are valid by W3C standards. 
    * We use a few invalid tags and attributes such as `<font>` and the name attribute on `<a>` tags. There are modern alternatives to these
- [ ] Move away from a table based layout
    * Depending on the users of the project, I would like to move to a div based layout that is styled with CSS grid where necessary.

# Design
- [ ] Conduct a user survey to understand needs
    - [ ] Structured survey with space for comments
    - [ ] Follow on interview with select participants 
- [ ] Change the entry pages to not be a key: value table
    * This format is very redundant and harder to parse than a standard layout.
- [ ] Improve the icon to an SVG version
    * The fidelity of the icon is poor and would be greatly improved with a flawless vector version.

# Software Engineering
- [ ] Add a search widget that isn't google
    - [ ] add it to the side bar
    * This is not something I'm too familiar with, but as there are only 560 articles it could probably be done on the client side.