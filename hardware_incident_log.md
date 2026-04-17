# Comprehensive Incident Log: 2017 MacBook Pro (Kali Linux) GPU Architecture

**Macro Objective:** Isolate and power down the discrete AMD Radeon Pro 560 GPU to eliminate excessive 38.4W idle battery drain on a headless Kali Linux node.

---

## Incident 1: GUI-Level Hardware Lock (`Xorg`)
* **Context:** Attempting a live hardware handoff from AMD to Intel using `vgaswitcheroo` while logged into the Xfce desktop.
* **The Problem:** The kernel refused to shift the active display `+` away from the `DIS` (Discrete) card.
* **Root Cause:** The `Xorg` display server was actively utilizing the AMD card to render the desktop. The Linux kernel prevents hot-swapping the active display controller to avoid an immediate graphical crash.
* **Solution/Workaround:** The desktop target must be killed (`systemctl isolate multi-user.target`) to release the OS-level lock on the hardware.

## Incident 2: The GRUB KMS Blindfold & Tool Breakage
* **Context:** Attempting to forcefully blind the OS to the AMD card before boot by injecting `radeon.modeset=0 amdgpu.modeset=0` into GRUB.
* **The Problem:** Power draw successfully dropped to 21.3W, but `vgaswitcheroo` began throwing `Client 101 refused switch` errors.
* **Root Cause:** Kernel Mode Setting (KMS) was disabled for the AMD card. `vgaswitcheroo` strictly requires KMS software hooks to negotiate the display route handoff.
* **Solution/Workaround:** Removed the GRUB parameters, sacrificing the immediate power drop to restore the functionality of the `vgaswitcheroo` tool.

## Incident 3: Peripheral Hardware Mux Polling (J5Create Dock)
* **Context:** Attempting a headless TTY handoff with a J5Create USB-C dock attached. External monitors were unplugged, but the dock remained connected to the Mac.
* **The Problem:** The `IGD` switch was rejected by the kernel. 
* **Root Cause:** Apple's motherboard is physically hardwired to route all Thunderbolt/USB-C display requests to the AMD card. Even without a monitor attached, the Mac's Thunderbolt controller detects the dock as a "Display-Capable Hub" and permanently locks the AMD card awake as a hardware-level precaution.
* **Solution/Workaround:** Completely removed the USB-C dock. Transitioned to a direct USB-A 2.4GHz wireless dongle via a basic adapter to maintain keyboard input using only standard USB data pathways, completely bypassing the Thunderbolt display lock.

## Incident 4: Apple ACPI Panic on State Change
* **Context:** Attempting a Delayed Integrated Graphics switch (`DIGD`), followed by a GUI logout to seamlessly restart the `Xorg` server on the new card.
* **The Problem:** Clicking "Log Out" caused the Mac to hard-freeze on a black screen, requiring a physical power-button reset.
* **Root Cause:** The Mac's Advanced Configuration and Power Interface (ACPI) firmware panicked. Tearing down the graphical desktop while simultaneously ripping the hardware display connection from AMD to Intel triggered a failsafe lockup.
* **Solution/Workaround:** Abandoned GUI-based logouts and delayed switches. All transitions must be handled via command-line target isolation.

## Incident 5: The Linux Framebuffer Trap (`fbcon`)
* **Context:** Attempting an immediate switch (`IGD`) from a raw TTY text console with all external docks removed.
* **The Problem:** `vgaswitcheroo: client 101 refused switch`. Diagnostics (`lsof /dev/dri/card*`) showed no user applications holding the GPU.
* **Root Cause:** The deepest layer of the Linux Kernel—the Framebuffer Console (`fbcon`)—was actively using the AMD card to draw the literal white text and blinking cursor of the terminal. The kernel refused to swap the GPU to protect the active console session.
* **Solution/Workaround:** Executed a chained unbind script (`echo 0 > /sys/class/vtconsole/vtcon0/bind...`) to temporarily blind the console, execute the switch in the dark, and instantly reboot the GUI to recover the screen.

## Incident 6: The GMUX EFI Firmware Override
* **Context:** Framebuffers unbound, hardware isolated, and command chain executed instantly without freezing.
* **The Problem:** The command chain processed perfectly, but the `+` active display indicator remained permanently stuck on the AMD card.
* **Root Cause:** Apple's Graphics Multiplexer (GMUX) chip. When the EFI (BIOS) detects a non-macOS bootloader (Kali), it defaults to a compatibility state that hardware-locks the display routing to the AMD card before the OS ever loads. OS-level utilities physically lack authorization to override this specific motherboard state.
* **Final Strategic Outcome:** Acknowledged the proprietary hardware wall. Pivoted to damage control. Accepted an optimized baseline of ~18.3W power draw. This limits thermal output to acceptable levels for a plugged-in headless node while retaining the critical ability to hot-plug external monitors via the J5Create dock without requiring kernel recompilation.
