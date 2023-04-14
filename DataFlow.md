```mermaid
---
title: Select Search Tag
---
classDiagram

class database{
  String meme_url
  String tag
}
class SearchBar{
  List~tag~ searchResults
  getSearchResults(String query) -> List~tag~
}
class SearchPage{
  List~tag~ selectedTags: useState
  List~memes~ memeResults: useQuery
  List~tag~ availableTags: useQuery
  selectTag(List~tag~) -> Dispatch~setStateAction~List~tag~~~
  getMemesByTags(selectedTags) -> List~meme~
  getAvailableTags(selectedTags) -> List~tags~
  handleClick(tag) -> selectTag(selectedTags || availableTags)
}
class TagList{
  List~tag~ selectedTags || availableTags
  handleClick(tag) -> selectTag(selectedTags || availableTags)
}

SearchBar <|-- database : getSearchResults()
SearchBar <|-- SearchPage: props{ selectedTags, selectTag }
SearchBar --|> SearchPage: selectTag(newTags)
SearchPage <|-- database : getMemesByTags(selectedTags)
SearchPage <|-- database : getAvailableTags(selectedTags)
TagList <|-- SearchPage: props{ selectedTags || availableTags, handleClick }
TagList --|> SearchPage: handleClick(selectedTags || availableTags)
```