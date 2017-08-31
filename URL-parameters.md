# URL Parameters

* Can be used with the front page, `/publications/tojson` and `/publications/tobibtex`.

* `~/?year=x`: show all publications of year x or the publications of the last two years, for e.g.
   *  `http://localhost/?year=2016`
   *  `http://localhost/?year=lastTwoYears`

* `~/?author=x`: show all publications of the author with id x, for e.g.
   *  `http://localhost/?author=25`

* `~/?category=x`: show all publications of the category with id x, for e.g.
   *  `http://localhost/?category=4`

* `~/?type=x`: show all publications of type x. Possible parameters `inproceedings, article, techreport, inbook, book, others`. 
`others`includes publications of types: `Conference, Incollection, Manual, Masterthesis, Misc, PhDThesis, Proceedings, Techreport, Unpublished`  e.g.
   *  `http://localhost/?type=article`
   *  `http://localhost/?type=other`

* `~/?chairs=x`: show all publications of the chair with id x, for e.g.
   *  `http://localhost/?chairs=1`
