I have not checked whether the followings work well or not.
I checked their documents and source code.

| Name | Method | OS | Architecture | License |
| --- | --- | --- | --- | --- |
| [Detours Professional](https://www.microsoft.com/en-us/research/project/detours/) (Microsoft) | Trampoline(*1) | Windows | x64, x86, IA64, ARM(32 bit) | [Commercial][Detours Commercial] |
| [Detours Express](https://www.microsoft.com/en-us/research/project/detours/) (Microsoft) | Trampoline(*1) | Windows | x86 only | no-fee for research, non-commercial, and non-production use |
| [Detours](https://github.com/Nukem9/detours) (Nukem)| Trampoline(*1) | Windows | x64, x86 | [GPLv3][] |
| [Deviare In-Process](http://www.nektra.com/products/deviare-api-hook-windows/deviare-in-process/) | Trampoline(*1) | Windows | x64, x86 | Commercial and [GPLv3][] |
| [diStormX](https://github.com/gdabah/distormx) | Trampoline(*1) | Windows | x64, x86 | [4-clause BSD][] |
| [Duckhook](https://github.com/kubo/duckhook) | Trampoline(*1) | Windows, Linux, macOS | x64, x86 | [GPL with linking exception][] |
| [EasyHook](https://github.com/EasyHook/EasyHook) | Trampoline(*1) | Windows | x64, x86, .Net | [MIT][] |
| [harpoon](https://github.com/jndok/harpoon) | Trampoline(*1) | macOS | x64, x86 | ? |
| [Mhook](http://codefromthe70s.org/mhook24.aspx) | Trampoline(*1) | Windows | x64, x86 | [MIT][] |
| [MinHook](https://github.com/TsudaKageyu/minhook) | Trampoline(*1) | Windows | x64, x86 | [2-clause BSD][] |
| [PLT Hook](https://github.com/kubo/plthook) | IAT Hook(*2) | Windows, Linux, macOS, Solaris, FreeBSD | x64, x86 | [2-clause BSD][] |
| [SubHook](https://github.com/Zeex/subhook) | Trampoline(*1) | Windows, Linux | x64, x86 | [2-clause BSD][] |

*1 hook by JMP instruction insertion

*2 hook by IAT(Import Address Table)/PLT(Procedure Linkage Table) patching

[Detours Commercial]: https://www.microsoftstore.com/store/msusa/en_US/pdp/Microsoft-Research-Detours-v3-Professional/productID.253663300
[GPLv3]: https://www.gnu.org/licenses/gpl-3.0.html
[GPL with linking exception]: https://en.wikipedia.org/wiki/GPL_linking_exception
[2-clause BSD]: https://en.wikipedia.org/wiki/BSD_licenses#2-clause_license_.28.22Simplified_BSD_License.22_or_.22FreeBSD_License.22.29
[4-clause BSD]: https://en.wikipedia.org/wiki/BSD_licenses#4-clause_license_.28original_.22BSD_License.22.29
[MIT]: https://en.wikipedia.org/wiki/MIT_License
