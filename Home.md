**These samples are for the older Xbox One XDK. For the latest Xbox ATG samples using the Microsoft GDK, see [Xbox-GDK-Samples](https://github.com/microsoft/Xbox-GDK-Samples/).**

<hr />

This repository contains game development samples published by the Microsoft Xbox Advanced Technology Group for Xbox One XDK and the Universal Windows Platform (UWP).

Each sample includes a ``Readme.docx`` file with details about the sample.

> For details on the layout of the C++ code samples, see [DeviceResources](https://github.com/Microsoft/DirectXTK/wiki/DeviceResources). The samples make use of _DirectX Tool Kit_ for [DirectX 11](https://github.com/Microsoft/DirectXTK/wiki/Getting-Started) or [DirectX 12](https://github.com/Microsoft/DirectXTK12/wiki/Getting-Started)

# Cleanup

The UWP samples are all deployed for testing, and will remain on your system until they are uninstalled. To remove them, you can use the following PowerShell script:

```
$atgsamples = @(
"ae969795-363c-4230-8d4d-3d02a0156d49",
"41336MicrosoftATG.RemoteChat",
"41336MicrosoftATG.WordGameSample",
"41336MicrosoftATG.ATGArenaGameClient",
"41336MicrosoftATG.ATGCubeImage",
"41336MicrosoftATG.ATGDodecahedronImage",
"41336MicrosoftATG.ATGDLCSample",
"41336MicrosoftATG.ATGInGameStoreSample",
"41336MicrosoftATG.ATGMandatoryUpdate",
"41336MicrosoftATG.NetRumbleReloaded",
"b249be7d-7da8-4fee-b113-f14e859b30af",
"7c44d58b-2263-4a61-b9ca-2c8777c34f3a",
"dc51ac37-863f-4690-9683-12f74c4ca7e6",
"0740e426-8063-4854-85aa-f14f7dd89eee",
"6ac6a976-9611-4a4f-9bbb-6480bb63732c",
"991b1842-5aa9-4557-8659-3fb5b2e4b6eb",
"dc51ac37-863f-4690-9683-12f74c4ca7e6",
"319febdf-023a-4b44-a9d9-d580c47a3e99",
"d49f638e-ccf7-4039-b9fe-0dc4dafb43f8",
"541972b5-ba38-49dd-9384-da79972a96af",
"3b208cda-c6f8-484c-b6d4-8e3703fa7177",
"211f164f-ecc5-4a22-8578-a4bd35d3d482",
"52a4ec15-b12c-4f3e-b32a-ede5f29d107c",
"3a1d197d-cff5-47c9-bed1-8ab6e84d7163",
"995edd4c-f943-4599-99aa-84f8fe1f8883",
"da5176b1-9315-4637-8f11-5c7aa9d86f87",
"b7152606-a365-4e23-8a5b-b10091654435",
"a9047f90-ffb3-4392-a926-185c1bc7416d",
"711b0277-9b1e-4e26-96ee-183f3e438e43",
"9c418b1a-7a67-40c6-af8b-bc7b16264499",
"e4abb904-59a0-4a6d-8be7-bde1791ff292",
"d26a5537-9bb0-4c9c-96ad-449e9f9fa90d",
"10a7c63e-ca5d-4bec-b78f-2435e8ab60f2",
"6da02c67-7f98-42ec-8a92-a4dde5af4cb7",
"48375ab0-4c83-4705-afe5-0e2cd61e3cdd",
"e4e289fc-e10a-4a99-b324-c30b2f56f0b5",
"6bba8e0b-fbdb-43a5-a4d2-36c130222568",
"d2416d7f-a7a3-4619-bcc1-c67232df5e20",
"f44693b7-b22f-4b3e-af3e-58ff4894161f",
"b862d377-38af-49b7-9cd8-6ae974bad234",
"e39ea0bb-1f5e-4bad-bc7c-2a7f20d96f19",
"7c8827af-e9e4-4745-b7ce-ec8794755960",
"ExtendedExecutionOnSuspend",
"PreemptiveExtendedExecution",
"4629f890-5be5-4fe7-8817-f6a983e6099d",
"1925a86d-2d74-41f8-a578-4434dc8d9a68",
"39bdd6b1-231d-4c9a-8d99-2e74968405ae",
"c7b9613d-f51e-4a5b-99e8-e324d7c69edd",
"837095eb-2514-4f2b-b80f-0352512344b5",
"3a50f0d0-133e-42de-a016-152c2f3b1b91",
"a593efca-79dd-4a6d-b065-928ddc277cbc",
"4629f890-5be5-4fe7-8817-f6a983e6099d",
"SimplePLM",
"3dcfb32d-527b-4a40-ba39-fbc97aefdb7c",
"ed62aa1a-7ee5-41e6-8f5a-9a4ba77d789d",
"7f617ea0-15d4-40f1-91d2-ae558c151b81"
)
$atgsamples | % { Get-AppxPackage -Name $_ } | Remove-AppxPackage
```