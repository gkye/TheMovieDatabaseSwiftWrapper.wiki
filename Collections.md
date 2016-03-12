<table>
<tbody>
<tr><td colspan="3"><strong>Required Parameters</strong></td></tr>
<tr><td>api_key <code> String!</code></td><td colspan="2">collectionId<code> Int!</code></td></tr>

<tr><td colspan="3"><strong>Optional Parameters</strong></td></tr>
<tr><td colspan="2">language(ISO 639-1 code) <code> String!</code>
<td></td>
</tr>
</tbody></table>

## Collection Information
<p>Get the basic collection information for a specific collection id. You can get the ID needed for this method by making a <a href="#get-%2F3%2Fmovie%2F%7Bid%7D">/movie/{id}</a> request and paying attention to the <code>belongs_to_collection</code> hash.</p>
```swift
       CollectionMDB.Collection(apikey, collectionId: 10, language: "en"){
                    collectionData in
                   let data = collectionData.data!
                    print(data.overview)
                    print(data.name)
                    print(data.collectionItems[0].original_title)
                    print(data.collectionItems[0].overview)
                }
```

## Collection Images
Get all of the images for a particular collection by collection id.
```swift
    CollectionMDB.CollectionImages(apikey, collectionId: 10, language: "en"){
            collectionData in
            let data = collectionData.data
            print(data?.posters[0].file_path)
            //print(data?.stills[0].file_path)
            print(data?.backdrops[0].file_path)
        }
```