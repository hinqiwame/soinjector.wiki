**welcome to the soinjector wiki!**

# introduction 
the injector is a command-line tool that allows you to inject a shared library (i.e., a ".so" file) into a running process. this can be useful for a variety of purposes, including debugging, profiling, and modifying the behavior of an application at runtime.

# usage
to use the injector, you will need to provide the path to the shared library you wish to inject and the process ID of the target process. you can do this by running the following command:
```
sudo ./injector <lib_path> <pid>
```
note that you must run the injector as root (i.e., with sudo) in order to have the necessary permissions to attach to the target process and inject the library.

# compiling
to compile the injector, simply run the following command:
```
gcc -o injector injector.c -ldl -Wall
```
this will create a standalone binary called "injector" that you can use to inject libraries into processes.

# limitations
the injector has some limitations that you should be aware of:
- the target process must be running on the same machine as the injector.
- the injector previously only supported x86_64 architectures, but now supports both 32-bit and 64-bit architectures.
- the injector may not work with all applications or libraries. some libraries may not be compatible with the dynamic loading mechanism used by the injector, or may have their own mechanisms for preventing injection.
- injecting libraries into a running process can be a dangerous operation, and can potentially crash the target process or cause other unintended behavior. use the injector with caution and make sure you understand the implications of what you are doing. <br><br>

# conclusion
injector is a powerful tool for injecting shared libraries into running processes. with careful use and an understanding of its limitations, it can be a valuable tool for debugging and modifying the behavior of applications at runtime.