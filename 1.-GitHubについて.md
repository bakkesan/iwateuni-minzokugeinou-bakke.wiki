Welcome to the iwateuni-minzokugeinou-bakke wiki!


# 見出し1
## 見出し2
### 見出し3

1. アイテム1
2. アイテム2
   - サブアイテム1
   - サブアイテム2
*斜体* または _斜体_
**太字** または __太字__

[GitHub](https://github.com/)

![GitHubロゴ](https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png)

インラインコード: `print("Hello, World!")`

```python
print("Hello, World!")
```



<h1>HTML記述できる？</h1>
# 各ファイルについて

### README.md
このファイル。srcディレクトリ内のファイル及び可逆論理関数のゲート数の下界を求めるプログラムの説明。

### result-time(フォルダ)
???

### old-lisp(フォルダ)
平山先生が書いた下界を求めるlispのコード。

### data-lb(フォルダ)
可逆論理関数や下界のデータが入っている。尚、詳細についてはこのフォルダ内のREADME.mdを参照。

### lb.jl
下界を求めるプログラム。$\kappa$まで。

### upsilon.jl
下界を求めるプログラム。最新の$\upsilon(F)$。

### shannon.jl 
シャノン展開部分を模索しながらコーディングしたもの。upsilon.jlに組み込み済みであるため必要はないかも。

### time.jl
プログラムの実行時間を測る。手法による下界を求めるまでの時間の違いを比較。

### time1.jl
time.jlに呼び出されるファイル。

### time2.jl
time.jlに呼び出されるファイル。

### test_lb.jl
lb.jlファイルのマクロテスト。

### test_shannon.jl
shannon.jlファイルのマクロテスト。

### test_upsilon.jl 
upsilon.jlファイルのマクロテスト。

### rewrite.jl
可逆関数の置換表現をTexの数式コマンドに変換したものを出力する。

***



# 可逆回路のゲート数の下界を求めるプログラム

## 主なファイル

<DL>
  <DT>header.jl</DT>
  <DD>ヘッダファイル。可逆関数、可逆回路のデータ構造を定義。実行の際に二度呼び出されると不具合を生じさせてしまう関数、すなわち一度だけ呼ばれる関数を集めた。</DD>
  <DT>basics.jl</DT>
  <DD>プログラム全体で使われる基本機能</DD>
  <DT>file2list.jl</DT>
  <DD>可逆関数のデータファイルがフォルダ"data-lb"に格納されており、そこへのデータのアクセスを担う。</DD>
  <DT>lb.jl</DT>
  <DD>可逆関数を変形したり、下界を求めたりと、実際に計算を行う関数が書かれている。</DD>
  <DT>test_lb.jl</DT>
  <DD>Julia標準規格にのっとったテストプログラム。フォルダ"data-lb"内の可逆関数の下界を求める。sigma, kappa, kappa_tildeそれぞれの手法による下界値を比較する。</DD>
</DL>

## 関連リンク

使い方の詳細は以下の Overleaf 内のファイル "HowToUse_lbProgram.tex" を参照。

* Overleaf : <https://www.overleaf.com/read/tmqfvzbcqhqf>

# 使い方

## テスト

test_lb.jlがテストプログラム。
例えば、test_lb.jlのテストを実行したいとき、コマンドラインから以下のようにすればよい。

```
julia test_lb.jl
```

他のテストプログラムの実行についても、やり方は同様。



## 実行
以下の回路、  
$G_1:[x_1\ \oplus x_2x_3\ /\ x_1]$  
$G_2:[x_2\ \oplus 1\ /\ x_2]$  
$G_3:[x_3\ \oplus x_1x_2\ /\ x_3]$  
$G_4:[x_1\ \oplus x_3\ /\ x_1]$  
$F = G_1\ \circ G_2\ \circ G_3\ \circ G_4
   = [x_2x_3\ \oplus x_3\ \oplus x_1x_2\ /\ x_1,\ x_2\ \oplus 1\ /\ x_2,\ x_3\ \oplus x_1x_2\ \oplus x_1\ /\ x_3]$
を例として扱う。  

この可逆関数の置換表現は、
$rfunc = [2,7,0,1,3,6,4,5]$  

### ファイルのロード
最初に、"lb.jl"ファイルをインクルード
```
julia> include("lb.jl")
dflint (generic function with 1 method)
```

可逆関数を準備
```
julia> rfunc = [2,7,0,1,3,6,4,5]
8-element Vector{Int64}:
 2
 7
 0
 1
 3
 6
 4
 5
```

### 関数 "rfunc_to_mpbits"
可逆関数の置換表現をPPRM表現に変換。引数は可逆関数の置換表現。
```
julia> mpbits = rfunc_to_mpbits(rfunc)
3-element Vector{BitVector}:
 [0, 1, 0, 0, 1, 0, 1, 0]
 [1, 0, 1, 0, 0, 0, 0, 0]
 [0, 1, 0, 1, 0, 0, 1, 0]
```

### 関数 "sigma_lb"
sigmaの手法に基づき下界を計算。引数は置換もしくはPPRM。
```
julia> sigma_lb(rfunc)
3

julia> sigma_lb(mpbits)
3
```

### 関数 "mpbits_to_svect"
PPRMを積項数に変換。
```
julia> svect = mpbits_to_svect(mpbits)
3-element Vector{Int64}:
 2
 1
 4
```

### 関数 "kappa_tilde"
kappa_tildeの手法に基づき下界を計算。引数はsvect。
```
julia> kappa_tilde(svect)
3
```

### 関数 "kappa_lb"
kappa_lbの手法に基づき下界を計算。引数は置換。
```
julia> kappa_lb(rfunc)
3
```

それぞれの手法で下界の計算をし、出力値3が得られた。これは、例に用いた4ゲート可逆論理回路のゲート数の下界が3であることを意味する。

