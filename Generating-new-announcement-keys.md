Hopefully this page is never needed, since if it is, that probably means the secret key leaked.

1. In the announcement-sender directory, open a Python prompt.
2. Run:

       from ellipticcurve import PrivateKey
       priv = PrivateKey()
       pub = priv.publicKey()
       print(f"Signing key: {priv.toString()}")
       print(f"Public key: {pub.toCompressed()}")

3. Put the signing key in a text file called signing_key.txt, and pin it in #shipwrecked-pcb.
4. Put the public key in Code/data/messenger/announcement_key.txt.
5. Test that the keypair works by flashing the firmware to one badge and trying to send an announcement to it
6. Push a new firmware version following [those docs](https://github.com/mpkendall/shipwrecked-pcb/wiki/Firmware-Development#to-make-a-new-version-available-in-the-webflasher).
7. Get everyone to download the new firmware. Maybe broadcast announcements with both the old key and the new one for a little until everyone switches.