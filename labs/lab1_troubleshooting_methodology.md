**Scenario:** PC powers on, fans spin, but shows “No boot device available.”

## Your Tasks
- Identify:Did you recently make any changes to the computer?Can you access the BIOS/UEFI?Is this the first time you are booting the computer, or has it worked before?
- Theory:The computer's BIOS/UEFI settings may be configured to look for a bootable operating system on the wrong device.The hard drive or SSD containing the operating system may have failed or become disconnected from the motherboard.
- Test: Restart the PC.Immediately and repeatedly press the key to enter the BIOS/UEFI setup (commonly F2, F10, F12, or Del).Navigate to the "Boot" section of the setup utility.Check if the hard drive or SSD is listed under the recognized storage devices.If it is detected,verify that it is first in the boot order priority list. 
- Plan & Fix: Change the boot priority in the BIOS/UEFI to set the correct hard drive or SSD as the first boot device. Then save the chnages and restart the PC.
- Verify:The PC should now boot successfully into the operating system.If that didnt work Attempt a Windows Repair/Reinstall.
