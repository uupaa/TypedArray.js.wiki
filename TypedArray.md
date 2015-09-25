## Namespace

Spec exists into the WebModule namespace.
see: [publish to global](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global)


## API

- [TypedArray.BIG_ENDIAN](#typedarraybig_endian) - TypedArray の内部表現が BIG_ENDIAN の場合に true になります
- convert host byte order to network byte order. ( BIG/LITTLE_ENDIAN -> BIG_ENDIAN )
    - [TypedArray.hton16](#typedarrayhton16) - TypedArray.hton16(**source**:Uint8Array|Array):Array
    - [TypedArray.hton32](#typedarrayhton32) - TypedArray.hton32(**source**:Uint8Array|Array):Array
    - [TypedArray.hton64](#typedarrayhton64) - TypedArray.hton64(**source**:Uint8Array|Array):Array
- convert network byte order to host byte order. ( BIG_ENDIAN -> BIG/LITTLE_ENDIAN )
    - [TypedArray.ntoh16](#typedarrayhton16) - TypedArray.ntoh16(**source**:Uint8Array|Array):Array
    - [TypedArray.ntoh32](#typedarrayhton32) - TypedArray.ntoh32(**source**:Uint8Array|Array):Array
    - [TypedArray.ntoh64](#typedarrayhton64) - TypedArray.ntoh64(**source**:Uint8Array|Array):Array
- expand buffer
    - [TypedArray.expand](#typedarrayexpand) - TypedArray.expand(**source**:Uint8Array):Uint8Array
- convert TypedArray to/from String
    - [TypedArray.toString](#typedarraytostring) - TypedArray.toString(**source**:TypedArray|Array = null):BinaryString
    - [TypedArray.fromString](#typedarrayfromstring) - TypedArray.fromString(**source**:BinaryString, **type**:Function = Uint8Array):TypedArray
- convert TypedArray to/from Blob/URL
    - [TypedArray.toArrayBuffer](#typedarraytoarraybuffer) - TypedArray.toArrayBuffer(**source**:BlobURLString|URLString|Blob|File|TypedArray|ArrayBuffer, **callback**:Function, **errorback**:Function = null):void
- hex dump
    - [TypedArray.hexDump](#typedarrayhexdump) - TypedArray.hexDump(**source**:TypedArray|Array, **begin**:UINT32 = 0, **end**:UINT32 = source.length):void

## TypedArray.BIG_ENDIAN

## TypedArray.hton16
## TypedArray.ntoh16
## TypedArray.hton32
## TypedArray.ntoh32
## TypedArray.hton64
## TypedArray.ntoh64

- TypedArray.BIG_ENDIAN はBIG_ENDIANで動作している場合に true になります。LITTLE_ENDIANでは false になります。
    - LITTLE_ENDIANな ARM Device や Intel CPU (x86, x64) においてはこの値は false になります。一般的なスマートフォンやPCデバイスでは false です。
- TypedArray.hton16(**source**:Uint8Array|Array):Array は **source** の先頭 2 byte を読み込み、バイトオーダーをネットワークバイトオーダー(BIG_ENDIAN)に変換した新しい配列を返します。  
    - hton32 は **source** の先頭 4 byte を読み込み変換します
    - hton64 は **source** の先頭 8 byte を読み込み変換します
- TypedArray.ntoh16(**source**:Uint8Array|Array):Array は **source** の先頭 2 byte を読み込み、バイトオーダーをホストバイトオーダーに変換した新しい配列を返します。ARM, x86 や x64 においてはLITTLE_ENDIANに変換します。
    - ntoh32 は **source** の先頭 4 byte を読み込み変換します
    - ntoh64 は **source** の先頭 8 byte を読み込み変換します

```js
TypedArray.BIG_ENDIAN     // -> false

TypedArray.hton16([A, B]) // -> [B, A]
TypedArray.ntoh16([B, A]) // -> [A, B]

TypedArray.hton32([A, B, C, D]) // -> [D, C, B, A]
TypedArray.ntoh32([D, C, B, A]) // -> [A, B, C, D]

TypedArray.hton64([A, B, C, D, E, F, G, H]) // -> [H, G, F, E, D, C, B, A]
TypedArray.ntoh64([H, G, F, E, D, C, A, B]) // -> [A, B, C, D, E, F, G, H]
```

## TypedArray.expand

TypedArray.expand(**source**:Uint8Array):Uint8Array は、**source** の2倍の長さを持つ、新しい Uint8Array を作成し、source の内容をコピーします。そして新しい Uint8Array を返します。

```js
var a = new Uint8Array([1,2,3]);
var b = TypedArray.expand(a);
b[0]      // -> 1
b[1]      // -> 2
b[2]      // -> 3
b.length  // -> 6
```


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


## TypedArray.hexDump

TypedArray.hexDump(**source**:TypedArray|Array, **begin**:UINT32 = 0, **end**:UINT32 = source.length):void は、TypedArray を console.log に HEX DUMP します。

TypedArray のワード幅(1byte, 2byte, 4byte)によって、ダンプ幅も変化します。  
source に Array を指定した場合は 下位1byte をダンプします。


`TypedArray.hexDump( TypedArray.fromString("あいうえお", Uint32Array) );`

```
ADRESS        0        1        2        3
------ -------- -------- -------- --------
000000 00003042 00003044 00003046 00003048
000004 0000304a
```

`TypedArray.hexDump( TypedArray.fromString("あいうえお", Uint16Array) );`

```
ADRESS    0    1    2    3    4    5    6    7
------ ---- ---- ---- ---- ---- ---- ---- ----
000000 3042 3044 3046 3048 304a
```

`TypedArray.hexDump( TypedArray.fromString("あいうえお", Uint8Array));`

```
ADRESS  0  1  2  3  4  5  6  7  8  9  A  B  C  D  E  F
------ -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
000000 42 44 46 48 4a
```

