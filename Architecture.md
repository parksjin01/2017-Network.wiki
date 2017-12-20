# Architecture

![](https://github.com/parksjin01/2017-Network/blob/master/Image/스크린샷%202017-12-20%20오후%207.34.43.png?raw=true)

We have 3 servers `DB Server`, `Server` and `Backup Server`

`Server` communicate `DB Server` to get informations in table / to store informations in table

`Server` communicate `Backup Server` to backup important files.

`Server` communicate `Client` to get user request / send response