Welcome to the nanoprofiler wiki!

Introduction
------------
NanoProfiler is a light weight profiling library written in C# which requires .NET 4.0+. It was inspired by the MiniProfiler project, but is designed for high performance, big-data analytics, and is easy to be used for both sync & async programming model. It has been used in EF (Education First) projects generating billions of profiling events per day with trivial performance penalty.
NanoProfiler itself implements the core profiling feature and a simple implementation for persisting results via slf4net. If you want better profiling result management feature, you could implement the IProfilingStorage interface by yourself.
NanoProfiler also provides a wonderful view-result Web UI supports view latest profiling results in a tree-timeline view (simply visit ~/nanoprofiler/view in your web application).

Installation
------------
Find NanoProfiler on nuget.org: http://nuget.org/packages?q=NanoProfiler

You will find at least 6 nuget packages:
* NanoProfiler - The core profiling feature which works for non-web applications without DB profiling support;
* NanoProfiler.Data - Depends on NanoProfiler package, provides additional DB profiling support;
* NanoProfiler.Web - Depends on NanoProfiler package, provides additional web application profiling support;
* NanoProfiler.Unity - Depends on NanoProfiler package, NanoProfiler's Unity extension for Unity IoC container based deep profiling support;
* NanoProfiler.Wcf - Depends on NanoProfiler.Web package, provides additional WCF profiling support;
* NanoProfiler.Web.Extensions - Depends on NanoProfiler.Web package, provides additional web components for log parsing, export & import;

Which packages should I add reference to my project?
* If you want to use NanoProfiler for profiling a non-web application, please at least add reference to * NanoProfiler;
* If you want to use NanoProfiler for profiling a web application, please at least add reference to NanoProfiler.Web;
* If you also want to do DB profling, please also add reference to NanoProfiler.Data;
* If you want to enable Unity container based deep profiling, please also add reference to NanoProfiler.Unity;
* If you also want to do WCF client or server side profiling, please also add reference to NanoProfiler.Wcf;