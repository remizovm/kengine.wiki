Welcome to the kengine wiki!

Important functions to know about:

# Memory-related functions:

## mem_init

### Input parameters:
- **proc_name**: A pointer to the game's process name as a 0-terminated string.

### Used registers:
- none

### Return value: 
- none

### Description:
`mem_init` simply calls the `mem_find_pid` function which fills the `pID` variable (game's process ID).

### Example usage:

```
pID          dd 0            ; process ID
process_name db 'Doom.exe',0 ; process name

stdcall mem_init, process_name
```

## mem_write

### Input parameters:
- **pid**: game's process ID.
- **address**: the memory address in the game's virtual memory where you want to write data.
- **payload**: a pointer to a byte array of data you want to write.
- **payload_size**: the size of payload, in bytes.

### Used registers:
- eax
- ebx

### Return value: 
- none

### Description:
`mem_write` behaves like the [[WriteProcessMemory](https://msdn.microsoft.com/en-us/library/windows/desktop/ms681674(v=vs.85).aspx)] WinAPI function - it writes the payload to an address in the virtual space of the process with the selected ID.

### Example usage:

```
pID     dd 0          ; process ID
my_data db '909090',0 ; data to write (3 NOP opcodes in this case)
my_addr dd 0x60000000 ; address to write to

stdcall mem_write, [pID], my_addr, my_data, 3
```