# NanoNative for Scoop

Install the published Windows x64 builds of [PodLord](https://yunabraska.github.io/podlord/) and [Squad Speak](https://yunabraska.github.io/SquadSpeak/) with [Scoop](https://scoop.sh/).

```powershell
scoop bucket add extras
scoop bucket add nanonative https://github.com/YunaBraska/scoop-bucket
scoop install nanonative/podlord
scoop install nanonative/squadspeak
```

Squad Speak uses the Microsoft Visual C++ runtime from the Extras bucket. The apps themselves are in the NanoNative bucket. Each manifest pins its GitHub release archive and SHA-256 checksum.

Run `scoop update` to refresh the bucket, then `scoop update podlord squadspeak` to update installed apps.
