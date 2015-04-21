
## API

```js
var TypedArray = {
    "BIG_ENDIAN":   BIG_ENDIAN,

    // hton (convert host to network byte order)
    "hton16":       hton16,         // TypedArray.hton16(source:Uint8Array|Array):Array
    "hton32":       hton32,         // TypedArray.hton32(source:Uint8Array|Array):Array
    "hton64":       hton64,         // TypedArray.hton64(source:Uint8Array|Array):Array

    // ntoh (convert network to host byte order)
    "ntoh16":       hton16,         // TypedArray.ntoh16(source:Uint8Array|Array):Array
    "ntoh32":       hton32,         // TypedArray.ntoh32(source:Uint8Array|Array):Array
    "ntoh64":       hton64,         // TypedArray.ntoh64(source:Uint8Array|Array):Array

    // convert TypedArray to/from String
    "toString":     toString,       // TypedArray.toString(source:TypedArray|Array = null):BinaryString
    "fromString":   fromString,     // TypedArray.fromString(source:BinaryString, type:Function = Uint8Array):TypedArray

    // convert TypedArray to/from Blob/URL
    "toArrayBuffer":toArrayBuffer,  // TypedArray.toArrayBuffer(source:BlobURLString|URLString|Blob|File|TypedArray|ArrayBuffer,
                                    //                          callback:Function, errorback:Function = null):void
    // debug
    "hexDump":      hexDump,        // TypedArray.hexDump(source:TypedArray|Array):void
};
```

## TypedArray.hton16
## TypedArray.hton32
## TypedArray.hton64

TypedArray.hton16(source:Uint8Array|Array):Array は、配列の先頭2byte を読み込み、ホストバイトオーダーをネットワークバイトオーダーに変換した配列を返します。  
TypedArray.hton32 は配列の先頭4byte を読み込み変換します。  
TypedArray.hton64 は配列の先頭8byte を読み込み変換します。

```
TypedArray.hton16( new Uint8Array([1,2]) );      // [2, 1]
```

## TypedArray.ntoh16
## TypedArray.ntoh32
## TypedArray.ntoh64

TypedArray.ntoh16(source:Uint8Array|Array):Array は、配列の先頭2byte を読み込み、ネットワークバイトオーダーをホストバイトオーダーに変換した配列を返します。  
TypedArray.ntoh32 は配列の先頭4byte を読み込み変換します。  
TypedArray.ntoh64 は配列の先頭8byte を読み込み変換します。

```
TypedArray.ntoh16( new Uint8Array([1,2]) );      // [2, 1]
```



## TypedArray.toString

TypedArray.toString(source:TypedArray|Array = null):BinaryString は source を BinaryString に変換します。  

```js
var source = new Uint8Array(32);
var string = TypedArray.toString(source);               // encode
var u8     = TypedArray.fromString(string, Uint8Array); // decode
```

## TypedArray.fromString

TypedArray.fromString(source:BinaryString, type:Function = Uint8Array):TypedArray は BinaryString を TypedArray に変換します。

## TypedArray.toArrayBuffer

TypedArray.toArrayBuffer(source:BlobURLString|URLString|Blob|File|TypedArray|ArrayBuffer, callback:Function, errorback:Function = null):void は source を ArrayBuffer に変換します。  
変換成功で callback を呼び、失敗で errorback を呼びます。

callback は callback(result:ArrayBuffer, source:Any):void の形でコールバックします。source は toArrayBuffer の引数がそのまま渡されます。

errorback は errorback(err:Error, source:Any):void の形でコールバックします。


```js
TypedArray.toArrayBuffer("http://example.com/404.png", function(buffer) {
    ...
});
```


## TypedArray.hexDump

TypedArray.hexDump(source:TypedArray|Array):void は、TypedArray を console.log に HEX DUMP します。

TypedArray のワード幅(1byte, 2byte, 4byte)によって、ダンプ幅も変化します。  
source に Array を指定した場合は 下位1byte をダンプします。


`TypedArray.hexDump( TypedArray.fromString("あいうえお", Uint32Array) );`

```
ADRESS  0 1 2 3  4 5 6 7  8 9 A B  C D E F
------ -------- -------- -------- --------
000000 00003042 00003044 00003046 00003048
000004 0000304a
```

`TypedArray.hexDump( TypedArray.fromString("あいうえお", Uint16Array) );`

```
ADRESS  0 1 2 3  4 5 6 7  8 9 A B  C D E F
------ -------- -------- -------- --------
000000 30423044 30463048 304a
```

`TypedArray.hexDump( TypedArray.fromString("あいうえお", Uint8Array));`

```
ADRESS  0 1 2 3  4 5 6 7  8 9 A B  C D E F
------ -------- -------- -------- --------
000000 42444648 4a
```




