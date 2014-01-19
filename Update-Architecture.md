# The Keybase Software Update Architecture

## Introduction

The goal of Keybase.io's `node-installer` module is to provide a secure
install and update of the Kebase.io `node-client` command-line interface.
Those the standard `npm` installation doesn't provide a mechanism for code
signing, and instead depends on a secure TLS connection to
[https://npmjs.org](npmjs.org), and also the end-to-end integrity of
`npmjs.org`'s serving infrastructure.

## Threat Model

We're assuming an adversary can man-in-the-middle all transfers between the server
and the client.  We make the pessimal assumption that an adversary can forge
HTTPS certificates and therefore can still mount an
MITM in the case of TLS/HTTPS.

## Keybase's High-Level Approach

The install and update procedure work the same way at a high level. There are four steps:

1.  Find the a local verification key
1.  Download and verify the most recent timestamp file, which indicates the most recent versions of all sofware components.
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
         1. Download `https://dist.keybase.io/keys/latest.gpg`
         1. Check that it maches the key bundled with the installer package.
         1. Install this key into the local GPG keychain.
         1. (As we discuss below, this is the weakest link in the installer security).
1. Download the latest signed timestamp file, signed with the version that corresponds to your key: <code>https://dist.keybase.io/<em>n</em>/timestamp.asc</code>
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
    1. Download <code>https://dist.keybase.io/<em>n</em>/keys/key-<em>m</em>.asc</code>
    1. Verify it, and decode the payload, which is also in JSON:
```json
{
	"version" : "4",
	"new_keys" : {
		"code" : "----- BEGIN PGP KEY BLOCK ----- .....",
		"timestamp" : "------ BEGIN PGP KEY BLOCK ----- ....",
	},
	"revocation" : {
		"code" : "----- BEGIN PGP KEY BLOCK ----- .....",
		"timestamp" : "------ BEGIN PGP KEY BLOCK ----- ....."
	}
}
```
    1. Note that there are both keys are certs, and for that matter two sets of both. We'll see more on this later, but the install system uses one set of keys for signing software packages, and one set of keys to sign timestamp files.
    1. Import the new keys into the keychain
    1. Revoke the old keys
1. **Software upgrade protocol**,
    1. Let `v` be either the version specified to update to, or `package.latest` from the above index file.
    1. Download <code>https://dist.keybase.io/dist/keybase-<em>v</em>.tar.gz</code>. This is a tarball of a node package will all included dependencies bundled in.
    1. Download the corresponding signature: <code>https://dist.keybase.io/<em>m</em>/sigs/keybase-<em>v</em>.tar.gz.asc</code>
    1. Check the tarball against the signature with the code-signing key.
    1. Run <code>npm install keybase-<em>v</em>.tar.gz</code>, which will
    mainly copy files over, but will compile the sqlite3 library.

## HTTP Transport Specifics

## How Signing Works

### Timestamp Signature

### File Signatures

### Key Signautres

## Upgrading Keys

## Use of the PGP Keyring

### Signing Keybase Keys

### Revocation And Version Upgrades

## Shortcomings