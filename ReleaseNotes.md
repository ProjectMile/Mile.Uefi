# Mile.Uefi Release Notes

**Mile.Uefi 1.0.2053.0**

- Provide UEFI Specification definitions based on [EDK II 202611 Release].

[EDK II 202605 Release]: https://github.com/tianocore/edk2/tree/edk2-stable202611

**Mile.Uefi 1.0.1966.0**

- Provide UEFI Specification definitions based on [EDK II 202608 Release].
- Update Mile.Project.Configurations to 1.1.2116.

[EDK II 202605 Release]: https://github.com/tianocore/edk2/tree/edk2-stable202608

**Mile.Uefi 1.0.1908.0**

- Decouple more project configurations from specific configuration profiles.
- Use global.json to simplify the MSBuild Project SDK version resolving.
- Update Mile.Project.Configurations to 1.0.2060.

**Mile.Uefi 1.0.1898.0**

- Ensure using inline interlocked functions for ARM64 targets.
- Simplify the condition logic for project configurations.

**Mile.Uefi 1.0.1846.0**

- Provide UEFI Specification definitions based on [EDK II 202605 Release].

[EDK II 202605 Release]: https://github.com/tianocore/edk2/tree/edk2-stable202605

**Mile.Uefi 1.0.1845.0**

- Provide UEFI Specification definitions based on 
  [EDK II commit c00c1216ce7f6e02b00da95747a7f4d4c239c1b1 after 202602 Release].
- Exclude Windows SDK include paths for better development experience.

[EDK II commit c00c1216ce7f6e02b00da95747a7f4d4c239c1b1 after 202602 Release]: https://github.com/tianocore/edk2/tree/c00c1216ce7f6e02b00da95747a7f4d4c239c1b1

**Mile.Uefi 1.0.1824.0**

- Provide UEFI Specification definitions based on [EDK II 202602 Release].
- Update Mile.Project.Configurations to 1.0.1917.

[EDK II 202602 Release]: https://github.com/tianocore/edk2/tree/edk2-stable202602

**Mile.Uefi 1.0.1729.0**

- Add UEFI PI definitions.
- Provide UEFI Specification definitions based on [EDK II 202511 Release]
- Update Mile.Project.Configurations to 1.0.1827.

[EDK II 202511 Release]: https://github.com/tianocore/edk2/tree/edk2-stable202511

**Mile.Uefi 1.0.1484.0**

- Disable actually unavailable runtime security checks in the bare-metal to
  reduce the compiler and linker warnings.
- Remove the specific optimizations to follow the related settings in
  Mile.Project.Configurations.
- Add MileUefiDisableUefiHeaders feature support.
- Add MileUefiDisableUefiGuidSources feature support.
- Update Mile.Project.Configurations to 1.0.1622.

**Mile.Uefi 1.0.1438.0**

- Initial release.
- Provide UEFI Specification definitions based on [EDK II 202502 Release].
- Provide NuGet package for Visual Studio out-of-box development experience.
- Provide x64 and ARM64 target support.

[EDK II 202502 Release]: https://github.com/tianocore/edk2/tree/edk2-stable202502
