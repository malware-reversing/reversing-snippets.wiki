[igfx.exe curl_setopt](https://github.com/malware-reversing/reversing-snippets/blob/master/c/lazarus/proxy/fastcash%20curl_setopt)
1. When we look at this function, we see calls to 0x140008e10 constantly with different arguments.
2. Looking at the functions in IDA, we see that 0x140008e10 is below a bunch of color-code functions recognized by IDA. One possible reason for this is that the function is a function from an embedded external library. But the question is what library and what function?
3. We see calls sub_140008e10(v5, 10002i64, v3), sub_140008e10(v6, 78i64, 10i64), etc. Notice that the second argument is the one which seems to always be different. We see hardcoded values 10002, 78, 44, 141, 10004, 59, 69, 10006, 111 for the second argument.
4. One library we know which is embedded is libcurl, and the easiest way to see this is from the strings.
5. A google search of "libcurl 10002, 78, 44, 141, 10004, 59, 69, 10006, 111" reveals that those numbers are curl option values and the function to set those options are either curl_setopt or curl_easy_setopt.
6. Since we know the function, we know that the corresponding library is the libcurl library.