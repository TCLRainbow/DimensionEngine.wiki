# Optimizaion approach
This page explains how we define the "Recommended/Minimum System specs" for Dimension Engine.

As a base design, we set market share of 50% as `Optimization(Recommended) target` and 75% as `Minimum(Required) target` unless otherwise specified.
## CPU
## Microarchitecture
The microarchitecture is set to tune instructions.  
We get CPU share by [UserBenchmark](https://cpu.userbenchmark.com/), then group each CPU by their microarchitectures **under [GCC march](https://gcc.gnu.org/onlinedocs/gcc/x86-Options.html#index-march-13)**.  
The compiled chart can be found on [Google Sheet](https://docs.google.com/spreadsheets/d/1eWoOe6YO77LUYX_IyNuPSX3QR6wA9SH40AAp-IJOcSU/edit?usp=sharing)
* Recommended  
  The most popular microarchitecture.
* Minimum  
  Pick the oldest microarchitecture within 75% by all the manufacturers, and select the one with highest share.