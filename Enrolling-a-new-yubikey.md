Some tips for enrolling a new GPG smartcard.

1. Reset the new smartcard

       ykman openpgp reset

2. Setup the card

       gpg --card-edit

   1. Set the various PINs

          gpg/card> admin
          gpg/card> passwd

   2. Set the key attributes to use ed25519 rather than RSA

          gpg/card> key-attr

   3. Set up extra details, e.g.

          gpg/card> name
          gpg/card> url
          gpg/card> language

3. Get into a position to create new subkeys.  You'll need access to the certification key.

   1. If you have an encryption key in soft format, you can import that.  You may need to delete a previous copy of the encryption key secret if the GNUPGHOME you're working from saw that secret on a smartcard previously.

      Note the trailing exclamation mark.  This ensures the subkey secret is deleted specifically.

          gpg --homedir path/to/.gnupg --delete-secret-key 'subkey_fingerprint!'

      You can now import your encryption subkey.

          gpg --homedir path/to/.gnupg --import subkey-encr.asc

      Then transfer it to the smartcard

          gpg --homedir path/to/.gnupg --edit-key 'key_fingerprint'
          gpg/card> keytocard

   2. Generate new signing and authentication keys on the card directly

          gpg --homedir path/to/.gnupg --edit-key 'key_fingerprint'
          gpg/card> addcardkey

   3. Export the SSH public key

          gpg --homedir path/to/.gnupg --export-ssh-key your@email.address

   4. Export the public keys for import into your daily used keychain

          gpg --homedir path/to/.gnupg --export 'key_fingerprint' --armor

   5. Import the new public keys into your daily keychain

          gpg --homedir ~/.gnupg --import 'exported_public.key'

   6. You may need to delete any previously known secret keys from your daily keychain to allow them to be found on your new smartcard.

      Note the trailing exclamation mark.  This ensures the subkey secret is deleted specifically.

          gpg --homedir path/to/.gnupg --delete-secret-key 'subkey_fingerprint!'
      
      Then prompt gpg to find the key on the smartcard

          gpg --homedir path/to/.gnupg --card-status