Get the basic information for a specific keyword id.
```swift
   KeywordsMDB.keyword(apikey, keywordId: 1721){
            apiReturn in
            let keyword = apiReturn.MBDBReturn as! KeywordsMDB
            print(keyword.id)
            print(keyword.name)
        }
``