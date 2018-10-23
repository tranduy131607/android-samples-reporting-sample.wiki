//Link
	https://toidicodedao.com/2015/12/15/series-c-hay-ho-tong-quan-ve-windows-services-ws/
	https://dzone.com/articles/create-windows-services-in-c
//*) ARCHITECTURE
	https://docs.microsoft.com/en-us/dotnet/framework/windows-services/service-application-programming-architecture
	https://docs.microsoft.com/en-us/dotnet/api/system.serviceprocess.servicebase?view=netframework-4.7.2
	https://visualstudiomagazine.com/Articles/2005/10/01/Write-a-Better-Windows-Service.aspx
	https://visualstudiomagazine.com/Articles/2005/10/01/Write-a-Better-Windows-Service.aspx?Page=2
	
	 For example, an online shop can use a service to send notifications about shipped products, 
	 payment collections, and weekly promotions. You can implement these operations as different services, 
	 or you can run them as different threads of the same service. 
	 A common approach is to implement logically related tasks as multiple threads of a single service 
	 and non-related tasks as different services.
	
	1. Create services
	2. Start services
	3. Received message, event from another app to active
	4. Sent message, event to another app
	5. calculate realtime
	6. Install services(using cmd as administrator)
		installutil.exe MyNewService.exe
	7. how to delete windows services
		https://www.howtogeek.com/howto/windows-vista/how-to-delete-a-windows-service-in-vista-or-xp/
		cmd: 	sc delete ServiceName	(run as administrators)
	8. Asp.net services-in-c
		https://www.aspsnippets.com/Articles/Tutorial-to-create-a-simple-Windows-Service-with-sample-example-in-C-and-VBNet.aspx
	9. windows services interact with sql server(insert, update...)
		https://stackoverflow.com/questions/42582894/windows-service-doesnt-write-to-mssql-server-database
		Main: https://stackoverflow.com/questions/25444254/writing-data-from-the-windows-service-to-sql-server-2012
		
		//Uninstall the service
		installutil.exe /u MyNewService.exe(ServiceName)
		
		//Services permition
			Administrator Rights 
			– Windows Services usually run under administrative privileges even 
			when a non-administrator user is logged in and using the computer. 
			The average Windows Service has more control over the machine compared to a regular application.
//Service Type
	+ Local Services:
	+ Network Services 
	+ System Services
	
//*)Additional Resources and Tutorials on Windows Services	
	Following resources:
		+ Walkthrough: Creating a Windows Service Application in the Component Designer	
			https://msdn.microsoft.com/en-us/library/zt39148a(v=vs.110).aspx
		+ Develop and Install a Windows Service in C#
			http://www.c-sharpcorner.com/UploadFile/naresh.avari/develop-and-install-a-windows-service-in-C-Sharp/
		+ Tutorial to create a simple Windows Service with sample example in C# and VB.Net
			https://www.aspsnippets.com/Articles/Tutorial-to-create-a-simple-Windows-Service-with-sample-example-in-C-and-VBNet.aspx
		+ Simple Windows Service Sample
			https://www.codeproject.com/Articles/3990/Simple-Windows-Service-Sample
		+ Create Windows Service in Visual Studio [C#]
			http://www.csharp-examples.net/create-windows-service/
		
//***)Set service status
// Services state
using System.Runtime.InteropServices;
	public enum ServiceState
	{
		SERVICE_STOPPED = 0x00000001,
		SERVICE_START_PENDING = 0x00000002,
		SERVICE_STOP_PENDING = 0x00000003,
		SERVICE_RUNNING = 0x00000004,
		SERVICE_CONTINUE_PENDING = 0x00000005,
		SERVICE_PAUSE_PENDING = 0x00000006,
		SERVICE_PAUSED = 0x00000007,
	}
	[StructLayout(LayoutKind.Sequential)]
	public struct ServiceStatus
	{
		public int dwServiceType;
		public ServiceState dwCurrentState;
		public int dwControlsAccepted;
		public int dwWin32ExitCode;
		public int dwServiceSpecificExitCode;
		public int dwCheckPoint;
		public int dwWaitHint;
	};
// Set services state
	[DllImport("advapi32.dll", SetLastError = true)]
	private static extern bool SetServiceStatus(System.IntPtr handle, ref ServiceStatus serviceStatus);
	
	// Update the service state to Start Pending.
	ServiceStatus serviceStatus = new ServiceStatus();
	serviceStatus.dwCurrentState = ServiceState.SERVICE_START_PENDING;
	serviceStatus.dwWaitHint = 100000;
	SetServiceStatus(this.ServiceHandle, ref serviceStatus);
// OnStart method
	// Update the service state to Running.
		serviceStatus.dwCurrentState = ServiceState.SERVICE_RUNNING;
		SetServiceStatus(this.ServiceHandle, ref serviceStatus);
		
		
//***)Set startup parameters for services
	public MyNewService(string[] args)
	{
		InitializeComponent();

		 string eventSourceName = "MySource";
		 string logName = "MyNewLog";

		 if (args.Length > 0)
		 {
			 eventSourceName = args[0];
		 }

		 if (args.Length > 1)
		 {
			 logName = args[1];
		 }

		 eventLog1 = new System.Diagnostics.EventLog();

		 if (!System.Diagnostics.EventLog.SourceExists(eventSourceName))
		 {
			 System.Diagnostics.EventLog.CreateEventSource(eventSourceName, logName);
		 }

		 eventLog1.Source = eventSourceName;
		 eventLog1.Log = logName;
	}
	
	
	
//***) Rotate polygon around center point
Main)
	https://math.stackexchange.com/questions/1917449/rotate-polygon-around-center-and-get-the-coordinates
	https://math.stackexchange.com/questions/270194/how-to-find-the-vertices-angle-after-rotation
	https://stackoverflow.com/questions/13767301/how-to-rotate-a-polygon-points-around-a-point-in-java
Step1. Reorganize your data a bit. Let us store the coordinates (xj,yj) of the vertices of the polygon your points in a 2×n array called P, like this
	P=[x1y1x2y2x3y3……xnyn]
Step2. Compute the centroid (a,b) that you need. If you are looking for the centroid of the vertices of the polygon you can do it as follows
	[ab]=1n([x1y1]+[x2y2]+[x3y3]+...+[xnyn])
	Note that there are various notions of centroid, depending on how you view your polygon -- a finite set of mass-points, a frame (a set of points and struts) or as a whole object with equally distributed mass inside the polygon. You can check the formulas on the net.

Step 3. Fill up another 2×n array
	C=[ababab……ab]
Step 4. Define the 2×2 rotation matrix of angle θ (the angle of rotation you choose)

	R=[cosθsinθ−sinθcosθ]
Step 5. The rotated polygon around the centroid (a,b) with rotation angle θ as follows

	Pnew=R⋅(P−C)+C
	where ⋅ is matrix multiplication and − and + are matrix subtraction and addition (basically component-wise).

	Pnew contains the vertices of the rotated polygon.
	
	
	TCP/IP