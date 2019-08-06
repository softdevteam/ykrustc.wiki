Yorick will have two tracing modes:
 * Software tracing.
 * Hardware tracing.

## Software Tracing

In software tracing mode, ykrustc inserts calls to a trace recorder at the beginning of each basic block. The arguments to the call identify the (statically known) location of the call-site. At runtime when tracing is enabled the trace recorder stores each location into a trace buffer.

 * A [MIR pass](https://github.com/softdevteam/ykrustc/blob/master/src/librustc_mir/transform/add_yk_swt_calls.rs) adds calls to the trace recorder.
 * The [trace recorder](https://github.com/softdevteam/ykrustc/blob/master/src/libcore/yk_swt.rs) lives in libcore and is implemented in C so that its contents are not recursively traced.

## Hardware Tracing

In hardware tracing mode, we will use [Intel Processor Trace](https://software.intel.com/en-us/blogs/2013/09/18/processor-tracing) to do trace collection. The chip gives us a trace of virtual addresses which we then map back to SIR locations.

This is not yet implemented.