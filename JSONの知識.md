### 文字列のJSON形式をパースする
nilや数値のJSON形式にも使える
```rb
JSON.parse('text'.to_json)
# => JSON::ParserError: 757: unexpected token at '"text"'
JSON.parse('text'.to_json, quirks_mode: true)
# => 'text'
```