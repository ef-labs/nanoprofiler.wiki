**How to enable Unity container based deep profiling?**

Deep profiling means to automatically profile any method calls of specified types. The Unity based deep profiling feature is implemented as a Unity extension. To enable it, you only need to simply add the extension to Unity container on application start-up with one line of code below:

	// Enable deep profiling extension for any method calls on interface types containing "DemoDBService"
	Container.AddExtension(new DeepProfilingExtension(new RegexDeepProfilingFilter("DemoDBService")));

**How to enable Unity container policy injection based profiling?**

Unity container supports policy based injection, depends on which could  either do interception declaratively with .NET attributes, or intercept via XML configuration. For details of how to configure policy injection, please check: http://msdn.microsoft.com/en-us/library/ff660915(v=pandp.20).aspx

NanoProfiler.Unity provides the PolicyInjectionProfilingCallHandler class, which is the ICallHandler implementation for profiling, and the ProfiledMethodAttribute class which supports declarative mode of policy injection.

For example, if you want to enable declarative profiling on the LoadActiveDemoData() method of IDemoDBDataService interface, we could simply mark the method with the [ProfiledMethod] attribute:

    public interface IDemoDBDataService
    {
        [ProfiledMethod]
        List<DemoData> LoadActiveDemoData();
    }

And in Global.asax.cs, we need to enable policy injection with code below (Alternatively, you could also enable policy injection by using unity's XML configuration):

            // Register types to unity container to demo unity based policy injection based profiling.
            Container.RegisterType<IDemoDBDataService, DemoDBDataService>(
                new ContainerControlledLifetimeManager()
                , new InterceptionBehavior<PolicyInjectionBehavior>()); //enable policy injection

            // Enable policy injection for interface types registered with PolicyInjectionBehavior
            Container.AddNewExtension<Interception>()
                .Configure<Interception>()
                .SetDefaultInterceptorFor<IDemoDBDataService>(new InterfaceInterceptor());
