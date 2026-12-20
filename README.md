# OnigiriPTG OTA / AP releases

OTA feed and Odin AP for Onigiri PTG ROM (SM-F731B / F731BXXS5EYI1).

## Latest release

- Tag: `AP_SM-F731B_F731BXXS5EYI1_G2014201226`
- Version: `G201226` (`ro.onigiri.version`, format `G<DDMMYY>`)
- Releases page: `https://github.com/ptg351994-del/OnigiriPTG/releases`
- Onigiri Software reads `latest/download/update.json` from the latest release.

## OTA from 572f00b (G1922) -> G201226

- Asset: `Onigiri_OTA_572f00b.zip` (16,214,716 bytes)
- SHA-256: `58860c44d96b103d94184714896913b1418bda6d639c2e4b1ef6f41e1988b04e`
- Signed with the Onigiri OTA key (trusted by the PTG recovery); installs via
  Onigiri Software > Software update or recovery.
- Old G1922 builds with the VortCorp feed can use the bridge release
  `AP_SM-F731B_F731BXXS5EYI1_G2217201226` on `https://vortcorp.com/ota` (same OTA hash).

## Full Odin AP

GitHub limits each release asset to 2 GB, so the 8.3 GB AP is split into 5 parts:

- `AP_SM-F731B_F731BXXS5EYI1_G2014201226.tar.0` .. `.3`: 1,992,294,400 bytes each
- `AP_SM-F731B_F731BXXS5EYI1_G2014201226.tar.4`: 345,681,996 bytes
- Reassemble: `cat AP_SM-F731B_F731BXXS5EYI1_G2014201226.tar.* > AP_SM-F731B_F731BXXS5EYI1_G2014201226.tar`
- Whole AP SHA-256: `c3c225500c1026da3ac71093ef68e78c58bbbeed46be037c217671b1603ad8ee`
- Checksums: `SHA256SUMS` (also `update.json` for the OTA mapping).
