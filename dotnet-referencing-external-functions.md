# Using imported functions
[Ploutus AgilisConfigurationUtility.exe](https://github.com/malware-reversing/reversing-snippets/blob/master/dotnet/atm-malware/ploutus/AgilisConfigurationUtility)
1. One of the functions references a "Dispenser.YkjoIvchS.MixAndDispense()" function which I had no idea what it was and had no links in the binary.
2. In the Class, we see that Dispenser.YkjoIvchS refers to KXCashDispenserClass, but this class is not in the file.
3. But actually, in dnSpy we can see the .Net import via the code "using KXCashDispenserLib". This works basically like an import statement.
4. After further digging, I found an older file used by Ploutus as well, a [Interop.KXCashDispenserLib.dll](https://github.com/malware-reversing/reversing-snippets/blob/master/dotnet/atm-malware/ploutus/Interop.KXCashDispenserLib). We see that this file is the one that contains MixAndDispense().

# Using extern functions
[ATM Utility Interop.KXCashDispenserLib.dll](https://github.com/malware-reversing/reversing-snippets/blob/master/dotnet/atm-malware/ploutus/Interop.KXCashDispenserLib)
1. In this class, we see that the MixAndDispense function is a virtual extern function, so there is no implementation of that function in the file.
2. I didn't find where the actual implementation is located at, because it's not in the import (using System etc). However, I'm sure it is implemented elsewhere because I saw some ATM code related to it online. My best bet is the actual implementation is in Guid("E7392B43-7702-11D1-842E-00409503C831") (although it seems more like the Guid of the KXCashDispenserClass itself).