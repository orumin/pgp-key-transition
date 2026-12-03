# Key Transition Statement

Date: 2026/12/04

I have recently set up a new OpenPGP key,
and will be transitioning away from my old one.

The old key will continue to be valid for some time, but I prefer all
future correspondence to come to the new one. I would also like this
new key to be re-integrated into the web of trust.  This message is
signed by both keys to certify the transition.

The old key was:

```
pub   ed25519/D37F14C6 2026-05-23 [C]
Key fingerprint = 500E7A2E599A364F7C73D895089B6ECBD37F14C64
```

And the new key is:

```
pub   nistp521/BC0928E4 2026-12-03 [SC]
Key fingerprint = EA4DA97B546A52587030E3588D1E4B8DBC0928E4
```

To fetch the full key from a public key server, you can simply do:

```
gpg --keyserver keys.openpgp.org --recv-key 'D51D3CF172FC1D661E0DE028FE74BB075BD36D41'
```

If you already know my old key, you can now verify that the new key is
signed by the old one:

```
gpg --check-sigs 'D51D3CF172FC1D661E0DE028FE74BB075BD36D41'
```

If you don't already know my old key, or you just want to be double
extra paranoid, you can check the fingerprint against the one above:

```
gpg --fingerprint 'D51D3CF172FC1D661E0DE028FE74BB075BD36D41'
```

If you are satisfied that you've got the right key, and the UIDs match
what you expect, I'd appreciate it if you would sign my key. You can
do that by issuing the following command:

**
NOTE: if you have previously signed my key but did a local-only
signature (lsign), you will not want to issue the following, instead
you will want to use --lsign-key, and not send the signatures to the
keyserver
**

```
gpg --sign-key 'D51D3CF172FC1D661E0DE028FE74BB075BD36D41'
```

I'd like to receive your signatures on my key. You can either send me
an e-mail with the new signatures (if you have a functional MTA on
your system):

```
gpg --export 'D51D3CF172FC1D661E0DE028FE74BB075BD36D41' | gpg --encrypt -r 'D51D3CF172FC1D661E0DE028FE74BB075BD36D41' --armor | mail -s 'OpenPGP Signatures' <contact@orum.in>
```

Please let me know if you have any questions, or problems, and sorry
for the inconvenience.

KANATSU Minoru

*This document is based on [this](https://help.riseup.net/en/security/message-security/openpgp/key-transition)

