The Implant is coded in C++, and cross-compiled from Linux using `x86_64-w64-mingw32-g++.` The compile command looks something like this:
```bash
x86_64-w64-mingw32-g++ <FILES> -s -w -lwininet -lsecur32 -lpsapi -static -mwindows -o <FILE>.exe
```
The compiled Implant doesn't have any useful evasion techniques.

* Sleep is done using WIN32 API `SleepEx` for 10 secs.
* Web Requests to the API are done through the `WinINet` library.
* Strings aren't obfuscated, and Token/ChannelId is easily exposed.
* No Sandbox evasion technique was used.
* So far no shellcode generations.
* Custom Implementation for `GetProcAddress`/`GetModuleHandle` is not used.
* And many more...