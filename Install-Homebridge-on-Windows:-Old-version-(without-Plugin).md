### **_This instructions is for the old Homebridge without Plugin!_**

### **_Updated: 27 November 2015_**

### **First, you need follow software:**

1 - GIT (https://git-scm.com/download/win)

2 - Visual Studio Community (https://www.visualstudio.com/products/visual-studio-community-vs)

3 - Python 2.7.10 (https://www.python.org/downloads/)

4 - Open SSL 1.0.2 (http://www.heise.de/download/win32-openssl.html)

5 - Nodejs v4.2.1 (https://nodejs.org/en/download/)

6 - Bonjour for Developers (https://developer.apple.com/bonjour/)

7 - getopt.h & getopt.c (http://www.codeproject.com/Articles/157001/Full-getopt-Port-for-Unicode-and-Multibyte-Microso => Download source - 6.4 KB)

8 - unistd.h (do it yourself => Source: https://github.com/KhaosT/HAP-NodeJS/issues/113)

8.1 - Create a file named unistd.h

8.2 - Open the file unistd.h with Notepad

8.3* - Copy following text in the file unistd.h
=> Version of Patcher (https://github.com/KhaosT/HAP-NodeJS/issues/113)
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
=> Version of WilliamHF (https://github.com/nfarina/homebridge/issues/402)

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

08 - Copy getopt.h, getopt.c and unistd.h to C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\include\

09 - You create a system environment variables -> Name: python | value: C:\Python27\python.exe
 (https://www.microsoft.com/resources/documentation/windows/xp/all/proddocs/en-us/sysdm_advancd_environmnt_addchange_variable.mspx?mfr=true)

10 - RESTART Computer


### **Running Homebridge:**

** - The Windows User-Account must have administrator rights!

** - xxx = Your Windows Username (C:\Users\xxx\...)

1 - Start GIT-CMD

2 - _Console command:_ git clone https://github.com/nfarina/homebridge.git

2* - The last old Version: https://github.com/nfarina/homebridge/tree/eda8e91d0f37c0c319c6b0481e300e61fb1a38d1

3 - Edit the package.json (C:\Users\xxx\homebridge\package.json)

3.1 - My package.json file:

```
{
  "name": "homebridge",
  "description": "HomeKit support for the impatient",
  "version": "0.1.1",
  "scripts": {
    "start": "DEBUG=* node app.js || true"
  },
  "repository": {
    "type": "git",
    "url": "git://github.com/nfarina/homebridge.git"
  },
  "license": "ISC",
  "dependencies": {
    "color": "0.10.x",
    "hap-nodejs": "git+https://github.com/KhaosT/HAP-NodeJS#4650e771f356a220868d873d16564a6be6603ff7",
    "mdns": "^2.2.4",
    "node-persist": "0.0.x",
    "q": "1.4.x",
    "request": "2.49.x",
    "xml2js": "0.4.x",
    "xmldoc": "0.1.x",
    "debug": "^2.2.0"
  }
}
```

4 - Copy config-sample.json to config.json (C:\Users\xxx\homebridge\)

4.1 - Edit config.json (C:\Users\xxx\homebridge\config.json)

4.2 - My config.json file:

```
{
    "bridge": {
        "name": "Homebridge",
        "username": "CC:22:3D:E3:CE:30",
        "port": 51826,
        "pin": "031-45-154"
    },
    
    "description": "This is an example configuration file with all supported devices. You can use this as a template for creating your own configuration file 

containing devices you actually own.",

    "platforms": [
    ],

    "accessories": [
        {
            "accessory": "Http",
            "name": "Test Lampe 1",
            "on_url": "http://10.0.0.215:3030/devices/23222/on",
            "off_url": "http://10.0.0.215:3030/devices/23222/off",
            "brightness_url": "http://10.0.0.215:3030/devices/23222/brightness/%b",
            "http_method": "GET"
        },
        {
            "accessory": "Http",
            "name": "Test Lampe 2",
            "on_url": "http://10.0.0.215:3030/devices/23223/on",
            "off_url": "http://10.0.0.215:3030/devices/23223/off",
            "brightness_url": "http://10.0.0.215:3030/devices/23223/brightness/%b",
            "http_method": "POST"
        }
    ]
}
```
5 - _Console command:_ cd homebridge

6 - _Console command:_ npm install

7 - _Console command:_ node app

8 - Homebridge runs hopefully :)