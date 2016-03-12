<p>This method currently holds the data relevant to building image URLs as well as the change key map.</p>
<p>To build an image URL, you will need 3 pieces of data. The <code>base_url</code>, <code>size</code> and <code>file_path</code>. Simply combine them all and you will have a fully qualified URL. Here’s an example URL:</p>
<pre><code>http://image.tmdb.org/t/p/w500/8uO0gUM8aNqYLs1OsTBQiXu0fEv.jpg
</code></pre>
<table>
<tbody><tr><td colspan="2"><strong>Required Parameters</strong></td></tr>
<tr><td colspan="2">api_key</td></tr>
</tbody></table>

# Usage

```swift
                ConfigurationMDB.configuration(apikey){
                    configs in
                    let configData = configs.data!
                    print(configData.base_url)
                    print(configData.secure_base_url)
                    print(configData.backdrop_sizes)
                    print(configData.still_sizes)
                    print(configData.logo_sizes)
                }
```