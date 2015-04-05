# Summary

`ICurl` is a wrapper for “easy” cURL interface.

# Creation and destruction

To create `ICurl`, call `CurlGet` from Curl.Easy unit.

The object will be auto-destructed, when all links to it disappear.

# Raw things

`property Handle : TCurlHandle;`

Returns cURL handle.

# Set options

    procedure SetOpt(aOption : TCurlOffOption; aData : TCurlOff);
    procedure SetOpt(aOption : TCurlOption; aData : pointer);
    procedure SetOpt(aOption : TCurlIntOption; aData : NativeUInt);
    procedure SetOpt(aOption : TCurlIntOption; aData : boolean);
    procedure SetOpt(aOption : TCurlStringOption; aData : PAnsiChar);
    procedure SetOpt(aOption : TCurlStringOption; aData : RawByteString);
    procedure SetOpt(aOption : TCurlStringOption; aData : UnicodeString);
    procedure SetOpt(aOption : TCurlSlistOption; aData : PCurlSList);
              deprecated 'Use SetXXX instead: SetCustomHeaders, SetResolveList, etc.';
    procedure SetOpt(aOption : TCurlPostOption; aData : PCurlHttpPost);
              deprecated 'Use SetForm or property Form instead.';

The rawmost version. Set an option.

**Warning:** Which options are stored, and which are referenced, read cURL documentation. In 7.40.0 string options are stored, and you may freely reassign them. SList, HttpPost and other objects are referenced and thus they should not disappear until `Perform` ends.

    procedure SetUrl(aData : PAnsiChar/RawByteString/UnicodeString);
    procedure SetCaFile(aData : PAnsiChar/RawByteString/UnicodeString);

…and many-many more with string/bool/int parameters are equivalent to corresponding SetOpt.

    procedure SetCustomHeaders(v : ICurlCustomSList);
    procedure SetPostQuote(v : ICurlCustomSList);

…and some more with `ICurlCustomSList` parameters store the `ICurlCustomSList` inside. If the object is mutable, you are no longer allowed to change it, but can freely reassign the reference, `ICurl` keeps it inside.