# 동적 라이브러리 In Linux

* 프로그램이 만일 동적 라이브러리를 사용한다면  
    * 프로그램이 실행될 때(메모리에 올라갈 때) 그 동적 라이브러리를 찾아야 한다.  
    * "어디서" 찾을지에 대한 `path` 정보는 환경변수인 `LD_LIBRARY_PATH`에 저장되어 있다.  
    * 혹은 시스템 설정 파일(`/etc/ld.so.conf`)에 동적 라이브러리가 저장된 디렉토리 경로가 저장된다.  
    * 로더(**ld.so**)는 이 두 가지 정보를 활용해서 동적 라이브러리를 찾는다.  


<br/>

### ldconfig 명령어  
* `/etc/ld.so.conf` 설정된 동적 라이브러리 정보를 `/etc/ld.so.cache` 파일로 만들어 준다.  
    * 로더는 **ld.so.cache 정보를 기반**으로 보다 빠르게 라이브러리를 찾아 낼 수가 있다.  
* **`/etc/ld.so.conf` 설정을 변경하면 반드시 ldconfig 명령을 수행하여 cache를 갱신해야 한다.**  

<br/>

### ldd 명령어  
* 실행파일에 대한 동적 라이브러리 의존성을 확인해준다.  
```
$ ldd python
        linux-vdso.so.1 =>  (0x00007ffee030a000)
        libpython2.7.so.1.0 => /usr/local/lib/libpython2.7.so.1.0 (0x00007fdbc1cb2000)
        libpthread.so.0 => /lib64/libpthread.so.0 (0x00007fdbc1a95000)
        libdl.so.2 => /lib64/libdl.so.2 (0x00007fdbc1891000)
        libutil.so.1 => /lib64/libutil.so.1 (0x00007fdbc168e000)
        libm.so.6 => /lib64/libm.so.6 (0x00007fdbc140a000)
        libc.so.6 => /lib64/libc.so.6 (0x00007fdbc1076000)
        /lib64/ld-linux-x86-64.so.2 (0x00007fdbc20a7000)
```

<br/>

### shared library 간단 설명  
* 명명 규칙 : `lib`으로 시작하고 `.so`로 끝난다.  
    * 예) abcd라는 shared library가 있다면 `libabcd.so`  

>you install it in one of a few special directories and then run the program ldconfig(8). ldconfig examines the existing files and creates the sonames as symbolic links to the real names, as well as setting up the cache file /etc/ld.so.cache (described in a moment).


* RHEL 계통 리눅스는 `/usr/local/lib` 경로를 디폴트로 추가해두지 않는다.  
>One complication is that Red Hat-derived systems don't include /usr/local/lib by default in their search for libraries; see the discussion below about /etc/ld.so.conf. 

* `/lib/ld-linux.so.X` -> `/lib/ld-X.so` : 이것이 로더이고, 모든 실행파일이 시작되면 이 로더를 시작시켜서, 이것이 shared library를 찾고 로딩해준다.  
>On GNU glibc-based systems, including all Linux systems, starting up an ELF binary executable automatically causes the program loader to be loaded and run. On Linux systems, this loader is named /lib/ld-linux.so.X (where X is a version number). This loader, in turn, finds and loads all other shared libraries used by the program.

* `/etc/ld.so.conf` 파일 : 위의 로더가 shared library 찾는데 사용하는 경로 모음 파일이다.  
>The list of directories to be searched is stored in the file /etc/ld.so.conf. Many Red Hat-derived distributions don't normally include /usr/local/lib in the file /etc/ld.so.conf. I consider this a bug, and adding /usr/local/lib to /etc/ld.so.conf is a common ``fix'' required to run many programs on Red Hat-derived systems.

* 매번 프로그램 시작마다 모든 디렉토리 탐사하면서 shared library 찾는 것은 비효율적이기, `/etc/ld.so.cache` 라는 캐시 파일을 생성하여 로더는 참조한다.  
* **ldconfig** 명령어는 `/etc/ld.so.conf`파일을 읽어서 `/etc/ld.so.cache`파일을 업데이트한다.  
    * On start-up, then, the dynamic loader actually uses the file /etc/ld.so.cache and then loads the libraries it needs.
> Searching all of these directories at program start-up would be grossly inefficient, so a caching arrangement is actually used. The program ldconfig(8) by default reads in the file /etc/ld.so.conf, sets up the appropriate symbolic links in the dynamic link directories (so they'll follow the standard conventions), and then writes a cache to /etc/ld.so.cache that's then used by other programs. This greatly speeds up access to libraries. The implication is that ldconfig must be run whenever a DLL is added, when a DLL is removed, or when the set of DLL directories changes; running ldconfig is often one of the steps performed by package managers when installing a library. On start-up, then, the dynamic loader actually uses the file /etc/ld.so.cache and then loads the libraries it needs.


<br/>

### LD_LIBRARY_PATH
* 여러 환경변수는 위의 과정을 제어할 수 있고, 위의 과정을 덮을 수도 있다.  
>Various environment variables can control this process, and there are environment variables that permit you to override this process.

* 임시적으로 특정 실행 시, 로드할 shared library를 바꿀 수 있다.  
>You can temporarily substitute a different library for this particular execution. In Linux, the environment variable LD_LIBRARY_PATH is a colon-separated set of directories where libraries should be searched for first, before the standard set of directories; this is useful when debugging a new library or using a nonstandard library for special purposes. 

* 이 환경변수 세팅은 권장되는 방식은 아니다. 그러나 차선책없으면 써라.   
>LD_LIBRARY_PATH is handy for development and testing, but shouldn't be modified by an installation process for normal use by normal users; see ``Why LD_LIBRARY_PATH is Bad'' at http://www.visi.com/~barr/ldpath.html for an explanation of why. But it's still useful for development or testing, and for working around problems that can't be worked around otherwise. 

<br/>

### ld.so 동작 순서   
* 참고 : https://linux.die.net/man/8/ld.so

1. LD_LIBRARY_PATH
> Using the environment variable LD_LIBRARY_PATH. Except if the executable is a set-user-ID/set-group-ID binary, in which case it is ignored.  
2. etc/ld.so.cache  
>From the cache file /etc/ld.so.cache, which contains a compiled list of candidate libraries previously found in the augmented library path. If, however, the binary was linked with the -z nodeflib linker option, libraries in the default library paths are skipped. Libraries installed in hardware capability directories (see below) are preferred to other libraries.
3. /lib & /usr/lib  
>In the default path /lib, and then /usr/lib. If the binary was linked with the -z nodeflib linker option, this step is skipped.
* https://tldp.org/HOWTO/Program-Library-HOWTO/shared-libraries.html