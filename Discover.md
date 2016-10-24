#### Discover methods have been split into three different classes and multiple functions . <a href="Discover"> Discover </a>, <a href="DiscoverTV"> DiscoverTV </a> and <a href="DiscoverMovie"> DiscoverMovie </a>.
Methods in the <code>Discover</code> class can be used to discover either tv shows or movies.
Here are some examples.

```swift
       // Basic discover query 
  DiscoverMDB.discover(apikey: apikey, discoverType: "tv", page: 1){
      data, movie, tv in
      if let tvShows = tv{
        print(tvShows[0].name)
        print(tvShows[0].overview)
        print(tvShows[0].popularity)
      }
    }
```

```swift
//Discover movies sorted by vote average (desc)
    DiscoverMDB.discover(apikey: apikey, discoverType: "movie", language: "en", page: 1, sort_by: DiscoverSortByMovie.vote_average_desc.rawValue){
      data, movie, tv in
      if let discoveredMovies = movie{
        print(discoveredMovies[0].title)
        print(discoveredMovies[0].original_title)
        print(discoveredMovies[0].release_date)
        print(discoveredMovies[0].overview)
      }
    }
```
 Discover Animation and War & Politics shows, language French. Genre ids available in `TVGenre`and `MovieGenre` enums. Also on http://docs.themoviedb.apiary.io/#reference/genres/genretvlist/get and http://docs.themoviedb.apiary.io/#reference/genres/genremovielist/get <br>
** Use , for AND and `|` for OR 
```swift
    DiscoverMDB.discover(apikey: apikey, discoverType: "tv", language: "fr", page: 1, sort_by: nil, with_genres: "\(TVGenres.Animation.rawValue) | \(TVGenres.WarPolitics.rawValue)"){
      data, movie, tv in
      if let tvshows = tv{
        print(tvshows[0].name)
        print(tvshows[0].overview)
        print(tvshows[0].popularity)
      }
    }
```

 Disocver movies  with genres Crime 80) OR Drama(18) with vote average greater than 5 and vote count greater than 7, sort by vote count desc (Highest to lowest)
```swift
        DiscoverMDB.discover(apikey, discoverType: "movie", language: "en", sort_by: DiscoverSortBy().popularity_desc,
 page: 1, with_genres: "\(MovieGenres.Crime.rawValue)|\(MovieGenres.Drama.rawValue)" , vote_average_gte: 7, vote_count_gte: 7){
            apiReturn in
            let movie = apiReturn.MBDBReturn as! [MovieMDB]
            print(movie[0].title)
            print(movie[0].original_title)
            print(movie[0].release_date)
            print(movie[0].overview)
        }
```