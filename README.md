
askw package
=================

個人マクロ集。

### 開発履歴

#### v0.0, 2017/01/22
開発開始．
#### v1.0, 2018/10/10
公開．
#### v1.1, 2019/10/31
環境追加．itemize 系，eqv 環境．
#### v1.11, 2020/01/06
パッケージオプションを（ほとんど）廃止して \askwoption を使用することに．Bug
fix．
#### v2.0, 2020/05/01
\makethm を正式に追加．
#### v2.1, 2021/03/10
tlarray パッケージへの依存関係を解消. 人名索引機能 (\namelabelOP) を追加．
#### v2.11, 2021/05/15
バグ修正（hyperref周辺）．linksオプションを廃止予定
#### v3.0, 2026/12/22
枝分かれしていた `askw.sty` と `askw3.sty` を `askw.sty` に統合．数学記号とノートの体裁のひな形を追加．ライセンスを MIT に変更．v2.11 から動作が変わる点は説明書の「Update History」を参照．

#### v4.0, 2026/12/22
使っていない機能を削除した．定理の枠を tcolorbox でも組めるようにした．一覧は説明書の「Update History」を参照．
#### v4.1, 2026/12/22
`sakura` などの項目を `\ref` で参照すると，括弧などを除いた番号だけを出力するように変更．
`eqv` の条件の番号，`\makethm` に従属するカウンタ，`thmnumber=1` の通し番号の不具合を修正．
#### v0.5, 2026/12/23
この版から番号を付け直した．v4.1 の次の版が v0.5 である．
互換用の `askw3.sty` を削除．
`thmnumber=2`，`3` のとき，数式番号も節ごとに戻すように変更．
hyperref パッケージがなくても `\phantomsection` を書けるように変更．
### 前提環境

* TeX エンジン： pTeX/upTeX
	- Yato (aka. "ZR")氏による"BXjscls"パッケージバンドルのもとで　LuaTeX, XeTeX
* フォーマット： LaTeX, (bx)jsclsを想定
* DVI ウェア： dvipdfmxを想定
* 必須パッケージ
	- xkeyval
	- iftex
	- bxghost
	- ascmac
	- amsmath,amssymb,amsthm
	- etoolbox

### 構成物

本体と，文書ごとに書き換えるひな形に分かれている．本体は `askw.dtx` から生成するので，直接は書き換えない．カスタマイズしたいときは，ひな形を文書と同じフォルダに写して編集する．

| ファイル | 内容 |
| --- | --- |
| `askw.dtx` | DocStrip ソースファイル |
| `askw.ins` | DocStrip インストーラファイル |
| `askw.pdf` | 説明書 |
| `askw.sty` | 本体（生成物）．定理環境，見出し，目次，箇条書き，数式の補助命令 |
| `template/askw-note.sty` | ノートの体裁のひな形．`askw.sty` と `askw-math.sty` を読み込む |
| `template/askw-math.sty` | 数学記号の短い名前（`\spec`，`\ideal`，`\Z` など）のひな形．単独でも使える |
| `test/askw-test.tex` | 動作確認用の文書 |
| `test/askw-test-thmnumber.tex` | 定理番号の既定の設定（`thmnumber=1`）の動作確認用の文書 |
| `test/askw-test-equation.tex` | 数式番号のリセットと `\phantomsection` の動作確認用の文書 |

### インストール

```
latex askw.ins
mktexlsr    （必要に応じて）
```

文書と同じフォルダに `askw.sty` を置いて使うこともできる．

説明書は次のように作る．

```
uplatex askw.dtx
uplatex askw.dtx
dvipdfmx askw.dvi
```

### 使用方法

本体だけを使うときは，プリアンブルに次のように書く．

```latex
\usepackage{askw}
```

筆者のノートの体裁を元にするときは，`template/` の2つのファイルを文書と同じフォルダに写し，必要な所を書き換えてから次のように書く．

```latex
\usepackage{askw-note}
```

詳しくは説明書を参照されたい．

#### 以前の様式からの移行

- `askw.sty`，`askw3.sty`：新しい `askw.sty` に差し替える．`\usepackage{askw3}` は `\usepackage{askw}` に書き換える．
- `adjustmentforme.sty`，`m@syu@operator.tex`：それぞれ `askw-note.sty` と `askw-math.sty` の元になったファイルである．カスタマイズ用なので，既存の文書ではそのまま使い続けられる．
- `overload.sty`：`askw.sty` は使わなくなった．`\spanned` の `\delimend` は残っていてもよい．

### ライセンス

MIT ライセンスの下で配布される．全文は `LICENSE` を参照．v2.11 までは修正BSDライセンスと表記していた．

`\part` や目次の定義は [jsclasses](https://github.com/texjporg/jsclasses) を，定理環境の定義は amsthm パッケージを元にしている．

------------------------
Ryoya Ando
https://ryoya9826.github.io/
