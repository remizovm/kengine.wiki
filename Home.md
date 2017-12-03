Welcome to the kengine wiki!

Important functions to know about:

# Memory-related functions:

## mem_init

### Input parameters:
- **hwnd**: A handle to the main window which is used for timer creation
- **proc_name**: A pointer to the game's process name as a 0-terminated string.

### Used registers:
- none

### Return value: 
- none

### Description:
`mem_init` sets up a timer which calls **mem_update** periodically.

### Example usage:

```
hwnd         dd 0            ; trainer's window HWND
process_name db 'Doom.exe',0 ; process name

stdcall mem_init, [hwnd], process_name

; somewhere in the wnd_proc
.if [msg] = WM_TIMER
  .if [wparam] = KENGINE_MEM_TIMER_ID
    ; handle the timer event. Typically here you should call **mem_update**
  .endif
.endif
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

## mem_update

### Input parameters:
- **pid**: A pointer to the game's process id.
- **proc_name**: A pointer to the game's process name as a 0-terminated string.

### Used registers:
- eax

### Return value: 
- none

### Description:
`mem_update` gets a new game's process id and then saves it into **pid** or sets **pid** to zero if the pid was not found.

### Example usage:

```
pID          dd 0            ; process ID
process_name db 'Doom.exe',0 ; process name

stdcall mem_update, [pID], process_name
```