
* Fill in the Info.plist file (in newbundle/Info.plist
* Extract ipsw contents to 'zip' folder. 
* Create the 'work' folder
* Extract the files: bundle_scripts/ipsw.py --bundle newbundle --ipsw zip --out work
* Patch asr: tools_bin/fuzzy_patcher --patch --fuzz 80 --delta bundle_scripts/ap/armv7/asr_42.patch.json --orig work/asr --patched work/asr_tosign
* Fix asr hashes: cp  work/asr_tosign  work/asr.ap ldid -s  work/asr.ap
* Extract the kernelcache (since it's absent from Info.plist, it won't be extracted automatically by ipsw.py): xpwntool zip/kernelcache.release._CPU_ work/kernelcache.release._CPU_.dec -iv .. -k ..
* Apply the kernel patch: tools_bin/fuzzy_patcher --patch --fuzz 80 --delta bundle_scripts/ap/armv7/kernelcache_armv7.patch.json --orig work/kernelcache.release._CPU_.dec --patched work/kernelcache.release._CPU_.dec.ap
* Apply the nor patch to iBSS: tools_bin/fuzzy_patcher --patch --fuzz 80 --delta bundle_scripts/ap/armv7/nor.patch.json --orig work/iBSS._CPU_.RELEASE.dfu.dec --patched work/iBSS._CPU_.RELEASE.dfu.dec.ap_pre
* Embed kernel patches into iBSS: tools_src/ibss_kpatch/ibss_patcher.py work/iBSS._CPU_.RELEASE.dfu.dec.ap_pre work/iBSS._CPU_.RELEASE.dfu.dec.ap work/kernelcache.release._CPU_.dec work/kernelcache.release._CPU_.dec.ap tools_bin/ibss_patchproc.bin
* Run bundle_scripts/ipsw.py --create --bundle newbundle --ipsw zip --out work to create bsdiff patches in newbundle dir.


