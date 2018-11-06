## AT commands and replies


Reply failure codes: fail, busy, nochannel, kill, cksum


| AT reply    | Separator | Data | Description |
| ------------|-----------|------|-------------|
| +DMOMES     | =         | unicode data | received chat message |
| +DMOSETGROUP| :         | status | set group response |
| +DMOMES     | :         | status | message send response |
| +DMOVERQ    | :         | action | get AT verq response |
| +DMOCONNECT | :         | status | connect response? (has no corresponding AT request) |
| +DMOAUTOPOWCONTR | :    | status | set auto power response |
| +DMOSETVOLUME | :       | status | set volume response |
| +DMOSETVOX  | :         | status | set vox response |
| +DMOSETMIC  | :         | status | set mic response |
| +DMOREADMES |           |        | unknown, is only referenced once in the context of "if not this message" |


| AT Command  | Separator | Data | Description |
| ------------|-----------|------|-------------|
| AT+DMOSETVOLUME | =     | volume | set volume |
| AT+DMOAUTOPOWCONTR | =  | 0 or 1 | set autopower |
| AT+DMOVERQ  |           | get verq | |
| AT+DMOSETGROUP | =      | gwb, tfv, rfv, cxcss, sq, cxcss, flag | set group |
| AT+DMOMES   | =         | (length < 10 ? "0" + length : length) + content | send message | |


## Binary commands

### Packet structure

| Byte|  0 |  1  |  2 |  3 |  4  |  5  |  6  |  7  |  n | last |
|-----|----|-----|----|----|-----|-----|-----|-----|----|------|
|Value| 68 | CMD | 01 | SR | SUM | SUM | LEN | LEN | ?? |  10  |

The 16bit checksum is generated over a packet whith an empty checksum.

### Commands

| CMD| SR       | Data      | Length        | Description  |
|----|----------|-----------|---------------|--------------|
| 02 | 01       | 00 01 + volume + 10 | volume | set volume      |
| 0C | 01       | aSwitch 1E 02 |         3 | aSwitch = 01 for auto power, FF for disable | set auto power |
| 25 | 01       | 01        |             1 | get verq     |
| 01 | 01       | group     | len(data)     | set group    |
| 07 | 01       | message   | len(msg)      | send message |
| 06 | 00 or FF | callType, callNumber | 4  | send sound, set SR to 0 to start, FF to stop |
| 88 | 01       |           |             0 | reset modem  |
| 11 | 01       |           |             0 | record message |
| 37 | 01       |           |             0 | check ac group |
| 38 | 01       |           |             0 | check dc group |


### SR values
```
+----+-------------+
| SR | Description |
+----+-------------+
| 00 | success     |
| 01 | busy        |
| 02 | nochannel   |
| 07 | kill        |
| 09 | cksum       |
| 70 | getmessage  |
| 71 | putmessage  |
| 7E | msgtimeout  |
| ?? | fail        |
+----+-------------+
```

#### SR for command 06
```
+----+-------------+
| SR | Description |
+----+-------------+
| 61 | sendstart   |
| 62 | sendstop    |
| 60 | recstart    |
| 6F | recstop     |
+----+-------------+
```

#### SR for command 07
```
+----+------------------------+
| SR |      Description       |
+----+------------------------+
| 70 | record message (audio) |
| 71 | chat message received  |
| ?? | no message             |
+----+------------------------+
```


#### SR for command 11

Unicode message received, recording will be stopped.
```
+----+-------------+
| SR | Description |
+----+-------------+
| 00 | success     |
| ?? | no message  |
+----+-------------+
```

#### SR for command 88

Reset success/fail
```
+----+-------------+
| SR | Description |
+----+-------------+
| 00 | success     |
| ?? | reset fail  |
+----+-------------+
```

### Checksumming algorithm
```
sum = (b[i+0] << 8 | b[i+1]) & 65535
if uneven length: sum += (b[i] & 255) << 8
while ((sum >> 16) != 0) {
    sum = (sum & 65535) + (sum >> 16);
}
return sum ^ 65535
```

### Update procedure

1. Send empty message
2. Transfer /system/etc/talkie/update.bin via ymodem protocol
3. Wait for RESTART as response, any other response means failure, try again up to 3x
