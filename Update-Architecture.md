# The Keybase Software Update Architecture

## Introduction

We built Keybase.io's `node-installer` to securely  install and update the .io
`node-client` command-line interface. The the standard `npm` installation
system is fine software, but it isn't secure enough for our needs.  It doesn't
provide a mechanism for code signing; rather, it depends on a secure TLS
connection to [https://npmjs.org](npmjs.org), and the end-to-end integrity of
`npmjs.org`'s serving infrastructure.

## Threat Model

We're assuming an adversary can man-in-the-middle all transfers between the
server and the client.  We make the pessimal assumption that an adversary can
forge HTTPS certificates and therefore can still mount an MITM in the case of
TLS/HTTPS.

## Keybase's High-Level Approach

The install and update procedure work the same way at a high level. There are four steps:

1.  Find the a local verification key
1.  Download and verify the most recent index file, which indicates the most recent versions of all sofware components.
1.  Perform a key upgrade if necessary
1.  Download, verify and install the sofware.

The weakest part of the system is the first step for the first use of the installer.
Here, it's impossible to be certain that the adversary hasn't MITM-ed the installer
package himself, and any subsequent calls to the server. However, once this
hurdle has been overcome, it's possible bootstrap security for all future 
upgrades, even if server keys are compromised.

### Protocol Details

Here are the protocol details:

1. Search the local GPG keyring for all valid signing keys issued by Keybase.io,
and take the most recent key, version *n*.
    1. If no such key exists: 
         1. Download <code>https://dist.keybase.io/sig/files/<em>n</em>/keyset.json</code>
         1. Check that it maches the key bundled with the installer package.
         1. Install this key into the local GPG keychain.
         1. (As we discuss below, this is the weakest link in the installer security).
1. Download the latest signed index file, signed with the version that corresponds to your key: <code>https://dist.keybase.io/sig/files/<em>n</em>/index.asc</code>
    1. Use a local GPG client to decode and verify this signature, which will be a JSON file of the form below.  The point of this file is to tell the installer
    what the most recent version of the software package and GPG signing keys are,
    to protect against an man-in-the-middle rolling back to earlier versions:

        ```json
        {
        	"timestamp" : 1390090842,
        	"keys" : {
        		"latest" : 4,
        		"all" : {
        			"4" : "222B85B0F90BE2D24CFEB93F47484E50656D16C7",
        			"3" : "1D1A20E57C763DD42258FBC5EE5C12EA6E15DB92"
        		}
        	},
        	"package" : {
        		"latest" : "0.0.3",
        		"all" : {
        			"0.0.3" : "da7bcf6760fe8e4f...",
        			"0.0.2" : "fd6d6953d4afaf3a..."
        		}
        	}
        }
        ```

    1. Verify that the timestamp is within 10 minutes of the current time.
1. **Key updgrade protocol**, to be followed if _n_ &lt; `keys.latest`
    1. Let _m_ = `keys.latest`
    1. Download <code>https://dist.keybase.io/sig/files/<em>n</em>/keys/key-<em>m</em>.asc</code>
    1. Verify it, and decode the payload, which is also in JSON:

        ```json
        {
            "keys" : {
                "code" : {
                    "fingerprint" : "AABBCC...",
                    "key_data" : "----- BEGIN PGP KEY BLOCK ----- .....",
                    "userid" : "Keybase.io Code Signing (v4) <code@keybase.io>"
                },
                "index" : {
                    "fingerprint" : "1ABCE9...",
                    "key_data" : "----- BEGIN PGP KEY BLOCK ----- .....",
                    "userid" : "Keybase Code Signing Key (v4) <code@keybase.io>",
                }
            },
            "revocation" : {
                "code" : "----- BEGIN PGP KEY BLOCK ----- .....",
                "index" : "------ BEGIN PGP KEY BLOCK ----- ....."
            },
            "self_sig" : "----- BEGIN PGP MESSAGE ----- ....",
            "version" : 4
        }
        ```

    1. Note that there are both keys and certs, and for that matter two sets of both. We'll see more on this later, but the install system uses one set of keys for signing software packages, and one set of keys to sign timestamp files.
    1. Verify the self-signature, as signed with the new key:
         1. Import the new code key into a temporary keychain.
         1. Read `self_sig` out of the JSON, and then set it to `null`, and hash the JSON-stringify-sorted result.  Hash with SHA512, and output in hex.
         1. Verify the signature with the new key in the temporary keychain; the signature should contain the 128-character hash computed above, and nothing else.
    1. Import the new keys into the keychain
    1. Revoke the old keys
1. **Software upgrade protocol**
    1. Let `v` be either the version specified to update to, or `package.latest` from the above index file.
    1. Download <code>https://dist.keybase.io/pkg/files/keybase-<em>v</em>.tar.gz</code>. This is a tarball of a node package will all included dependencies bundled in.
    1. Download the corresponding signature: <code>https://dist.keybase.io/sig/files/<em>m</em>/keybase-<em>v</em>.tar.gz.asc</code>
    1. Check the tarball against the signature with the code-signing key.
    1. Run <code>npm install keybase-<em>v</em>.tar.gz</code>, which will
    mainly copy files over, but will also compile the sqlite3 library.

## HTTP Transport Specifics

For most operations, the security of this protocol does not depend upon 
HTTP or even TLS security.  We still use HTTPS if possible, as an added
layer of protection, but with the standard CAs.  Earlier versions of the software
used Keybase's CA, but that extra complication didn't buy much more security,
so we've simplified mechanism here.

## How Signing Works

Signing work is done by two sets of keys.

#### Code Signing Keyset

The more important, secure keyset is called the **code signing keyset**.  This
keyset is a standard GPG keyset, as output by `gpg --gen-keys`.  As such, it
consists of two keypairs, a primary keypair, and a subkey pair.  We use this
keyset for three types of signatures:

   1. Key upgrades and revocations (as in the *Key Upgrade Protocol* above)
   1. Software distribution signatures, over the code tarballs (as in the *Software Update Protocol* above).

Our intention is to keep this key in cold storage, and only to use it for 
signatures when a new software package, or a new keypair is distributed.
We expect the latter to happen extremely infrequently, if at all.

### Index Signing Keyset

The lesser and less secure of the keysets is the **index signing keyset**, which
we use only to sign the index files.  This signature is reissued once ever minute,
so we can't keep this key in cold storage.  However, if compromised, an adversary only
gets the ability to withhold updates, and not to distributed mallicious software.

## Upgrading Keys

## Use of the PGP Keyring

### Signing Keybase Keys

### Revocation And Version Upgrades

## Shortcomings