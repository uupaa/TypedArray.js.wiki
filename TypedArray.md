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
