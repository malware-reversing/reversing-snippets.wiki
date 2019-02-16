# 146a61205c3eebf248ba2e808246315fab5fe1d1c57759bf2475ee7be6c0dc2d - DLL memory dump of Elise malware

Hex Editor
Offset 00010EE0: "\0\0Evil.dll\0EvilEntry"

This refers to the original name created by the author and the original function name.

## Using CFF Explorer
Export Directory > Click on Function Name EvilEntry > See Name Ordinal = 0x00010ee0

## PE Bear
Exports > Name = Evil.dll

## PPEE
DIRECTORY_ENTRY_EXPORT > Dll Name = Evil.dll