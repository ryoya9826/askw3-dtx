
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
枝分かれしていた `askw.sty` と `askw3.sty` を `askw.sty` に統合．数学記号を `askw-math.sty` に，ノートの体裁を `askw-note.sty` に分けて追加．ライセンスを MIT に変更．v2.11 から動作が変わる点は説明書の「Update History」を参照．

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
* "links"オプションで読み込むパッケージ
	- hyperref
	- （場合により）pxjahyper

### 構成物

| ファイル | 内容 |
| --- | --- |
| `askw.dtx` | DocStrip ソースファイル．下の `.sty` はすべてここから生成する |
| `askw.ins` | DocStrip インストーラファイル |
| `askw.pdf` | 説明書 |
| `askw.sty` | 本体．定理環境，見出し，目次，箇条書き，数式の補助命令 |
| `askw-math.sty` | 数学記号の短い名前（`\spec`，`\ideal`，`\Z` など）．単独でも使える |
| `askw-note.sty` | 筆者のノートの体裁．`askw.sty` と `askw-math.sty` を読み込む |
| `askw3.sty` | v2.11 までの名前で読み込むための互換用ファイル |
| `test/askw-test.tex` | 動作確認用の文書 |

### インストール

```
latex askw.ins
mktexlsr    （必要に応じて）
```

文書と同じフォルダに `.sty` を置いて使うこともできる．その場合は，読み込む `.sty` をすべて置くこと．

説明書は次のように作る．

```
uplatex askw.dtx
uplatex askw.dtx
dvipdfmx askw.dvi
```

### 使用方法

```latex
\usepackage{askw}       % 本体だけを使う
\usepackage{askw-math}  % 数学記号だけを使う
\usepackage{askw-note}  % 筆者のノートと同じ体裁にする（上の2つも読み込む）
```

`askw-math.sty` は `\R` や `\E` のような短い名前を多数定義するので，`askw.sty` からは読み込まない．詳しくは説明書を参照されたい．

#### 以前の様式からの移行

| 以前 | v3.0 |
| --- | --- |
| `askw.sty`，`askw3.sty` | `askw.sty`．どちらの名前でも読み込める |
| `adjustmentforme.sty` | `askw-note.sty` |
| `m@syu@operator.tex` | `askw-math.sty` |
| `overload.sty` | 不要．`\spanned` の `\delimend` は残っていてもよい |

### ライセンス

MIT ライセンスの下で配布される．全文は `LICENSE` を参照．v2.11 までは修正BSDライセンスと表記していた．

`\part` や目次の定義は [jsclasses](https://github.com/texjporg/jsclasses) を，定理環境の定義は amsthm パッケージを元にしている．

------------------------
Ryoya Ando
https://ryoya9826.github.io/
