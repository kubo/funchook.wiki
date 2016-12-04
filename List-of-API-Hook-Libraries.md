I have not checked whether the followings work well or not.
I checked their documents and source code.

| Name | Method | OS | Architecture | License |
| --- | --- | --- | --- | --- |
| [Detours Express](https://www.microsoft.com/en-us/research/project/detours/) (Microsoft) | HotPatch(*1) | Windows | x86 only | no-fee for research, non-commercial, and non-production use |
| [Detours Professional](https://www.microsoft.com/en-us/research/project/detours/) (Microsoft) | HotPatch(*1) | Windows | x64, x86, IA64, ARM(32 bit) | [Commercial][Detours Commercial] |
| [Detours](https://github.com/Nukem9/detours) (Nukem)| HotPatch(*1) | Windows | x64, x86 | [GPLv3][] |
| [Deviare In-Process](http://www.nektra.com/products/deviare-api-hook-windows/deviare-in-process/) | HotPatch(*1) | Windows | x64, x86 | Commercial and [GPLv3][] |
| [diStormX](https://github.com/gdabah/distormx) | HotPatch(*1) | Windows | x64, x86 | [4-clause BSD][] |
| [Duckhook](https://github.com/kubo/duckhook) | HotPatch(*1) | Windows, Linux, macOS | x64, x86 | [GPL with linking exception][] |
| [EasyHook](https://github.com/EasyHook/EasyHook) | HotPatch(*1) | Windows | x64, x86, .Net | [MIT][] |
| [harpoon](https://github.com/jndok/harpoon) | HotPatch(*1) | macOS | x64, x86 | ? |
| [madCodeHook](http://madcollection.madshi.net/) | ? | Windows | x64, x86 | Commercial |
| [Mhook](http://codefromthe70s.org/mhook24.aspx) | HotPatch(*1) | Windows | x64, x86 | [MIT][] |
| [MinHook](https://github.com/TsudaKageyu/minhook) | HotPatch(*1) | Windows | x64, x86 | [2-clause BSD][] |
| [PLT Hook](https://github.com/kubo/plthook) | IAT Hook(*3) | Windows, Linux, macOS, Solaris, FreeBSD | x64, x86 | [2-clause BSD][] |
| [SubHook](https://github.com/Zeex/subhook) | HotPatch(*1 and *2) | Windows, Linux | x64, x86 | [2-clause BSD][] |
| [urmem](https://github.com/urShadow/urmem) | HotPatch(*2) | Windows, Unixes | x86 | [MIT][] |

*1 hook by JMP instruction insertion. The original code can be called via trampoline.
Some tools don't check whether the trampoline code works well at the address different from the original and cause unexpected behaviors.

*2 hook by JMP instruction insertion. The original code can be called by restoring instructions temporarily.

*3 hook by IAT(Import Address Table)/PLT(Procedure Linkage Table) patching

[Detours Commercial]: https://www.microsoftstore.com/store/msusa/en_US/pdp/Microsoft-Research-Detours-v3-Professional/productID.253663300
[GPLv3]: https://www.gnu.org/licenses/gpl-3.0.html
[GPL with linking exception]: https://en.wikipedia.org/wiki/GPL_linking_exception
[2-clause BSD]: https://en.wikipedia.org/wiki/BSD_licenses#2-clause_license_.28.22Simplified_BSD_License.22_or_.22FreeBSD_License.22.29
[4-clause BSD]: https://en.wikipedia.org/wiki/BSD_licenses#4-clause_license_.28original_.22BSD_License.22.29
[MIT]: https://en.wikipedia.org/wiki/MIT_License
