Options are a way of keeping the trainer's functionality structurized. For example, "Toggle godmode" is an option. You have to declare the corresponding KOPTION struct in the `data` section:

```
struct KOPTION
        Description   db MAX_PATH dup (?) ; option description
        Address       dd ?                ; option address to write to
        Payload       db 1024 dup (?)     ; option payload to be written
        PayloadSize   dd ?                ; size of the payload in bytes
        OriginalBytes db 1024 dup (?)     ; the original bytes that will be replaced by the payload
        Key           dd ?                ; user hotkey
        IsApplied     dd 0                ; applied flag for TOGGLE option type
        Type          dd ?                ; option type
ends
```

```
; options
option_0 KOPTION "toggle infinite ammo",\   
                 0x0D16F874,\               
                 <0x90, 0x90, 0x90>,\       
                 3,\                        
                 <0x89, 0x47, 0x28>,\       
                 VK_SPACE,\                 
                 KENGINE_OPTION_TYPE_TOGGLE 
```

Now, in the `WM_INITDIALOG` message handler of the `dlgproc.inc` you will need to call both memory and options init:

```
...
.elseif [msg] = WM_INITDIALOG
        ...
        stdcall mem_init, [hwnddlg]
        stdcall options_init, [hwnddlg]
        ...
        jmp     .processed 
```

And add the option checking function calls for each of your options to the `on_timer_event` handler:

```
...
.elseif [timer_id] = KENGINE_OPTIONS_TIMER_ID
        stdcall check_option, option_0
.endif
```

Now, when user will press `space` button, engine will write the payload or the original bytes of the option to it's address.


