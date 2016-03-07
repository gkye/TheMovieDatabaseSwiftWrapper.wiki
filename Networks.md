<p>This method is used to retrieve the basic information about a TV network. You can use this ID to search for TV shows with the <a href="https://github.com/gkye/TheMovieDatabaseSwiftWrapper/wiki/Discover">discover</a>.

```swift
  NetworksMDB.networks(apikey, networkId: 200){
            netwrk in
            let network = netwrk.MBDBReturn as! NetworksMDB
            print(network.id)
            print(network.name)
        }
```