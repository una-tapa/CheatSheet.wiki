This is my cheatsheet when requesting SSL data for Traditional WebSphere issue

## JSSE trace

In the administrative console, set the javax.net.debug system property by using one of the following options, depending on where the SSL issue is occurring:


For tracing an Application server, select the following:
```
Servers > Server Types > WebSphere Application Servers > server_name 
> Expand Java and Process Management (under Server Infrastructure) > Process definition 
> Java Virtual Machine > Custom properties > New...
```
For tracing a Deployment Manager, select the following:
```
System Administration > Deployment manager > Expand Java and Process Management (under Server Infrastructure) 
> Process definition > Java Virtual Machine > Custom properties > New...
```
For tracing a Node agent, select the following:
```
System Administration > Node agents > (pick a node agent) > Expand Java and Process Management (under Server Infrastructure) 
> Process definition > Java Virtual Machine > Custom properties > New...
```
Enter the following:
```
Name: javax.net.debug
Value: all
```
Click Apply, then Save

## Xtrace

```
Application servers > (server name) > Process definition > Java Virtual Machine 
   Configuration tab > "Generic JVM arguments" entry field. 
Xtrace:print=mt,trigger=method{com/ibm/jsse2/SSLSocketFactoryImpl.createSocket,jstacktrace}
```
 
The first line will show only  "-" (dash), and the second line starts with "Xtrace".  It looks strange but it usually works for us.  
Xtrace will make the system slow so once the trace and native_stderr.log is collected, please remove the Xtrace.

## SSL=all
Expand Troubleshooting > Logs and trace > server_name 
Select Diagnostic Trace.
Set the Maximum Number of Historical Files to 20.
Click Apply
Select Change log detail levels.
Set the trace specification to:
```
*=info:SSL=all
```
Click OK, then OK
Select JVM Logs.
Under System.out, ensure that the Show application print statements box is checked under Installed Application Output.
Click OK, then Save