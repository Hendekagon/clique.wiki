Examples:

* (warning huge png) [Clojure's dependency network](https://github.com/Hendekagon/lein-clique/wiki/images/clojure-in-degree-huge.png) coloured by in-degree
* [Clojure deps by betweenness centrality](https://github.com/Hendekagon/lein-clique/wiki/images/clojure-betweenness-centrality.png), graphviz [.deps file](https://github.com/Hendekagon/lein-clique/wiki/images/clojure-deps.dot)
* [Lamina deps by in-degree](https://github.com/Hendekagon/lein-clique/wiki/images/lamina-in-degree-huge.png), graphviz [.deps file](https://github.com/Hendekagon/lein-clique/wiki/images/lamina-deps.dot)
* ![semantic-csv-deps](https://github.com/Hendekagon/lein-clique/wiki/images/semantic-csv-deps.png)


The Lamina graph contains some duplicate subgraphs due to its use of a macro which imports symbols into a namespace.

pngs produced with Gephi, which didn't completely export them properly (some node labels missing).