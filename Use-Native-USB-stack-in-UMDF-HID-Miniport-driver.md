Install WUDFRd as an upper filter driver.

	[MagicTrackpad2PtpDevice_Install.NT.Services]
	AddService=mshidumdf, 0x000001fa, MSHIDUMDF_ServiceInstall ; flag 0x2 sets this as the service for the device
	AddService=WUDFRd,0x000001f8,WUDFRD_ServiceInstall         ; this service is installed because its a filter.
 
Specify `NativeUSB` dispatcher instead of `WinUsb`.

	[MagicTrackpad2PtpDevice_Install.NT.Wdf]
	UmdfDispatcher=NativeUSB
	UmdfService=MagicTrackpad2PtpDevice,MagicTrackpad2PtpDevice_Install
	UmdfServiceOrder=MagicTrackpad2PtpDevice
	UmdfKernelModeClientPolicy=AllowKernelModeClients
	UmdfFileObjectPolicy=AllowNullAndUnknownFileObjects
	UmdfMethodNeitherAction=Copy
        UmdfFsContextUsePolicy=CanUseFsContext2