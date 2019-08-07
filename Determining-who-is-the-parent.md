ssMUIDLL.dll is sideloaded by RunHelp.exe
1. A "usual" method of determining who is the parent is to find out the parent EXE name, and if the parent EXE is something like rundll32.exe, then the malware aborts immediately/eventually.
2. Instead, another trick is to perform GetModuleHandle(0), and then check a certain byte(s) to see if that byte(s) matches the byte that is supposed to be in the parent executabe.
3. For example, a ssMUIDLL.dll performs x = GetModuleHandle(0) and then checks for x+0x1E9E==0x8B and x+0x1E9F==0xF0.