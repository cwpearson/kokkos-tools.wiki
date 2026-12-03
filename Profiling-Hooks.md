This page documents the C interface between Kokkos and a profiling or tuning tool library (`kokkos/core/src/impl/Kokkos_Profiling_C_Interface.h` and `kokkos/core/src/impl/Kokkos_Profiling.cpp`).

Every function prototype on this page is an optional interface hook. Tool libraries may define any subset of the hooks listed here; hooks that are not defined by the library are ignored by Kokkos (provided at least one recognized profiling or tuning hook is present). The hooks have C linkage, shown below with `extern "C"` as required when defining symbols in C++.

### Interface Version

```cpp
#define KOKKOSP_INTERFACE_VERSION 20261022
```

Kokkos passes `KOKKOSP_INTERFACE_VERSION` to `kokkosp_init_library`. The integer encodes a revision date as `((year * 100) + month) * 100 + day`; the current interface version is `20261022`.

### Data Structures (Profiling)

#### `Kokkos_Profiling_KokkosPDeviceInfo`

```cpp
struct Kokkos_Profiling_KokkosPDeviceInfo {
  size_t deviceID;
};
```

#### `Kokkos_Profiling_SpaceHandle`

```cpp
struct Kokkos_Profiling_SpaceHandle {
  char name[64];
};
```

This handle identifies a Kokkos memory space. The `name` member is a null-terminated string copied from the memory space name (up to 63 characters), such as `"Host"`, `"Cuda"`, `"CudaUVM"`, `"CudaHostPinned"`, `"HIP"`, `"HIPHostPinned"`, `"HIPManaged"`, `"SYCLDeviceUSM"`, `"SYCLHostUSM"`, `"SYCLSharedUSM"`, or `"OpenMPTarget"`.

#### `Kokkos_Tools_ToolProgrammingInterface`

```cpp
typedef void (*Kokkos_Tools_toolInvokedFenceFunction)(const uint32_t);
typedef void (*Kokkos_Tools_functionPointer)();

struct Kokkos_Tools_ToolProgrammingInterface {
  Kokkos_Tools_toolInvokedFenceFunction fence;
  Kokkos_Tools_functionPointer padding[31];
};
```

Provides callbacks from the tool back into Kokkos (currently `fence`, which triggers `Kokkos::fence` when invoked by a tool).

#### `Kokkos_Tools_ToolSettings`

```cpp
struct Kokkos_Tools_ToolSettings {
  bool requires_global_fencing;
  bool padding[255];
};
```

Allows a tool to configure runtime behavior in Kokkos. By default, `requires_global_fencing` is `true`, causing Kokkos to fence before and after kernel, single, and region callbacks. A tool can set `requires_global_fencing = false` in `kokkosp_request_tool_settings` to disable automatic global fencing around callbacks.

### Initialization, Finalization, Arguments, and Tool Settings

#### `kokkosp_init_library`

```cpp
extern "C" void kokkosp_init_library(
    const int loadSeq,
    const uint64_t interfaceVer,
    const uint32_t devInfoCount,
    Kokkos_Profiling_KokkosPDeviceInfo* deviceInfo);
```

Called once during `Kokkos::initialize()`, prior to kernel execution. `loadSeq` is `0` for the primary library loaded by Kokkos (chaining tools may increment it when initializing a child library), `interfaceVer` is `KOKKOSP_INTERFACE_VERSION` (`20261022`), and `devInfoCount` / `deviceInfo` are currently `0` and `nullptr`.

#### `kokkosp_request_tool_settings`

```cpp
extern "C" void kokkosp_request_tool_settings(
    const uint32_t num_settings,
    Kokkos_Tools_ToolSettings* settings);
```

Called during initialization immediately after `kokkosp_init_library` (with `num_settings = 1`). The tool may modify `settings->requires_global_fencing` to control whether Kokkos fences around kernel and region callbacks.

#### `kokkosp_provide_tool_programming_interface`

```cpp
extern "C" void kokkosp_provide_tool_programming_interface(
    const uint32_t num_actions,
    Kokkos_Tools_ToolProgrammingInterface ptpi);
```

Called during initialization after `kokkosp_request_tool_settings` (with `num_actions = 1`) to supply the tool with callable actions in `Kokkos_Tools_ToolProgrammingInterface`, such as `ptpi.fence(devID)`.

#### `kokkosp_print_help`

```cpp
extern "C" void kokkosp_print_help(char* progName);
```

Called at most once during initialization if the application was invoked with `--kokkos-tools-help`. The tool should print usage information describing arguments accepted via `--kokkos-tools-args` or `KOKKOS_TOOLS_ARGS`.

#### `kokkosp_parse_args`

```cpp
extern "C" void kokkosp_parse_args(int argc, char** argv);
```

Called at most once during initialization when `--kokkos-tools-help` is not requested. Arguments supplied via `--kokkos-tools-args="..."` or `KOKKOS_TOOLS_ARGS` are tokenized (with the program name prepended when passed via `--kokkos-tools-args`) and passed to the tool as `argc` and `argv`.

#### `kokkosp_finalize_library`

```cpp
extern "C" void kokkosp_finalize_library();
```

Called once during `Kokkos::finalize()`, after which tool callbacks are paused.

### Parallel Execution and Fence Hooks

#### `kokkosp_begin_*`

```cpp
extern "C" void kokkosp_begin_parallel_for(const char* name, const uint32_t devID, uint64_t* kID);
extern "C" void kokkosp_begin_parallel_reduce(const char* name, const uint32_t devID, uint64_t* kID);
extern "C" void kokkosp_begin_parallel_scan(const char* name, const uint32_t devID, uint64_t* kID);
extern "C" void kokkosp_begin_single(const char* name, const uint32_t devID, uint64_t* kID);
extern "C" void kokkosp_begin_fence(const char* name, const uint32_t devID, uint64_t* kID);
```

Called before `Kokkos::parallel_for`, `Kokkos::parallel_reduce`, `Kokkos::parallel_scan`, `Kokkos::single`, and `Kokkos::fence` (or execution-space instance `.fence()`) execute.
- `name` is the user-supplied label, or a compiler-dependent functor/lambda type name (or fence description) when no label was provided.
- `devID` encodes the execution space / device identifier.
- `kID` is an output parameter set by the tool; Kokkos passes the value written to `*kID` into the corresponding `kokkosp_end_*` callback.

#### `kokkosp_end_*`

```cpp
extern "C" void kokkosp_end_parallel_for(const uint64_t kID);
extern "C" void kokkosp_end_parallel_reduce(const uint64_t kID);
extern "C" void kokkosp_end_parallel_scan(const uint64_t kID);
extern "C" void kokkosp_end_single(const uint64_t kID);
extern "C" void kokkosp_end_fence(const uint64_t kID);
```

Called when the corresponding parallel construct, `single`, or fence finishes, receiving the `kID` assigned by the matching `kokkosp_begin_*` call.

### Regions, Sections, and Events

#### `kokkosp_push_profile_region` and `kokkosp_pop_profile_region`

```cpp
extern "C" void kokkosp_push_profile_region(const char* name);
extern "C" void kokkosp_pop_profile_region();
```

Called by `Kokkos::Profiling::pushRegion(name)` and `Kokkos::Profiling::popRegion()`. Regions follow strict stack (LIFO) nesting.

#### `kokkosp_create_profile_section`, `kokkosp_start_profile_section`, `kokkosp_stop_profile_section`, and `kokkosp_destroy_profile_section`

```cpp
extern "C" void kokkosp_create_profile_section(const char* name, uint32_t* sec_id);
extern "C" void kokkosp_start_profile_section(const uint32_t sec_id);
extern "C" void kokkosp_stop_profile_section(const uint32_t sec_id);
extern "C" void kokkosp_destroy_profile_section(const uint32_t sec_id);
```

Called by `Kokkos::Profiling::ProfilingSection` to manage named sections that may overlap arbitrarily (unlike stack-based regions) and can be started and stopped multiple times before destruction.

#### `kokkosp_profile_event`

```cpp
extern "C" void kokkosp_profile_event(const char* name);
```

Called by `Kokkos::Profiling::markEvent(name)` to record an instantaneous named event.

### Memory, Deep Copy, DualView, and Metadata Hooks

#### `kokkosp_allocate_data` and `kokkosp_deallocate_data`

```cpp
extern "C" void kokkosp_allocate_data(
    const Kokkos_Profiling_SpaceHandle space,
    const char* label,
    const void* const ptr,
    const uint64_t size);

extern "C" void kokkosp_deallocate_data(
    const Kokkos_Profiling_SpaceHandle space,
    const char* label,
    const void* const ptr,
    const uint64_t size);
```

Called when a Kokkos shared allocation (such as a `Kokkos::View` buffer) is allocated or deallocated. `space` identifies the memory space, `label` is the allocation label, `ptr` is the base address (`const void*`), and `size` is the size in bytes.

#### `kokkosp_begin_deep_copy` and `kokkosp_end_deep_copy`

```cpp
extern "C" void kokkosp_begin_deep_copy(
    Kokkos_Profiling_SpaceHandle dst_handle, const char* dst_name, const void* dst_ptr,
    Kokkos_Profiling_SpaceHandle src_handle, const char* src_name, const void* src_ptr,
    uint64_t size);

extern "C" void kokkosp_end_deep_copy();
```

Called at the start and end of a contiguous `Kokkos::deep_copy` transfer between `src_ptr` (in `src_handle`, labeled `src_name`) and `dst_ptr` (in `dst_handle`, labeled `dst_name`) of `size` bytes. `kokkosp_end_deep_copy` marks the completion of the preceding `kokkosp_begin_deep_copy` call.

#### `kokkosp_dual_view_sync` and `kokkosp_dual_view_modify`

```cpp
extern "C" void kokkosp_dual_view_sync(const char* label, const void* const ptr, bool is_device);
extern "C" void kokkosp_dual_view_modify(const char* label, const void* const ptr, bool is_device);
```

Called when a `Kokkos::DualView` synchronizes (`sync`) or marks data modified (`modify`). `label` is the `DualView` name, `ptr` is its pointer, and `is_device` indicates whether the target of the sync or modification is the device view (`true`) or host view (`false`).

#### `kokkosp_declare_metadata`

```cpp
extern "C" void kokkosp_declare_metadata(const char* key, const char* value);
```

Called by `Kokkos::Tools::declareMetadata(key, value)` to pass key-value metadata strings from the application or runtime to the loaded tool.


### Autotuning Hooks

When Kokkos is configured with `Kokkos_ENABLE_TUNING=ON`, Kokkos looks up the following tuning symbols in the loaded tool library:

#### Tuning Data Types

```cpp
#define KOKKOS_TOOLS_TUNING_STRING_LENGTH 64
typedef char Kokkos_Tools_Tuning_String[KOKKOS_TOOLS_TUNING_STRING_LENGTH];

union Kokkos_Tools_VariableValue_ValueUnion {
  int64_t int_value;
  double double_value;
  Kokkos_Tools_Tuning_String string_value;
};

union Kokkos_Tools_VariableValue_ValueUnionSet {
  int64_t* int_value;
  double* double_value;
  Kokkos_Tools_Tuning_String* string_value;
};

struct Kokkos_Tools_ValueSet {
  size_t size;
  union Kokkos_Tools_VariableValue_ValueUnionSet values;
};

enum Kokkos_Tools_OptimizationType {
  Kokkos_Tools_Minimize,
  Kokkos_Tools_Maximize
};

struct Kokkos_Tools_OptimizationGoal {
  size_t type_id;
  enum Kokkos_Tools_OptimizationType goal;
};

struct Kokkos_Tools_ValueRange {
  union Kokkos_Tools_VariableValue_ValueUnion lower;
  union Kokkos_Tools_VariableValue_ValueUnion upper;
  union Kokkos_Tools_VariableValue_ValueUnion step;
  bool openLower;
  bool openUpper;
};

enum Kokkos_Tools_VariableInfo_ValueType {
  kokkos_value_double,
  kokkos_value_int64,
  kokkos_value_string,
};

enum Kokkos_Tools_VariableInfo_StatisticalCategory {
  kokkos_value_categorical,
  kokkos_value_ordinal,
  kokkos_value_interval,
  kokkos_value_ratio
};

enum Kokkos_Tools_VariableInfo_CandidateValueType {
  kokkos_value_set,
  kokkos_value_range,
  kokkos_value_unbounded
};

union Kokkos_Tools_VariableInfo_SetOrRange {
  struct Kokkos_Tools_ValueSet set;
  struct Kokkos_Tools_ValueRange range;
};

struct Kokkos_Tools_VariableInfo {
  enum Kokkos_Tools_VariableInfo_ValueType type;
  enum Kokkos_Tools_VariableInfo_StatisticalCategory category;
  enum Kokkos_Tools_VariableInfo_CandidateValueType valueQuantity;
  union Kokkos_Tools_VariableInfo_SetOrRange candidates;
  void* toolProvidedInfo;
};

struct Kokkos_Tools_VariableValue {
  size_t type_id;
  union Kokkos_Tools_VariableValue_ValueUnion value;
  struct Kokkos_Tools_VariableInfo* metadata;
};
```

#### Tuning Callback Prototypes

```cpp
extern "C" void kokkosp_declare_input_type(
    const char* name, const size_t id, Kokkos_Tools_VariableInfo* info);

extern "C" void kokkosp_declare_output_type(
    const char* name, const size_t id, Kokkos_Tools_VariableInfo* info);

extern "C" void kokkosp_declare_optimization_goal(
    const size_t context, const Kokkos_Tools_OptimizationGoal goal);

extern "C" void kokkosp_begin_context(const size_t context);

extern "C" void kokkosp_request_values(
    const size_t context,
    const size_t num_inputs, const Kokkos_Tools_VariableValue* inputs,
    const size_t num_outputs, Kokkos_Tools_VariableValue* outputs);

extern "C" void kokkosp_end_context(
    const size_t context, Kokkos_Tools_VariableValue goal_value);
```

- `kokkosp_declare_input_type`: declares a context (input) variable with name `name`, identifier `id`, and metadata `info`.
- `kokkosp_declare_output_type`: declares a tunable (output) variable with name `name`, identifier `id`, and candidate set or range in `info`.
- `kokkosp_declare_optimization_goal`: associates an optimization goal (`Kokkos_Tools_Minimize` or `Kokkos_Tools_Maximize`) for a variable `type_id` with tuning `context`.
- `kokkosp_begin_context`: begins a tuning context identified by `context`.
- `kokkosp_request_values`: requests tuned values for `outputs` (`num_outputs` entries) given active context `inputs` (`num_inputs` entries) in `context`.
- `kokkosp_end_context`: ends tuning `context` and provides the observed `goal_value` for the context's optimization goal.

