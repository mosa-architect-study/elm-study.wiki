# Elm勉強会資料

## 第一回 Elmとは＆Elmで動くものを作ろう

### Elmとはなんぞや
Elm は高品質なWebフロントエンド開発を可能にするためのプログラミング言語

特徴  
・純粋関数型言語である -> テストが楽  
・シンプルで快適 -> 初学者にも優しい(関数型の中では簡単)  
・型定義がある -> 実行時エラーが出ない。  

そもそも純粋関数とは  
・外部の変数や状態に出力が依存しないもの  
・1つの入力に対し常に出力が同じであるもの  
・副作用（外部の変数や状態に変化を及ぼすこと）が発生しない

→乱数や時間取得などはElm内で書くことはできない

### じゃあ乱数使いたいときってどうするの・・？  
Elm Runtime に処理を依頼する。  
ElmRuntimeが乱数の処理を行うことで、Elmは純粋関数型として成立する  

似たような考え方がReduxのredux-saga
>redux-sagaはReduxで副作用を扱うためのMiddleware

ex) ReduxではsetStateしないよね

### Elmパイプライン演算子の話とか
https://qiita.com/mather314/items/1d5917b2b9f415d18372

### Tips
#### グローバルのpathを汚染せずにelm CLIを動かす方法
elm CLIをダウンロードする際にマシンのグローバルpathに`elm`をインストールしなくてはならないのか
```bash
npm i -g elm
```
elm CLI自体はelmがnode_modulesにあれば動かせる。（`npx elm reactor`）
が、VSCode上で型チェックなどを行う都合上、elmをVSCodeが読み取れる必要があり、手っ取り早い