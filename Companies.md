## Company Information
<table>
<tbody><tr><td colspan="3"><strong>Required Parameters</strong></td></tr>
<tr><td colspan="2">api_key <code> String!</code></td><td colspan="2">companyId<code> Int!</code></td></tr>
</tbody></table>
This method is used to retrieve all of the basic information about a company.
```swift
          CompanyMDB.companyInfo(apikey, companyId: 2){
            apiReturn in
            let companyInfo = apiReturn.MBDBReturn as! CompanyMDB
            print(companyInfo.name)
            print(companyInfo.description)
            print(companyInfo.parent_company?.logo_path)
            print(companyInfo.parent_company?.name)
        }
```
## Company Movies
<table>
<tbody><tr><td colspan="3"><strong>Required Parameters</strong></td></tr>
<tr><td colspan="2">api_key <code> String!</code></td><td colspan="2">companyId<code> Int!</code></td></tr>
<tr><td colspan="3"><strong>Optional Parameters</strong></td></tr>
<tr><td colspan="2">language <code> String!</code></td><td colspan="2">page<code> Int!</code></td></tr>
</tbody></table>
Get the list of movies associated with a particular company.
```swift 
           CompanyMDB.companyMovies(apikey, companyId: 2, language: "EN", page: 1){
            apiReturn in
            let companyMovies = apiReturn.MBDBReturn as! [MovieMDB]
            print(companyMovies[0].title)
            print(companyMovies[0].original_title)
            print(companyMovies[0].release_date)
            print(companyMovies[0].overview)
            
        }
```