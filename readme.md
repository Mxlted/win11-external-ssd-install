# Installing Windows 11 to an Internal SSD Through a USB Enclosure

This guide is for preparing an internal SSD while it is connected through a USB enclosure, then moving that SSD into another PC later.

This is useful when you do not have access to the target PC yet, but you want the drive to already have Windows 11 installed and ready for first boot.

## Important Notes

Do not use the normal Windows Setup installer for this.

Windows Setup usually does not like installing directly to a drive that is connected over USB. It may block the install or treat the drive differently than a normal internal Windows installation.

The better method is to manually apply the Windows image to the SSD using `DISM`, then create the EFI boot files using `BCDBoot`.

This creates a normal Windows installation that should boot once the SSD is installed internally in the other PC.

## What You Need

* A Windows 11 ISO
* The target SSD
* A USB SSD enclosure or adapter
* A working Windows PC
* Administrator access
* The target PC must support Windows 11

## Step 1: Mount the Windows 11 ISO

Right-click the Windows 11 ISO and choose **Mount**.

Take note of the mounted ISO drive letter. In this guide, it will be shown as:

```cmd
D:
```

Change it if your ISO uses a different letter.

## Step 2: Open Command Prompt as Administrator

Open Start, search for:

```text
cmd
```

Right-click **Command Prompt** and choose **Run as administrator**.

You can also use Windows Terminal as administrator.

## Step 3: Partition the SSD

Be very careful with this step. The `clean` command will erase the selected disk completely.

Start DiskPart:

```cmd
diskpart
```

List all connected disks:

```cmd
list disk
```

Find the SSD connected through the USB enclosure.

Select it:

```cmd
select disk X
```

Replace `X` with the correct disk number.

Erase and prepare the disk:

```cmd
clean
convert gpt

create partition efi size=260
format quick fs=fat32 label=System
assign letter=S

create partition msr size=16

create partition primary
format quick fs=ntfs label=Windows
assign letter=W

exit
```

After this, the SSD will have:

* `S:` as the EFI system partition
* `W:` as the Windows partition

## Step 4: Check the Windows Image Index

Most Windows 11 ISOs use either `install.wim` or `install.esd`.

First try:

```cmd
dism /Get-WimInfo /WimFile:D:\sources\install.wim
```

If that file does not exist, try:

```cmd
dism /Get-WimInfo /WimFile:D:\sources\install.esd
```

Look for the edition you want to install, such as:

```text
Windows 11 Home
Windows 11 Pro
```

Write down the index number for that edition.

## Step 5: Apply Windows to the SSD

If your ISO has `install.wim`, use:

```cmd
dism /Apply-Image /ImageFile:D:\sources\install.wim /Index:INDEXNUMBER /ApplyDir:W:\
```

If your ISO has `install.esd`, use:

```cmd
dism /Apply-Image /ImageFile:D:\sources\install.esd /Index:INDEXNUMBER /ApplyDir:W:\
```

Replace `INDEXNUMBER` with the index you found earlier.

Example:

```cmd
dism /Apply-Image /ImageFile:D:\sources\install.wim /Index:6 /ApplyDir:W:\
```

Do not blindly use index `6`. Always check the index first.

## Step 6: Create the EFI Boot Files

Run:

```cmd
bcdboot W:\Windows /s S: /f UEFI
```

This copies the Windows boot files to the EFI partition and sets up the drive so it can boot in UEFI mode.

## Step 7: Move the SSD to the Other PC

After the command finishes:

1. Shut down your current PC.
2. Disconnect the SSD from the USB enclosure.
3. Install the SSD internally into the other PC.
4. Boot into the BIOS or UEFI settings.
5. Select **Windows Boot Manager** for that SSD.

Windows should boot into the first-time setup screen.

## What to Expect on First Boot

When the SSD boots in the other PC, Windows should detect the new hardware and install the needed drivers.

This may take a little longer than a normal first boot.

You may need to install chipset, Wi-Fi, GPU, audio, or motherboard drivers afterward, depending on the PC.

## Activation

Windows activation may not carry over.

Activation depends on the target PC. If the other PC already has a Windows 11 digital license or an embedded OEM key, it may activate automatically.

If not, you will need a valid Windows license.

## Should You Boot the SSD Before Moving It?

The safest answer is no.

Do not boot the SSD on your own PC after applying the image. Just prepare it, shut down, remove it, and move it to the target PC.

This keeps the install clean and lets the target PC go through its own first boot process.

## Should You Use Sysprep?

Usually, no.

If you are just applying a fresh Windows image with `DISM`, you do not need Sysprep.

Sysprep is more useful if you already booted into Windows, installed programs, changed settings, or customized the system, then want to generalize it before moving the drive to different hardware.

For this method, avoid booting it first and Sysprep should not be needed.

## Quick Command Summary

Replace the disk number, ISO drive letter, and image index before running these.

```cmd
diskpart
list disk
select disk X
clean
convert gpt

create partition efi size=260
format quick fs=fat32 label=System
assign letter=S

create partition msr size=16

create partition primary
format quick fs=ntfs label=Windows
assign letter=W

exit
```

Check the image index:

```cmd
dism /Get-WimInfo /WimFile:D:\sources\install.wim
```

Or:

```cmd
dism /Get-WimInfo /WimFile:D:\sources\install.esd
```

Apply Windows:

```cmd
dism /Apply-Image /ImageFile:D:\sources\install.wim /Index:INDEXNUMBER /ApplyDir:W:\
```

Or:

```cmd
dism /Apply-Image /ImageFile:D:\sources\install.esd /Index:INDEXNUMBER /ApplyDir:W:\
```

Create boot files:

```cmd
bcdboot W:\Windows /s S: /f UEFI
```

## Bottom Line

Yes, you can install Windows 11 to an internal SSD while it is connected through USB, then move it into another PC later.

Use `DISM` and `BCDBoot`.

Avoid the normal Windows installer.

Avoid Windows To Go.

Do not boot the SSD on your own PC first unless you plan to generalize it later.
