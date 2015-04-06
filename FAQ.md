# About

**How was curl4delphi created?**

Curl4delphi was created for one private project that coped with a REST service. “Too clever” Indy “managed” to fail without apparent reason, so `curl.exe` became a temporary solution. In a weekend I wrote a wrapper for libcurl that later evolved into curl4delphi.

# Streams

**Why does `ICurl.Clone` keep input/output/header streams in such a state?**

Because streams are one-per-object. You should anyway recreate and replace everything that contains streams. **Warning**: including `ICurlForm` with file uploads — as [[cURL does not support Unicode|Unicode support]], I’m forced to emulate it via `TFileStream`.

**But `cacert.pem` can be at Unicode path…**

A dependent library, OpenSSL, supports Unicode. cURL itself does not.

# Localization

**Why don’t you localize `ICurlForm` errors?**

Because they are programming overlooks, not programmer-independent runtime problems.