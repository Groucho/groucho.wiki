### Work In Progress, NOT YET ACCURATE
- _Moving [markdown file](https://github.com/tableau-mkt/groucho/blob/master/DOCS.md) to wiki page(s)._
- Adding details for [personalization PR](https://github.com/tableau-mkt/groucho/pull/31).

### Managed Favorites
You can allow some user properties to be dynamically controlled and updated through favorites.

```javascript 
groucho.config.favorites = [
  {
    userProperty: 'genre',
    favoritesKey: 'music_genre',
    overwrite: true
  }, {
    userProperty: 'role',
    favoritesKey: 'audience_type',
    overwrite: false
  }
];
```

## Personalization
...

### Page Adjustments
...

### Param Overrides
...

```javascript 
groucho.config.overrides = [
  {
    parameter: 'music',
    userProperty: 'user.genre'
  }, {
    parameter: 'campaign',
    userProperty: 'campaign'
  }
];
```