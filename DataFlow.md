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

```mermaid
---
title: Create New Meme
---
classDiagram

class database{
  String meme_url
  String tag
}
class EditPage{
  List~newMemes~ : useState
  List~memes~ : useQuery *enabled by createMeme() res*
  Bool enableQuery : createMeme(memeUrls)
  setNewMemes(List~newMemes~) -> Dispatch~setStateAction~List~newMemes~~~
  getTagsByMemes(newMemes) -> List~memes~
  createMeme(memeUrls) -> Mutation
}

EditPage --|> database : createMeme(memeUrls)
EditPage <|-- database : getTagsByMemes(memeUrls)
```

```mermaid
---
title: Edit Meme
---
classDiagram

class database{
  String meme_url
  String tag
}
class EditPage{
  List~memes~ : useQuery *enabled by query string*
  Bool enableQuery : !!meme
  String meme : URL Query string
  getTagsByMemes(meme) -> List~memes~
  addTag(meme, tag) -> Mutation
  rmTag(meme, tag) -> Mutation
}
class SearchBar{
  List~tag~ searchResults
  getSearchResults(String query) -> List~tag~
}
class TagList{
  List~tag~ selectedTags
  handleClick(tag) -> rmTag(meme, tag)
}

EditPage <|-- database : getTagsByMemes(meme)
SearchBar --|> database : addTag(meme, tag)
TagList --|> database : rmTag(meme, tag)
TagList <|-- EditPage: props{ selectedTags, handleClick }
SearchBar <|-- database : getSearchResults()
SearchBar <|-- EditPage: props{ selectedTags, addTag }
```