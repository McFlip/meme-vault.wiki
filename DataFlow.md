# Data Flow

```mermaid
---
title: Select Search Tag
---
classDiagram

class database{
  String meme_url
  String tag
}
class searchBar{
  List~tag~ searchResults
  getSearchResults(String query) -> List~tag~
}

searchBar <|-- database : getSearchResults()
```