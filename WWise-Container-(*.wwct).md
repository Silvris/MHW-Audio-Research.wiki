A general purpose file that loads other files, such as WWEV and WWBK.

## Structure

| Name | Data Type | Info | Offset |
| ---- | --------- | ---- | ------ |
| WWCT | char[4] | Magic bytes for WWCT files | 0x0 |
| Version | uint | File will not load if changed | 0x4 |
| WWBK Count | uint | Determines how many WWBK to load | 0x8 |
| WWPK Count | uint | Determines how many WWPK to load | 0xA |
| WWEV Count | uint | Determines how many WWEV to load | 0x10 |
| WWSW Count | uint | Determines how many WWSW to load | 0x14 |
| WWST Count | uint | Determines how many WWST to load | 0x18 |
| WWGP Count | uint | Determines how many WWGP to load | 0x1A |
| WWENF Count | uint | Determines how many WWENF to load | 0x20 |
| Unknown Value | uint | Assumed to be an unknown count | 0x24 |
| WWEVs | (uint, string) | Actual paths to WWEVs to load | variable |
| WWBKs | (uint, string) | Actual paths to WWBKs to load | variable |
| WWPKs | (uint, string) | Actual paths to WWPKs to load | variable |
| WWSWs | (uint, string) | Actual paths to WWSWs to load | variable |
| WWSTs | (uint, string) | Actual paths to WWSTs to load | variable |
| WWGPs | (uint, string) | Actual paths to WWGPs to load | variable |
| WWENFs | (uint, string) | Actual paths to WWENFs to load | variable |