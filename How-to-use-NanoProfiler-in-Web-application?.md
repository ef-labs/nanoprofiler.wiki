For profiling a web application, the simplest way:

**First**, you need to add code to your HttpModule or Global.asax.cs for starting a profling in BeginRequest event handler and stopping a profling in EndRequest event handler:

    protected void Application_BeginRequest(object sender, EventArgs e)
    {
        ProfilingSession.Start(Request.Url.ToString());
    }

    protected void Application_EndRequest(object sender, EventArgs e)
    {
        ProfilingSession.Stop();
    }

**Second**, in your application code, you could add profiling steps by calling the Step() method:

    public override async Task ProcessRequestAsync(HttpContext context)
    {
        using (ProfilingSession.Current.Step("ProcessRequestAsync"))
        {
            await ExecuteTask(context);

            // it supports to use a delegate for getting the step name
            // so that, in case profiling is disabled, there is no string concat cost
            var data = GetDataForProcessing();
            using (ProfilingSession.Current.Step(() =>BuildStepNameFromData(data)))
            {
                // do something with data
                //...
            }
        }
    }

To understand more configuration options, please check the Global.asax.cs file of the demo project in source code.