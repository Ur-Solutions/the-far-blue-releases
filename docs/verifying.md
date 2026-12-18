# Verifying downloads

Each release lists the SHA-256 checksum of every file in `SHA256SUMS`.

```sh
cd ~/Downloads
curl -LO https://github.com/Ur-Solutions/the-far-blue-releases/releases/latest/download/SHA256SUMS
shasum -a 256 --ignore-missing -c SHA256SUMS
```

Check the app's signature and notarization after installing it:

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

The description names the version, the network protocol it speaks, the macOS it requires, and the URL, size and SHA-256 checksum of each download.
