# Summary

`ICurl` is a wrapper for “easy” cURL interface.

# Creation and destruction

To create `ICurl`, call `CurlGet` from Curl.Easy unit.

The object will be auto-destructed, when all links to it disappear.

# Raw things

`property Handle : TCurlHandle;`

Returns cURL handle.

# Set options

    procedure SetOpt(aOption : TCurlOffOption; aData : TCurlOff);  overload;
    procedure SetOpt(aOption : TCurlOption; aData : pointer);  overload;
    procedure SetOpt(aOption : TCurlIntOption; aData : NativeUInt);  overload;
    procedure SetOpt(aOption : TCurlIntOption; aData : boolean);  overload;
    procedure SetOpt(aOption : TCurlStringOption; aData : PAnsiChar);  overload;
    procedure SetOpt(aOption : TCurlStringOption; aData : RawByteString);  overload;
    procedure SetOpt(aOption : TCurlStringOption; aData : UnicodeString);  overload;
    procedure SetOpt(aOption : TCurlSlistOption; aData : PCurlSList);  overload;
              deprecated 'Use SetXXX instead: SetCustomHeaders, SetResolveList, etc.';
    procedure SetOpt(aOption : TCurlPostOption; aData : PCurlHttpPost);  overload;
              deprecated 'Use SetForm or property Form instead.';

Set an option.

**Warning:** String options are stored, and you may freely reassign them. SList, HttpPost and other objects are not stored, the you should store them for yourself.

    procedure SetUrl(aData : PAnsiChar/RawByteString/UnicodeString);
    procedure SetCaFile(aData : PAnsiChar/RawByteString/UnicodeString);

…and many-many more with string/bool/int parameters are equivalent to corresponding SetOpt.

    procedure SetCustomHeaders(v : ICurlCustomSList);
    procedure SetPostQuote(v : ICurlCustomSList);

…and some more with `ICurlCustomSList` parameters store the `ICurlCustomSList` inside. If the object is mutable, you are no longer allowed to change it, but can freely reassign the reference, `ICurl` keeps it inside.