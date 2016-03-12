### Genre List
Get the list of movie OR tv genres
```swift  
         GenresMDB.genres(apikey, listType: "tv", language: "en"){
            apiReturn in
            let genres = apiReturn.data!
            for i in genres {
                print(i.name)
            }
        }
```

###Movie List based on genre id
Get the list of movies for a particular genre by id. By default, only movies with 10 or more votes are included.
```swift
//Get all Western(37) movies, exclude adult movies
    GenresMDB.genre_movies(apikey, genreId: 37, include_all_movies: true, include_adult_movies: false, language: "EN"){
            apiReturn in
            let movie = apiReturn.data!
            print(movie[0].title)
            print(movie[0].original_title)
            print(movie[0].release_date)
            print(movie[0].overview)
        }
```