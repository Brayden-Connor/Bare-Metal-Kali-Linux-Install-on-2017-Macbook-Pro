# Bare-Metal-Kali-Linux-Install-on-2017-Macbook-Pro
Documentation and configuration logs for converting a 2017 MacBook Pro into a Kali Linux penetration testing lab.

___

# Kali Linux Pentest Lab & Storage Node

**Macro Objective:** Convert an aging 2017 MacBook Pro (equipped with a massive 2TB NVMe SSD, Broadcom Wi-Fi, and a Radeon Pro 560 GPU) into a dedicated, high-capacity Kali Linux penetration testing lab and localized storage node. By transitioning this hardware from a portable laptop to a stationary, headless offensive security machine, the system will leverage its massive storage for heavy tool repositories, extensive packet captures (pcaps), and secure network file sharing, acting as a remote backend for the primary HP Envy workstation.

## 🟢 Phase 1: Pre-Installation & Hardware Bypass (Completed)

* **Boot Initialization:** Successfully booted from the Kali Linux USB live installer by overriding the default Apple EFI using the macOS startup manager (holding the Option key during boot).
* **Firmware Block Bypass:** Navigated around Apple's proprietary Broadcom Wi-Fi hardware blocks. The standard Kali open-source installer lacks the closed-source drivers (`wl` module) required to natively communicate with the MacBook's internal Wi-Fi card, leaving the machine entirely offline during the critical initial setup phase.
* **Temporary Network Bridging:** Established a temporary network bridge utilizing Android USB tethering. This operational workaround forced the Kali installer to pull a standard DHCP configuration through the physical USB port. This completely bypassed the wireless hardware wall, providing the `apt` package manager with the internet access required to fetch the missing proprietary blobs and allowing the installation to proceed seamlessly.

## 🟢 Phase 2: OS Installation & Core Setup (Completed)

* **System Identity:** Configured the core system identity (Hostname, User Accounts) to establish basic operational security, ensuring the machine operates under a standard non-root user for daily tasks before escalating privileges for offensive operations.
* **Disk Formatting Strategy:** Executed a Guided disk format utilizing the entire 2TB NVMe drive with a standard single-partition layout (No LVM). Avoiding Logical Volume Management (LVM) provides maximum boot stability on older Apple hardware, minimizing complex UEFI boot conflicts and ensuring the permanent, single-drive architecture remains highly resilient to corruption.
* **Desktop Environment Selection:** Installed the lightweight Xfce Desktop Environment. By consciously avoiding heavier environments like GNOME or KDE, Xfce drastically minimizes graphical overhead, background processing, and thermal strain on the Mac's hardware. This dedicates maximum CPU cycles and RAM to memory-intensive offensive security tasks like running Burp Suite or executing massive parallel `nmap` scans.
* **Targeted Toolset Installation:** Installed only the base "Top 10" security toolset. This strategic choice avoids the multi-hour bloat and unnecessary attack surface introduced by the "Kali Everything" metapackage, creating a lean, focused starting point.
* **Core System Upgrade:** Executed a full system upgrade via `apt update && apt full-upgrade && apt autoremove -y`. This pulled down the latest Linux kernel, applied critical security patches, and automatically purged obsolete packages and orphaned dependencies, preventing filesystem bloat and ensuring baseline stability.

## 🟢 Phase 3: Hardware Drivers & Network Isolation (Completed)

* **Kernel Header Alignment:** Realigned the Dynamic Kernel Module Support (DKMS) framework and installed `linux-headers` for the newly upgraded kernel. This critical step resolves the silent build failures that occur when the active, running kernel outpaces the installed compilation blueprints, which prevents proprietary drivers from building correctly.
* **Driver Injection:** Successfully injected the proprietary Broadcom driver (`wl`) directly into the kernel via `modprobe`, restoring fundamental communication with the internal Wi-Fi chip.
* **Disable MAC Randomization:** Disabled Kali NetworkManager's default MAC Randomization feature (`wifi.scan-rand-mac-address=no`). Apple's legacy Broadcom chips frequently panic when modern OS protocols attempt to physically spoof their burned-in hardware addresses, leading to silent network drops and failed access point scans.
* **WPA3 Protocol Incompatibility:** Identified a severe incompatibility with WPA3 Protected Management Frames (PMF). The older Broadcom chip physically lacks the hardware instruction set required to parse and decrypt modern WPA3 management frames. This results in the network manager getting trapped in a silent, continuous authentication loop when attempting to connect to modern routers.

## 🟢 Phase 4: Apple SMC, Battery & GPU Troubleshooting (Completed - Pivoted)

* **Thermal & Power Diagnostics:** Investigated abnormal, extreme battery drain idling at approximately 38.4W, accompanied by significant thermal output. Identified the discrete AMD Radeon Pro 560 as the root culprit, failing to power down due to Apple's GMUX (Graphics Multiplexer) hardware locks.
* **OS-Level Handoff Failures:** Attempted numerous OS-level hardware handoffs via the `vgaswitcheroo` utility. Tested live GUI switching, headless TTY unbinds, and blind Framebuffer scripts. All attempts were ultimately rejected by the kernel (`Client 101 refused switch`) due to a combination of Apple's EFI permanently routing display signals to the AMD card during non-macOS boots, and the J5Create external dock polling the Thunderbolt controller for video feeds.
* **Strategic Pivot:** Concluded that fighting the proprietary Apple EFI/GMUX hardware lock yields heavily diminishing returns for a machine explicitly destined to be a permanently plugged-in headless node. We accepted an optimized ~18W baseline power draw. This limits thermal output to safe levels while preserving the critical ability to hot-plug external monitors via the dock, effectively abandoning further risky EFI hex injections.
  * **Read the full technical breakdown:** [MacBook Pro GPU Troubleshooting Incident Log](./hardware_incident_log.md)

## 🔴 Phase 5: The WPA2 Bridge Workaround (Pending)

* **Hardware Bridge Configuration:** Configure the TP-Link Wi-Fi 6 Range Extender to broadcast a completely unique SSID (e.g., `HomeNetwork_EXT`). Using a distinct name is critical; it physically isolates the network identifier, preventing Kali's aggressive NetworkManager from confusing the extender with the main WPA3 router and attempting the incompatible handshake.
* **Protocol Downgrade:** Lock the Extender's security protocol strictly to WPA2-PSK (AES). While a technical downgrade from modern WPA3 standards, this creates a dedicated, legacy-compatible environment specifically tailored to allow the Broadcom hardware to authenticate successfully without dropping PMF packets.
* **Profile Sanitization:** Clean all ghost profiles and corrupted connection data from the Kali NetworkManager utilizing the `nmtui` interface. This ensures that no cached security parameters or failed WPA3 handshakes interrupt the clean connection attempt to the new WPA2 bridge.
* **Autonomous Link Establishment:** Establish a highly stable, persistent Kali connection to the 2.4GHz/5GHz WPA2 bridge. This secures a reliable, autonomous network link for remote SSH operations without relying on the physical Ethernet dock.

## 🔴 Phase 6: Post-Install File Sharing & Lab Tooling (Pending)

* **Network Vault Configuration:** Set up localized network file sharing (via SMB or NFS) between the primary workstation and Kali's massive 2TB internal NVMe drive. This formally transforms the Mac's unused storage into a high-speed, network-accessible vault for heavy payloads, wordlists (like custom `rockyou.txt` permutations), and forensic backups.
  * *Security Note:* Strict Access Control Lists (ACLs) and strong user authentication must be rigorously enforced on this share. Because this penetration testing lab will eventually house active, potentially malicious malware samples and highly sensitive client packet captures, the shared directory must be completely air-gapped from the rest of the local home network to prevent lateral movement or accidental exposure.
* **Headless Power Management:** Configure the system's power daemon (specifically modifying `HandleLidSwitch=ignore` inside `/etc/systemd/logind.conf`). This "Lid-Close hack" ensures the Mac simply turns off its internal display but remains fully awake and operational as a headless node when physically closed, preventing broken SSH pipes or interrupted network scans.
* **Dynamic Repository Management:** Pull down specific, specialized security tool repositories dynamically via `apt` or GitHub clones only as specific testing scenarios demand, maintaining a lean operating environment while utilizing the 2TB drive primarily for localized data storage.
