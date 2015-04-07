Here are some registry keys used by the TortoiseSI integration and what they do. Note that since these are developer-specific registry keys, they will need to be created and configured manually:

     HKCU\Software\TortoiseSI\LoadDllOnlyInExplorer
     type: DWORD

If this value is set to a non-zero value the integration will only load in Windows Explorer.

     HKCU\Software\TortoiseSI\DebugDllLocation
     HKCU\Software\TortoiseSI\DebugDll32Location
     type: Unicode nul terminated string

If this value exists then it is assumed to be the location of the (64 bit and 32 bit) TortoiseSI.dll. Useful when debugging local builds.

     HKCU\Software\TortoiseSI\IntegrationPoint
     type: DWORD

If set, this is assumed to be the port on localhost of the local PTC Integrity Client we want the integration to connect to.

     HKCU\Software\TortoiseSI\DebugLogging
     type: DWORD

If this value is set to a non-zero value the integration will produce a lot more logging to the Windows Application log.

     HKCU\Software\TortoiseSI\DebugLanguageID
     type: DWORD

If this value is set to a valid locale ID, the corresponding language localized .dll will be loaded. This assumes the appropriate language pack has been installed. The list of valid locale IDs can be found under the column "LCID Dec" here: http://www.microsoft.com/globaldev/reference/lcid-all.mspx.