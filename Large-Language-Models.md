
[Word counter](https://www.grammarly.com/word-counter?utm_source=google&utm_medium=cpc&utm_campaign=22269333103&utm_content=707332485571&utm_term=&target=&targetid=dsa-1999151093501&adgroup=174491959879&device=c&matchtype=&placement=&network=g&extension=&clickid=Cj0KCQiA8q--BhDiARIsAP9tKI1MyqhumlpX3skFjylPXwJ-KXICQNAjesKbMmXWcKW_eQlcEXmEhv4aArHKEALw_wcB&gad_source=1&gclid=Cj0KCQiA8q--BhDiARIsAP9tKI1MyqhumlpX3skFjylPXwJ-KXICQNAjesKbMmXWcKW_eQlcEXmEhv4aArHKEALw_wcB&gclsrc=aw.ds)

## Models tried


| Model    | Params<br>(bn) | Memory<br>(GB) | Disk Space<br>(GB) | Query | Answer<br>(words) | CPU Intensive | Response Time<br>(mins) | Power<br>(watt-hour) |
| -------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| deepseek-r1:32b  | 32    | 21.2 | 31| Tell me an interesting fact about the Romans<br>is Donald Trump a Russian spy?<br>Summarise <27KB text upload> | 468<br>611<br>DNF | 16 cores @ 100% | 5 <br> 13<br> xx| 5<br>15<br>>1 hour 

* No faster than ~1 word / second

### Model considerations 

[Ollama Models](https://ollama.com/search)

[Some models reviewed](https://nullprogram.com/blog/2024/11/10/)

[Model features & hardware considerations ](https://www.pugetsystems.com/labs/articles/tech-primer-what-hardware-do-you-need-to-run-a-local-llm/)

***


### PC CPU/GPU Spec

CPU : [Intel Spec sheet](https://www.intel.com/content/www/us/en/products/sku/232155/intel-core-i71360p-processor-18m-cache-up-to-5-00-ghz/specifications.html)
* Max Power 64 W

GPU : [Intel Spec sheet](https://www.intel.com/content/www/us/en/products/sku/211014/intel-iris-xe-dedicated-graphics-card-80-eu/specifications.html) , [Iris XE explained](https://9meters.com/technology/graphics/intel-iris-xe-graphics) - no dedicated VRAM
* 28 W

<pre>Vendor ID:                GenuineIntel
  Model name:             13th Gen Intel(R) Core(TM) i7-1360P
    CPU family:           6
    Model:                186
    Thread(s) per core:   2
    Core(s) per socket:   12
    Socket(s):            1
    Stepping:             2
    CPU max MHz:          5000.0000
    CPU min MHz:          400.0000
    BogoMIPS:             5222.40
    Flags:                fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush dts acpi mmx fxsr sse sse2 ss ht tm pbe syscall nx pdpe1gb rdtscp lm constant_tsc ar
                          t arch_perfmon pebs bts rep_good nopl xtopology nonstop_tsc cpuid aperfmperf tsc_known_freq pni pclmulqdq dtes64 monitor ds_cpl vmx smx est tm2 ssse3 sdbg fma cx16 
                          xtpr pdcm sse4_1 sse4_2 x2apic movbe popcnt tsc_deadline_timer aes xsave avx f16c rdrand lahf_lm abm 3dnowprefetch cpuid_fault epb ssbd ibrs ibpb stibp ibrs_enhance
                          d tpr_shadow flexpriority ept vpid ept_ad fsgsbase tsc_adjust bmi1 avx2 smep bmi2 erms invpcid rdseed adx smap clflushopt clwb intel_pt sha_ni xsaveopt xsavec xgetb
                          v1 xsaves split_lock_detect user_shstk avx_vnni dtherm ida arat pln pts hwp hwp_notify hwp_act_window hwp_epp hwp_pkg_req hfi vnmi umip pku ospke waitpkg gfni vaes 
                          vpclmulqdq rdpid movdiri movdir64b fsrm md_clear serialize arch_lbr ibt flush_l1d arch_capabilities
Virtualisation features:  
  Virtualisation:         VT-x
Caches (sum of all):      
  L1d:                    448 KiB (12 instances)
  L1i:                    640 KiB (12 instances)
  L2:                     9 MiB (6 instances)
  L3:                     18 MiB (1 instance)
NUMA:                     
  NUMA node(s):           1
  NUMA node0 CPU(s):      0-15
</pre>