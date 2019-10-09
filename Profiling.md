# Profiling C++ Polylidar

0. `cd examples/cpp`
1. Change makefile to have a `-lprofiler` in the Linker Flags. `make`
2. `LD_PRELOAD=/usr/lib/x86_64-linux-gnu/libprofiler.so CPUPROFILE=polylidar.prof CPUPROFILE_FREQUENCY=1000 ./bin/simple`
3. google-pprof --cum --web ./bin/simple polylidar.prof