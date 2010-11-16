* Download http://apt.telesphoreo.org/cydia/debs/cydia_1.0.3222-73_iphoneos-arm.deb
* Open with 7-Zip, extract /Applications/Cydia.app/Cydia_
* mkdir patched
* bspatch Cydia_ patched/Cydia_ cy/Cydia.patch
* Using CyberDuck/WinSCP/scp, copy the binary from the 'patched' folder to '/Applications/Cydia.app/' on the device.
* Run in SSH/Terminal: 'chmod +sx /Applications/Cydia.app/Cydia_'

What it does: replaces '_UISwitchSlider' with 'UISwitch' in Cydia binary and fixes the hashes. No, that doesn't make switches work and any Cydia page that has switches on it will cause a crash. e.g. the 'Sections' tab. Yes, that at least makes it possible to launch Cydia on 4.2 where the '_UISwitchSlider' private class was removed.