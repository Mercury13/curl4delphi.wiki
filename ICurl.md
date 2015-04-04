# Summary

`ICurl` is a wrapper for “easy” cURL interface.

# Creation and destruction

To create `ICurl`, call `CurlGet` from Curl.Easy unit.

The object will be auto-destructed, when all links to it disappear.

# Raw things

`property Handle : TCurlHandle;`

    Returns 