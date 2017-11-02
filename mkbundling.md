Self-contained CLR executables with `mkbundle`
========

When you build an application that uses an external runtime, the very first challenge when distributing it is how to get the runtime deployed as well.  With applications targeting the .NET framework on platforms supported by mono, there is an excellent part of the toolchain that addresses this issue: `mkbundle`.  The `mkbundle` executable is part of the mono framework that is able to create a self-contained executable that contains a tiny bit of native bootstrapping code, the mono runtime, mscorlib, and the assemblies for a .NET application.  All of this is compressed and put in a single file, compiled into a native executable that will extract and load the runtime and assemblies on startup.

Hello world
--------
A quick example with a simple application.

A web server
--------
A larger example with more dependencies.

If you send a large enough response that gzip compression will be effective, then mono will try to load System.IO.Compression and the native libraries to handle it.  This requires libMonoPosixHelper.so to be copied to the environment where the application will run.  If you're building a container image, this is best placed in /usr/lib.

Configuration
--------
Configuration files are often necessary for third party libraries or even your own application code.  These can be bundled in as well.

Cross-compiling
--------
The mono community provides [cross compiling targets](https://download.mono-project.com/runtimes/raw/).  With these, you can build bundles for other environments than the one where you have the mono SDK installed.

Building for other targets in Docker
--------
Mono distributions are available on a _huge_ number of operating systems, far more than the list of cross compiling targets.  One technique for creating bundles on other environments besides those targets is to use Docker for the mkbundle step only.  Build the application, then copy the output to additional containers under different operating systems, and use the mkbundle tool from mono within that container.  For example, there is currently no cross compiling target for Alpine, but there is a mono SDK for it.  You can build on Debian with the standard mono image, then copy the assemblies to an Alpine image and run mkbundle there so your application is linked with the mono runtime that supports the musl implementation of the C standard library.