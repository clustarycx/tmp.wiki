
In the flame graph like https://github.com/clustarycx/tmp/blob/master/tpchq1.svg

sun.nio.ch.EPollArrayWrapper.epollWait consumes the most of CPU.

It seems h
 If you are profiling the application it can appear to be spending allot of time in this method, when the method is actually blocking. Most profilers have problems telling the difference between a method which is spending allot of time in native code (consumes lots of CPU) and one which is blocking (consumes very little CPU)

Thread state for a runnable thread. A thread in the runnable
state is executing in the Java virtual machine but it may
be waiting for other resources from the operating system
such as processor.

It samples based on Java's notion of a thread being runnable, rather than the kernel's notion of a thread actually running on a CPU. These can differ, such as in epollWait, leading to profiles that blame the wrong methods for CPU consumption. 


