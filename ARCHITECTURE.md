# Memory Analysis Library - Architecture Document

## Overview

This document outlines the architecture and design of a C# library for reading unit data (Health, Mana, Cooldowns) from an x64 process memory space. The library provides a clean, type-safe interface for external memory access while handling address space layout randomization (ASLR) and managing complex memory structures.

## System Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Application Layer                         │
│  (Consumer of Memory Analysis Library)                       │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│              Memory Analysis Library                         │
│  ┌──────────────────────────────────────────────────────┐  │
│  │          Memory Reader Service                        │  │
│  │  - Process Attach/Detach                             │  │
│  │  - Module Resolution                                 │  │
│  │  - ASLR Offset Calculation                           │  │
│  └──────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │          Object Manager                              │  │
│  │  - Local Player Resolution                           │  │
│  │  - Target Object Tracking                            │  │
│  └──────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │          Unit Data Structures                        │  │
│  │  - UnitDescriptor Struct                             │  │
│  │  - Field Offset Mapping                              │  │
│  └──────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────┐  │
│  │          Native Memory Wrapper                       │  │
│  │  - ReadProcessMemory Interface                       │  │
│  │  - Memory Access Abstraction                         │  │
│  └──────────────────────────────────────────────────────┘  │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│              Windows API Layer                               │
│  - kernel32.dll (ReadProcessMemory)                         │
│  - Process Memory Space                                     │
└─────────────────────────────────────────────────────────────┘
```

## Core Components

### 1. Native Memory Wrapper

**Purpose**: Provides low-level access to Windows API memory reading functions.

**Responsibilities**:
- Wrapping `kernel32.dll` functions (ReadProcessMemory, OpenProcess)
- Handling process handle management
- Providing memory read operations with error handling
- Managing process access rights and permissions

**Key Classes**:
- `NativeMemoryReader`: Core wrapper for ReadProcessMemory API calls
- `ProcessMemoryHandle`: Manages process handles and lifecycle

### 2. Memory Reader Service

**Purpose**: High-level memory reading operations with ASLR support.

**Responsibilities**:
- Resolving module base addresses
- Calculating ASLR offsets dynamically
- Converting relative offsets to absolute memory addresses
- Providing read operations for different data types (int, float, long, etc.)

**Key Classes**:
- `MemoryReaderService`: Main service for memory operations
- `ModuleResolver`: Handles module enumeration and base address resolution

### 3. Object Manager

**Purpose**: Resolves and manages game object references (Local Player, Target).

**Responsibilities**:
- Reading static pointers from memory
- Applying pointer chains to resolve object addresses
- Maintaining references to Local Player and Target objects
- Handling object invalidation and re-resolution

**Key Classes**:
- `ObjectManager`: Manages game object resolution
- `PointerResolver`: Handles multi-level pointer dereferencing

### 4. Unit Data Structures

**Purpose**: Type-safe representation of unit data fields.

**Responsibilities**:
- Mapping memory offsets to struct fields
- Providing strongly-typed access to unit properties
- Handling descriptor array navigation
- Supporting both Local Player and Target unit data

**Key Classes**:
- `UnitDescriptor`: Main struct for unit data
- `UnitFields`: Constants defining field offsets
- `UnitDataReader`: Specialized reader for unit-specific data

## Technical Design

### ASLR Handling

**Problem**: Address Space Layout Randomization causes module base addresses to change between process launches.

**Solution**:
1. Dynamically resolve module base address at runtime
2. Store offsets relative to module base
3. Calculate absolute addresses as: `BaseAddress + Offset`
4. Cache module base addresses per process

**Implementation Pattern**:
```csharp
IntPtr baseAddress = ModuleResolver.GetModuleBaseAddress(processId, "ModuleName.dll");
IntPtr absoluteAddress = baseAddress + staticOffset;
```

### Static Pointer Resolution

**Problem**: Game objects are referenced through static pointers that may have multiple indirection levels.

**Solution**:
1. Store static pointer offsets (relative to module base)
2. Read pointer chain: `Base → Pointer1 → Pointer2 → Object`
3. Validate each pointer in the chain
4. Cache resolved addresses with validation

**Pointer Chain Pattern**:
```
ModuleBase + Offset1 → Address1
Address1 + Offset2 → Address2
Address2 + Offset3 → Object Address
```

### Unit Descriptor Array Mapping

**Problem**: Unit data is stored in a descriptor array with specific field offsets.

**Solution**:
1. Identify descriptor array base address from object
2. Map field offsets to struct members
3. Use `StructLayout` with `Explicit` layout for precise memory mapping
4. Read entire struct or individual fields as needed

**Struct Layout Pattern**:
```csharp
[StructLayout(LayoutKind.Explicit)]
public struct UnitDescriptor
{
    [FieldOffset(0x0)] public uint Health;
    [FieldOffset(0x4)] public uint MaxHealth;
    [FieldOffset(0x8)] public uint Mana;
    // ... additional fields
}
```

## Data Flow

### Reading Local Player Health

```
1. Application requests Local Player Health
   ↓
2. ObjectManager resolves Local Player address
   - Resolves static pointer: ModuleBase + LocalPlayerOffset
   - Follows pointer chain if necessary
   ↓
3. UnitDataReader calculates descriptor address
   - ObjectAddress + DescriptorOffset = DescriptorBase
   ↓
4. MemoryReaderService reads unit field
   - DescriptorBase + HealthOffset
   - Calls NativeMemoryReader.ReadInt32()
   ↓
5. Return value to application
```

### Reading Target Unit Data

```
1. Application requests Target data
   ↓
2. ObjectManager resolves Target address
   - Resolves static pointer: ModuleBase + TargetOffset
   - Validates target is valid (not null)
   ↓
3. UnitDataReader reads target descriptor
   - Same process as Local Player
   ↓
4. Returns structured UnitDescriptor data
```

## Memory Safety

### Validation Mechanisms

1. **Pointer Validation**: Check if resolved pointers are within valid memory ranges
2. **Handle Validation**: Verify process handle is still valid before operations
3. **Null Checks**: Validate object addresses are not zero/null
4. **Error Handling**: Wrap all memory operations in try-catch with meaningful errors

### Error Recovery

- **Invalid Process**: Attempt to reattach to process
- **Invalid Pointer**: Re-resolve static pointers
- **Access Denied**: Provide clear error messages for permission issues
- **Object Invalidated**: Automatically re-resolve on next read attempt

## Implementation Details

### Core Interfaces

```csharp
public interface IMemoryReader
{
    byte[] ReadMemory(IntPtr address, int size);
    T Read<T>(IntPtr address) where T : struct;
    IntPtr ResolvePointerChain(IntPtr baseAddress, params int[] offsets);
}

public interface IObjectManager
{
    IntPtr GetLocalPlayerAddress();
    IntPtr GetTargetAddress();
    bool IsObjectValid(IntPtr address);
}
```

### Configuration Structure

```csharp
public class MemoryConfiguration
{
    public string ProcessName { get; set; }
    public string ModuleName { get; set; }
    public int LocalPlayerOffset { get; set; }
    public int TargetOffset { get; set; }
    public int DescriptorArrayOffset { get; set; }
    public Dictionary<string, int> FieldOffsets { get; set; }
}
```

## Methodology for Finding Object Manager

### Phase 1: Static Pointer Identification

1. **Memory Scanning**: Use memory scanning tools to locate patterns
2. **Pointer Analysis**: Identify static addresses that point to player data
3. **Offset Calculation**: Calculate relative offsets from module base
4. **Verification**: Validate pointers remain consistent across sessions

### Phase 2: Object Structure Analysis

1. **Structure Scanning**: Examine memory around identified object addresses
2. **Field Identification**: Correlate known values (current health) with memory locations
3. **Offset Mapping**: Document offsets for each unit field
4. **Descriptor Discovery**: Locate descriptor array base within object structure

### Phase 3: Validation and Documentation

1. **Multi-Session Testing**: Verify offsets across multiple game launches
2. **Value Validation**: Confirm read values match in-game displays
3. **Pointer Chain Mapping**: Document complete pointer resolution paths
4. **Offset Documentation**: Create comprehensive offset reference document

### Tools and Techniques

- **Cheat Engine**: Initial memory scanning and pointer identification
- **x64dbg**: Reverse engineering for structure analysis
- **Process Monitor**: Module loading and base address tracking
- **Custom Memory Dump Tools**: Detailed structure analysis

## File Structure

```
MemoryAnalysisLibrary/
├── Core/
│   ├── NativeMemoryReader.cs          # Windows API wrapper
│   ├── MemoryReaderService.cs         # High-level memory operations
│   └── ModuleResolver.cs              # ASLR offset calculation
├── Objects/
│   ├── ObjectManager.cs               # Object resolution service
│   └── PointerResolver.cs             # Pointer chain resolution
├── Units/
│   ├── UnitDescriptor.cs              # Unit data structure
│   ├── UnitFields.cs                  # Field offset constants
│   └── UnitDataReader.cs              # Unit-specific reading logic
├── Configuration/
│   └── MemoryConfiguration.cs         # Offset and configuration management
└── Utilities/
    ├── MemoryExtensions.cs            # Helper extension methods
    └── ValidationHelper.cs            # Memory validation utilities
```

## Security Considerations

1. **Process Permissions**: Requires appropriate process access rights (PROCESS_VM_READ)
2. **Error Messages**: Avoid exposing sensitive information in error messages
3. **Handle Management**: Properly dispose of process handles
4. **Memory Access**: Validate all memory addresses before reading

## Performance Considerations

1. **Caching**: Cache module base addresses and resolved pointers
2. **Batch Reading**: Read multiple fields in single operations when possible
3. **Lazy Loading**: Resolve objects only when requested
4. **Memory Validation**: Balance validation frequency with performance needs

## Extensibility

The architecture supports extension through:
- **Additional Unit Types**: Extend UnitDescriptor for new unit types
- **New Fields**: Add fields to UnitDescriptor as offsets are discovered
- **Multiple Games**: Abstract game-specific logic into configuration
- **Reading Strategies**: Pluggable memory reading implementations

## Deliverables Summary

1. **Source Code**: Clean, documented C# library with separation of concerns
2. **Offset Documentation**: Configuration file or documentation listing all offsets
3. **Methodology Guide**: Detailed explanation of Object Manager discovery process
4. **Usage Examples**: Sample code demonstrating library usage
5. **Architecture Documentation**: This document

## Testing Strategy

1. **Unit Tests**: Test individual components (memory reading, pointer resolution)
2. **Integration Tests**: Test complete data flow from memory to struct
3. **Validation Tests**: Verify offsets remain valid across game updates
4. **Error Handling Tests**: Ensure graceful handling of invalid memory access

---

## Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0     | -    | -      | Initial architecture document |
