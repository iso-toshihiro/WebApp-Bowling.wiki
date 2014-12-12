### ラジオボタンのマッチャー
`be_checked`が使える。チェックボックスと同じ。
```spec
find('#id').should be_checked
```

### disableのマッチャー
`have_content`は見えていないとき(display: none)、falseになる。
```
expect(page).to have_content('見えているもの')
```