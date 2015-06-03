## Grid Library
エクセルのような形式フォームで編集できるライブラリ

# Ruby
## net/http
### GET
http://docs.ruby-lang.org/ja/2.0.0/library/net=2fhttp.html
```rb
require 'net/http'
require 'uri'

url = URI.parse('http://www.example.com/index.html')
req = Net::HTTP::Get.new(url.path)
res = Net::HTTP.start(url.host, url.port) {|http|
  http.request(req)
}
puts res.body
```
## httpclient
http://www.rubydoc.info/gems/httpclient/HTTPClient
http://sessan.hatenablog.com/entry/2012/07/28/183934
#### Get
```rb
clnt = HTTPClient.new
query = { 'keyword' => 'ruby', 'lang' => 'en' }
res = clnt.get(uri, query)
p res.status
p res.contenttype
p res.header['X-Custom']
puts res.body
```
