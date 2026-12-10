# HAO Patcher on a Broadwell laptop: a Claude-guided walkthrough

Companion write-up for my YouTube tutorial on using **HAO Patcher** to build a **macOS 27 "Golden Gate"** image for an unsupported Intel laptop, with Claude walking me through the build one step at a time.

> **Status: experimental.** This is a record of what worked on *my* machine, not a supported install guide. My Golden Gate install boots, but it is slow and has glitches I'm still working on. Expect to troubleshoot.

📺 **Video:** <https://youtu.be/fYDLg3hQpcs>
📝 **Prompt I used with Claude:** [jump to the prompt](#the-prompt-i-used)

---

## What this is (and isn't)

- It **is** a description of the workflow I used: gather the HAO files, check disk space, build the Golden Gate image in QEMU on a Hackintosh host, then write the image to a USB drive or SSD for the target laptop.
- It **isn't** an official guide, and I'm not affiliated with HAO Patcher, HAO-X299, or Anthropic. All the hard work belongs to the projects credited below.
- HAO Patcher's documentation says it has been proven on a **MacBook Pro mid-2012 with Intel HD 4000**. That is the baseline. Other hardware, including mine, is unproven, so whether it works on yours is an open question.

## Credits and links

| Project | Link |
|---|---|
| HAO Patcher (lythka) | <https://github.com/lythka/hao-patcher> |
| HAO Patcher releases (beta 1) | <https://github.com/lythka/hao-patcher/releases> |
| HAO-X299 (KGP), the reference I used | <https://github.com/kgp-macPro/HAO-X299> |
| KGP's write-up on InsanelyMac | <https://www.insanelymac.com/forum/topic/363448-macos-27-golden-gate-on-intel-x299-with-lythka%E2%80%99s-hao-radeon-vii/> |
| MacPorts | <https://www.macports.org> |
| Dortania OpenCore Install Guide | <https://dortania.github.io/OpenCore-Install-Guide/> |
| OpCore Simplify | <https://github.com/lzhoang2801/OpCore-Simplify> |
| Nullmoth 1401 | <https://github.com/nullmoth/1401> |

Please go star and follow the original authors. HAO-X299 states that HAO Patcher and HAO Runtime are the foundation of that project, and that the HAO source patch keeps its MIT license.

## My hardware

**Target machine (where Golden Gate runs)**

- Headless Broadwell laptop
- Core i5, 5th generation (i5-5200U)
- Intel HD Graphics 5500
- 4 GB soldered RAM, 120 GB NVMe

**Host machine (where the image is built)**

- Hackintosh (HP ProDesk) running macOS Tahoe
- 256 GB NVMe, 16 GB RAM
- About **175 GB of free disk space** for the build

**Also needed:** an internet connection and a 128 GB USB stick *or* an SSD enclosure that can hold the target machine's SSD.

## Files you need

1. **HAO Patcher beta 1** from lythka's releases page (link above).
2. **HAO-X299 experimental 3** (`.tar.gz`) from KGP's releases page, under Assets.
3. **`docs/BUILD.md`** from KGP's repo, using the raw file.
4. **`release.json`**, which is a hardware profile of your target machine (next section).
5. An **EFI folder** for your Hackintosh host. Make one with the Dortania guide, or the automated way with OpCore Simplify or another EFI builder.

## Generating `release.json`

Extract the HAO Patcher archive, open a terminal in the extracted folder, and run:

```sh
python3.14 -I -B tools/hao/hao detect --out release.json
```

`hao detect` reads the hardware of the machine it runs on, so run it on the **target** machine. The result lists your CPU, GPU, audio devices and which HAO packs match. For my HD 5500 laptop it reported that no GPU pack exists, which is a good reason to expect no graphics acceleration.

## The workflow

1. Open a new Claude chat and attach the HAO-X299 experimental 3 archive, `release.json`, and your EFI folder.
2. Paste your customized prompt (the hardware details are the part you change).
3. Open Terminal. Claude gives **one command at a time**. Run it, paste the output back, and read what it says so you understand each step.
4. Roughly, the flow is:
   - check free disk space
   - install and check tools (MacPorts, Python 3.14, QEMU)
   - download and stage the build inputs
   - boot QEMU and build the Golden Gate image for your hardware
   - customize the EFI for the target machine
   - write the image to a USB drive or external SSD (this can be your storage of the target computer)
5. The QEMU build is the long part. It took me about **6.5 hours**. Use `caffeinate -i` so the Mac doesn't sleep partway through.

## The prompt I used

Paste this into a new Claude chat **after** attaching the HAO-X299 experimental 3 archive, your `release.json`, and your EFI folder. Change the hardware details (target CPU, GPU, RAM, and your build machine's specs) to match your own setup, and leave the rest alone.

```text
I want to build a macOS 27 "Golden Gate" (26B131) bootable image using HAO Patcher with the generic profile. The target is a laptop with an Intel Core i5-5200U (Broadwell, 5th gen), Intel HD Graphics 5500 (8086:1616) and 4 GB of RAM. I have a hardware detect file (release.json) from that laptop that I uploaded.

I'm starting from scratch. Please guide me ONE step at a time: give me a single command or edit, wait for me to paste the output, then give the next one. Before any step that deletes, overwrites, formats, or edits a script, say what it does and how to undo it. Never have me write to a disk or USB drive without first confirming the device with me. Explain each error I paste in plain language before suggesting a fix.

MY BUILD MACHINE
- A hackintosh running macOS Tahoe, 16 GB RAM, internal disk about 238 GB. I'll tell you the free space when you ask.
- Start by checking what's already installed (xcode-select -p, port version, python3.14 --version, qemu-system-x86_64 --version, git --version). Only install what's missing.
- If MacPorts is missing, walk me through installing it (Xcode Command Line Tools first), then Python 3.14 and QEMU through MacPorts.

THE REFERENCE
I have HAO-X299-0.1.0-experimental.3.tar.gz, someone else's X299 adaptation of HAO Patcher (commit b3367205) and HAO Runtime (commit 5a7d3fc4). I want to use it as a model for making a generic-profile image, NOT to target X299 hardware. Read its docs/BUILD.md with me and explain the build before we start. I also attached my EFI folder so that you can integrate the kext and Hao patches on.

CHECK THESE BEFORE WE BUILD ANYTHING
1. The official route: the HAO installer script and hao-assets release (27.2.1-26B131.1) from github.com/lythka. Search the web to see whether the release exists right now. At one point its download returned HTTP 404. If it works, use it, because it is simpler than a source build.
2. Disk space: a full source build needs about 175 GB free. If I don't have that, help me plan an external SSD before starting. Don't lower the safety floor (HAO_DISK_FLOOR_GB) as a workaround.
3. What the source build needs that I would have to supply myself: a custom QEMU 11.1.3 build, a validated Tahoe 25G342 Recovery disk image with an OpenCore ESP, OpenCore 1.0.5, the Tahoe installer and KDK, and locally built donor roles, runtime and shims. Tell me honestly which of these I can realistically get.
4. RAM: the reference's Recovery VM script gives the guest 16 GB (-m 16G). My host has 16 GB. Tell me what to change.
5. Known gotchas from similar builds: volumes mounted "noowners" causing hdiutil "Permission denied", scripts that fail on missing parent folders, and guard files that make reruns exit silently after a failed run.

BE HONEST ABOUT RISK
HAO's docs say only a 2012 MacBook Pro with HD 4000 is proven. My detect file shows no GPU or audio pack for the HD 5500, and the generic profile is software graphics only. Before I spend hours, tell me:
- whether this is likely to give me a working display and Finder on my laptop,
- what to test in QEMU first,
- and what the fallback is if it isn't.
Treat writing to a USB drive or disk as the very last step, and only after the QEMU test passes.
```

**What to change for your machine:** the target CPU, GPU (including the PCI ID from your `release.json`) and RAM in the first paragraph, and your build machine's OS, RAM and disk size under "My build machine". If your host isn't a Hackintosh, drop the EFI sentence in "The reference".

## Notes from my build

These are things I ran into, so read them as warnings, not rules.

- **Check the disk before you write.** Writing an image to the wrong device erases it. Confirm the disk identifier with `diskutil list` first, and never point it at a drive you care about.
- **Free space matters.** The build refuses to start without enough space, and lowering the safety floor doesn't create more room. An external SSD for the work folders is safer than squeezing your internal drive.
- **Type commands exactly.** Inside the QEMU stage you type commands by hand. A missed character costs you hours.
- **USB speed.** A plain flash drive booted very slowly for me. A USB 3 enclosure with an SSD was much better.
- **Free Claude limits.** The free plan has a usage limit that resets after a few hours. Keep a short summary of your progress and paste it into a new chat, with the files attached again, so Claude has the context.
- **Official release availability.** At the time I was working, the `hao-assets` release download was returning a 404, which is why the source-build route is used here. Check the repository for the current state before you start.

## Troubleshooting log

If you hit an error, open an issue with the exact command, the full output, and your hardware. I'll add the fixes here as I find them.

## Disclaimer

Everything here is provided as-is, with no warranty. You are modifying system files and writing disk images, which can destroy data. Back up first, double-check device names, and use at your own risk. macOS is a trademark of Apple Inc. This project is not affiliated with or endorsed by Apple.
