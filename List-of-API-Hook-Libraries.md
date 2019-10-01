I have not checked whether the followings work well or not.
I checked their documents and source code.

| Name | Method | OS | Architecture | License |
| --- | --- | --- | --- | --- |
| [BoxedApp SDK](https://www.boxedapp.com/boxedappsdk/) | HotPatch(*1) | Windows | x64, x86 | Commercial |
| [cpp-stub](https://github.com/coolxv/cpp-stub) | HotPatch(*2) | Windows, Unixes | x64, x86 | [MIT][] |
| [Detours](https://www.microsoft.com/en-us/research/project/detours/) (Microsoft) | HotPatch(*1) | Windows | x64, x86, arm, arm64, IA64 | [MIT][] |
| [Detours](https://github.com/Nukem9/detours) (Nukem)| HotPatch(*1) IATHook(*4) | Windows | x64, x86 | [MIT][] |
| [DetoursNT](https://github.com/wbenny/DetoursNT) | HotPatch(*1) | Windows | x64, x86, arm, arm64 | [MIT][] |
| [Deviare In-Process](http://www.nektra.com/products/deviare-api-hook-windows/deviare-in-process/) | HotPatch(*1) | Windows | x64, x86 | Commercial and [GPLv3][] |
| [diStormX](https://github.com/gdabah/distormx) | HotPatch(*1) | Windows | x64, x86 | [4-clause BSD][] |
| [EasyHook](https://github.com/EasyHook/EasyHook) | HotPatch(*1) | Windows | x64, x86, .Net | [MIT][] |
| [ELF-Hook](https://github.com/shoumikhin/ELF-Hook) | IATHook(*4) | Unixes? | any? | [CPOL][] |
| [ELFspy](https://github.com/mollismerx/elfspy) | IATHook(*4) | Linux | x64, x86? | [GPLv2][] |
| [Funchook](https://github.com/kubo/funchook) | HotPatch(*1) | Windows, Linux, macOS | x64, x86 | [GPL with linking exception](https://github.com/kubo/funchook/#user-content-license) |
| [harpoon](https://github.com/jndok/harpoon) | HotPatch(*1) | macOS | x64, x86 | ? |
| [madCodeHook](http://madcollection.madshi.net/) | ? | Windows | x64, x86 | Commercial |
| [Mhook](http://codefromthe70s.org/mhook24.aspx) | HotPatch(*1) | Windows | x64, x86 | [MIT][] |
| [MinHook](https://github.com/TsudaKageyu/minhook) | HotPatch(*1) | Windows | x64, x86 | [2-clause BSD][] |
| [PLT Hook](https://github.com/kubo/plthook) | IAT Hook(*4) | Windows, Linux, macOS, Solaris, FreeBSD | x64, x86, arm, aarch64, powerpc, powerpc64le | [2-clause BSD][] |
| [SubHook](https://github.com/Zeex/subhook) | HotPatch(*1 and *2) | Windows, Linux, macOS | x64, x86 | [2-clause BSD][] |
| [urmem](https://github.com/urShadow/urmem) | HotPatch(*3) | Windows, Unixes | x86 | [MIT][] |

*1 hook by JMP instruction insertion. The original code can be called via trampoline.
Some tools don't check whether the trampoline code works well at the address different from the original and cause unexpected behaviors.

*2 hook by JMP instruction insertion. The original code can be called by manually restoring instructions temporarily.

*3 hook by JMP instruction insertion. The original code can be called by automatically restoring instructions temporarily.

*4 hook by IAT(Import Address Table)/PLT(Procedure Linkage Table) patching

[GPLv3]: https://www.gnu.org/licenses/gpl-3.0.html
[GPLv2]: https://www.gnu.org/licenses/old-licenses/gpl-2.0.html
[2-clause BSD]: https://en.wikipedia.org/wiki/BSD_licenses#2-clause_license_.28.22Simplified_BSD_License.22_or_.22FreeBSD_License.22.29
[3-clause BSD]: https://en.wikipedia.org/wiki/BSD_licenses#3-clause_license_.28.22Revised_BSD_License.22.2C_.22New_BSD_License.22.2C_or_.22Modified_BSD_License.22.29
[4-clause BSD]: https://en.wikipedia.org/wiki/BSD_licenses#4-clause_license_.28original_.22BSD_License.22.29
[MIT]: https://en.wikipedia.org/wiki/MIT_License
[CPOL]: https://www.codeproject.com/info/cpol10.aspx
