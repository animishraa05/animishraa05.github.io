---
title: "AMD Server Performance Up 200x Geo Mean & 13,402x Peak In Under 20 Years: Opteron vs. 6th Gen EPYC Benchmarks"
date: 2026-12-01
source: "Phoronix"
url: "https://www.phoronix.com/review/amd-opteron-epyc-zen6"
category: security_perf
tags: [articles, security_perf, "security_perf"]
score: 71
---

# AMD Server Performance Up 200x Geo Mean & 13,402x Peak In Under 20 Years: Opteron vs. 6th Gen EPYC Benchmarks

> Originally published at [Phoronix](https://www.phoronix.com/review/amd-opteron-epyc-zen6) · 2026-11-30

---

# AMD Server Performance Up 200x Geo Mean & 13,402x Peak In Under 20 Years: Opteron vs. 6th Gen EPYC Benchmarks

Written by [Michael Larabel](<https://www.michaellarabel.com/>) in [Processors](</reviews/Processors>) on 30 November 2026 at 09:40 AM EST. **Page 1 of 7**. [18 Comments](</forums/node/1672754>).

[](<//www.phoronix.com/image-viewer.php?id=amd-opteron-epyc-zen6&image=amd_epyc_opteron_1_lrg>)

Last week I published benchmarks looking at how the new [6th Gen AMD EPYC "Venice" performance compares to the original 1st Gen EPYC "Naples"](<https://www.phoronix.com/review/amd-epyc-9006-7601>). That was around 12x faster on a geo mean basis while in cases like AI was as much as 133x faster. Curiosity got the best of me so I reassembled some old AMD Opteron server hardware that's nearly twenty years old to see how the AMD Opteron to [EPYC 9006](<https://www.phoronix.com/search/EPYC+9006>) performance compares these days on a modern Linux software stack.

[](<//www.phoronix.com/image-viewer.php?id=amd-opteron-epyc-zen6&image=amd_epyc_opteron_2_lrg>)

Following the EPYC Zen 1 vs. EPYC Zen 6 comparison benchmarks, I dug out the oldest AMD server review hardware I still had: a TYAN THUNDER n3600M (S2932) dual Socket F motherboard that Tyan launched back in 2007 with the NVIDIA nForce Pro 3600 chipset, 16 x DDR2 DIMM slots, and a combination of PCIe, PCI-X, and PCI slots. Installed in the sockets were still some old AMD Opteron 2384 processors while for the RAM were 8 x 2GB DDR2-800 ECC DIMMs between the two sockets. The Opteron Socket F processors supported dual channel DDR2 memory.

[](<//www.phoronix.com/image-viewer.php?id=amd-opteron-epyc-zen6&image=amd_epyc_opteron_4_lrg>)

Surprisingly, after reassembling this Tyan Thunder server platform that had been sitting in a box for years, it powered up without issue besides the CMOS battery obviously being long depleted. From there I got in a round of benchmarking after installing Ubuntu 26.10 on the 1TB SATA HDD. I then planned to switch for some older AMD Opteron 2356 processors but sadly at that point the server bid farewell. After swapping the CPUs, the dreaded Tyan "FF" BIOS code. Clearing the CMOS, swapping back to the other Opteron CPUs, re-seating the memory, etc were all to no avail. With either the Opteron 2384 or Opteron 2356 processors, the motherboard review sample after being nearly 20 years old and seeing a lot of benchmark stress in its early years of use seems to have finally finished its last benchmark cycle. 

[](<//www.phoronix.com/image-viewer.php?id=amd-opteron-epyc-zen6&image=amd_epyc_opteron_3_lrg>)

So while the Opteron 2356 Barcelona CPUs couldn't be tested as the early 2008 Opteron part, I was able to complete the benchmarking the Opteron 2384 CPUs that launched later in 2008. The AMD Opteron 2384 "Shanghai" are quad core processors (4 cores / 4 threads), 2.7GHz clock speed, 45nm AMD K10 cores, 6MB shared L3 cache, dual channel DDR2 support, and 115 Watt TDP per CPU. Now today at the top-end of the new 6th Gen AMD EPYC CPUs is as much as 256 cores / 512 threads per socket, 5.3GHz for the EPYC 9686F high frequency SKU or 4.1GHz on the EPYC 9996 with its Zen 6C cores, as much as 1024MB of L3 cache, and up to 600 Watt TDPs with the top-end Venice processors.

[](<//www.phoronix.com/image-viewer.php?id=amd-opteron-epyc-zen6&image=amd_epyc_opteron_5_lrg>)

Besides the Opteron 2384 CPUs being painfully slow by 2026 standards, the scope of benchmarks had to be reduced further beyond the time constraints. Many of the software packages by default were not able to run on these Opteron CPUs... All of the prominent AI packages depended upon at least AVX support for CPU execution, various software packages like Blender and other common software depended upon at least SSE4.2 where as that came with Bulldozer and the Opteron K10 CPUs had just SSE4a, etc. So a lot of the benchmarks encountered illegal instructions and failed in trying to run on the nearly twenty year old Opteron server.

[](<//www.phoronix.com/image-viewer.php?id=amd-opteron-epyc-zen6&image=amd_epyc_opteron_7_lrg>)

But in the end there were 46 benchmarks that ended up running fine on the dual Opteron 2384 server and then compared to the EPYC 7601 2P Zen 1 results shared last week and then the new EPYC 9996 2P Zen 6 flagship "Venice" server processors with the flagship EPYC 9996 256-core processor. The EPYC 7601 2P Zen 1 data was left in to help show how much of the performance gains came during the "Zen era" versus prior to Zen. From there was about a 200x geo mean improvement from Opteron 2384 to EPYC 9996! Had more of the benchmarks been able to run on the Opteron K10 server, the geo mean would have been much greater as we saw from Naples to Venice with the ~133x gains there in the AI workloads, many of the HPC benchmarks failing on Opteron but would be even more of a substantial difference, etc.

Unfortunately the AMD Opteron Shanghai processors don't offer any CPU power consumption reporting that only came with Bulldozer CPUs via the fam15h_power driver or newer AMD CPUs with the PowerCap/RAPL interfaces. So for this benchmarking it was just a look at the raw performance and not any power efficiency / performance-per-Watt comparisons. 

[](<//www.phoronix.com/image-viewer.php?id=amd-opteron-epyc-zen6&image=amd_epyc_opteron_8_lrg>)

So for those wondering what a nearly twenty year old Tyan + AMD Opteron server looks like against the new 6th Gen AMD EPYC "Venice" CPUs, here are the results from that wild ride.

[18 Comments](</forums/node/1672754>) \- [Next Page](</review/amd-opteron-epyc-zen6/2> "Go To Next Page")

[Tweet](<https://twitter.com/share>)

Page 1 - IntroductionPage 2 - libxsmm, NAMD, QuantLib, BRL-CADPage 3 - OpenSSLPage 4 - Databases, Embree, Code CompilationPage 5 - Video Encoding, PrimesievePage 6 - Stockfish, Image Manipulation, Texture Encoding, C-RayPage 7 - Coremark, 7-Zip, sysbench, Overall Metrics

Page:  1 [ 2 ](</review/amd-opteron-epyc-zen6/2>)[ 3 ](</review/amd-opteron-epyc-zen6/3>)[ 4 ](</review/amd-opteron-epyc-zen6/4>)[ 5 ](</review/amd-opteron-epyc-zen6/5>)[ 6 ](</review/amd-opteron-epyc-zen6/6>)[ 7 ](</review/amd-opteron-epyc-zen6/7>)[**Next Page**](</review/amd-opteron-epyc-zen6/2> "Go To Next Page")

---
*Fetched by article-pipeline · 2026-12-01*
