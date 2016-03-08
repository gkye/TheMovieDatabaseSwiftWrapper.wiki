Get the full details of a review by ID.
```swift
        ReviewsMDB.review(apikey, reviewId: "5013bc76760ee372cb00253e"){
                    apiReturn in
                    let rev = apiReturn.MBDBReturn as! ReviewsMDB
                    print(rev.id)
                    print(rev.content)
                    print(rev.iso_639_1)
                    print(rev)
                }

```