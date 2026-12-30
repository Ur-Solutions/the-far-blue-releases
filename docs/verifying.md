# Verifying downloads

Each release lists the SHA-256 checksum of every file in `SHA256SUMS`.

```sh
cd ~/Downloads
curl -LO https://github.com/Ur-Solutions/the-far-blue-releases/releases/latest/download/SHA256SUMS
shasum -a 256 --ignore-missing -c SHA256SUMS
```

On Windows, in PowerShell:

```powershell
cd ~\Downloads
Invoke-WebRequest https://github.com/Ur-Solutions/the-far-blue-releases/releases/latest/download/SHA256SUMS -OutFile SHA256SUMS
$sums = Get-Content SHA256SUMS -Raw
Get-ChildItem The-Far-Blue-*-win-x64* | ForEach-Object {
  $hash = (Get-FileHash $_ -Algorithm SHA256).Hash.ToLower()
  if ($sums -match "$hash [ *]$($_.Name)") { "OK $($_.Name)" } else { "MISMATCH $($_.Name)" }
}
```

Windows builds are signed by Ur Solutions AS from 0.5.0 on. Windows may still show a SmartScreen prompt for a while as the signature builds reputation. Check the signature in PowerShell:

```powershell
Get-ChildItem The-Far-Blue-*-win-x64-setup.exe | Get-AuthenticodeSignature |
  Format-List Path, Status, @{ n = 'Signer'; e = { $_.SignerCertificate.Subject } }, @{ n = 'Timestamp'; e = { $_.TimeStamperCertificate.Subject } }
```

`Status` must be `Valid`, and the signer `CN=Ur Solutions AS, O=Ur Solutions AS, L=Oslo, S=Oslo, C=NO`. Check the installed app the same way with `Get-AuthenticodeSignature "$env:LOCALAPPDATA\Programs\the-far-blue-desktop\The Far Blue.exe"`. Releases up to 0.4.0 are not signed; for those, the checksum is the only way to confirm a download is ours.

Check the Mac app's signature and notarization after installing it:

```sh
codesign --verify --deep --strict --verbose=2 "/Applications/The Far Blue.app"
codesign -dv "/Applications/The Far Blue.app" 2>&1 | grep TeamIdentifier   # 4QK8JBAU4V
spctl --assess --type execute -vv "/Applications/The Far Blue.app"       # Notarized Developer ID
xcrun stapler validate "/Applications/The Far Blue.app"
```

## Update feeds

`feeds/client/stable.json` describes the latest desktop release, and `feeds/server/stable.json` the latest server. Each is a JSON envelope: `payload` is the base64-encoded release description and `signature` is its Ed25519 signature. The client and server feeds are signed with different keys, published in [`keys/`](../keys), so neither can ever install the other's update.

Check a feed with Node.js:

```sh
curl -sLO https://raw.githubusercontent.com/Ur-Solutions/the-far-blue-releases/main/feeds/client/stable.json
curl -sLO https://raw.githubusercontent.com/Ur-Solutions/the-far-blue-releases/main/keys/client-feed.pub.pem
node -e '
const fs = require("fs"), crypto = require("crypto")
const { payload, signature } = JSON.parse(fs.readFileSync("stable.json"))
const ok = crypto.verify(null, Buffer.from(payload, "base64"), fs.readFileSync("client-feed.pub.pem"), Buffer.from(signature, "base64"))
console.log(ok ? "signature valid" : "SIGNATURE INVALID")
console.log(JSON.parse(Buffer.from(payload, "base64")))'
```

The description names the version, the network protocol it speaks, the macOS and Windows versions it requires, and the URL, size and SHA-256 checksum of each download. Downloads are keyed by platform (`darwin-arm64`, `darwin-x64`, `win32-x64`), and the app also checks the file name, so a Mac never installs a Windows update or the reverse.
