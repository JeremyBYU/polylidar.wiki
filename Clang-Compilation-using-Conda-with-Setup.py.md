Clang has some weird issues on my system of missing symbols from libstdc++ when using setup.py python extension module. The error was an undefined symbol referencing this function `std::basic_ostringstream<char, std::char_traits<char>, std::allocator<char> >::basic_ostringstream()`. In the end I traced it back to the setuptools calling the clang linker with these aruguments:

```
clang++ -pthread -shared -B /home/jeremy/miniconda3/envs/polylidar/compiler_compat -L/home/jeremy/miniconda3/envs/polylidar/lib -Wl,-rpath=/home/jeremy/miniconda3/envs/polylidar/lib -Wl,--no-as-needed -Wl,--sysroot=/ build/temp.linux-x86_64-3.6/polylidar/module.o build/temp.linux-x86_64-3.6/polylidar/polylidar.o build/temp.linux-x86_64-3.6/polylidar/delaunator.o build/temp.linux-x86_64-3.6/polylidar/helper.o -o build/lib.linux-x86_64-3.6/polylidar.cpython-36m-x86_64-linux-gnu.so
```

Also:
```
(polylidar) ➜  polylidarv2 git:(cpp-debug) ✗ ldd polylidar.cpython-36m-x86_64-linux-gnu.so              
	linux-vdso.so.1 (0x00007fff13b53000)
	libstdc++.so.6 => /home/jeremy/miniconda3/envs/polylidar/lib/libstdc++.so.6 (0x00007f6413f97000)
	libm.so.6 => /lib/x86_64-linux-gnu/libm.so.6 (0x00007f6413bf9000)
	libgcc_s.so.1 => /home/jeremy/miniconda3/envs/polylidar/lib/libgcc_s.so.1 (0x00007f6414508000)
	libpthread.so.0 => /lib/x86_64-linux-gnu/libpthread.so.0 (0x00007f64139da000)
	libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007f64135e9000)
	/lib64/ld-linux-x86-64.so.2 (0x00007f6414377000)

```

I noticed the rpath and the -L pointing to the conda environment as well as the linking. When investigating symbols I see:


While conda version of libstdc++.so did not have the symbols. Yeah...crazy.
```
nm -D -C -g --defined-only /home/jeremy/miniconda3/envs/polylidar/lib/libstdc++.so | grep "std::basic_ostringstream<char, std::char_traits<char>, std::allocator<char> >::basic_ostringstream()"
``

No symbols. But here on the system path:

```
(polylidar) ➜  polylidarv2 git:(cpp-debug) ✗ nm -D -C -g --defined-only /usr/lib/x86_64-linux-gnu/libstdc++.so.6  | grep "std::basic_ostringstream<char, std::char_traits<char>, std::allocator<char> >::basic_ostringstream()"              
00000000000e0290 W std::basic_ostringstream<char, std::char_traits<char>, std::allocator<char> >::basic_ostringstream()
00000000000e0190 W std::basic_ostringstream<char, std::char_traits<char>, std::allocator<char> >::basic_ostringstream()
```

So I just copied the system one over to the conda environment and it now works.



