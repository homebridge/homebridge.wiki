### **_This instructions is for the new Homebridge with Plugin!_**

### **First, you need follow software:**

1 - GIT (https://git-scm.com/download/win)

2 - Visual Studio Community (https://www.visualstudio.com/products/visual-studio-community-vs)

3 - Python 2.7.10 (https://www.python.org/downloads/)

4 - Open SSL 1.0.2 (http://www.heise.de/download/win32-openssl.html)

5 - Nodejs v4.2.2 (https://nodejs.org/en/download/)

6 - Bonjour for Developers (https://developer.apple.com/bonjour/)

7 - getopt.h & getopt.c (http://www.codeproject.com/Articles/157001/Full-getopt-Port-for-Unicode-and-Multibyte-Microso -> Download source - 6.4 KB)

8 - unistd.h (do it yourself -> Source: https://github.com/KhaosT/HAP-NodeJS/issues/113)

8.1 - Create a file named unistd.h

8.2 - Open the file unistd.h with Notepad


8.3* - Copy following text in the file unistd.h
=> Version from Patcher (https://github.com/nfarina/homebridge/wiki/Install-Homebridge-on-Windows:-Old-version-%28without-Plugin%29)
```
#ifndef _UNISTD_H
#define _UNISTD_H 1

/* This file intended to serve as a drop-in replacement for

    unistd.h on Windows
    Please add functionality as neeeded */

#include
#include
#include
#include /* for getpid() and the exec..() family /
#include / for _getcwd() and _chdir() */

#define srandom srand
#define random rand

/* Values for the second argument to access.
These may be OR'd together. /
#define R_OK 4 / Test for read permission. /
#define W_OK 2 / Test for write permission. /
//#define X_OK 1 / execute permission - unsupported in windows/
#define F_OK 0 / Test for existence. */

#define access _access
#define dup2 _dup2
#define execve _execve
#define ftruncate _chsize
#define unlink _unlink
#define fileno _fileno
#define getcwd _getcwd
#define chdir _chdir
#define isatty _isatty
#define lseek _lseek
/* read, write, and close are NOT being #defined here, because while there are file handle specific versions for Windows, they probably don't work for sockets. You

need to look at your app and consider whether to call e.g. closesocket(). */

#define ssize_t int

#define STDIN_FILENO 0
#define STDOUT_FILENO 1
#define STDERR_FILENO 2
/* should be in some equivalent to */
typedef signed __int8 int8_t;
typedef signed __int16 int16_t;
typedef signed __int32 int32_t;
typedef signed __int64 int64_t;
typedef unsigned __int8 uint8_t;
typedef unsigned __int16 uint16_t;
typedef unsigned __int32 uint32_t;
typedef unsigned __int64 uint64_t;

#endif /* unistd.h */
```


8.3* - Or copy following text in the file unistd.h
=> Version from WilliamHF (https://github.com/nfarina/homebridge/issues/402)

```
#ifndef _UNISTD_H
#define _UNISTD_H 1

/* This file intended to serve as a drop-in replacement for

    unistd.h on Windows
    Please add functionality as neeeded */

/* #include
#include
#include
#include */  /* for getpid() and the exec..() family /
#include / for _getcwd() and _chdir() */

#define srandom srand
#define random rand

/* Values for the second argument to access.
These may be OR'd together. /
#define R_OK 4 / Test for read permission. /
#define W_OK 2 / Test for write permission. /
//#define X_OK 1 / execute permission - unsupported in windows/
#define F_OK 0 / Test for existence. */

#define access _access
#define dup2 _dup2
#define execve _execve
#define ftruncate _chsize
#define unlink _unlink
#define fileno _fileno
#define getcwd _getcwd
#define chdir _chdir
#define isatty _isatty
#define lseek _lseek
/* read, write, and close are NOT being #defined here, because while there are file handle specific versions for Windows, they probably don't work for sockets. You

need to look at your app and consider whether to call e.g. closesocket(). */

#define ssize_t int

#define STDIN_FILENO 0
#define STDOUT_FILENO 1
#define STDERR_FILENO 2
/* should be in some equivalent to */
typedef signed __int8 int8_t;
typedef signed __int16 int16_t;
typedef signed __int32 int32_t;
typedef signed __int64 int64_t;
typedef unsigned __int8 uint8_t;
typedef unsigned __int16 uint16_t;
typedef unsigned __int32 uint32_t;
typedef unsigned __int64 uint64_t;

#endif /* unistd.h */
```


8.4 - Save the file unistd.h


### **Install Now with the following order:**

** - The Windows User-Account must have administrator rights!

01 - Visual Studio Community (C:\Program Files (x86)\Microsoft Visual Studio 14.0)

02 - Python 2.7.10 (C:\Python27)

03 - Open SSL (C:\OpenSSL-Win32)

04 - GIT (C:\Program Files (x86)\Git)

05 - Nodejs (C:\Program Files (x86)\nodejs)

06 - Bonjour for Developers (C:\Program Files (x86)\Bonjour SDK)

07 - RESTART Computer

08 - Copy getopt.h, getopt.c and unistd.h to "C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\include\"

09 - You create a system environment variables -> Name: python | value: C:\Python27\python.exe
 (http://www.microsoft.com/resources/documentation/windows/xp/all/proddocs/en-us/sysdm_advancd_environmnt_addchange_variable.mspx?mfr=true)

10 - RESTART Computer


### **Running Homebridge:**

** - The Windows User-Account must have administrator rights!

** - xxx = Your Windows Username (C:\Users\xxx\...)

1 - Start GIT-CMD

2 - _Console command:_ npm install -g homebridge

3 - _Console command:_ npm install -g homebridge-http

4 - Check if folder "C:\Users\xxx\\.homebridge\" exists

4.1 - When folder "C:\Users\xxx\\.homebridge\" not exists you create this over Windows-CMD

4.1.1 - Open Windows-CMD

4.1.2 - CD C:\Users\xxx\

4.1.3 - mkdir .homebridge

5 - Copy "config-sample.json" from "C:\Users\xxx\AppData\Roaming\npm\node_modules\homebridge-http\" to "C:\Users\xxx\\.homebridge\"

5.1 - Rename the "config-sample.json" to "config.json" (C:\Users\xxx\\.homebridge\)

6 - _Console command:_ cd C:\Users\xxx\AppData\Roaming\npm\node_modules\homebridge\bin

7 - _Console command:_ node homebridge

8 - Homebridge runs hopefully :)