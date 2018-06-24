# Overview

The main README.md contains comprehensive information for using GhostBSD as the live system for air-gapped management of a smartcard.

Below are partial notes for making use of a Raspberry Pi running stock Raspbian as the management device.  At the time of writing stock Raspbian is Debian 9 stretch.

# Using Raspbian

To make it easier to manage our smartcards we can use a persistent airgapped device.  One example would be to use a Raspberry Pi with Raspbian.  A good choice is one of the models without onboard network connectivity.

## Requirements

Depending on the model of device you've chosen you're likely to need some additional peripherals:

- Powered USB hub
- Multiple USB sticks as summarized in the main README.md
- If you have a device without network connectivity you'll need a USB network adaptor to initially install and update the new OS.

Once you have a stock OS installed on an SD card for the device you'll need to apply updates and get some essential packages installed:

```
apt update
apt dist-upgrade
apt install gnupg2 scdaemon paperkey cryptsetup swig python3-dev libffi-dev python3-pip
pip3 install yubikey-manager
```

# USB stick preparation

You may want to store your GPG key material on an encrypted USB stick.  This isn't essential if you're only storing your GPG keys on the device in an encrypted format.  The main README.md contains instructions for using ZFS with eCryptFS, however ZFS won't work on a 32bit Rasbian.  On Raspbian/Debian if you want encryption you can use LUKS, and choose a filesystem of your preference.

# Next steps

Once you have the foundations set up the remaining steps are the same as before.  Refer to the details in the main README.md