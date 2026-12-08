---
title: What's new in Windows SDK
description: Provides information about release notes for the Windows SDK.
ms.topic: release-notes
ms.date: 12/07/2026
keywords: windows win32, windows app development, Windows SDK, Windows Platform SDK, windows 11
ms.localizationpriority: medium
---

# What's new in the Windows SDK

In a new or existing Windows app, you can get the Windows SDK in several ways: install it from the installer or ISO, in the Visual Studio 2022 Installer, or by downloading the NuGet package.
You can update the SDK by manually installing the new build, updating in Visual Studio or update the Nuget package

For the the latest builds, see [Downloads for the Windows SDK](./downloads.md).

## 28000 versions

## Build 10.0.28000.3231

Released: **October, 2026** <br><br>

<details>
<summary>WinRT API additions and updates</summary>

> **Windows.AI.IsolationSession.Preview**:
> <br/>
> New namespace:
>
> - `IsoSessionOps`, `IsoSessionProcess`, `IsoSessionProcessOptions`: New isolation session operation and process types
> - `IsoSessionResult`, `IsoSessionProcessResult`, `IsoSessionUserResult`: New isolation session result types
> - `IsoSessionError`, `IsoSessionFeature`: New isolation session error and feature types
>
> **Windows.ApplicationModel.Overlay**:
> <br/>
> New:
>
> - `OverlayApp.OverlayAppEnabled`: Static property that gets or sets whether the overlay app is enabled
>
> Updated:
>
> - `IOverlayAppStatics`: The interface ID changed with the addition of `OverlayAppEnabled`
>
> **Windows.Graphics.DirectX**:
> <br/>
> New:
>
> - `DirectXColorSpace.RgbFullG10NoneP2020`, `DirectXColorSpace.RgbFullG22ExtNoneP709`, `DirectXColorSpace.RgbFullG22NoneP3`: New color space values

</details>

<details>
<summary>Win32 API additions and updates</summary>

> **Power Management (WinBase.h)**
> <br/>
> New:
>
> - `GetSystemPowerStatus2`: Gets the system power status, including the energy saver status
> - `SYSTEM_POWER_STATUS2`: Structure returned by `GetSystemPowerStatus2`
> - `SYSTEM_ENERGY_SAVER_STATUS`: Enumeration describing the energy saver state (`UNKNOWN`, `OFF`, `STANDARD`, `HIGH_SAVINGS`)
>
> **Process Creation (WinBase.h)**
> <br/>
> New:
>
> - `PROC_THREAD_ATTRIBUTE_SECURITY_ENVIRONMENT`: Process attribute for the security environment
>
> **Security and Identity (winnt.h)**
> <br/>
> New:
>
> - `TokenAgentId`: New `TOKEN_INFORMATION_CLASS` value
>
> **User Profiles (UserEnv.h)**
> <br/>
> New:
>
> - `PT_COMPOSABLE_AGENT`, `PT_SHELL_AGENT`: Profile types for isolation-session agents
>
> **Remote Desktop Services (WtsApi32.h)**
> <br/>
> New:
>
> - `WTSUserSid`: New `WTS_INFO_CLASS` value
>
> New (experimental):
>
> - `EXPERIMENTAL_WTSCreateHeadlessSession`, `EXPERIMENTAL_WTSStopHeadlessSession`: Create and stop a headless session
> - `EXPERIMENTAL_HEADLESS_SESSION_PARAMS`, `EXPERIMENTAL_WTS_HEADLESS_SESSION_KIND`: Parameters and session kind (`Utility` or `Full`) for a headless session
> - `EXPERIMENTAL_HEADLESS_SESSION_PARAMS_V1_SIZE`, `EXPERIMENTAL_HEADLESS_PARENT_SESSION_CALLER`, `EXPERIMENTAL_HEADLESS_PARENT_SESSION_CONSOLE`: Size and parent session constants
>
> **Battery (batclass.h / poclass.h)**
> <br/>
> New battery charge limit support:
>
> - `BATTERY_CHARGE_LIMIT_DATA`, `BATTERY_CHARGE_LIMIT_CONTROL`, `BATTERY_CHARGE_LIMIT_STATUS_FLAGS`, `BATTERY_CHARGE_LIMIT_CAPABILITY_FLAGS`: Charge limit data, control, status, and capability structures for battery miniport drivers
> - `BCLASS_QUERY_CHARGE_LIMIT_DATA`, `BCLASS_SET_CHARGE_LIMIT_CONTROL`: Miniport callbacks to query and set the charge limit
> - `BATTERY_MINIPORT_INFO_V1_3`, `BATTERY_CLASS_MINOR_VERSION_3`: Miniport info version 1.3 with charge limit callbacks
> - `BATTERY_CLASS_DRIVER_CAPABILITIES`: New `ChargeLimitingV2` capability bit
> - `BATTERY_QUERY_CHARGE_LIMIT_DATA`, `BATTERY_QUERY_CHARGE_LIMIT_DATA_LEVEL`, `BATTERY_CHARGE_LIMIT_INFORMATION`, `BATTERY_CHARGE_LIMIT_STATUS`, `BATTERY_SET_CHARGE_LIMIT_CONTROL_BUFFER`: Structures for querying and setting the charge limit
> - `BATTERY_INFO_CAPABILITY_CHARGE_LIMIT_*` and `BATTERY_INFO_STATUS_CHARGE_LIMIT_*`: Charge limit capability and status flags
>
> **DirectX Kernel (d3dkmthk.h / d3dukmdt.h)**
> <br/>
> New:
>
> - `D3DKMT_SETCONTEXTQOSOVERRIDE`, `D3DKMT_SETCONTEXTQOSOVERRIDE_FLAGS`, `PFND3DKMT_SETCONTEXTQOSOVERRIDE`: Override the quality of service (QoS) for a GPU context
> - `D3DKMT_GETCONTEXTQOS`, `D3DKMT_GETCONTEXTQOS_FLAGS`, `PFND3DKMT_GETCONTEXTQOS`: Get the effective QoS for a GPU context
> - `D3DDDI_QOS`: Enumeration of context QoS levels (`HIGH`, `MEDIUM`, `LOW`, `ECO`, `UTILITY`)
> - `DXGK_FEATURE_ENGINE_PPM_SETTINGS_INTERFACE_V1`: Feature interface table for the engine PPM settings feature
> - `DXGK_DRIVER_FEATURE_ENGINE_PPM_SETTINGS`, `DXGK_FEATURE_ENGINE_PPM_SETTINGS`: Engine PPM settings feature IDs
>
> **DirectX Graphics Infrastructure (dxgicommon.h)**
> <br/>
> New:
>
> - `DXGI_COLOR_SPACE_RGB_FULL_G22EXT_NONE_P709`, `DXGI_COLOR_SPACE_RGB_FULL_G22_NONE_P3`: New color space values
>
> **Storage (ntddstor.h / winioctl.h)**
> <br/>
> New:
>
> - `StorageDeviceDependentDeviceAttributesProperty`: New `STORAGE_PROPERTY_ID` value
> - `StorageIceTypeReserved`: New `STORAGE_ICE_TYPE` value
>
> **Video (ntddvdeo.h)**
> <br/>
> New:
>
> - `VideoDxgkEnableRecalc`, `VideoDxgkDisableRecalc`: New `VIDEO_WIN32K_CALLBACKS_PARAMS_TYPE` values
>
> **Resource Hub (reshub.h)**
> <br/>
> Updated:
>
> - `RESOURCE_HUB_STRING_PRINTF`, `RESOURCE_HUB_UNICODE_STRING_PRINTF`: The format string parameter is now `NTSTRSAFE_PCWSTR`
>
> **WinSQLite (winsqlite3.h / winsqlite3ext.h)**
> <br/>
> SQLite version update from 3.51.1 to 3.53.4:
>
> - `sqlite3_carray_bind_v2`: Binds an array value to a parameter, with an extra argument passed to the destructor
> - `sqlite3_str_truncate`, `sqlite3_str_free`: New dynamic string functions
> - `sqlite3changegroup_config`, `SQLITE_CHANGEGROUP_CONFIG_PATCHSET`: Configure a changegroup
> - `sqlite3changegroup_change_begin`, `sqlite3changegroup_change_int64`, `sqlite3changegroup_change_null`, `sqlite3changegroup_change_double`, `sqlite3changegroup_change_text`, `sqlite3changegroup_change_blob`, `sqlite3changegroup_change_finish`: Build a change directly in a changegroup
> - `SQLITE_DBCONFIG_FP_DIGITS`, `SQLITE_LIMIT_PARSER_DEPTH`, `SQLITE_PREPARE_FROM_DDL`, `SQLITE_UTF8_ZT`, `SQLITE_CHANGESETAPPLY_NOUPDATELOOP`, `SQLITE_TESTCTRL_ATOF`: New constants
> - `sqlite3_carray_bind`, `sqlite3_carray_bind_v2`, `sqlite3_str_truncate`, `sqlite3_str_free`: Added to the extension API in winsqlite3ext.h
>
> **Status and Error Codes (ntstatus.h / winerror.h)**
> <br/>
> New:
>
> - `STATUS_FVE_HARDWARE_ACCELERATION_VERIFICATION_FAILED`, `FVE_E_HARDWARE_ACCELERATION_VERIFICATION_FAILED`: BitLocker couldn't use crypto hardware acceleration because of verification errors
>
> **New headers**
> <br/>
>
> - `i3c.h`: I3C protocol types and definitions
> - `wini3c.h`: User-mode APIs for discovering and communicating with I3C targets
> - `processmodel.h`: APIs for creating, querying, and managing process security environments and learning-mode traces
> - `isosessioncore.h`: Isolation session core definitions

</details>

<details>
<summary>COM API updates</summary>

> **Direct3D 12 (d3d12.idl)**
> <br/>
> New:
>
> - `ID3D12ResourceOpaqueTextureLayout`: Interface for querying the row-major layout of an opaque texture resource
> - `ID3D12ResourceOpaqueTextureLayout::GetOpaqueTextureRowMajorLayoutInfo`: Gets the row-major layout info for a range of subresources
> - `D3D12_OPAQUE_TEXTURE_ROW_MAJOR_LAYOUT_INFO`: Structure that describes whether a subresource is row-major, plus its offset, row pitch, width, and height
>
> **DirectX Graphics Infrastructure (dxgicommon.idl)**
> <br/>
> New:
>
> - `DXGI_COLOR_SPACE_RGB_FULL_G22EXT_NONE_P709`, `DXGI_COLOR_SPACE_RGB_FULL_G22_NONE_P3`: New color space values

</details>

---

## Build 10.0.28000.2957

Released: **September, 2026** <br><br>

<details>
<summary>WinRT API additions and updates</summary>

> **Windows.ApplicationModel.Overlay**:
> <br/>
> New:
>
> - `OverlayContract`: New API contract for the `Windows.ApplicationModel.Overlay` namespace
> - `OverlayApp`, `OverlayAppOptions`, `OverlayCommand`, `OverlayCommandSource`: New overlay app and command types
> - `OverlayActivatedEventArgs`, `OverlayDisconnectedEventArgs`, `OverlayVisualTransitionEventArgs`: New overlay event argument types
> - `OverlayTransitionAnimation`, `OverlayVisualState`: New overlay visual state and transition types
>
> **Windows.Management.Update**:
> <br/>
> Updated:
>
> - `WindowsSoftwareUpdateProvider.ProviderIdentity`: Gets the identity of the software update provider
>
> **Windows.Networking.Vpn**:
> <br/>
> New:
>
> - `VpnChannel.ConnectionDetail`, `VpnChannel.DisconnectReason`: Get details about the current connection and the reason it was disconnected
> - `VpnChannel.SetErrorMessage(String, UInt32)`: New overload that sets an error message with an error code
> - `VpnConnectionDetailsPreview`: Class exposing the connection `Type` and `Attempt` count
> - `VpnConnectionTypePreview`, `VpnDisconnectReasonPreview`: Enumerations describing how a connection was started and why it ended
> - `VpnManagementAgent.GetAlwaysOnActiveProfile`, `VpnManagementAgent.GetAlwaysOnActiveProfileAsync`, `VpnManagementAgent.SetAlwaysOnActiveProfile`, `VpnManagementAgent.SetAlwaysOnActiveProfileAsync`: Get or set the active always-on VPN profile
>
> **Windows.System**:
> <br/>
> New:
>
> - `User.GetUserAgeRangeAsync`: Gets the age range associated with the user
> - `User.GetAgeVerificationStatusAsync`: Gets the age verification status of the user
> - `UserAgeRange`: Class exposing the `Lower` and `Upper` bounds of a user's age range
> - `UserAgeVerificationStatus`: Enumeration describing the user's age verification status
>
> **Windows.System.RemoteDesktop.Provider**:
> <br/>
> Graduated from experimental to stable:
>
> - `IRemoteDesktopRegistrarStatics2`: The `RemoteDesktopRegistrar` static members added in build 10.0.28000.2526 are no longer experimental
>
> **Windows.UI.Input**:
> <br/>
> New:
>
> - `GamepadKeyRoutingConfiguration`: Runtime class that configures gamepad key routing
> - `GamepadKeyRoutingConfiguration.IsSupported`: Indicates whether gamepad key routing configuration is supported
> - `GamepadKeyRoutingConfiguration.IsKeyRoutingEnabled`: Gets whether gamepad key routing is enabled
> - `GamepadKeyRoutingConfiguration.TrySetKeyRoutingEnabled`: Attempts to enable or disable gamepad key routing
>
> Removed (experimental):
>
> - `GamepadNavigationConfiguration`: The experimental class added in build 10.0.28000.2526 was removed and replaced by `GamepadKeyRoutingConfiguration`
>
> **Windows.ApplicationModel.Contacts**:
> <br/>
> Removed (experimental):
>
> - `ContactAnnotationOperations.Activity`: The experimental enumeration value was removed
>
> **Windows.Devices.WiFiDirect.Services**:
> <br/>
> Deprecated:
>
> - The Wi-Fi Direct Services APIs are now deprecated and might not work on all platforms

</details>

<details>
<summary>Win32 API additions and updates</summary>

> **Cryptography (wincrypt.h)**
> <br/>
> New post-quantum cryptography (PQC) and CMS support:
>
> - Composite ML-DSA and ML-KEM OIDs (for example `szOID_MLDSA44_ECDSA_P256_SHA256`, `szOID_MLKEM768_ECDH_P256_SHA3_256`) and matching `CRYPT32_COMPOSITE_*` algorithm names, pairing ML-DSA/ML-KEM with classical ECDSA/ECDH
> - NIST AES-CCM and AES-GCM OIDs (`szOID_NIST_AES128_CCM` through `szOID_NIST_AES256_GCM`) and `CRYPT_OID_AES_EXTRA_INFO_*` values
> - `szOID_RSA_HKDF_WITH_SHA256`: HKDF key-derivation OID
> - Authenticated enveloped data: `CMSG_AUTH_ENVELOPED`, `CMSG_AUTH_ENVELOPED_ENCODE_INFO`, and `szOID_RSA_authEnvelopedData`
> - KEM recipient info: `CMSG_KEM_RECIPIENT`, `CMSG_KEM_RECIPIENT_ENCODE_INFO`, `CMSG_KEM_RECIPIENT_INFO`, `CMSG_CTRL_KEM_DECRYPT`, `CMSG_CTRL_KEM_DECRYPT_PARA`, and `szOID_ORI_KEM`
> - `CRYPT_MESSAGE_REQUIRE_OAEP_FLAG`, `CRYPT_MESSAGE_REQUIRE_AUTH_FLAG`: Message flags that require OAEP padding or authenticated encryption
> - `szOID_PREHASH`: Prehash OID
>
> **Schannel (schannel.h)**
> <br/>
> New:
>
> - `TlsSignatureAlgorithm_Mldsa`: ML-DSA TLS signature algorithm value
>
> **WebAuthn (webauthn.h)**
> <br/>
> New:
>
> - `WEBAUTHN_COSE_ALGORITHM_ML_DSA_44`, `WEBAUTHN_COSE_ALGORITHM_ML_DSA_65`, `WEBAUTHN_COSE_ALGORITHM_ML_DSA_87`: ML-DSA COSE algorithm identifiers
>
> **Security and Identity (winnt.h)**
> <br/>
> New anti-tamper and process isolation support:
>
> - `SECURITY_ISOLATION_CONFIGURATION` and its `_GENERAL`, `_DEBUG`, `_UI`, `_PROCESS`, and `_SIGNING` sub-structures: Isolation configuration passed at process creation
> - `SECURITY_ANTITAMPER_POLICY` and related structures (`SECURITY_ANTITAMPER_POLICY_DEBUG`, `SECURITY_ANTITAMPER_POLICY_PROCESS`, `SECURITY_ANTITAMPER_POLICY_SIGNING`, `SECURITY_ANTITAMPER_POLICY_MODULES`, `SECURITY_ANTITAMPER_IDENTITY`, `SECURITY_ANTITAMPER_ENTITLEMENT`), plus `SECURITY_ANTITAMPER_POLICY_PRESENT_*` flags: Anti-tamper policy definitions
> - `SECURITY_ANTI_TAMPER_AUTHORITY` and `SECURITY_ANTI_TAMPER_*_RID` values: Anti-tamper SID authority and RIDs
> - `SYSTEM_MANDATORY_APP_ACCESS_ALLOWED_ACE_TYPE`, `SYSTEM_MANDATORY_ACCESS_ALLOWED_ACE_TYPE`, `MANDATORY_ACCESS_SECURITY_INFORMATION`: New ACE types and security information flag
> - `TokenHasTamperProtection`, `TokenAppIdentitySid`, `TokenAppInstanceSid`, `TokenAppSuiteSid`, `TokenEntitlements`: New `TOKEN_INFORMATION_CLASS` values
>
> **Process Creation (WinBase.h / processthreadsapi.h)**
> <br/>
> New:
>
> - `PROC_THREAD_ATTRIBUTE_ISOLATION_CONFIGURATION`: Process attribute that applies a `SECURITY_ISOLATION_CONFIGURATION`
> - `PROC_THREAD_ATTRIBUTE_DESKTOP_APP_IDENTITY_POLICY`, `PROCESS_CREATION_DESKTOP_APP_IDENTITY_ENABLE`, `PROCESS_CREATION_DESKTOP_APP_IDENTITY_DISABLE`: Control desktop app identity for a new process
> - `QUEUE_USER_APC_FLAGS` now has bitwise flag operators
>
> **System Information (winnt.h)**
> <br/>
> New:
>
> - `PROCESSOR_RELATIONSHIP.RelativePerformance`, `PROCESSOR_RELATIONSHIP.RelativeEfficiency`: Relative performance and efficiency of a processor
> - `PF_APX_F_INSTRUCTIONS_AVAILABLE`, `PF_ARM_FEAT_ECV_INSTRUCTIONS_AVAILABLE`, `PF_ARM_FEAT_ECV_POFF_INSTRUCTIONS_AVAILABLE`: Processor feature flags
> - `XSTATE_APX_F`, `XSTATE_MASK_APX_F`: Extended state for Intel APX
> - `ARM64_CNTVCTSS_EL0`: ARM64 self-synchronized virtual count register
> - `ATTRIBUTE_NODISCARD` (ntdef.h / winnt.h): Expands to `[[nodiscard]]` when the compiler supports it
>
> **DXCore (dxcore_interface.h)**
> <br/>
> New:
>
> - `IDXCoreAdapterFactory2` with `GetReservedAcceleratorMemoryInfo`, plus `DXCoreReservedAcceleratorMemoryInfo` and `DXCoreReservedAcceleratorMemoryFlags`: Query reserved accelerator memory
> - `DXCoreMemoryType::ReservedPartition`: New memory type value
>
> **Media Foundation (mfapi.h / dxva.h)**
> <br/>
> New:
>
> - `MFT_DECODER_AUTO_POSTPROCESS`: Enables automatic post-processing after decode
> - `MFSampleExtension_AverageBitrate`, `MFSampleExtension_ScenarioInfo`: Per-sample bitrate target and encoding scenario attributes
> - `DXVA_PicParams_HEVC`: `EncoderBitrateHint`, `EncoderQualityHint`, and `ContentAwareHint` bit fields replace `ReservedBits6`
>
> **WinHTTP (winhttp.h)**
> <br/>
> New:
>
> - `WinHttpConnectionSetProxyInfo`, `WinHttpConnectionDeleteProxyInfo`, `WINHTTP_CONNECTION_PROXY_INFO`, and related types: Set or delete the proxy for a connection
> - `WinHttpConnectionUpdateIfIndexTable`, `WINHTTP_CONNECTION_IFINDEX_LIST`: Map connections to interface indexes
> - `WinHttpConnectionSetPolicyEntries`, `WinHttpConnectionDeletePolicyEntries`, `WinHttpConnectionDeletePolicyEntriesByAppSid`, `WINHTTP_CONNECTION_POLICY_ENTRY_LIST`, `WINHTTP_CONNECTION_POLICY_TAG`: Manage connection policy entries
> - `WINHTTP_CONNECTION_POLICY_ALLOW_DEFAULT_INTERFACE_SELECTION`, `WINHTTP_FEATURE_CONNECTION_PROXY_EX`: New policy flag and feature value
>
> **DNS (WinDNS.h)**
> <br/>
> New:
>
> - `DnsConnectionDeletePolicyEntriesByAppSid`: Deletes DNS connection policy entries for an app SID
> - `DNS_CONNECTION_POLICY_ALLOW_DEFAULT_INTERFACE_SELECTION`: New policy entry flag
>
> **Networking (ws2def.h / wlantypes.h)**
> <br/>
> New:
>
> - `AI_EXTRA_UNTRUSTED_QUERY`: Reserved addrinfo hint flag
> - `DOT11_AUTH_ALGO_PQC_1X` / `DOT11_AUTH_ALGORITHM_PQC_1X`: Wi-Fi PQC 802.1X authentication algorithm
>
> **Windows Hypervisor Platform (WinHvPlatformDefs.h)**
> <br/>
> Updated:
>
> - `WHV_X64_PENDING_INTERRUPTION_REGISTER`: `NestedEvent` is renamed to `NestedGuestEvent`, and a `NestedException` bit is added
>
> **Shell Properties (propkey.h)**
> <br/>
> New:
>
> - `PKEY_ItemFolderPathDisplayNarrowNamespaceRelative`: Namespace-relative folder path for display
>
> **Print (prnasntp.h)**
> <br/>
> New:
>
> - `IID_IPrintAsyncCookie`, `IID_IPrintAsyncNewChannelCookie`, `IID_IAsyncGetSendNotificationCookie`, `IID_IAsyncGetSrvReferralCookie`: Interface IDs for asynchronous print notification
>
> **USB (usbspec.h)**
> <br/>
> New:
>
> - `USB_DEVICE_CLASS_RVC`: USB device class code
>
> **Status and Error Codes (ntstatus.h / winerror.h / wuerror.h)**
> <br/>
> New:
>
> - `STATUS_SPACES_API_VERSION_MISMATCH`, `STATUS_SPACES_METADATA_SIZE_INVALID`, `ERROR_SPACES_API_VERSION_MISMATCH`, `ERROR_SPACES_METADATA_SIZE_INVALID`: Storage Spaces error codes
> - `FVE_E_WIM_TRUST_DISABLED_BY_POLICY`: BitLocker can't trust the WinRE image because the trust mechanism is disabled by policy
> - `WU_E_UH_POSTREBOOT_VERSION_ABOVE_TARGET`, `WU_E_UH_POSTREBOOT_VERSION_BELOW_TARGET`, `WU_E_UH_COMMIT_FAILED`, `WU_E_UH_APPX_STAGING_TIMEOUT`: Windows Update handler error codes

</details>

---

## Build 10.0.28000.2705

Released: **August, 2026** <br><br>

<details>
<summary>WinRT API additions and updates</summary>

> **Windows.Management.Update**:
> <br/>
> Updated:
>
> - `WindowsSoftwareUpdateIdentity`, `WindowsSoftwareUpdateIdentityType`, `WindowsSoftwareUpdateCategory`: New identity and category types for describing a software update
> - `WindowsUpdateManagerScanMode` and `WindowsUpdateManager.PerformScan`: Scanning now takes a scan mode instead of a scan options object (`WindowsUpdateManagerScanOptions` was removed)
> - `WindowsSoftwareUpdate.IsSeeker`, `WindowsSoftwareUpdate.UpdateCategory`, `WindowsSoftwareUpdate.UpdateIdentity`, `WindowsSoftwareUpdate.Properties`, `WindowsSoftwareUpdate.GetPropertyValue`: Additional update metadata and property access
>
> **Windows.System.Profile**:
> <br/>
> New:
>
> - `RetailInfo.IsDemoModeEnabledEx`: Indicates whether retail demo mode is enabled
>
> **Windows.UI.Notifications**:
> <br/>
> New:
>
> - `ToastNotification.IsExpandableContentSupported`: Indicates whether expandable toast content is supported

</details>

<details>
<summary>Win32 API additions and updates</summary>

> **Cryptography (wincrypt.h)**
> <br/>
> New:
>
> - Endorsement-key enrollment v2 OIDs: `szOID_ENROLL_V2_CONTAINER_NAME`, `szOID_ENROLL_V2_EK_ALGORITHM`, `szOID_ENROLL_V2_EK_PARAMETER`, `szOID_ENROLL_V2_AIK_INFO`, `szOID_ENROLL_V2_ATTESTATION_STATEMENT`, `szOID_CERTSRV_V2_ATTESTATION_VERIFIED`
>
> **Media Foundation codecs (codecapi.h)**
> <br/>
> New:
>
> - `CODECAPI_AVEncAV1EncoderOperatingMode` and `eAV1EncoderOperatingMode`: Configure the AV1 encoder operating mode
>
> **Direct3D 12 (d3d12.h)**
> <br/>
> New:
>
> - `ID3D12DeviceStatistics` with `GetStateObjectStatistics`, plus `D3D12_STATE_OBJECT_STATISTICS` and `D3D12_CREATE_STATE_OBJECT_STATISTICS`: Query statistics for a state object
>
> **Remote Desktop Protocol (wtsprotocol.h / wtsdefs.h)**
> <br/>
> New:
>
> - `IWRdsProtocolConnection3_Experimental` with `GetSerializedUserCredentialInteractively`: Retrieve a serialized user credential interactively
> - `WRDS_CREDENTIAL_SCENARIO_INTERACTIVE_UNLOCK`, `WRDS_CREDENTIAL_SCENARIO_INTERACTIVE_LOGON`: Credential scenario identifiers
>
> **Storage (ntddstor.h / winioctl.h)**
> <br/>
> New:
>
> - `GUID_STORPORT_PAGING_DEVICE_DUMP`, `STOR_PAGING_DEVICE_DUMP_ENTRY`, `STOR_PAGING_DEVICE_DUMP_DATA`: Paging device dump definitions for storage crash dumps
>
> **Shell Properties (propkey.h)**
> <br/>
> New:
>
> - `PKEY_Devices_WiFiAware_IsSupported`: Indicates whether Wi-Fi Aware is supported
>
> **Status and Error Codes (ntstatus.h / winerror.h)**
> <br/>
> New:
>
> - `STATUS_FIPS_FAILURE` and `NTE_FIPS_FAILURE`: A cryptographic operation failed FIPS validation
> - `STATUS_DEVICE_NACKED` and `ERROR_DEVICE_NACKED`: The device returned a negative acknowledgement
> - `UTC_E_WINRE_COMPLIANCE_CAPTURE_FAILED`, `UTC_E_WINRE_ETM_ENABLED`, and `PPF_E_*` diagnostics error codes

</details>

<details>
<summary>COM API updates</summary>

> **Direct3D 12 (d3d12.idl)**
> <br/>
> New:
>
> - `ID3D12DeviceStatistics` with `GetStateObjectStatistics`: Query statistics for a state object
>
> **Remote Desktop Protocol (wtsprotocol.idl)**
> <br/>
> New:
>
> - `IWRdsProtocolConnection3_Experimental` with `GetSerializedUserCredentialInteractively`: Retrieve a serialized user credential interactively

</details>

---

## Build 10.0.28000.2526

Released: **July, 2026** <br><br>

<details>
<summary>WinRT API additions and updates</summary>

> **Windows.Devices.Printers**, **Windows.Graphics.Printing.PrintSupport**, **Windows.Graphics.Printing.PrintTicket**, **Windows.Graphics.Printing.Workflow**:
> <br/>
> Graduated from experimental to stable:
>
> - A number of IPP printing, print support, print ticket, and print workflow interfaces graduated from experimental to stable
>
> **Windows.System.Power**:
> <br/>
> New:
>
> - `EnergySaverStatus2`: Enumeration describing the energy saver state (`Unknown`, `Off`, `Standard`, `HighSavings`)
> - `PowerManager.EnergySaverStatus2`: Gets the current energy saver status
> - `PowerManager.IsEnergySaverStatus2Supported`: Indicates whether `EnergySaverStatus2` is supported on the device
> - `PowerManager.EnergySaverStatus2Changed`: Fires when the energy saver status changes

</details>

<details>
<summary>WinRT Experimental API additions</summary>

> **Windows.System.RemoteDesktop.Provider**:
> <br/>
> New (experimental):
>
> - `RemoteDesktopRegistrar.ConnectionCenterRequested`: Event raised when the connection center is requested
>
> **Windows.UI.Input**:
> <br/>
> New (experimental):
>
> - `GamepadNavigationConfiguration`: Runtime class that configures gamepad-based navigation
> - `GamepadNavigationConfiguration.NavigationEnabled`: Gets whether gamepad navigation is enabled
> - `GamepadNavigationConfiguration.TrySetNavigationEnabled`: Attempts to enable or disable gamepad navigation
> - `GamepadNavigationConfiguration.TryGetForCurrentProcess`: Gets the configuration for the current process
> - `GamepadNavigationConfiguration.IsSupported`: Indicates whether gamepad navigation configuration is supported

</details>

<details>
<summary>Win32 API additions and updates</summary>

> **Cryptography (bcrypt.h / ncrypt.h)**
> <br/>
> New post-quantum cryptography (PQC) support:
>
> - `BCRYPT_COMPOSITE_MLDSA_ALGORITHM` / `BCRYPT_COMPOSITE_MLKEM_ALGORITHM`: Composite ML-DSA and ML-KEM algorithm identifiers, with corresponding algorithm handles, key blob types, magics, and parameter-set names
> - `BCRYPT_PARAMETER_SET_NAMES` / `BCRYPT_PARAMETER_SET_KEY_BLOB`: Structures for enumerating and importing parameter-set keys
> - `NCRYPT_COMPOSITE_MLDSA_ALGORITHM` / `NCRYPT_COMPOSITE_MLKEM_ALGORITHM` and algorithm groups: CNG key storage support for composite ML-DSA and ML-KEM
> - `NCRYPT_PAD_PQDSA_FLAG`, `NCRYPT_MLDSA_EXTERNAL_MU_FLAG`: Padding and signing flags for PQC signatures
>
> **DirectX Kernel (d3dukmdt.h / d3dkmthk.h)**
> <br/>
> New:
>
> - `DXGK_FEATURE_*_VERSION` defines and `DXGK_QUERYFEATURESUPPORT2_VERSION`: DXGK feature version identifiers
> - `D3DDDI_SEGMENTPREFERENCE2`: Segment-preference structure with large-page preference support
>
> **Status Codes (ntstatus.h)**
> <br/>
> New:
>
> - `STATUS_FVE_VOLUME_HANDLE_OPEN`: The BitLocker volume handle is open
>
> **RPC (rpcndr.h)**
> <br/>
> New:
>
> - `USER_MARSHALUNMARSHAL_DONT_CLEANUP_UNMARSHALLED_OBJECT`: Marshaling flag that skips cleanup of an unmarshalled object
>
> **Process Creation (WinBase.h)**
> <br/>
> New:
>
> - `PROC_THREAD_ATTRIBUTE_CONTAINMENT_CONFIGURATION`: Process/thread attribute for containment configuration
>
> **Windowing and Input (WinUser.h)**
> <br/>
> New:
>
> - `WM_STOPINERTIA`, `WM_ENDINERTIA`: Window messages for inertia handling
> - `GetPointerTouchpadInfo`, `GetPointerTouchpadInfoHistory`, `GetPointerFrameTouchpadInfo`, `GetPointerFrameTouchpadInfoHistory`: Retrieve precision-touchpad pointer information
> - `CreateSyntheticPointerDevice2`: Creates a synthetic pointer device from `SYNTHETIC_DEVICE_CREATION_PARAMS`
> - `SYNTHETIC_DEVICE_CREATION_OPTIONS`, `SYNTHETIC_DEVICE_CREATION_PARAMS`: Options and parameters for synthetic pointer device creation
> - `TOUCHPAD_ACTION` and `InjectTouchpadAction`: Enumeration and function for injecting synthetic touchpad actions
> - `ReportWindowContentInertia`: Reports the start and end of window content inertia
> - `RegisterTouchpadCapableWindow`, `RegisterTouchpadCapableThread`, `SetMaxTouchpadSensitivity`: Opt in to and configure precision-touchpad input
>
> **Security (winnt.h)**
> <br/>
> New:
>
> - `SECURITY_CONTAINMENT_CONFIGURATION`: Structure describing containment configuration
>
> **ReFS Attestation (wbcl.h / winioctl.h)**
> <br/>
> New:
>
> - `SIPAEVENT_REFS_ATTESTATION_*` event types, headers, and structures: ReFS volume attestation SIPA event definitions
> - `FSCTL_REFS_VOLUME_ATTESTATION_BIND_TO_TPM`, `FSCTL_REFS_VOLUME_ATTESTATION_QUERY_STATUS`, `FSCTL_REFS_VOLUME_ATTESTATION_RESET`: File system control codes for ReFS volume attestation
>
> **WRL Async (wrl/async.h)**
> <br/>
> Updated:
>
> - Async completion handling reworked for thread safety

</details>

---

## Build 10.0.28000.2270

Released: **June, 2026** <br><br>

<details>
<summary>WinRT API additions and updates</summary>

> **Windows.ApplicationModel.DataTransfer**:
> <br/>
> New:
>
> - `DataPackageOperation.NewTarget` — Hint indicating the drag is over a new logical target (for example, individual files and folders on the desktop)
> - `DataPackageOperation.BackgroundTarget` — Hint indicating the drag is over a logical target that represents the background (for example, the desktop itself)
>
> **Windows.Devices.Printers**:
> <br/>
> Graduated from experimental to stable:
>
> - `ReplaceDevicePropertiesStatus` — Enumeration for the status of a replace-device-properties operation
> - `IIppPrintDevice5` — IPP print device interface
> - `IReplaceDevicePropertiesResult` — Result of a replace-device-properties operation
>
> **Windows.Graphics.Capture**:
> <br/>
> Graduated from experimental to stable:
>
> - `IDirect3D11CaptureFrame3` — Direct3D 11 capture frame interface
> - `IGraphicsCaptureSession7` — Graphics capture session interface
>
> **Windows.Graphics.Printing.PrintSupport**:
> <br/>
> Graduated from experimental to stable:
>
> - `IPrintSupportEnterpriseManagementUIEventArgs` — Event arguments for print support enterprise management UI
>
> **Windows.UI.Input**:
> <br/>
> Updated:
>
> - `TouchpadGlobalAction` — Renamed `ThreeFingerPressDown`/`FourFingerPressDown`/`FiveFingerPressDown` to `ThreeFingerPress`/`FourFingerPress`/`FiveFingerPress`, and `ThreeFingerPressUp`/`FourFingerPressUp`/`FiveFingerPressUp` to `ThreeFingerRelease`/`FourFingerRelease`/`FiveFingerRelease`

</details>

<details>
<summary>Win32 API additions and updates</summary>

> **App Model (appmodel.h)**
> <br/>
> New:
>
> - `PackageOrigin2` — Enumeration describing the origin of a staged package (adds `LineOfBusiness` and `SignedSBOM` values)
> - `GetStagedPackageOrigin2` — Retrieves the `PackageOrigin2` of a staged package
> - `AppModelPackageFeature` — Enumeration of queryable package features (`SignedSBOM`)
> - `IsPackageFeatureSupported` — Queries whether a package feature is currently available or enabled
>
> Updated:
>
> - `PackageOrigin` — Adds `PackageOrigin_LineOfBusiness` and `PackageOrigin_SignedSBOM` values
>
> **Bug Codes (bugcodes.h)**
> <br/>
> New:
>
> - `ASSERTBUGCODE_I3CHOST_DRIVER` — Assertion bug code for the I3C host driver
>
> **Codec API (codecapi.h)**
> <br/>
> New:
>
> - `eAVDecDDOperationalMode_PORTABLE16` — Dolby Digital portable operational mode with dialogue at -16 dBFS
>
> **Device Class GUIDs (devguid.h)**
> <br/>
> New:
>
> - `GUID_DEVCLASS_MIDIENDPOINT`, `GUID_DEVCLASS_PROXIMITY`, `GUID_DEVCLASS_SDHOST`, `GUID_DEVCLASS_SECURITYDEVICES`, `GUID_DEVCLASS_SOFTWAREDEVICE`, `GUID_DEVCLASS_USBDEVICE`, `GUID_DEVCLASS_USBFUNCTIONCONTROLLER` — Device setup class GUIDs
>
> **DHCP (DhcpCSdk.h / Dhcpv6cSdk.h)**
> <br/>
> New:
>
> - `OPTION_CAPTIVE_PORTAL` — DHCPv4 captive portal option (114)
> - `DHCPV6_OPTION_CAPTIVE_PORTAL` — DHCPv6 captive portal option (103)
>
> **Direct3D 11 (d3d11.h)**
> <br/>
> New:
>
> - `D3D11_DECODER_PROFILE_APV_VLD_422_10`, `..._422_12`, `..._444_10`, `..._444_12`, `..._4444_10`, `..._4444_12`, `..._400_10` — Advanced Professional Video (APV) decoder profile GUIDs (RFC 9924)
>
> **DirectX Video Acceleration (dxva.h)**
> <br/>
> New:
>
> - `DXVA_ModeAPV_VLD_422_10`, `..._422_12`, `..._444_10`, `..._444_12`, `..._4444_10`, `..._4444_12`, `..._400_10` — Advanced Professional Video (APV) DXVA profile GUIDs (RFC 9924)
> - `DXVA_PicEntry_APV` and related APV DXVA structures — Picture and slice data structures for APV decode
>
> **EAP Types (eaptypes.h)**
> <br/>
> New:
>
> - `EAP_FLAG_DISABLE_SESSION_RESUMPTION` — Flag to disable TLS session resumption
>
> **Media Engine (mfmediaengine.h)**
> <br/>
> New:
>
> - `IMFMediaEngineVideoRendererEffect` — Interface that allows an app to set a custom video renderer effect
>
> **TPM / Key Storage (ncrypt.h)**
> <br/>
> New:
>
> - `NCRYPT_PCP_SDDIDK_KEY` — Platform Crypto Provider SDDI DK key
>
> **Security Packages (NTSecPKG.h)**
> <br/>
> New:
>
> - `SecpkgFailureReason_GlobalSPN` — Failure reason indicating the target name resolved to a global SPN
>
> **OLE (oleidl.h)**
> <br/>
> New:
>
> - `DROPEFFECT_NEWTARGET` — Drop effect hint that the drag is over a new logical target (0x40000000)
> - `DROPEFFECT_BACKGROUNDTARGET` — Drop effect hint that the drag is over a background logical target (0x20000000)
>
> **Windows Definitions (winnt.h)**
> <br/>
> New:
>
> - `SECURITY_AGENTIC_PLATFORM_BASE_RID` — Base relative identifier (RID) for the agentic platform
>
> **Windows Hypervisor Platform (WinHvPlatformDefs.h)**
> <br/>
> New:
>
> - `LowerVtlGuestRequestSupport` — Synthetic processor feature bit for lower-VTL guest request support
>
> **Windows Update Errors (wuerror.h)**
> <br/>
> New:
>
> - `WU_E_FEATURE_CONTAINMENT_NOT_ENABLED` — Unexpected code execution when the feature is not enabled
> - `WU_E_UPDATE_SESSIONDATA_CONFLICT` — The specified session data conflicts with the existing value
> - `WU_E_DS_UNKNOWNSERVICE_NOTFOUND` — The service was not found in the data store
> - `WU_E_DS_UNKNOWNSERVICE_DELETEPENDING` — The service is pending deletion from the data store
> - `WU_E_DS_UNKNOWNSERVICE_REMOVED` — The service has been removed from the data store
> - `WU_E_UH_TIMEOUT` — The update handler operation timed out
> - `WU_E_UH_DRV_PREINSTALL_OPERATION_FAILED` — The driver update handler's pre-install operation failed

</details>

<details>
<summary>COM API updates</summary>

> **Direct3D 11 (d3d11.idl)**
> <br/>
> New:
>
> - `D3D11_DECODER_PROFILE_APV_VLD_422_10`, `..._422_12`, `..._444_10`, `..._444_12`, `..._4444_10`, `..._4444_12`, `..._400_10` — Advanced Professional Video (APV) decoder profile GUIDs (RFC 9924)
>
> **Media Engine (mfmediaengine.idl)**
> <br/>
> New:
>
> - `IMFMediaEngineVideoRendererEffect` — Interface that allows an app to set a custom video renderer effect
>
> **OLE (oleidl.idl)**
> <br/>
> New:
>
> - `DROPEFFECT_NEWTARGET` — Drop effect hint that the drag is over a new logical target (0x40000000)
> - `DROPEFFECT_BACKGROUNDTARGET` — Drop effect hint that the drag is over a background logical target (0x20000000)

</details>

---

## Build 10.0.28000.2114

Released: **May, 2026** <br><br>

<details>
<summary>WinRT API additions and updates</summary>

> **Windows.Devices.Printers**:
> <br/>
> Graduated from experimental to stable:
>
> - `IppAttributeConverter.ConvertPrintTicketToIppAttributesForPrinter(String, WorkflowPrintTicket, String)` — Print ticket to IPP attribute conversion
>
> **Windows.Graphics.Printing.Workflow**:
> <br/>
> Graduated from experimental to stable:
>
> - `PrintWorkflowPrinterJob.IsPassthroughJobWithAttributes` — Property indicating whether a print job is a passthrough job (renamed from `IsPassthroughJob`)

</details>

<details>
<summary>Win32 API additions and updates</summary>

> **Direct3D Kernel Mode (d3dkmthk.h)**
> <br/>
> New:
>
> - `_D3DKMT_QUERYFEATUREINTERFACE` — Query feature interface structure
>
> **Status Codes (ntstatus.h)**
> <br/>
> New:
>
> - `STATUS_SMB_ALTERNATIVE_PORT_CONFLICT` — SMB alternative port conflict status code
>
> **Power (poclass.h)**
> <br/>
> New:
>
> - `BATTERY_TEST_EXEMPT` — Battery test exemption flag
>
> **Error Codes (winerror.h)**
> <br/>
> New:
>
> - `FVE_E_METHOD_MISMATCH` — Full Volume Encryption method mismatch error
> - `ERROR_SMB_ALTERNATIVE_PORT_CONFLICT` — SMB alternative port conflict error
>
> **TPM / Key Storage (ncrypt.h)**
> <br/>
> New:
>
> - `NCRYPT_PCP_SDDIDK_OPERATION` — Platform Crypto Provider SDDI DK operation
> - `NCRYPT_PCP_AIKSTORE_PROPERTY` — AIK store property
> - `NCRYPT_PCP_EKSTORE_PROPERTY` — EK store property
> - `NCRYPT_PCP_SDDIDK_CONTEXT_PROPERTY` — SDDI DK context property
>
> **Content Index (NTQuery.h)**
> <br/>
> New:
>
> - `CI_VERSION_QUERY_METADATA` — Content index version query metadata
>
> **Security Packages (NTSecPKG.h)**
> <br/>
> New:
>
> - `SECPKG_CALL_AGENT_LOGON` — Security package agent logon call flag
>
> **Shell (shellapi.h)**
> <br/>
> New:
>
> - `ABC_OVERLAYDESKTOPICONS` — Overlay desktop icons flag
>
> **Windows Filtering Platform (fwpmtypes.h / fwpvi.h)**
> <br/>
> Removed:
>
> - `FWPM_LAYER_STATISTICS0_`, `FWPM_STATISTICS0_` — Filtering platform statistics structures
> - `FWPM_LAYER_STATISTICS`, `FWPM_STATISTICS` — Filtering platform statistics defines
>
> **Terminal Services Virtual Channels (tsvirtualchannels.h)**
> <br/>
> Removed:
>
> - `IWTSRemoteAppWindowInfoService` — Remote app window info service interface and related definitions

</details>

<details>
<summary>COM API updates</summary>

> **Windows Filtering Platform (fwpmtypes.idl)**
> <br/>
> Removed:
>
> - `FWPM_LAYER_STATISTICS0_`, `FWPM_STATISTICS0_` — Filtering platform statistics structures
>
> **Terminal Services Virtual Channels (tsvirtualchannels.idl)**
> <br/>
> Removed:
>
> - `IWTSRemoteAppWindowInfoService` — Remote app window info service interface
> - `GetLocalHwnd` — Get local window handle function

</details>

---

## Build 10.0.28000.1839

Released: **April, 2026** <br><br>

<details>
<summary>WinRT API additions and updates</summary>

> **Windows.Devices.Haptics** (UniversalApiContract 19.0):
> <br/>
> New properties on `KnownSimpleHapticsControllerWaveforms`:
>
> - `Collide` — Waveform ID for collision haptic feedback
> - `Align` — Waveform ID for alignment haptic feedback
> - `Step` — Waveform ID for step haptic feedback
> - `Grow` — Waveform ID for growth haptic feedback
>
> **Windows.Devices.Printers**:
> <br/>
> Graduated from experimental to stable:
>
> - `VirtualPrinterInstallationStatus` enum — Installation status values including `InstallationSucceeded`
> - `VirtualPrinterPreferredInputFormat` enum — Preferred input format values including `OpenXps`
> - `IVirtualPrinterInstallationParameters` interface
> - `IVirtualPrinterInstallationResult` interface
> - `IVirtualPrinterManagerStatics` interface
> - `IVirtualPrinterSupportedFormat` interface
> - `IVirtualPrinterSupportedFormatFactory` interface
> - `VirtualPrinterInstallationParameters` runtime class
> - `VirtualPrinterInstallationResult` runtime class
> - `VirtualPrinterSupportedFormat` runtime class
>
> **Windows.Media.ClosedCaptioning** (UniversalApiContract 15.0):
> <br/>
> New types:
>
> - `ClosedCaptionTheme` runtime class — Represents a closed caption theme with customization support
> - `IClosedCaptionTheme` interface — Properties: `Id`, `DisplayName`, `FontColor`, `ComputedFontColor`, `FontOpacity`, `FontSize`, `FontStyle`, `FontEffect`, `BackgroundColor`, `ComputedBackgroundColor`, `BackgroundOpacity`, `RegionColor`, `ComputedRegionColor`, `RegionOpacity`
> - `IClosedCaptionThemeStatics` interface — Methods: `GetAvailableThemes`, `GetSelectedTheme`, `TrySetSelectedTheme`; Events: `ThemesChanged`, `SelectedThemeChanged`

</details>

<details>
<summary>WinRT Experimental API additions</summary>

> **Windows.Storage.Search** (UniversalApiContract 19.0):
> <br/>
> New interface:
>
> - `IQueryOptionsAdditionalSearchSources` — Adds `IncludeCloudProviders` and `IncludeLocalSemanticIndex` properties to `QueryOptions`

</details>

<details>
<summary>Win32 API additions and updates</summary>

> **Bluetooth Hands-Free Profile (bthdef.h)**
> <br/>
> Added comprehensive Bluetooth Hands-Free Profile (HFP) feature constants:
>
> - `HFP_AG_SDP_SUPPORTED_FEATURE_*` — Audio Gateway SDP supported feature flags for three-way calling, echo cancellation, voice recognition, in-band ring tone, voice tag, wide-band speech, and more
> - `HFP_AG_BRSF_SUPPORTED_FEATURE_*` — Audio Gateway BRSF supported feature flags for three-way calling, echo cancellation, voice recognition, codec negotiation, and more
> - `HFP_HF_SDP_SUPPORTED_FEATURE_*` — Hands-Free SDP supported feature flags for echo cancellation, three-way calling, CLI presentation, voice recognition, and more
> - `HFP_HF_BRSF_SUPPORTED_FEATURE_*` — Hands-Free BRSF supported feature flags for echo cancellation, three-way calling, voice recognition, codec negotiation, and more
> - `HFP_NETWORK_NO_ABILITY_TO_REJECT`, `HFP_NETWORK_ABILITY_TO_REJECT` — Network call rejection capability flags
>
> **HID Usages (hidusage.h)**
> <br/>
> New haptics usage values:
>
> - `HID_USAGE_HAPTICS_WAVEFORM_COLLIDE`, `HID_USAGE_HAPTICS_WAVEFORM_ALIGN`, `HID_USAGE_HAPTICS_WAVEFORM_STEP`, `HID_USAGE_HAPTICS_WAVEFORM_GROW`
>
> **NVMe (nvme.h)**
> <br/>
> Fixed typo:
>
> - `NVME_LOG_PAGE_BOOT_PARTITON` renamed to `NVME_LOG_PAGE_BOOT_PARTITION`
>
> **Security / SSPI (sspi.h)**
> <br/>
> New GUID:
>
> - `SEC_WINNT_AUTH_DATA_TYPE_PLACEHOLDER` — Placeholder authentication data type
>
> **Security / LSA (ntlsa.h)**
> <br/>
> New agent-based authentication APIs:
>
> - `LsaCreateAgentAccount` — Creates an agent account
> - `LsaRetrieveAgentLogonCredential` — Retrieves agent logon credentials
> - `LsaEnumerateAgentAccounts` — Enumerates agent accounts
> - `LsaDeleteAgentAccount` — Deletes an agent account
> - `LsaGetAgentOwner` — Gets the agent owner
> - `LSA_AGENT_LOGON_CREDENTIAL` — Agent logon credential struct
> - `LSA_AGENT_ACCOUNT_INFO` — Agent account information struct
> - `LSA_AGENT_ACCOUNT_LIST` — List of agent accounts struct
>
> **Security / Authentication (NTSecPKG.h)**
> <br/>
> New definitions:
>
> - `KSecAllocateContextBuffer` — Function for allocating security context buffers
> - Added `extern "C"` guards for C++ compatibility
>
> **Content Indexing (NTQuery.h)**
> <br/>
> New define:
>
> - `CI_VERSION_CORRID` — Content index correlation ID version constant
>
> **Text Services (TextStor.h)**
> <br/>
> New defines:
>
> - `TS_SD_DISABLEWRITINGSUGGESTIONS` — Flag to disable writing suggestions
> - `TS_SS_MULTILINE` — Flag for multiline text store support
>
> **WRL Async (wrl/async.h)**
> <br/>
> Updated:
>
> - Async completion handling reworked for thread safety using `_InterlockedCompareExchange` and reference counting (`cCompleteDelegateRefCount_`)

</details>

<details>
<summary>COM API updates</summary>

> **Edition Upgrade Helper (EditionUpgradeHelper.idl)**
> <br/>
> Updated method:
>
> - `IClipServiceNotificationHelper::ShowToast` — Parameter list simplified from 5 BSTR parameters to `void`
>
> **Text Services Framework (TextStor.idl)**
> <br/>
> New constants:
>
> - `TS_SD_DISABLEWRITINGSUGGESTIONS` — Flag to disable writing suggestions
> - `TS_SS_MULTILINE` — Flag for multiline text store support

</details>

---

## Build 10.0.28000.1721

Released: **March, 2026** <br><br>

This is a major version bump to the **28000** SDK series.

<details>
<summary>WinRT API additions and updates</summary>

> **Windows.Devices.Haptics** (UniversalApiContract 19.0):
> <br/>
> New types:
>
> - `HapticDeviceType` enum — Defines haptic device types: `None`, `Generic`, `Pen`, `Touchpad`, `Mouse`
> - `HapticsControllerOverrideToken` struct — Token for managing haptics controller overrides
> - `IInputHapticsManager` interface — Provides per-thread haptics management with methods for sending waveforms, controlling duration/play count, stopping feedback, and overriding haptics controllers
> - `IInputHapticsManagerStatics` interface — Static methods: `IsSupported`, `IsHapticDevicePresent`, `GetForCurrentThread`, `TryGetForThread`
> - `InputHapticsManager` runtime class
>
> **Windows.ApplicationModel.Contacts.Provider** (UniversalApiContract 19.0):
> <br/>
> New types:
>
> - `IContactProvider` interface — Provides `GetContactFromRemoteIdAsync` method and `ContactListId` property for contact provider scenarios

</details>

<details>
<summary>WinRT Experimental API additions (UniversalApiContract 20.0)</summary>

> **Windows.Devices.Printers**:
> <br/>
> New types:
>
> - `IppAttributeGroupKind` enum — Defines IPP attribute group kinds: `Printer`, `Job`, `Operation`
> - `IIppAttributeConverterStatics` interface — Provides `ConvertPrintTicketToIppAttributesForPrinter`, `ConvertBufferToIppAttributes`, `ConvertIppAttributesToBuffer`
> - `IppAttributeConverter` runtime class
> - `IPdlPassthroughProvider2` interface — Adds `IsPassthroughWithJobAttributesSupported` property and `StartPrintJobWithIppJobAttributes` method
>
> **Windows.Graphics.Printing.PrintSupport**:
> <br/>
> New types:
>
> - `IPrintSupportPrintDeviceCapabilitiesChangedEventArgs5` interface — Adds `SetPdlPassthroughWithJobAttributesSupported` method
>
> **Windows.Graphics.Printing.Workflow**:
> <br/>
> New types:
>
> - `IPrintWorkflowPrinterJob3` interface — Adds `IsPassthroughJob` property, `GetPassthroughJobAttributes`, and `GetPassthroughJobOperationAttributes` methods
>
> **Windows.UI.Shell.Tasks**:
> <br/>
> New types:
>
> - `IAppTaskInfo2` interface — Adds `Id` and `HiddenByUser` properties and `UpdateDeepLink` method
> - `AppTaskContract` version bumped from 1.0 to 2.0

</details>

<details>
<summary>Win32 API additions and updates</summary>

> **Video Encoding — D3D12 Reconstructed Picture Output (codecapi.h / mfapi.h)**
> <br/>
> New enum and properties for D3D12-based video encoder reconstructed picture output:
>
> - `eAVEncVideoD3D12ReconstructedPictureOutputMode` enum — Values: `None`, `Copy`, `Shared`
> - `CODECAPI_AVEncVideoD3D12ReconstructedPictureOutputMode` codec API GUID
> - `MFSampleExtension_VideoEncodeD3D12ReconstructedPicture` Media Foundation sample extension GUID
>
> **HTTP Server API (http.h)**
> <br/>
> New server property and struct:
>
> - `HttpServerRequestInfoProperty` (=19) — New server property to enable optional request info fields
> - `HTTP_REQUEST_INFO_PROPERTY_INFO` struct with `HTTP_REQUEST_INFO_FLAG_INITIAL_TTL` flag
> - `HttpFeatureTlsHandshakePerformanceCounters` (=17) — New HTTP feature for TLS handshake performance counters
>
> **Graphics / Display Driver (d3dukmdt.h)**
> <br/>
> New driver feature:
>
> - `DXGK_DRIVER_FEATURE_PANEL_BUFFER_CONTROL` (=46) and corresponding `DXGK_FEATURE_PANEL_BUFFER_CONTROL` feature ID
>
> **Event Tracing (evntprov.h / evntcons.h)**
> <br/>
> New definitions:
>
> - `EVENT_DATA_DESCRIPTOR_TYPE_RESERVED1` (=4) — Reserved event data descriptor type
> - `EventProviderSetReserved2` — New value in `EVENT_INFO_CLASS` enum
> - `EVENT_HEADER_FLAG_RESERVED1` (0x0400) — New event header flag
>
> **Storage Provider Properties (propkey.h)**
> <br/>
> New property:
>
> - `PKEY_StorageProviderUserAccountKind` — Identifies the account kind (Unknown, Consumer, Business) for the authenticated storage provider user
>
> **User Input (WinUser.h)**
> <br/>
> New function:
>
> - `ConvertPrimaryPointerToMouseDrag` — Converts primary pointer input to a mouse drag operation
>
> Updated struct:
>
> - `TOUCHPAD_PARAMETERS_V2` — Improved C/C++ layout compatibility
>
> **WebAuthn Plugin API (webauthnplugin.h)**
> <br/>
> Graduated from experimental to stable:
>
> - `WEBAUTHN_PLUGIN_ADD_AUTHENTICATOR_OPTIONS_2` (previously `EXPERIMENTAL_WEBAUTHN_PLUGIN_ADD_AUTHENTICATOR_OPTIONS_2`)
> - `WEBAUTHN_PLUGIN_UPDATE_AUTHENTICATOR_DETAILS_2` (previously `EXPERIMENTAL_WEBAUTHN_PLUGIN_UPDATE_AUTHENTICATOR_DETAILS_2`)
> - `WEBAUTHN_PLUGIN_USER_VERIFICATION_REQUEST_2` (previously `EXPERIMENTAL_WEBAUTHN_PLUGIN_USER_VERIFICATION_REQUEST_2`)
> - `WebAuthNPluginAddAuthenticator2`, `WebAuthNPluginUpdateAuthenticatorDetails2`, `WebAuthNPluginPerformUserVerification2` functions
>
> **Rust Bindgen Compatibility (ntdef.h / winnt.h)**
> <br/>
> Updated:
>
> - `DECLSPEC_NOINITALL` macro now excludes Rust bindgen passes via `!defined(RUST_BINDGEN)`

</details>

<details>
<summary>COM API updates</summary>

> **Shell Object IDL (ShObjIdl_core.idl)**
> <br/>
> Updated:
>
> - `IAttachmentExecute2` — Method comments corrected: `Save2()` renamed to `SaveNoVirusCheck()`, `SaveWithUI2()` renamed to `SaveWithUINoVirusCheck()`

</details>

---

## 26100 versions

## Build 10.0.26100.9457

Released: **September, 2026** <br><br>

<details>
<summary>WinRT API additions and updates</summary>

> **Windows.ApplicationModel.Overlay**:
> <br/>
> New:
>
> - `OverlayContract`: New API contract for the `Windows.ApplicationModel.Overlay` namespace
> - `OverlayApp`, `OverlayAppOptions`, `OverlayCommand`, `OverlayCommandSource`: New overlay app and command types
> - `OverlayActivatedEventArgs`, `OverlayDisconnectedEventArgs`, `OverlayVisualTransitionEventArgs`: New overlay event argument types
> - `OverlayTransitionAnimation`, `OverlayVisualState`: New overlay visual state and transition types
>
> **Windows.Graphics.DirectX**:
> <br/>
> New:
>
> - `DirectXColorSpace.RgbFullG10NoneP2020`, `DirectXColorSpace.RgbFullG22ExtNoneP709`, `DirectXColorSpace.RgbFullG22NoneP3`: New color space values
>
> **Windows.Networking.Vpn**:
> <br/>
> New:
>
> - `VpnChannel.ConnectionDetail`, `VpnChannel.DisconnectReason`: Get details about the current connection and the reason it was disconnected
> - `VpnChannel.SetErrorMessage(String, UInt32)`: New overload that sets an error message with an error code
> - `VpnConnectionDetailsPreview`: Class exposing the connection `Type` and `Attempt` count
> - `VpnConnectionTypePreview`, `VpnDisconnectReasonPreview`: Enumerations describing how a connection was started and why it ended
> - `VpnManagementAgent.GetAlwaysOnActiveProfile`, `VpnManagementAgent.GetAlwaysOnActiveProfileAsync`, `VpnManagementAgent.SetAlwaysOnActiveProfile`, `VpnManagementAgent.SetAlwaysOnActiveProfileAsync`: Get or set the active always-on VPN profile

</details>

<details>
<summary>Win32 API additions and updates</summary>

> **Security and Identity (winnt.h)**
> <br/>
> New anti-tamper and process isolation support:
>
> - `SECURITY_ISOLATION_CONFIGURATION` and its `_GENERAL`, `_DEBUG`, `_UI`, `_PROCESS`, and `_SIGNING` sub-structures: Isolation configuration passed at process creation
> - `SECURITY_ANTITAMPER_POLICY` and related structures (`SECURITY_ANTITAMPER_POLICY_DEBUG`, `SECURITY_ANTITAMPER_POLICY_PROCESS`, `SECURITY_ANTITAMPER_POLICY_SIGNING`, `SECURITY_ANTITAMPER_POLICY_MODULES`, `SECURITY_ANTITAMPER_IDENTITY`, `SECURITY_ANTITAMPER_ENTITLEMENT`), plus `SECURITY_ANTITAMPER_POLICY_PRESENT_*` flags: Anti-tamper policy definitions
> - `SECURITY_ANTI_TAMPER_AUTHORITY` and `SECURITY_ANTI_TAMPER_*_RID` values: Anti-tamper SID authority and RIDs
> - `SYSTEM_MANDATORY_APP_ACCESS_ALLOWED_ACE_TYPE`, `SYSTEM_MANDATORY_ACCESS_ALLOWED_ACE_TYPE`, `MANDATORY_ACCESS_SECURITY_INFORMATION`: New ACE types and security information flag
> - `TokenHasTamperProtection`, `TokenAppIdentitySid`, `TokenAppInstanceSid`, `TokenAppSuiteSid`, `TokenEntitlements`, `TokenAgentId`: New `TOKEN_INFORMATION_CLASS` values
>
> **Process Creation (WinBase.h)**
> <br/>
> New:
>
> - `PROC_THREAD_ATTRIBUTE_ISOLATION_CONFIGURATION`: Process attribute that applies a `SECURITY_ISOLATION_CONFIGURATION`
> - `PROC_THREAD_ATTRIBUTE_SECURITY_ENVIRONMENT`: Process attribute for the security environment
>
> Updated:
>
> - `ProcThreadAttributeContainmentConfiguration` and `ProcThreadAttributeDesktopAppIdentityPolicy` changed from 31 and 32 to 33 and 34
>
> **User Profiles (UserEnv.h)**
> <br/>
> New:
>
> - `PT_COMPOSABLE_AGENT`, `PT_SHELL_AGENT`: Profile types for isolation-session agents
>
> **DirectX Graphics Infrastructure (dxgicommon.h)**
> <br/>
> New:
>
> - `DXGI_COLOR_SPACE_RGB_FULL_G10_NONE_P2020`, `DXGI_COLOR_SPACE_RGB_FULL_G22EXT_NONE_P709`, `DXGI_COLOR_SPACE_RGB_FULL_G22_NONE_P3`: New color space values
>
> **Media Foundation (mfapi.h / dxva.h)**
> <br/>
> New:
>
> - `MFT_DECODER_AUTO_POSTPROCESS`: Enables automatic post-processing after decode
> - `MFSampleExtension_AverageBitrate`, `MFSampleExtension_ScenarioInfo`: Per-sample bitrate target and encoding scenario attributes
> - `DXVA_PicParams_HEVC`: `EncoderBitrateHint`, `EncoderQualityHint`, and `ContentAwareHint` bit fields replace `ReservedBits6`
>
> **WinHTTP (winhttp.h)**
> <br/>
> New:
>
> - `WinHttpConnectionSetProxyInfo`, `WinHttpConnectionDeleteProxyInfo`, `WINHTTP_CONNECTION_PROXY_INFO`, and related types: Set or delete the proxy for a connection
> - `WinHttpConnectionUpdateIfIndexTable`, `WINHTTP_CONNECTION_IFINDEX_LIST`: Map connections to interface indexes
> - `WinHttpConnectionSetPolicyEntries`, `WinHttpConnectionDeletePolicyEntries`, `WinHttpConnectionDeletePolicyEntriesByAppSid`, `WINHTTP_CONNECTION_POLICY_ENTRY_LIST`, `WINHTTP_CONNECTION_POLICY_TAG`: Manage connection policy entries
> - `WINHTTP_CONNECTION_POLICY_ALLOW_DEFAULT_INTERFACE_SELECTION`, `WINHTTP_FEATURE_CONNECTION_PROXY_EX`: New policy flag and feature value
>
> **DNS (WinDNS.h)**
> <br/>
> New:
>
> - `DnsConnectionDeletePolicyEntriesByAppSid`: Deletes DNS connection policy entries for an app SID
> - `DNS_CONNECTION_POLICY_ALLOW_DEFAULT_INTERFACE_SELECTION`: New policy entry flag
>
> **Networking (wlantypes.h)**
> <br/>
> New:
>
> - `DOT11_AUTH_ALGO_PQC_1X` / `DOT11_AUTH_ALGORITHM_PQC_1X`: Wi-Fi PQC 802.1X authentication algorithm
>
> **Print (prnasntp.h)**
> <br/>
> New:
>
> - `IID_IPrintAsyncCookie`, `IID_IPrintAsyncNewChannelCookie`, `IID_IAsyncGetSendNotificationCookie`, `IID_IAsyncGetSrvReferralCookie`: Interface IDs for asynchronous print notification
>
> **USB (usbspec.h)**
> <br/>
> New:
>
> - `USB_DEVICE_CLASS_RVC`: USB device class code
>
> **Status and Error Codes (ntstatus.h / winerror.h)**
> <br/>
> New:
>
> - `STATUS_SPACES_API_VERSION_MISMATCH`, `STATUS_SPACES_METADATA_SIZE_INVALID`, `ERROR_SPACES_API_VERSION_MISMATCH`, `ERROR_SPACES_METADATA_SIZE_INVALID`: Storage Spaces error codes
> - `FVE_E_WIM_TRUST_DISABLED_BY_POLICY`: BitLocker can't trust the WinRE image because the trust mechanism is disabled by policy
>
> **New headers**
> <br/>
>
> - `i3c.h`: I3C protocol types and definitions
> - `wini3c.h`: User-mode APIs for discovering and communicating with I3C targets
> - `processmodel.h`: APIs for creating, querying, and managing process security environments and learning-mode traces

</details>

<details>
<summary>COM API updates</summary>

> **DirectX Graphics Infrastructure (dxgicommon.idl)**
> <br/>
> New:
>
> - `DXGI_COLOR_SPACE_RGB_FULL_G10_NONE_P2020`, `DXGI_COLOR_SPACE_RGB_FULL_G22EXT_NONE_P709`, `DXGI_COLOR_SPACE_RGB_FULL_G22_NONE_P3`: New color space values

</details>

---

## Build 10.0.26100.9169

Released: **August, 2026** <br><br>

<details>
<summary>WinRT API additions and updates</summary>

> **Windows.Management.Update**:
> <br/>
> Updated:
>
> - `WindowsSoftwareUpdateIdentity`, `WindowsSoftwareUpdateIdentityType`, `WindowsSoftwareUpdateCategory`: New identity and category types for describing a software update
> - `WindowsUpdateManagerScanMode` and `WindowsUpdateManager.PerformScan`: Scanning now takes a scan mode instead of a scan options object
> - `WindowsSoftwareUpdate.IsSeeker`, `WindowsSoftwareUpdate.UpdateCategory`, `WindowsSoftwareUpdate.UpdateIdentity`, `WindowsSoftwareUpdate.Properties`, `WindowsSoftwareUpdate.GetPropertyValue`: Additional update metadata and property access
>
> **Windows.System**:
> <br/>
> New:
>
> - `User.GetUserAgeRangeAsync`: Gets the age range associated with the user
> - `User.GetAgeVerificationStatusAsync`: Gets the age verification status of the user
> - `UserAgeRange`: Enumeration describing the user's age range
> - `UserAgeVerificationStatus`: Enumeration describing the user's age verification status
>
> **Windows.UI.Notifications**:
> <br/>
> New:
>
> - `ToastNotification.IsExpandableContentSupported`: Indicates whether expandable toast content is supported
>
> **Windows.UI.Input**:
> <br/>
> New:
>
> - `GamepadKeyRoutingConfiguration`: Runtime class that configures gamepad key routing
> - `GamepadKeyRoutingConfiguration.IsSupported`: Indicates whether gamepad key routing configuration is supported
> - `GamepadKeyRoutingConfiguration.IsKeyRoutingEnabled`: Gets whether gamepad key routing is enabled
> - `GamepadKeyRoutingConfiguration.TrySetKeyRoutingEnabled`: Attempts to enable or disable gamepad key routing
>
> **Windows.Devices.WiFiDirect.Services**:
> <br/>
> Deprecated:
>
> - The Wi-Fi Direct Services APIs are now deprecated and might not work on all platforms

</details>

<details>
<summary>Win32 API additions and updates</summary>

> **Cryptography (wincrypt.h)**
> <br/>
> New post-quantum cryptography (PQC) and CMS support:
>
> - Composite ML-DSA and ML-KEM OIDs (for example `szOID_MLDSA44_ECDSA_P256_SHA256`, `szOID_MLKEM768_ECDH_P256_SHA3_256`) pairing ML-DSA/ML-KEM with classical ECDSA/ECDH
> - NIST AES-CCM and AES-GCM OIDs (`szOID_NIST_AES128_CCM` through `szOID_NIST_AES256_GCM`)
> - `szOID_RSA_HKDF_WITH_SHA256`: HKDF key-derivation OID
> - Authenticated enveloped data: `CMSG_AUTH_ENVELOPED`, `CMSG_AUTH_ENVELOPED_ENCODE_INFO`, and `szOID_RSA_authEnvelopedData`
> - KEM recipient info: `CMSG_KEM_RECIPIENT`, `CMSG_KEM_RECIPIENT_ENCODE_INFO`, and `szOID_ORI_KEM`
> - Endorsement-key enrollment v2 OIDs (`szOID_ENROLL_V2_EK_ALGORITHM`, `szOID_ENROLL_V2_ATTESTATION_STATEMENT`, and related)
> - `szOID_PREHASH`: Prehash OID
>
> **WebAuthn (webauthn.h)**
> <br/>
> New:
>
> - `WEBAUTHN_COSE_ALGORITHM_ML_DSA_44`, `WEBAUTHN_COSE_ALGORITHM_ML_DSA_65`, `WEBAUTHN_COSE_ALGORITHM_ML_DSA_87`: ML-DSA COSE algorithm identifiers
>
> **Media Foundation codecs (codecapi.h)**
> <br/>
> New:
>
> - `CODECAPI_AVEncAV1EncoderOperatingMode` and `eAV1EncoderOperatingMode`: Configure the AV1 encoder operating mode
>
> **Direct3D 12 (d3d12.h)**
> <br/>
> New:
>
> - `ID3D12DeviceStatistics` with `GetStateObjectStatistics`, plus `D3D12_STATE_OBJECT_STATISTICS` and `D3D12_CREATE_STATE_OBJECT_STATISTICS`: Query statistics for a state object
>
> **Process Creation (WinBase.h)**
> <br/>
> New:
>
> - `PROC_THREAD_ATTRIBUTE_DESKTOP_APP_IDENTITY_POLICY`, `PROCESS_CREATION_DESKTOP_APP_IDENTITY_ENABLE`, `PROCESS_CREATION_DESKTOP_APP_IDENTITY_DISABLE`: Control desktop app identity for a new process
>
> **Shell Properties (propkey.h)**
> <br/>
> New:
>
> - `PKEY_Devices_WiFiAware_IsSupported`: Indicates whether Wi-Fi Aware is supported
> - `PKEY_ItemFolderPathDisplayNarrowNamespaceRelative`: Namespace-relative folder path for display
>
> **Status and Error Codes (ntstatus.h / winerror.h)**
> <br/>
> New:
>
> - `STATUS_FIPS_FAILURE` and `NTE_FIPS_FAILURE`: A cryptographic operation failed FIPS validation
>
> **Networking (ws2def.h)**
> <br/>
> New:
>
> - `AI_EXTRA_UNTRUSTED_QUERY`: Reserved addrinfo hint flag

</details>

<details>
<summary>COM API updates</summary>

> **Direct3D 12 (d3d12.idl)**
> <br/>
> New:
>
> - `ID3D12DeviceStatistics` with `GetStateObjectStatistics`: Query statistics for a state object

</details>

---

## Build 10.0.26100.8876

Released: **July, 2026** <br><br>

<details>
<summary>WinRT API additions and updates</summary>

> **Windows.ApplicationModel.DataTransfer**:
> <br/>
> New:
>
> - `DataPackageOperation.NewTarget`: Hint indicating the drag is over a new logical target (for example, individual files and folders on the desktop)
> - `DataPackageOperation.BackgroundTarget`: Hint indicating the drag is over a logical target that represents the background (for example, the desktop itself)
>
> **Windows.Devices.Printers**:
> <br/>
> Graduated from experimental to stable:
>
> - `IIppPrintDevice5`: IPP print device interface
> - `IIppPrintDeviceInstallationResult`: Result of an IPP print device installation
> - `IReplaceDevicePropertiesResult`: Result of a replace-device-properties operation
>
> **Windows.Graphics.Printing.PrintSupport**:
> <br/>
> Graduated from experimental to stable:
>
> - `IPrintSupportAppInfo`: Provides information about the print support app
> - `IPrintSupportEnterpriseManagementUIEventArgs`: Event arguments for print support enterprise management UI
> - `IPrintSupportPrintTicketValidationRequestedEventArgs`: Event arguments for print ticket validation requests
>
> **Windows.Graphics.Printing.Workflow**:
> <br/>
> Graduated from experimental to stable:
>
> - `IPrintWorkflowJobBackgroundSession3`: Print workflow background session interface
> - `IPrintWorkflowPdlConverter3`: Print workflow PDL converter interface
> - `IPrintWorkflowPdlModificationRequestedEventArgs`: Event arguments for PDL modification requests
> - `IPrintWorkflowPrinterJobStatusChangedEventArgs`: Event arguments for printer job status changes
> - `IPrintWorkflowXpsObjectModelProvider`: Provides access to the XPS object model
> - `IPrintWorkflowObjectModelProvider`: Provides access to the print workflow object model
>
> **Windows.System.Power**:
> <br/>
> New:
>
> - `EnergySaverStatus2`: Enumeration describing the energy saver state (`Unknown`, `Off`, `Standard`, `HighSavings`)
> - `PowerManager.EnergySaverStatus2`: Gets the current energy saver status
> - `PowerManager.IsEnergySaverStatus2Supported`: Indicates whether `EnergySaverStatus2` is supported on the device
> - `PowerManager.EnergySaverStatus2Changed`: Fires when the energy saver status changes
>
> **Windows.System.Profile**:
> <br/>
> New:
>
> - `RetailInfo.IsDemoModeEnabledEx`: Indicates whether retail demo mode is enabled
>
> **Windows.UI.Input**:
> <br/>
> Updated:
>
> - `TouchpadGlobalAction`: Renamed `ThreeFingerPressDown`/`FourFingerPressDown`/`FiveFingerPressDown` to `ThreeFingerPress`/`FourFingerPress`/`FiveFingerPress`, and `ThreeFingerPressUp`/`FourFingerPressUp`/`FiveFingerPressUp` to `ThreeFingerRelease`/`FourFingerRelease`/`FiveFingerRelease`

</details>

<details>
<summary>WinRT Experimental API additions</summary>

> **Windows.System.RemoteDesktop.Provider**:
> <br/>
> New (experimental):
>
> - `RemoteDesktopRegistrar.ConnectionCenterRequested`: Event raised when the connection center is requested
>
> **Windows.UI.Input**:
> <br/>
> New (experimental):
>
> - `GamepadNavigationConfiguration`: Runtime class that configures gamepad-based navigation
> - `GamepadNavigationConfiguration.NavigationEnabled`: Gets whether gamepad navigation is enabled
> - `GamepadNavigationConfiguration.TrySetNavigationEnabled`: Attempts to enable or disable gamepad navigation
> - `GamepadNavigationConfiguration.TryGetForCurrentProcess`: Gets the configuration for the current process
> - `GamepadNavigationConfiguration.IsSupported`: Indicates whether gamepad navigation configuration is supported

</details>

<details>
<summary>Win32 API additions and updates</summary>

> **App Model (appmodel.h)**
> <br/>
> New:
>
> - `PackageOrigin2`: Enumeration describing the origin of a staged package (adds `LineOfBusiness` and `SignedSBOM` values)
> - `GetStagedPackageOrigin2`: Retrieves the `PackageOrigin2` of a staged package
> - `AppModelPackageFeature`: Enumeration of queryable package features (`SignedSBOM`)
> - `IsPackageFeatureSupported`: Queries whether a package feature is currently available or enabled
>
> **Cryptography (bcrypt.h / ncrypt.h)**
> <br/>
> New post-quantum cryptography (PQC) support:
>
> - `BCRYPT_COMPOSITE_MLDSA_ALGORITHM` / `BCRYPT_COMPOSITE_MLKEM_ALGORITHM`: Composite ML-DSA and ML-KEM algorithm identifiers, with corresponding algorithm handles, key blob types, magics, and parameter-set names
> - `BCRYPT_PARAMETER_SET_NAMES` / `BCRYPT_PARAMETER_SET_KEY_BLOB`: Structures for enumerating and importing parameter-set keys
> - `NCRYPT_COMPOSITE_MLDSA_ALGORITHM` / `NCRYPT_COMPOSITE_MLKEM_ALGORITHM` and algorithm groups: CNG key storage support for composite ML-DSA and ML-KEM
> - `NCRYPT_PAD_PQDSA_FLAG`, `NCRYPT_MLDSA_EXTERNAL_MU_FLAG`: Padding and signing flags for PQC signatures
> - New TPM platform crypto provider (PCP) properties
>
> **Bug Codes (bugcodes.h)**
> <br/>
> New:
>
> - `ASSERTBUGCODE_I3CHOST_DRIVER`: Assertion bug code for the I3C host driver
>
> **Direct3D 11 (d3d11.h)**
> <br/>
> New:
>
> - `D3D11_DECODER_PROFILE_APV_VLD_422_10`, `..._422_12`, `..._444_10`, `..._444_12`, `..._4444_10`, `..._4444_12`, `..._400_10`: Advanced Professional Video (APV) decoder profile GUIDs (RFC 9924)
>
> **DirectX Kernel (d3dkmthk.h / d3dukmdt.h)**
> <br/>
> New:
>
> - `D3DKMT_QUERYFEATUREINTERFACE` and `D3DKMTQueryFeatureInterface`: Query a kernel-mode feature interface
> - `DXGK_FEATURE_*_VERSION` defines and `DXGK_QUERYFEATURESUPPORT2_VERSION`: DXGK feature version identifiers
> - `D3DDDI_SEGMENTPREFERENCE2`: Segment-preference structure with large-page preference support
>
> **Device Class GUIDs (devguid.h)**
> <br/>
> New:
>
> - Additional device setup class GUIDs
>
> **DirectX Video Acceleration (dxva.h)**
> <br/>
> New:
>
> - `DXVA_ModeAPV_VLD_422_10`, `..._422_12`, `..._444_10`, `..._444_12`, `..._4444_10`, `..._4444_12`, `..._400_10`: Advanced Professional Video (APV) DXVA profile GUIDs (RFC 9924)
> - `DXVA_PicEntry_APV` and related APV DXVA structures: Picture and slice data structures for APV decode
>
> **EAP Types (eaptypes.h)**
> <br/>
> New:
>
> - `EAP_FLAG_DISABLE_SESSION_RESUMPTION`: Flag to disable TLS session resumption
>
> **Media Foundation (mfidl.h)**
> <br/>
> New:
>
> - `IMFDXGIScheduler`, `IMFDXGISchedulerClient`, `IMFDXGISchedulerRegistration`: Interfaces for DXGI-based media scheduling
> - `MF_DXGI_SCHEDULING_PRIORITY`: Enumeration of DXGI scheduling priorities
>
> **Media Engine (mfmediaengine.h)**
> <br/>
> New:
>
> - `IMFMediaEngineVideoRendererEffect`: Interface that allows an app to set a custom video renderer effect
>
> **Storage (ntddstor.h / winioctl.h)**
> <br/>
> New:
>
> - Structures supporting storage paging-device dump collection
>
> **Status Codes (ntstatus.h)**
> <br/>
> New:
>
> - `STATUS_DEVICE_NACKED`: The device rejected the request
> - `STATUS_SMB_ALTERNATIVE_PORT_CONFLICT`: SMB alternative port conflict
>
> **Power (poclass.h)**
> <br/>
> New:
>
> - `BATTERY_TEST_EXEMPT`: Battery flag indicating the battery is exempt from testing
>
> **Process Creation (WinBase.h)**
> <br/>
> New:
>
> - `PROC_THREAD_ATTRIBUTE_CONTAINMENT_CONFIGURATION`: Process/thread attribute for containment configuration
>
> **Windowing and Input (WinUser.h)**
> <br/>
> New:
>
> - `WM_STOPINERTIA`, `WM_ENDINERTIA`: Window messages for inertia handling
> - `GetPointerTouchpadInfo`, `GetPointerTouchpadInfoHistory`, `GetPointerFrameTouchpadInfo`, `GetPointerFrameTouchpadInfoHistory`: Retrieve precision-touchpad pointer information
> - `CreateSyntheticPointerDevice2`: Creates a synthetic pointer device from `SYNTHETIC_DEVICE_CREATION_PARAMS`
> - `SYNTHETIC_DEVICE_CREATION_OPTIONS`, `SYNTHETIC_DEVICE_CREATION_PARAMS`: Options and parameters for synthetic pointer device creation
> - `TOUCHPAD_ACTION` and `InjectTouchpadAction`: Enumeration and function for injecting synthetic touchpad actions
> - `ReportWindowContentInertia`: Reports the start and end of window content inertia
> - `RegisterTouchpadCapableWindow`, `RegisterTouchpadCapableThread`, `SetMaxTouchpadSensitivity`: Opt in to and configure precision-touchpad input
>
> **Security (winnt.h)**
> <br/>
> New:
>
> - `SECURITY_SHADOWADMINACCOUNT_RID`, `SECURITY_AGENTIC_PLATFORM_BASE_RID`: Well-known security identifier values
> - `SECURITY_CONTAINMENT_CONFIGURATION`: Structure describing containment configuration
> - Heap memory usage structures
>
> **Error Codes (winerror.h / wuerror.h / deliveryoptimizationerrors.h / slerror.h)**
> <br/>
> New:
>
> - UTC, per-processor, device-NACKED, and SMB error codes in `winerror.h`
> - New Windows Update (`WU_E_*`) and Delivery Optimization (`DO_E_*`) error codes
> - `SL_ACS` licensing error code
>
> **Terminal Services (wtsdefs.h / wtsprotocol.h)**
> <br/>
> New:
>
> - WRDS credential scenario GUIDs
> - `IWRdsProtocolConnection3_Experimental`: Experimental protocol connection interface
>
> **OLE (oleidl.h)**
> <br/>
> New:
>
> - `DROPEFFECT_NEWTARGET`, `DROPEFFECT_BACKGROUNDTARGET`: Drop-effect hints matching the new `DataPackageOperation` values

</details>

<details>
<summary>COM API updates</summary>

> **Media Foundation (Mfidl.h)**
> <br/>
> New:
>
> - `IMFDXGIScheduler`, `IMFDXGISchedulerClient`, `IMFDXGISchedulerRegistration` and `MF_DXGI_SCHEDULING_PRIORITY`: DXGI media scheduling interfaces and enumeration
>
> **Media Engine (mfmediaengine.h)**
> <br/>
> New:
>
> - `IMFMediaEngineVideoRendererEffect`: Interface for setting a custom video renderer effect
>
> **Audio (mmdeviceapi.h)**
> <br/>
> New:
>
> - `PKEY_AudioEndpoint_StableId`: Property key for a stable audio endpoint identifier
>
> **Direct3D 11 (d3d11.h)**
> <br/>
> New:
>
> - APV decoder profile GUIDs (RFC 9924)
>
> **OLE (oleidl.h)**
> <br/>
> New:
>
> - `DROPEFFECT_NEWTARGET`, `DROPEFFECT_BACKGROUNDTARGET`: Drop-effect hints

</details>

---

## Build 10.0.26100.8249

Released: **April, 2026** <br><br>

<details>
<summary>WinRT API additions and updates</summary>

> **Windows.Devices.Printers**:
> <br/>
> Updated methods:
>
> - `IIppAttributeConverterStatics.ConvertPrintTicketToIppAttributesForPrinter` — Now accepts an additional `targetPdlFormat` parameter
>
> Graduated from experimental to stable:
>
> - `IppAttributeConverter` runtime class
> - `IppAttributeGroupKind` enum
> - `IPdlPassthroughProvider2` interface
>
> **Windows.Graphics.Printing.PrintSupport**:
> <br/>
> Graduated from experimental to stable:
>
> - `IPrintSupportPrintDeviceCapabilitiesChangedEventArgs5` — Interface with `SetPdlPassthroughWithJobAttributesSupported` method
>
> New types:
>
> - `PrintSupportEnterpriseManagementUIEventArgs` — Implements `IActivatedEventArgs` and `IActivatedEventArgsWithUser` for enterprise management UI activation scenarios
>
> **Windows.Graphics.Printing.Workflow**:
> <br/>
> Graduated from experimental to stable:
>
> - `IPrintWorkflowPrinterJob3` — Interface with passthrough attribute support
>
> Updated properties:
>
> - `IsPassthroughJob` renamed to `IsPassthroughJobWithAttributes`

</details>

<details>
<summary>WinRT Experimental API additions</summary>

> **Windows.AI.Agents.Mcp**:
> <br/>
> New interface:
>
> - `IMcpMessageFilterExperimental2` — Adds `Initialize` method with client/server process identifiers and IDs, plus `OnMessage` for MCP message filtering
>
> **Windows.Devices.Haptics**:
> <br/>
> New properties on `KnownSimpleHapticsControllerWaveforms`:
>
> - `Collide` — Waveform ID for collision haptic feedback
> - `Align` — Waveform ID for alignment haptic feedback
> - `Step` — Waveform ID for step haptic feedback
> - `Grow` — Waveform ID for growth haptic feedback
>
> **Windows.Graphics.Capture**:
> <br/>
> New interfaces:
>
> - `IDirect3D11CaptureFrame3` — Adds `ConfigurationIteration` property to capture frames
> - `IGraphicsCaptureSession7` — Adds `ConfigurationIteration` property and window exclusion list management
> - `IDisplayGraphicsCaptureSession` — Display-specific graphics capture session
>
> New methods:
>
> - `SetWindowExclusionList` — Sets a list of windows to exclude from capture
> - `GetWindowExclusionList` — Gets the current window exclusion list
>
> **Windows.Media.ClosedCaptioning**:
> <br/>
> New types:
>
> - `ClosedCaptionTheme` — Represents a closed caption theme with customization support
>
> New methods:
>
> - `GetAvailableThemes` — Retrieves available closed caption themes
> - `GetSelectedTheme` — Gets the currently selected theme
> - `TrySetSelectedTheme` — Attempts to set the selected theme
>
> New events:
>
> - `SelectedThemeChanged` — Fires when the selected closed caption theme changes

</details>

<details>
<summary>Win32 API additions and updates</summary>

> **Event Tracing (evntprov.h / evntcons.h)**
> <br/>
> New definitions:
>
> - `EVENT_DATA_DESCRIPTOR_TYPE_RESERVED1` — Reserved event data descriptor type
> - `EventProviderSetReserved2` — New value in `EVENT_INFO_CLASS` enum
> - `EVENT_HEADER_FLAG_RESERVED1` — New event header flag
>
> **HID Usages (hidusage.h)**
> <br/>
> New haptics usage values:
>
> - `HID_USAGE_HAPTICS_WAVEFORM_COLLIDE` — Collision haptic waveform
> - `HID_USAGE_HAPTICS_WAVEFORM_ALIGN` — Alignment haptic waveform
> - `HID_USAGE_HAPTICS_WAVEFORM_STEP` — Step haptic waveform
> - `HID_USAGE_HAPTICS_WAVEFORM_GROW` — Growth haptic waveform
>
> **Error Codes (winerror.h)**
> <br/>
> New BitLocker error codes:
>
> - `FVE_E_MISSING_PROTECTORS` — BitLocker protectors are missing
> - `FVE_E_METHOD_MISMATCH` — BitLocker method mismatch
>
> **Security / Authentication (NTSecPKG.h)**
> <br/>
> New definitions:
>
> - `SECPKG_CALL_AGENT_LOGON` — Security package call flag for agent-based logon
> - `KSecAllocateContextBuffer` — Function for allocating security context buffers
> - Added `extern "C"` guards for C++ compatibility
>
> **Crypto / TPM (ncrypt.h)**
> <br/>
> New TPM property defines:
>
> - `NCRYPT_PCP_AIKSTORE_PROPERTY` — TPM AIK store property
> - `NCRYPT_PCP_EKSTORE_PROPERTY` — TPM EK store property
>
> **Content Indexing (NTQuery.h)**
> <br/>
> New define:
>
> - `CI_VERSION_QUERY_METADATA` — Content index version for query metadata / semantic reliability
>
> **Shell API (shellapi.h)**
> <br/>
> New define:
>
> - `ABC_OVERLAYDESKTOPICONS` — Overlay desktop icons flag for `ABM_NEW`
>
> **Rust Bindgen Compatibility (ntdef.h / winnt.h)**
> <br/>
> Updated:
>
> - `DECLSPEC_NOINITALL` macro now excludes Rust bindgen passes via `!defined(RUST_BINDGEN)`
>
> **WRL Async (wrl/async.h)**
> <br/>
> Updated:
>
> - Async completion handling reworked for thread safety using `_InterlockedCompareExchange` and reference counting (`cCompleteDelegateRefCount_`)

</details>

---

## Build 10.0.26100.8038

Released: **March, 2026** <br><br>

<details>
<summary>WinRT API additions and updates</summary>

> **Windows.ApplicationModel.Contacts.Provider**:
> <br/>
> New types:
>
> - `IContactProvider` - Interface with `GetContactFromRemoteIdAsync` method
>
> **Windows.Devices.Printers**:
> <br/>
> New types:
>
> - `IppAttributeGroupKind` - Enum for IPP attribute group kinds
> - `IIppAttributeConverterStatics` - Interface with `ConvertPrintTicketToIppAttributesForPrinter`, `ConvertBufferToIppAttributes`, `ConvertIppAttributesToBuffer`
> - `IppAttributeConverter` - Runtime class
> - `IPdlPassthroughProvider2` - Interface with `IsPassthroughWithJobAttributesSupported` property and `StartPrintJobWithIppJobAttributes` method
>
> **Windows.Graphics.Printing.PrintSupport**:
> <br/>
> New types:
>
> - `IPrintSupportPrintDeviceCapabilitiesChangedEventArgs5` - Interface with `SetPdlPassthroughWithJobAttributesSupported` method
>
> **Windows.Graphics.Printing.Workflow**:
> <br/>
> New types:
>
> - `IPrintWorkflowPrinterJob3` - Interface with `IsPassthroughJob` property, `GetPassthroughJobAttributes`, and `GetPassthroughJobOperationAttributes` methods
>
> **Windows.Storage.Search**:
> <br/>
> New types:
>
> - `IQueryOptionsAdditionalSearchSources` - Adds `IncludeCloudProviders` and `IncludeLocalSemanticIndex` properties to `QueryOptions`

</details>

<details>
<summary>Win32 API additions and updates</summary>

> **Bluetooth Hands-Free Profile (bthdef.h)**
> <br/>
> Added new defines for HFP Audio Gateway and Hands-Free SDP and BRSF supported features:
>
> - `HFP_AG_SDP_SUPPORTED_FEATURE_*` - Audio Gateway SDP feature flags for three-way calling, echo cancellation, voice recognition, in-band ring tone, voice tag, wide-band speech, and more
> - `HFP_AG_BRSF_SUPPORTED_FEATURE_*` - Audio Gateway BRSF feature flags for three-way calling, echo cancellation, voice recognition, reject call, enhanced call status/control, codec negotiation, and more
> - `HFP_HF_SDP_SUPPORTED_FEATURE_*` - Hands-Free SDP feature flags for echo cancellation, three-way calling, CLI presentation, voice recognition, remote volume control, wide-band speech, and more
> - `HFP_HF_BRSF_SUPPORTED_FEATURE_*` - Hands-Free BRSF feature flags for echo cancellation, three-way calling, CLI presentation, voice recognition, remote volume control, codec negotiation, and more
> - `HFP_NETWORK_NO_ABILITY_TO_REJECT`, `HFP_NETWORK_ABILITY_TO_REJECT` - Network call rejection capability flags
>
> **Virtualization-Based Security (ntstatus.h / winerror.h)**
> <br/>
> New error codes:
>
> - `STATUS_VSM_FW_MEASUREMENTS_SEAL_FAILURE` - VSM firmware measurements seal failure status
> - `ERROR_VSM_FW_MEASUREMENTS_SEAL_FAILURE` - Corresponding Win32 error code
>
> **Video Encoding (codecapi.h)**
> <br/>
> New enum and property for D3D12 reconstructed picture output:
>
> - `eAVEncVideoD3D12ReconstructedPictureOutputMode` enum
> - `CODECAPI_AVEncVideoD3D12ReconstructedPictureOutputMode` codec API GUID
>
> **Direct3D 12 (d3d12.h)**
> <br/>
> Spelling corrections for tight alignment defines:
>
> - `D3D12_TIGHT_ALIGNMENT_MIN_COMMITTED_RESOURCE_ALIGNMENT` (replaces misspelled `ALIGNEMNT` variant)
> - `D3D12_TIGHT_ALIGNMENT_MIN_PLACED_RESOURCE_ALIGNMENT` (replaces misspelled `ALIGNEMNT` variant)
>
> **Local Security Authority (ntlsa.h)**
> <br/>
> Added new structs for agent-based logon:
>
> - `_LSA_AGENT_LOGON_CREDENTIAL` - Agent logon credential data
> - `_LSA_AGENT_ACCOUNT_INFO` - Agent account information
> - `_LSA_AGENT_ACCOUNT_LIST` - List of agent accounts
>
> **Content Indexing (NTQuery.h)**
> <br/>
> New define:
>
> - `CI_VERSION_CORRID` - Content index version correlation ID
>
> **Secure Channel (schannel.h)**
> <br/>
> Added new types for TLS extension copying:
>
> - `SCH_COPY_EXTS_DATA` struct - Data structure for copying TLS extensions
> - `SchCopyExtsOptions` enum - Options for TLS extension copy operations
>
> **Text Services Framework (TextStor.h)**
> <br/>
> New defines:
>
> - `TS_SD_DISABLEWRITINGSUGGESTIONS` - Flag to disable writing suggestions
> - `TS_SS_MULTILINE` - Flag for multiline text store support
>
> **Remote Desktop Virtual Channels (tsvirtualchannels.h)**
> <br/>
> Added new interfaces, structs, and enums for RDP window information:
>
> - `IWTSWindowChangedCallback` - Callback interface for window change notifications
> - `IWTSWindowInfoService` - Interface for querying window info, client process ID, session type, and subscribing to window changes
> - `WTSWindowInfo` struct - Window information data
> - `RdpSessionType` enum - RDP session type values
>
> **WebAuthn Plugin API (webauthnplugin.h)**
> <br/>
> Graduated from experimental to stable:
>
> - `WEBAUTHN_PLUGIN_ADD_AUTHENTICATOR_OPTIONS_2` (previously `EXPERIMENTAL_WEBAUTHN_PLUGIN_ADD_AUTHENTICATOR_OPTIONS_2`)
> - `WEBAUTHN_PLUGIN_UPDATE_AUTHENTICATOR_DETAILS_2` (previously `EXPERIMENTAL_WEBAUTHN_PLUGIN_UPDATE_AUTHENTICATOR_DETAILS_2`)
> - `WEBAUTHN_PLUGIN_USER_VERIFICATION_REQUEST_2` (previously `EXPERIMENTAL_WEBAUTHN_PLUGIN_USER_VERIFICATION_REQUEST_2`)

</details>

<details>
<summary>COM API updates</summary>

> **Remote Desktop Virtual Channels (tsvirtualchannels.idl)**
> <br/>
> Added new interfaces for RDP window information:
>
> - `IWTSWindowChangedCallback` - Callback interface with `WindowChanged` method
> - `IWTSWindowInfoService` - Interface with `GetWindowInfo`, `GetRdpClientProcessId`, `GetRdpSessionType`, `SubscribeWindowChanged`, `UnsubscribeWindowChanged`
> - `WTSWindowInfo` struct - Window information data
> - `RdpSessionType` enum - RDP session type values

</details>

---

## Build 10.0.26100.7705

Released: **February, 2026** <br><br>

<details>
<summary>WinRT API additions and updates</summary>

> **Windows.UI.Shell.Tasks**:
> <br/>
> New namespace for managing app tasks:
>
> - `AppTaskContract` - API contract for the task APIs
> - `AppTaskState` - Enumeration for task states
> - `IAppTaskContent`, `IAppTaskContentStatics` - Interfaces for task content
> - `IAppTaskInfo`, `IAppTaskInfo2`, `IAppTaskInfoStatics` - Interfaces for task information
> - `IAppTaskResultAsset`, `IAppTaskResultAssetFactory` - Interfaces for task result assets
> - `AppTaskContent` - Runtime class for task content
> - `AppTaskInfo` - Runtime class for task information
> - `AppTaskResultAsset` - Runtime class for task result assets
>
> **Windows.UI.Shell.CompanionWindows**:
> <br/>
> New namespace for companion window management:
>
> - `CompanionWindowsContract` - API contract for companion windows
> - `CompanionWindowRequestResultStatus` - Enumeration for request result status
> - `ICompanionWindowCoordinator`, `ICompanionWindowCoordinatorStatics` - Coordinator interfaces
> - `ICompanionWindowRequest`, `ICompanionWindowRequestResult` - Request interfaces
> - `CompanionWindowCoordinator` - Runtime class for coordinating companion windows
> - `CompanionWindowRequest`, `CompanionWindowRequestResult` - Runtime classes for requests
>
> **Windows.Devices.Haptics**:
> <br/>
> New types and enhancements for haptic feedback:
>
> - `HapticDeviceType` - New enum for haptic device types (UniversalApiContract 19.0)
> - `HapticsControllerOverrideToken` - New struct for controller override tokens
> - `IInputHapticsManager`, `IInputHapticsManagerStatics` - New interfaces for input haptics management
> - `InputHapticsManager` - New runtime class for managing input haptics
>

</details>

<details>
<summary>Win32 API additions and updates</summary>

> **Windows Hypervisor Emulation (WinHvEmulation.h)**
> <br/>
> Added new emulator management functions for AMD64:
>
> - `WHvEmulatorCreateEmulator` - Creates a new emulator instance with specified callbacks
> - `WHvEmulatorDestroyEmulator` - Destroys an emulator instance
> - Additional emulator management APIs for memory access, I/O port handling, and virtual processor register operations
>
> **WebAuthn Plugin (webauthnplugin.h)**
> <br/>
> Updated documentation:
>
> - Plugin RPID is now required (previously optional) for nested WebAuthN calls originating from a plugin
>
> **Windows Error Codes (winerror.h)**
> <br/>
> Updated error definitions and codes
>
> **Graphics Driver Model (d3dukmdt.h, d3dkmdt.h)**
> <br/>
> Updates to graphics driver display mode definitions and user mode types
>
> **Windows User Interface (WinUser.h)**
> <br/>
> Updates to user interface definitions
>
> **Cryptography (wincrypt.h)**
> <br/>
> Updates to cryptographic function definitions
>
> **Property Keys (propkey.h)**
> <br/>
> Updated property key definitions
>
> **HTTP API (http.h)**
> <br/>
> Updates to HTTP server API definitions

</details>

> The following issue is fixed in this SDK version: **BinSkim Warning 4146 Triggered by Windows SDK 10.0.26100.7175 in Visual Studio**

---

## Build 10.0.26100.7627

Released: **January, 2026** <br><br>

<details>
<summary>WinRT API additions and updates</summary>

> **Windows.Security.Credentials**:
> <br/>
> New interfaces:
>
> - `IKeyCredentialManagerCreateWithWindowStatics` - Provides methods for creating key credentials with an associated window handle
> - `IKeyCredentialWithWindow` - Extends key credential functionality with window association support
>
> New methods:
>
> - `KeyCredentialManager.RequestCreateForWindowAsync` - Creates a key credential associated with a specific window

</details>

<details>
<summary>Win32 API additions and updates</summary>

> **WinSQLite (winsqlite3.h / winsqlite3ext.h)**
> <br/>
> SQLite version update:
>
>
> New error codes:
>
> - `SQLITE_ERROR_RESERVESIZE`
> - `SQLITE_ERROR_KEY`
> - `SQLITE_ERROR_UNABLE`
>
> New IO error codes:
>
> - `SQLITE_IOERR_BADKEY`
> - `SQLITE_IOERR_CODEC`
>
> New capabilities:
>
> - `SQLITE_IOCAP_SUBPAGE_READ`
>
> New file control codes:
>
> - `SQLITE_FCNTL_NULL_IO`
> - `SQLITE_FCNTL_BLOCK_ON_CONNECT`
>
> New source control management constants:
>
> - `SQLITE_SCM_BRANCH`
> - `SQLITE_SCM_TAGS`
> - `SQLITE_SCM_DATETIME`
>     
> **winnt.h**
> <br/>
> New definitions:
>
> - `SECURITY_MANDATORY_MEDIUM_PLUS_CREDUI_RID` - New security mandatory integrity level RID for Credential UI contexts

</details>

---

## Build 10.0.26100.7463

Released: **December, 2025** <br><br>

<details>
<summary>WinRT API additions and updates</summary>

> **Windows.Management.Deployment**:
>    - Added the `PackageOperationPriority` enum and new priority fields exposed via `AddPackageOptions` and `StagePackageOptions`.

</details>

<details>
<summary>Win32 API additions and updates</summary>

> **Driver runtime reporting**
> <br/>
> Added new structs:
>
> - `_DRIVER_INFO_ENTRY`
> - `_DRIVER_RUNTIME_REPORT`
> - `_RUNTIME_REPORT_DIGEST_HEADER`
>     
> **DNS SVCB/HTTPS record parsing**
> <br/>
> Added new structs:
>
> - `DNS_SVCB_PARAM`
> - `DNS_SVCB_PARAM_IPV4`, `DNS_SVCB_PARAM_IPV6`
> - `DNS_SVCB_PARAM_ALPN`
> - `DNS_SVCB_PARAM_MANDATORY`
> - `DNS_SVCB_PARAM_UNKNOWN`
>     
> **Search and Query engine**
> <br/>
> Updated or added structs:
>
> - `CONTENTRESTRICTION`
> - `VECTORRESTRICTION`
> - `NODERESTRICTION`
> - `NOTRESTRICTION`
>     
> **Audio / Device activation**
> <br/>
> Added the `IMMDeviceActivator` interface for new device-level activation scenarios within the audio stack.
>     
> **Firmware table enumeration**
> <br/>
> Updated:
>
> - `EnumSystemFirmwareTables`
> - `GetSystemFirmwareTable`

</details>

--- 

## Build 10.0.26100.7175

Released: **November, 2025** <br><br>

<details>
<summary>Updated APIs</summary>

> Updates made to the following Win32 API headers (defines, structs, enums, interfaces and other changes):
>
> - AppxPackaging.h, AppxPackaging.idl (interfaces IAppxFactory4, IAppxBundleFactory3, IAppxBundleReader2)

</details>

<details>
<summary>New APIs</summary>

> WinRT namespaces updated (new or modified APIs/types):
>
> - Windows.ApplicationModel.DataTransfer
> - Windows.Management.Update
> - Windows.Security.Credentials
> - Windows.Storage.Provider
> - Windows.System.RemoteSystems
> - AppxManifestTypes.xsd schema updated

</details>

<details>
<summary>Known issues</summary>

> **BinSkim Warning 4146 Triggered by Windows SDK 10.0.26100.7175 in Visual Studio**
>
>  - We are aware of an issue where builds may fail with BinSkim rule BA2007 due to warning C4146 being explicitly disabled in a small number of Windows SDK libraries included in the Windows SDK version 10.0.26100.7175, which shipped with Visual Studio 17.14.22.
> - Developers may see build breaks or security‑tool validation failures when using this SDK version, depending on project configuration and toolchain settings.
> - A fix has been identified and is currently being prepared for a Visual Studio update. This will update the affected SDK content to restore expected behavior. Until the fix is available, you may use one of the following mitigations:
>   - Retarget your project to another supported Windows SDK version, or
>   - Suppress the specific BinSkim warning in your build configuration (not recommended long‑term)

</details>

--- 

## Build 10.0.26100.6901

Released: **October, 2025** <br><br>

<details>
<summary>Updated APIs</summary>

> Updates made to the following Win32 API headers, defines, structs, enums, and other changes:
>
> - networksetup.h
> - windows.system.power.thermal.h
> - windows.ui.input.preview.text.h

</details>

<details>
<summary>New APIs</summary>

> Added new APIs to the following WinRT namespaces:
>
> - Windows.AI.Actions
> - Windows.Management.Update
> - Windows.Media.Core

</details>

--- 

## Build 10.0.26100.6584

Released: **September, 2025**

Release to correspond with the Windows 11, version 25h2 public release. <br><br>

<details>
<summary>Updated APIs</summary>

> Updates made to the following Win32 API headers, defines, structs, enums, and other changes:
>
> - winnt.h
> - WtsApi32.h
> - wtsdefs.h
> - wtsprotocol.h
> - NetworkSetup.h
> - FoundationManifestSchema.xsd
> - AccessControlManifestSchema.xsd
> - AppDataManifestSchema.xsd
>
> Added new APIs to the following WinRT headers and idl:
>
> - windows.security.credentials.h
> - windows.system.power.thermal.h, windows.system.power.thermal.idl

</details>

<details>
<summary>New Experimental APIs</summary>

> Updated or added experimental APIs to the following:
>
> - windows.ai.actions.h
> - windows.ai.actions.hosting.h
> - windows.ai.agents.mcp.h
> - windows.ai.agents.h
> - windows.graphics.printing.printsupport.h
> - windows.graphics.printing.printticket.h, windows.graphics.printing.printticket.idl
> - windows.devices.printers.h
> - windows.applicationmodel.contacts.h

</details>

--- 

### Build 10.0.26100.4948

Released: **August, 2025**

<details>
<summary>Updated APIs</summary>

> Updates made to the following Win32 API headers, adding new defines, structs, enums, and other changes:
>
> - ModelContextProtocolHelpers.h
> - PrintSupportManifestSchema_v3.xsd

</details>

<details>
<summary>New APIs</summary>

> Added new APIs to the following WinRT headers and idl:
>
> - windows.graphics.printing.printsupport.h
> - windows.storage.provider.h
> - windows.devices.printers.h
> - windows.applicationmodel.activation.h
> - windows.ui.input.preview.text.h
>
> Removed experimental tag from:
>
> - windows.ui.input.preview.text (APIs previously behind ENABLE_WINRT_EXPERIMENTAL_TYPES are now stable)

</details>

--- 

## Build 10.0.26100.4654

Released: **July, 2025** <br><br>

<details>
<summary>Updated APIs</summary>

> Updates made to the following Win32 API headers, adding new defines, structs, enums and other changes:
>
> - bugcodes.h
> - d3d12.h
> - d3d12.idl
> - DbgEng.h
> - fwpmu.h
> - hidusage.h
> - ksarm64.h
> - minidumpapiset.h
> - ModelContextProtocolHelpers.h
> - ntddstor.h
> - ntddvdeo.h
> - ntlsa.h
> - ntstatus.h
> - nvme.h
> - Raseapif.h
> - sherrors.h
> - srb.h
> - WaaSApiTypes.h
> - WaaSApiTypes.idl
> - webauthn.h
> - winbio_types.h
> - winerror.h
> - WinHvPlatformDefs.h
> - winioctl.h

</details>

<details>
<summary>New APIs</summary>

> Added new APIs to the following Win32 headers:
>
> - wincodec.h, wincodec.idl
>   - **IWICBitmapFrameChainReader**
>   - **IWICBitmapFrameChainWriter**
>   - **IWICDisplayAdaptationControl2**
> - wincodecsdk.h, wincodecsdk.idl
>   - **GUID_MetadataFormatGainMap**
>   - **CLSID_WICGainMapMetadataReader**
>   - **CLSID_WICGainMapMetadataWriter**
>
> Added new WinRT Preview namespaces:
>
> - **windows.ui.input.preview.text**

</details>

--- 

## Build 10.0.26100.4188

Released: **May, 2025** <br><br>

<details>
<summary>New APIs</summary>

> Added or updated new APIs to the following WinRT namespaces:
>
> - **Windows.AI.Actions**
> - **Windows.AI.ModelContextProtocol** (experimental)
> - **Windows.ApplicationModel.Background.Bluetooth**
> - **Windows.Devices.Bluetooth**
> - **Windows.UI.ViewManagement**
>
> Added new APIs to the following Win32 headers:
>
> - http.h
>   - **HttpQueryRequestProperty**
> - ntlsa.h
>   - **LsaSetLocalSystemAccess**
>   - **LsaQueryLocalSystemAccess**
>   - **LsaQueryLocalSystemAccessAll**
> - WinUser.h
>   - **ConvertToInterceptWindow**
>   - **IsInterceptWindow**
>   - **ApplyWindowAction**
>   - **RegisterCloakedNotification**
>   - **EnterMoveSizeLoop**

</details>

<details>
<summary>Updated APIs</summary>

> Updates made to the Win32 CRT headers:
>
> - corecrt_search.h
> - wchar.h
>
> Updates made to the following Win32 API headers, adding new defines, structs and enums:
>
> - CertSrv.h
> - codecapi.h
> - dwmapi.h
> - MDMRegistration.h
> - mfapi.h
> - ntddvdeo.h
> - NTSecAPI.h
> - NTSecPKG.h
> - ntstatus.h
> - overridecapabilities.h
> - Propkey.h
> - WindowsSearchErrors.h
> - Winldap.h
> - rpcndr.h
> - winerror.h
>
> Added new Win32 API header:
>
> - ModelContextProtocolHelpers.h 

</details>

<details>
<summary>New Experimental APIs</summary>

> Added experimental APIs to the following Win32 API headers:
>
> - webauthn.h
> - WinBio.h
> - winbio_types.h

</details>

--- 

## Build 10.0.26100.3916

Released: **April, 2025** <br><br>

<details>
<summary>New APIs</summary>

> Added new APIs to the **windows.ui.viewmanagement** WinRT namespace to support the user's preferred UserInteractionMode.
>
> Added support for semantic search to the **searchapi.h** Win 32 API header.
>
> Added new **GamingExperience** Win32 API header.
>
> Added new APIs to the following Win32 headers:
>
> - dcomp.h
> - http.h
> - ntsecpkg.h
> - winioctl.h

</details>

--- 

## Build 10.0.26100.3624

Released: **March, 2025** <br><br>

<details>
<summary>New APIs</summary>

> Added gamepad support to the CoreInputViewKind enumeration in the **windows.ui.viewmanagement.core** WinRT namespace.
>
> Added new APIs to the following Win32 headers:
>
> - fileapi.h
> - ntlsa.h
> - shobjidl_core.h
> - softintrin.h
> - webauthn.h
> - webservices.h
> - winenclaveapi.h
> - winnt.h

</details>

--- 

## Build 10.0.26100.3323

Released: **February, 2025** <br><br>

<details>
<summary>Updated APIs</summary>

> Renamed the PrivacyScreen WinRT APIs added to the **windows.devices.sensors** namespace in the previous build. These are now OnlookerDetection APIs.

</details>

--- 

## Build 10.0.26100.3037

Released: **January, 2025** <br><br>

<details>
<summary>New APIs</summary>

> Added new WinRT APIs in the **windows.devices.sensors** namespace:
>
> - PrivacyScreenOptions class.
> - HumanPresenceSettings.PrivacyScreenOptions method.
> - LightSensor.IsChromaticitySupported method.
> - New properies and structs were also added to support these methods.

</details>

<details>
<summary>New Experimental APIs</summary>

> Experimental APIs were changed within the following Win32 header (please note that Expertimental APIs should not be used in a production environment):
>
> - webauthn.h

</details>

--- 

## Build 10.0.26100.2454

Released: **January, 2025** <br><br>

<details>
<summary>Updated APIs</summary>

> Made major additions or changes to the following Win32 headers:
>
> - windows.applicationmodel.background.h: Added many bluetooth-related APIs.
> - windows.applicationmodel.calls.h: Added many VOIP call configuration APIs.
>
> Added or modified the following Win32 APIs:
>
> certsrv.h:
> - CRL_BUILD_PROPID
> - CRL_EXTRACT_KEY_INDEX
> - CRL_EXTRACT_PARTITION_INDEX
>
> clusapi.h:
> - NodeSriovInfo
>
> combaseapi.h:
> - STDMETHOD_CHPE_PATCHABLE
>
> d2d11.h:
> - d3d11.D3D11_FEATURE_DATA_D3D11_OPTIONS6
>
> filter.h:
> - IPixelFilter
> - IPixelFilter.GetImageInfo
> - IPixelFilter.GetPixelsForImage
> - IMAGE_INFO
> - IPixelFilterVtbl
>
> http.h:
> - _HTTP_REQUEST_TRANSPORT_IDLE_CONNECTION_TIMEOUT_INFO
>
> msclus.h:
> - NodeSriovInfo
>
> ntsecapi.h:
> - _KERB_CHANGEMACHINEPASSWORD_REQUEST
>
> winenclaveapi.h:
> - EnclaveEncryptDataForTrustlet
> - EnclaveUsesAttestedKeys
>
> winnt.h:
> - STDAPI_CHPE_PATCHABLE_
>
> winuser.h:
> - GetCurrentMonitorTopologyId
>
> Please follow best practices to ensure an API is available on a machine before it is called.

</details>

<details>
<summary>New Experimental APIs</summary>

> Many experimental APIs were added to the following Win32 header (Please note that experimental APIs should not be used in a production environment):
>
> - webauthn.h

</details>

--- 

## Build 10.0.26100.1742

Released: **September 24, 2024**

Release to correspond with the Windows 11, version 24H2 public release.

---

## Build 10.0.26100

Released: **May 5, 2024**

Initial release of the 10.0.26100 series, to correspond with the Windows 11, version 24H2 preview.

---

## 22000 versions and earlier

## Build 10.0.22621.3235

Released: **February 29, 2024**

Servicing update 10.0.22621.3235.

---

## Build 10.0.22621.2428

Released: **October 24, 2023**

Servicing update 10.0.22621.2428.

---

## Build 10.0.22621.1778

Released: **May, 2023**

Servicing update 10.0.22621.1778. <br><br>

<details>
<summary>Highlighted features</summary>

> - WindowTabManager APIs allows applications with tabbed interfaces to provide information on open tabs to the Windows shell.
> - Updates to HumanPresence APIs to improve ease-of-use and add new settings for sensors that support human presence capabilities.
> - RemoteDesktop APIs allows applications to switch between a remote and local desktop.

</details>

--- 

## Windows SDK for Windows 11, version 22H2

Servicing update 10.0.22621.755. Includes ARM64 support for the VS 17.4 release

---

## Windows 10 SDK, Version 2104

<details>
<summary>Updated APIs</summary>

> - Removed api-ms-win-net-isolation-l1-1-0.lib. Apps that were linking against api-ms-win-net-isolation-l1-1-0.lib can switch t OneCoreUAP.lib as a replacement.
> - Removed irprops.lib. Apps that were linking against irprops.lib can switch to bthprops.lib as a drop-in replacement.
> - Moved ENUM tagServerSelection from wuapicommon.h to wupai.h and removed the header. If you would like to use the ENUM tagServerSelection, you will need to include wuapi.h or wuapi.idl.
> - The Windows 10 WinRT API Pack lets you add the latest Windows Runtime APIs support to your .NET Framework 4.5+ and .NET Core 3.0+ libraries and apps. To access the Windows 10 WinRT API Pack, see the [Microsoft.Windows.SDK.Contracts nuget package](https://www.nuget.org/packages/Microsoft.Windows.SDK.Contracts).
> - The printf family of functions now [conforms with the IEEE 754 rounding rules](/cpp/c-runtime-library/reference/printf-printf-l-wprintf-wprintf-l#requirements) when printing exactly representable floating-point numbers and will honor the rounding mode requested via calls to [fesetround](/cpp/c-runtime-library/reference/fegetround-fesetround2). Legacy behavior is available when linking with [legacy_stdio_float_rounding.obj](/cpp/c-runtime-library/link-options).
> - Windows App Certification Kit. Several new APIs were added to the Supported APIs list in the App Certification Kit and Windows Store. If there are APIs in the supported list that appear greyed out or disabled in Visual Studio, you can make a small change to your source file, to access them. For more details, see this [known issue](https://social.msdn.microsoft.com/Forums/86ae092f-a9df-4d2d-8d09-8bf1e93c029c/known-issue-in-visual-studio-a-windows-api-is-greyed-out-and-i-cannot-access-it-even-though-it-is?forum=Win10SDKToolsIssues). [Find more updates to tests](/windows/uwp/debug-test-perf/windows-app-certification-kit).

</details>

<details>
<summary>Tool updates</summary>

> Message Compiler (mc.exe) updates:
>
> - Now detects the Unicode byte order mark (BOM) in .mc files. If the .mc file starts with a UTF-8 BOM, it will be read as a UTF-8 file. Otherwise, if it starts with a UTF-16LE BOM, it will be read as a UTF-16LE file. If the -u parameter was specified, it will be read as a UTF-16LE file. Otherwise, it will be read using the current code page (CP_ACP).
> - Now avoids one-definition-rule (ODR) problems in MC-generated C/C++ ETW helpers caused by conflicting configuration macros (e.g. when two .cpp files with conflicting definitions of MCGEN_EVENTWRITETRANSFER are linked into the same binary, the MC-generated ETW helpers will now respect the definition of MCGEN_EVENTWRITETRANSFER in each .cpp file instead of arbitrarily picking one or the other).
>
> Windows Trace Preprocessor (tracewpp.exe) updates:
>
> - Supports Unicode input (.ini, .tpl, and source code) files. Input files starting with a UTF-8 or UTF-16 byte order mark (BOM) will be read as Unicode. Input files that do not start with a BOM will be read using the current code page (CP_ACP). For backwards-compatibility, if the -UnicodeIgnore command-line parameter is specified, files starting with a UTF-16 BOM will be treated as empty.
> - Supports Unicode output (.tmh) files. By default, output files will be encoded using the current code page (CP_ACP). Use command-line parameters -cp:UTF-8 or -cp:UTF-16 to generate Unicode output files.
> - Behavior change: tracewpp now converts all input text to Unicode, performs processing in Unicode, and converts output text to the specified output encoding. Earlier versions of tracewpp avoided Unicode conversions and performed text processing assuming a single-byte character set. This may lead to behavior changes in cases where the input files do not conform to the current code page. In cases where this is a problem, consider converting the input files to UTF-8 (with BOM) and/or using the -cp:UTF-8 command-line parameter to avoid encoding ambiguity.
>
> TraceLoggingProvider.h updates:
>
> - Avoids one-definition-rule (ODR) problems caused by conflicting configuration macros (e.g. when two .cpp files with conflicting definitions of TLG_EVENT_WRITE_TRANSFER are linked into the same binary, the TraceLoggingProvider.h helpers will now respect the definition of TLG_EVENT_WRITE_TRANSFER in each .cpp file instead of arbitrarily picking one or the other).
> - In C++ code, the TraceLoggingWrite macro has been updated to enable better code sharing between similar events using variadic templates.
>
> Signing your apps. Device Guard signing is a Device Guard feature that is available in Microsoft Store for Business and Education, which allows enterprises to guarantee every app comes from a trusted source. See the [documentation about Device Guard Signing](/windows/msix/package/signing-package-device-guard-signing).

</details>

<details>
<summary>SDK updates</summary>

> - SDK headers have been updated to address errors when compiling using the standard-conformant C preprocessor in the MSVC compiler cl.exe (/Zc:preprocessor, introduced in VS 2019 v16.6).
> - Fixed: "GdiplusTypes.h does not compile with NOMINMAX". [See Visual Studio Feedback](https://developercommunity2.visualstudio.com/t/GdiplusTypesh-does-not-compile-with-NOM/727770).
> - When building with /std:c11 or /std:c17, you now get:
>   - C99 tgmath.h
>   - C11 static_assert in assert.h
>   - C11 stdalign.h
>   - C11 stdnoreturn.h

</details>

<details>
<summary>Known issues</summary>

> - Clang/LLVM for Windows v11 targeting ARM64 is not compatible with the latest winnt.h
>   - As a workaround, use the previous version of the Windows 10 SDK (build 19041), or clang/LLVM for Windows v10 when targeting ARM64 platforms
> - DirectXMath (including version 3.16 in this release) is not compatible with Clang/LLVM for Windows on ARM64.
>   - As a workaround, use the latest version of DirectXMath, available from NuGet, vcpkg, or GitHub. These versions include the required hot fixes (version 3.16b).
>     - [//www.nuget.org/packages/directxmath](https://www.nuget.org/packages/directxmath)
>     - [//github.com/microsoft/vcpkg/tree/master/ports/directxmath](https://github.com/microsoft/vcpkg/tree/master/ports/directxmath)
>     - [//github.com/microsoft/DirectXMath](https://github.com/microsoft/DirectXMath)
> - The case of some header files were changed, to normalize them for case-sensitive file systems:
>   - OAIdl.h, ObjIdl.h, ObjIdlbase.h, OCIdl.h, Ole2.h, OleAuto.h, and OleCtl.h were all made lower-case.
>   - For Clang/LLVM for Windows builds, to support both older version and the latest Windows 10 SDK without warnings, add `-Wno-nonportable-system-include-path` to the CLI, or the following #pragma in source:
>
>   `#ifdef __clang__`
>
>   `#pragma clang diagnostic ignored "-Wnonportable-system-include-path"`
>
>   `#endif`

</details>

--- 

## Windows 10 SDK, Version 2004 servicing update

Released: **December 16, 2020**

<details>
<summary>Bugfixes</summary>

> - Resolved unpredictable and hard to diagnose crashes when linking both umbrella libraries and native OS libraries (for example, onecoreuap.lib and kernel32.lib)
> - Resolved issue that prevented AppVerifier from working
> - Resolved issue that caused WACK to fail with "Task failed to enable HighVersionLie"

</details>
