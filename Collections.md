<table>
<tbody><tr><td colspan="2"><strong>Required Parameters</strong></td><td colspan="2"><strong>Optional Parameters</strong></td></tr>
<tr><td colspan="2">api_key</td><td>language</td><td>ISO 639-1 code.</td></tr>
</tbody></table>


## Collection Information
<p>Get the basic collection information for a specific collection id. You can get the ID needed for this method by making a <a href="#get-%2F3%2Fmovie%2F%7Bid%7D">/movie/{id}</a> request and paying attention to the <code>belongs_to_collection</code> hash.</p>
```swift
//Get information about The Avengers Collection(86311)
       CollectionMDB.Collection(apikey, collectionId: 86311, language: "EN"){
            apiReturn in
            if apiReturn.error == nil{
                let collection = apiReturn.MBDBReturn as! CollectionMDB
                print(collection.name)
                print(collection.overview)
                print(collection.collectionItems[0].title)
                print(collection.collectionItems[0].overview)
            }
        }
```

## Collection Images
Get all of the images for a particular collection by collection id.
```swift
//Get images from Starwars collection (10)
        CollectionMDB.CollectionImages(apikey, collectionId: 10, language: "EN"){
            apiReturn in
            if(apiReturn.error == nil){
                let images = apiReturn.MBDBReturn as! ImagesMDB
                print(images.backdrops[0].file_path)
                print(images.posters[0].file_path)
            }
        }

```