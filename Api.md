# API

這份API是參考[4chan](https://github.com/4chan/4chan-API)的格式實作出來的，實作目前在程式中`module/mod_ajax.php`的位置。

## Intro
- 目前營運數個板均提供JSON API作為抓取文章的接口
- 使用不需要經過申請，但寫程式時請注意不要做超過5秒1次的請求
- 沒有回覆或發文等功能

## Apis

### Api 網址
- `http://elsa.komica.org/{board}/pixmicat.php?mode=module&load=mod_ajax&action={action}`
- `http://komicolle.dreamhosters.com/{board}/pixmicat.php?mode=module&load=mod_ajax&action={action}`
- `http://emc4.dreamhosters.com/{board}/pixmicat.php?mode=module&load=mod_ajax&action={action}`

| **Api**                 | **功能**        | ** 輸出格式 **                                |
|:------------------------|:--------------|:------------------------------------------|
| `action=threads`        | 顯示所有討論串       | `{threads: [{thread1}, {thread2}, ...] }` |
| `action=posts`          | 顯示所有回覆        | `{posts: [{post1}, {post2}, ...] }`       |
| `action=thread&op={OP}` | 顯示編號為{OP}的討論串 | `{posts: [{post1}, {post2}, ...] }`       |

### Thread Object

| **attribute** | **value** | **description** | **possible values**           | **example value** | **Comment**                |
|:--------------|:----------|:----------------|:------------------------------|:------------------|:---------------------------|
| `no`          | `integer` | OP的編號           | 1-???                         | `114514`          | 注意32位元時的overflow問題 |
| `replies`     | `integer` | 回覆數量            | 0-???                         | `0`               |                            |
| `created`     | `integer` | UNIX timestamp  | UNIX timestamp + milliseconds | `1344570123`      | 注意overflow問題               |
| `integer`     | `integer` | UNIX timestamp  | UNIX timestamp + milliseconds | `1344570123`      | 注意overflow問題               |




### Post Object

| **attribute** | **value** | **description** | **possible values**                        | **example value**                                                | **Comment**                |
|:--------------|:----------|:----------------|:-------------------------------------------|:-----------------------------------------------------------------|:---------------------------|
| `no`          | `integer` | Post的編號         | 1-???                                      | `114514`                                                         | 注意32位元時的overflow問題 |
| `resto`       | `integer` | 回覆的OP no編號      | 0 (is a thread OP), 1-???                  | `0`                                                              |                            |
| `now`         | `string`  | Date and time   | YY\/MM\/DD(Day)HH:MM:SS.百分秒 (秒和百分秒目前還在實作中) | `16\/03\/31(五)19:19:00.00`                                       |                            |
| `time`        | `integer` | UNIX timestamp  | UNIX timestamp + milliseconds              | `1344570123`                                                     | 注意overflow問題               |
| `name`        | `string`  | Name            | text                                       | `Admin`                                                           |                            |
| `id`          | `string`  | ID              | text (8 characters)                        | `mJznSJC6`                                                          |                            |
| `sub`         | `string`  | Subject         | text                                       | `這是標題`                                                           |                            |
| `com`         | `string`  | Comment         | text (includes escaped HTML)               | `這是回覆內容`                                                         |                            |
| `ext`         | `string`  | File extension  | .jpg, .png, .gif, .webm                    | `.jpg`                                                           |                            |
| `w`           | `integer` | Image width     | 1-版面限制                                     | `500`                                                            |                            |
| `h`           | `integer` | Image height    | 1-版面限制                                     | `500`                                                            |                            |
| `image`       | `string`  | 附圖URL位置         | text                                       | `http://komicolle.dreamhosters.com/test/src/1145148931919.jpg`   |                            |
| `thumb`       | `string`  | 縮圖URL位置         | text                                       | `http://komicolle.dreamhosters.com/test/thumb/1145148931919.jpg` |                            |
