Search for companies by name.
```swift
      SearchMDB.company(apikey, query: "Sony", page: 1){
        cp in
        print(cp.company?[0].id)
        print(cp.company?[0].logo_path)
        print(cp.company?[0].name)
      }
```

Search for collections by name. Overview and collectionItems will return nil
```swift
    SearchMDB.collection(apikey, query: "Superman", page: 1, language: "en"){
      cl in
      print(cl.collection?[0].id)
      print(cl.collection?[0].name)
      print(cl.collection?[0].backdrop_path)
    }
```

Search for keywords by name.
```swift
    SearchMDB.keyword(apikey, query: "Fight", page: 1){
      wrds in
      print(wrds.keyword?[0].id)
      print(wrds.keyword?[0].name)
    }
```

Search for lists by name and description.
```swift
    SearchMDB.list(apikey, query: "Action", page: 1, include_adult: true){
      list in
      print(list.list?[0].description)
      print(list.list?[0].name)
    }
```
Search for movies by title.
```swift
    SearchMDB.movie(apikey, query: "Superman", language: "en", page: 1, includeAdult: true, year: nil, primaryReleaseYear: nil){
      mvs in
      print(mvs.movie?[0].title)
      print(mvs.movie?[0].overview)
    }
```
Search for people by name.
```swift
   SearchMDB.person(apikey, query: "Brad Pitt", page: 1, includeAdult: true){
      ppl in
      print(ppl.person?[0].name)
      print(ppl.person?[0].known_for.movies?.count)
      print(ppl.person?[0].known_for.tvShows?.count)
    }
```
Search for TV shows by title.
```swift
    SearchMDB.tv(apikey, query: "Breaking Ba", page: 1, language: "en", first_air_date_year: nil){
      data in
      print(data.tvShows?[0].name)
      print(data.tvShows?[0].overview)
      print(data.tvShows?[0].popularity)
    }
```
