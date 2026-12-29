# Schema.org at a glance

![Schema.org overview: People and places; Offers and work; Activity; Values](overview.svg)

Drawn from Schema.org, repository main branch. Counts include imported terms where the release contains them.

## What is inside

| Layer | Parts |
| --- | --- |
| People and places | Person (1), Organization (34), Local business (123), Place (68) |
| Offers and work | Creative work (145), Product (7), Service (21), Offer and other intangibles (94) |
| Activity | Event (34), Action (111) |
| Values | Structured value (39), Enumeration (75) |

## Relationships on the map

- Creative work → `author` → Person
- Creative work → `publisher` → Organization
- Event → `location` → Place
- Event → `organizer` → Organization
- Person → `worksFor` → Organization
- Product → `offers` → Offer and other intangibles
- Service → `provider` → Organization
- Action → `agent` → Person
- Offer and other intangibles → `itemCondition` → Enumeration
- Organization → `address` → Structured value

## Try a query

This lists the largest class families. It works in any SPARQL 1.1 tool.

```sparql
# The classes with the most direct subclasses: a quick way to see how an ontology is organized.
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?children (SAMPLE(STR(?l)) AS ?label) ?class WHERE {
  { SELECT ?class (COUNT(DISTINCT ?child) AS ?children) WHERE {
      ?child rdfs:subClassOf ?class FILTER(isIRI(?class) && isIRI(?child))
    } GROUP BY ?class ORDER BY DESC(?children) LIMIT 12 }
  OPTIONAL { ?class rdfs:label|skos:prefLabel ?l FILTER(LANG(?l) = "" || LANGMATCHES(LANG(?l), "en")) }
} GROUP BY ?class ?children ORDER BY DESC(?children) ?class
```

## Browse the graph

[`webvowl/`](webvowl/) holds a static [WebVOWL](https://github.com/VisualDataWeb/WebVOWL) graph of the main terms. It needs no server code. From the repository root:

```bash
python -m http.server -d docs/overview/webvowl 8000
```

Then open <http://localhost:8000>. It also works as it is on GitHub Pages. WebVOWL keeps its MIT license.
