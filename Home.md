# Overview

The main README.md contains comprehensive information for using GhostBSD as the live system for air-gapped management of a smartcard.

Below are partial notes for making use of a Raspberry Pi running stock Raspbian as the management device.  At the time of writing stock Raspbian is Debian 9 stretch.

**UPDATE 2019-01: I am no longer able to get my Yubikey working on a stock Raspbian instance.**   The Yubikey is simply not properly recognized, despite attempting to tweak access as describe by yubico here: https://developers.yubico.com/yubikey-personalization/USB-Hid-Issue.html - my approach now is to use a separate Yubikey that only holds the certification key, documented below.

# Using a separate smartcard for the master certification key

Using an offline system is fairly cumbersome, so reducing our need to use it simplifies things.  If you have a spare smartcard, or if you're willing to invest in one, you can store your master certification key on it and use this to manage your sub keys without exposing your master key.

The steps here assume you have generated your keys as outlined in the main README in the repo.

## Transfer your master certification key to a smart card

First - note that if you don't have a backup of your master certification key this process will **irrevocably** transfer your only copy to the smartcard.  Make sure you have a copy!

The process of transferring the master certification key is much like the transfer of a sub key, except that you don't need to select a sub key for transfer.

Note that you will need a key capable of supporting the size of your master certification key.  For example if you generated a 4096 bit master key you'll need a smartcard capable of holding that size.

The steps are:

0. Ensure you have a backup of your master certification key.
1. `gpg --edit-key YOUR_KEY_ID`
2. `keytocard` - (note that you **don't** select a subkey at this point)
3. Chose the `signature` slot for the transfer.
4. `save` the changes.  This will also return you to your shell prompt.
5. Verify the transfer with `gpg --list-secret-keys` and `gpg --card-status`

## Extend the validity of your sub keys

Now that you have your master key on a smartcard you can easily extend the validity of your sub keys:

1. Disconnect your usual smartcard containing your sub keys
2. Insert the smartcard with your master key
3. Edit your key with `gpg --edit-key YOUR_KEY_ID`
4. Select the sub key(s) you want to extend with `key 1`, `key 2`, etc.
5. Change the expiry of the sub keys with `expire` and follow the prompts.
6. `save` the changes and remove your master smartcard.
7. Insert your main smartcard and verify the changes with `gpg --card-status` and `gpg --list-secret-keys`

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

## USB stick preparation

You may want to store your GPG key material on an encrypted USB stick.  This isn't essential if you're only storing your GPG keys on the device in an encrypted format.  The main README.md contains instructions for using ZFS with eCryptFS, however ZFS won't work on a 32bit Rasbian.  On Raspbian/Debian if you want encryption you can use LUKS, and choose a filesystem of your preference.

## Next steps

Once you have the foundations set up the remaining steps are the same as before.  Refer to the details in the main README.md
