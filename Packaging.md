Included in this repo is a [munki-pkg](https://github.com/munki/munki-pkg) build file.  You will need to sign the final package either a `Developer ID Installer` or `Mac Installer` signing certificate.

## Signing with the build file
This package must be signed for use with DEP/MDM. 
To acquire a signing certificate, join the [Apple Developers Program](https://developer.apple.com/) or join the [Apple Developer Enterprise Program](https://developer.apple.com/programs/enterprise/).

Open the build-info.json file and specify your signing certificate.
```json
"signing_info": {
    "identity": "Mac Installer: Erik Gomez (XXXXXXXXXXX)",
    "timestamp": true
},
```
#### Note that you cannot use a Mac Developer: signing identity as that is used for application signing and not package signing. Attempting to use this will result in the following error:

`An installer signing identity (not an application signing identity) is required for signing flat-style products.`

## Signing with Hancock

If one chooses, you can also build the package for testing and then sign it with [Hancock](https://github.com/JeremyAgost/Hancock).

1. Open Hancock and choose the correct signing certificate from the dropdown. It will have a ✅ next to acceptable certificates.
2. Click sign and choose the package you wish to sign OR drag the package onto the Hancock window.
3. Hancock will ask you where to save the signed version.
