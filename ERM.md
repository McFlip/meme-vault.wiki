# Database Tables

The single table uses a composite key of `meme_url` and `tag`

```mermaid
---
title: Memes
---
erDiagram

meme_tags{
  string meme_url
  string tag
}

meme_tags }|--|{ meme_tags : "Self Join"
```

## CRUD Operations

| tRPC Query/Mutation        | Purpose                                                                          |
| -------------------------- | -------------------------------------------------------------------------------- |
| createMemeTag(meme, tag)   | Either create a new meme or tag an existing meme. New memes must be given a tag. |
| getSearchResults(queryStr) | Used by the searchbar to search for available tags                               |
| getMemesByTags(tag)        | Find all memes that match the tag                                                |
| untagMeme(meme, tag)       | Remove a tag from a meme. Deleting the last remaining tag deletes the meme       |
| deleteMeme(meme)           | Removes meme. If a tag only existed on this meme the tag is removed.             |
