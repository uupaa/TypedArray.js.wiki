## Namespace

Spec exists into the WebModule namespace.
see: [publish to global](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global)


## API

- [TypedArray.BIG_ENDIAN](#typedarraybig_endian) - TypedArray の内部表現が BIG_ENDIAN の場合に true になります
- convert host-byte-order to network-byte-order. (to BIG_ENDIAN)
    - [TypedArray.hton2](#typedarrayhton)
    - [TypedArray.hton4](#typedarrayhton)
    - [TypedArray.hton8](#typedarrayhton)
- convert network-byte-order to host-byte-order. (from BIG_ENDIAN)
    - [TypedArray.ntoh2](#typedarrayhton)
    - [TypedArray.ntoh4](#typedarrayhton)
    - [TypedArray.ntoh8](#typedarrayhton)
- expand buffer
    - [TypedArray.expand](#typedarrayexpand) - サイズを2倍にした新しい配列を返します
- read N bytes (big-endian)
    - [TypedArray.read1](#typedarrayread1) - 要素を1つ読み出し、カーソルをその分進めます
    - [TypedArray.read2](#typedarrayread2) - 要素を2つ読み出し、カーソルをその分進めます
    - [TypedArray.read4](#typedarrayread4) - 要素を4つ読み出し、カーソルをその分進めます
- read N bytes (little-endian)
    - [TypedArray.read2LE](#typedarrayread16le) - 要素を2つ読み出し、カーソルをその分進めます
    - [TypedArray.read4LE](#typedarrayread32le) - 要素を4つ読み出し、カーソルをその分進めます
- convert TypedArray to/from String
    - [TypedArray.toString](#typedarraytostring) - TypedArray を文字列に変換します
    - [TypedArray.fromString](#typedarrayfromstring) - 文字列を TypedArray に変換します
- convert TypedArray to/from Blob/URL
    - [TypedArray.toArrayBuffer](#typedarraytoarraybuffer) - URL/BLOB/TypedArray を ArrayBuffer に変換します
- hex dump
    - [TypedArray.dump](#typedarraydump) - 16進ダンプします

## TypedArray.BIG_ENDIAN

TypedArray.BIG_ENDIAN はTypedArray のメモリイメージが BIG_ENDIAN の場合に true になります。LITTLE_ENDIANでは false になります。

一般的なスマートフォンやPCデバイスは false になります。

Uint[n]Array や Int[n]Array, Float[n]Array などの TypedArray型 に格納したデータはエンディアンの影響を受けます。

```js
TypedArray.BIG_ENDIAN // -> false
```

## TypedArray.hton[n]
## TypedArray.ntoh[n]

- TypedArray.hton2(**source**:TypedArray|Array):Array は **source** の先頭から要素を2つ読み込み、ホストバイトオーダーからBIG_ENDIAN に変換した新しい配列を返します
    - hton4 は **source** の先頭から要素を4つ読み込み変換します
    - hton8 は **source** の先頭から要素を8つ読み込み変換します
- TypedArray.ntoh2(**source**:TypedArray|Array):Array は **source** の先頭から要素を2つ読み込み、BIG_ENDIANからホストバイトオーダーに変換します
    - ntoh32 は **source** の先頭から要素を4つ読み込み変換します
    - ntoh64 は **source** の先頭から要素を8つ読み込み変換します

```js
TypedArray.hton2([A, B]) // -> [B, A]
TypedArray.ntoh2([B, A]) // -> [A, B]

TypedArray.hton4([A, B, C, D]) // -> [D, C, B, A]
TypedArray.ntoh4([D, C, B, A]) // -> [A, B, C, D]

TypedArray.hton8([A, B, C, D, E, F, G, H]) // -> [H, G, F, E, D, C, B, A]
TypedArray.ntoh8([H, G, F, E, D, C, A, B]) // -> [A, B, C, D, E, F, G, H]
```

## TypedArray.expand

TypedArray.expand(**source**:TypedArray):TypedArray は、**source** の2倍の長さを持つ新しい TypedArray を作成し、そこに source の内容をコピーして返します。

```js
var a = new Uint8Array([1,2,3]);
var b = TypedArray.expand(a);
b[0]      // -> 1
b[1]      // -> 2
b[2]      // -> 3
b.length  // -> 6
```

## TypedArray.read[n]
## TypedArray.read[n]LE

TypedArray.read1(**view**:Object):UINT32 は、**view.source** の **view.cursor**の位置から要素を1つ読み込み値を返します。**view.cursor** を1つ進めます。

- TypedArray.read2(**view**:Object):UINT32 は 要素を2つ読み込み BIG_ENDIAN に変換した値を返します。**view.cursor** を2つ進めます。
- TypedArray.read4(**view**:Object):UINT32 は 要素を4つ読み込み BIG_ENDIAN に変換した値を返します。**view.cursor** を4つ進めます。
- TypedArray.read2LE(**view**:Object):UINT32 は 要素を2つ読み込み LITTLE_ENDIAN に変換した値を返します。**view.cursor** を2つ進めます。
- TypedArray.read4LE(**view**:Object):UINT32 は 要素を4つ読み込み LITTLE_ENDIAN に変換した値を返します。**view.cursor** を4つ進めます。

## TypedArray.toString

TypedArray.toString(**source**:TypedArray|Array = null):BinaryString は **source** を BinaryString に変換します。

```js
var source = new Uint8Array(32);
var string = TypedArray.toString(source);               // encode
var u8     = TypedArray.fromString(string, Uint8Array); // decode
```

## TypedArray.fromString

TypedArray.fromString(**source**:BinaryString, **type**:Function = Uint8Array):TypedArray は **source** を **type** で指定した TypedArray に変換します。

## TypedArray.toArrayBuffer

TypedArray.toArrayBuffer(**source**:BlobURLString|URLString|Blob|File|TypedArray|ArrayBuffer, **callback**:Function, **errorback**:Function = null):void は **source** を ArrayBuffer に変換します。  
変換成功で **callback** を呼び、失敗で **errorback** を呼びます。

**callback** は **callback**(result:ArrayBuffer, source:Any):void の形でコールバックします。source は toArrayBuffer の引数がそのまま渡されます。

**errorback** は **errorback**(error:Error, source:Any):void の形でコールバックします。


```js
TypedArray.toArrayBuffer("http://example.com/404.png", function(buffer) {
    ...
});
```


## TypedArray.dump

TypedArray.dump(**source**:TypedArray|Array, **begin**:UINT32 = 0, **end**:UINT32 = source.length, **radix**:UINT8 = 16, **markup**:Array|Function|Object = null):void は、 **source** を console.log に HEX DUMP します。

- **source** の型(1byte, 2byte, 4byte)によって、ダンプ幅も変化します
- **source** がArray の場合は 1byte の数値としてダンプします
- **source** が 1byte型(Unit8Array)の場合は、右側に ASCII code を表示します


```js
TypedArray.dump( TypedArray.fromString("あいうえお", Uint32Array) );

> ADDR          0        1        2        3
> ------ -------- -------- -------- --------
> 000000 00003042 00003044 00003046 00003048
> 000004 0000304a
```

```js
TypedArray.dump( TypedArray.fromString("あいうえお", Uint16Array) );

> ADDR      0    1    2    3    4    5    6    7
> ------ ---- ---- ---- ---- ---- ---- ---- ----
> 000000 3042 3044 3046 3048 304a
```

```js
TypedArray.dump( TypedArray.fromString("あいうえお", Uint8Array));

> ADDR    0  1  2  3  4  5  6  7  8  9  A  B  C  D  E  F
> ------ -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
> 000000 42 44 46 48 4a
```

**radix** には 16, 10, 2 の何れかの値を指定できます。  
10 や 2 を指定すると、16進数の値の隣に `(10進数)` や `(2進数)` の値を併記します。

```js
TypedArray.dump(source, 0, 0, 16);

> ADDR    0  1  2  3  4  5  6  7  8  9  A  B  C  D  E  F
> ------ -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
> 000000 00 00 00 20 66 74 79 70 69 73 6f 6d 00 00 02 00 ･･･ ftypisom････
> 000010 69 73 6f 6d 69 73 6f 32 61 76 63 31 6d 70 34 31 isomiso2avc1mp41

TypedArray.dump(source, 0, 0, 10);

> ADDR         0       1       2       3       4       5       6       7
> ------ ------- ------- ------- ------- ------- ------- ------- -------
> 000000 ea(234) e6(230) aa(170) b0(176) 5e( 94) 46( 70) 43( 67) 2c( 44)
> 000008 58( 88) 69(105) d4(212) 25( 37) f0(240) e9(233) 74(116) d5(213)

TypedArray.dump(source, 0, 0, 2);

> ADDR              0            1            2            3            4            5            6            7
> ------ ------------ ------------ ------------ ------------ ------------ ------------ ------------ ------------
> 000000 ea(11101010) e6(11100110) aa(10101010) b0(10110000) 5e(01011110) 46(01000110) 43(01000011) 2c(00101100)
> 000008 58(01011000) 69(01101001) d4(11010100) 25(00100101) f0(11110000) e9(11101001) 74(01110100) d5(11010101)
```

**markup** には Array, Function, Object を指定できます。

- `[1,2,3]` のように Array で値を指定すると、指定された値が赤で着色されます
- `{ min: 0, max: 0x16 }` のように Object で範囲を指定すると、指定された範囲の色が赤で着色されます
- `{ 0xff: "blue", 0xfe: "green" } のように Object で値を指定すると、指定された値を指定された色で着色します
    - `{ 0xff: "blue", min: 0, max: 0x16 }` のように混在もできます
- Function を指定すると markup(index:UINT32, num:UINT32):CSSStyleTextString の形でコールバックします
    - 文字列を返すとそれをCSSのスタイル文字列(cssText)として適用します。着色などができます
    - 空文字列を返すと何もしません

```js
var source = new Uint8Array(...);
var markup = { 3: "blue", 234: "red", 18858: "green", 0x00b0: "green" };

TypedArray.dump(source, 0, 0, 16, markup);
```

![](https://gyazo.com/674e1d47e77fafa35d4fe5e3435078bc.png)

### より複雑な例

```js
function testTypedArray_dumpMarkup(test, pass, miss) {
    var src8  = _makeRndomValue(60).map(function(v) { return v & 0xff });
    var src16 = _makeRndomValue(60).map(function(v) { return v & 0xffff });
    var src32 = _makeRndomValue(60).map(function(v) { return v & 0xffffffff });
    var markupObject = { min: 0x00, max: 0x80, 0xea: "blue", 0xe6: "green" };
    var markupArray = [0x45ea, 0x16e6];
    var markupFunction = function(index, num, markup) {
        var rand = (Math.random() * 10) | 0;
        switch (rand) {
        case 0: return "color:black";
        case 1: return "color:red";
        case 2: return "color:blue";
        case 3: return "color:green";
        case 4: return "color:navy";
        case 5: return "color:lime";
        case 6: return "color:pink";
        case 7: return "color:tomato";
        case 8: return "color:skyblue";
        case 9: return "color:gold";
        }
        return "white";
    };

    TypedArray.dump(new Uint8Array(src8),    0, 0, 16, markupObject);
    TypedArray.dump(new Uint16Array(src16),  0, 0, 16, markupArray);
    TypedArray.dump(new Uint32Array(src32),  0, 0, 16, markupFunction);

    test.done(pass());
}
```

![](https://gyazo.com/5b9a0d1f05c79a1bbc8866a170159dff.png)

色文字列は、"red" や "blue" とする他にも、"red;text-decoration:underline" とすることで色以外のスタイルも指定が可能です。参考にしてください


