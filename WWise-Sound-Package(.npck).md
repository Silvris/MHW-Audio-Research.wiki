Used when audio files are especially large, such as for BGM. Some variants of WWise will embed bnks into pcks, the QuickBMS script at the bottom of the page is for unpacking those.

## Structure

| Name | Data Type | Info | Offset |
| ---- | --------- | ---- | ------ |
| AKPK | char[4] |ID string for NPCK/PCK files | 0x0h |
| Header Size | uint32 | Size of the total header | 0x4h |
| Unkn1 | uint32 | Unknown | 0x8h |
| Unkn2 | uint32 | Unknown | 0xCh |
| Unkn3 | uint32 | Unknown | 0x10h |
| Header Wem Data Length | Uint32 | Length of the Wem Data present within the header | 0x14h |
| Unkn4 | uint32 | Unknown | 0x18h |
| Unkn5 | uint32 | Unknown | 0x1Ch |
| Unkn6 | uint32 | Unknown | 0x20h |
| LangStructCount | uint32 | Unknown | 0x24h |
| LanguageStruct | (uint32, uint32, wstring) | normally present in dialogue files, like with "english" | (0x8h + length of string)*LangStructCount |
| s.f.x. | wstring | Purpose is unknown, but spells out sfx | 0x28h |
| Unkn8 | uint32 | Unknown | 0x30h |
| Wem Count | uint32 | Number of wems present within the npck | 0x34h |
| Wem ID [i] | uint32 | ID of the wem used within the DIDX and HIRC sections of the associated nbnk | |
| Unkn9 | uint32 | Unknown, normally 1 | |
| Wem Length [i] | uint32 | Length of the wem in bytes | |
| Wem Offset [i] | uint32 | Offset of the wem in hex | |
| Unkn10 | uint32 | Unknown, normally 0 | |
| Wem Data [i] | Wem Length [i] | rest of the file is the actual data of the wem, stored normally | |

# Embedded Bnk QuickBMS Script
```# Double WWise script, written by Silvris
append
idstring "AKPK"
get headerLength long
get header1 long
get header2 long
get header3 long
get TableLength long
get header6 long
get header7 long
get header8 long
get header9 long
if header9 > 0
    get unkn1 long
    get unknA long
    get audioType unicode
endif
get sfx unicode
get fileCount long
For i > fileCount - 1
    get fileID long
    get unkn long
    get length long
    get offset long
    get unkn2 long
    string fileID + ".bnk"
    log fileID offset length
Next i
```
