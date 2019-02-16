# Using imported functions
[Ploutus AgilisConfigurationUtility.exe](https://github.com/malware-reversing/reversing-snippets/blob/master/dotnet/atm-malware/ploutus/AgilisConfigurationUtility)
1. One of the functions references a "Dispenser.YkjoIvchS.MixAndDispense()" function which I had no idea what it was and had no links in the binary.
2. In the Class, we see that Dispenser.YkjoIvchS refers to KXCashDispenserClass, but this class is not in the file.
2. But actually, in dnSpy we can see the .Net import via the code "using KXCashDispenserLib". This works basically like an import statement.
3. After further digging, I found an older file used by Ploutus as well, a [Interop.KXCashDispenserLib.dll](https://github.com/malware-reversing/reversing-snippets/blob/master/dotnet/atm-malware/ploutus/Interop.KXCashDispenserLib). We see that this file is the one that contains MixAndDispense().