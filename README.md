# O Bricks 擴充商店

O Bricks 編輯器「擴充商店」的登記清單與自動打包。運作方式與 Arduino 的函式庫管理員相同：

- 每個擴充功能為**作者自己的 GitHub repo**。
- 第一次於本 repo 的 `registry.json` **登記一次**（提交 PR）。
- 之後作者在自己的 repo **推送版本 tag 即發布新版**；本 repo 每小時自動取得新的 tag、檢查並上架。

網站讀取本 repo 的 `index` 分支（自動產生的 `index.json` 與每個版本的 zip）。

| 位置 | 內容 |
|---|---|
| `registry.json` | 登記清單：擴充功能及其所在的 repo |
| `tools/` | 檢查、打包工具（自動產生，請勿手動修改） |
| `scripts/` | 打包程式（`build-index.mjs`）、檢查登記的程式（`check-registry.mjs`） |
| `action.yml` | 供擴充功能的 repo 使用的檢查（見「在 GitHub 上自動檢查」） |
| `index` 分支 | 擴充商店的清單 `index.json`、`packages/`、每個擴充功能的紀錄 `logs/<id>.txt` |

範例：[ext-mqtt](https://github.com/Antontek/ext-mqtt)（MQTT），包含本文件說明的各項檔案：積木、產生程式碼的樣板、四種語言的文字與說明、`lib/`、範例、圖示。

---

## 一、擴充功能的 repo

repo 的**最上層**即為擴充功能的檔案（請勿再包一層資料夾）：

```
ext-ultrasonic/
├─ extension.json        擴充功能的設定（見下方）
├─ blocks/
│  ├─ definitions.json   積木定義（Blockly 的 JSON 格式）
│  ├─ toolbox.json       積木清單與預設值
│  ├─ generator/
│  │  └─ python.json     產生程式碼的樣板
│  ├─ msg/               積木的文字，一個語言一個檔案：zh-hant.json、zh-hans.json、en.json、ja.json
│  └─ icons/             積木的圖示（選用）
├─ lib/                  上傳至主機的函式庫（選用）
├─ samples/              範例（選用）：samples.json 與 .obk
├─ icon.svg              擴充商店的圖示（亦可使用 icon.png）
├─ README.md             說明與接線方式（繁體中文，顯示於擴充商店的詳細頁）
└─ README.<語言>.md       其他語言的說明（選用）：README.zh-hans.md、README.en.md、README.ja.md
```

以 `.` 開頭的檔案與資料夾（`.git`、`.github`、`.gitignore`）不放入擴充商店的 zip。

### extension.json

```json
{
  "id": "ultrasonic",
  "version": "1.0.1",
  "name": { "zh-hant": "超音波感測器", "zh-hans": "超声波传感器", "en": "Ultrasonic sensor", "ja": "超音波センサー" },
  "description": { "zh-hant": "HC-SR04 超音波測距模組，量測前方物體的距離（公分）。", "en": "…" },
  "author": "O Bricks",
  "category": "sensor",
  "app": ">=1.2.0",
  "codeTypes": ["micropython"],
  "requires": { "ports": ["gpio"] }
}
```

| 欄位 | 說明 |
|---|---|
| `id` | 小寫英文字母開頭，僅可包含小寫英文字母、數字與 `-`。登記後**不得變更**。積木與文字代號皆須以其開頭（見「命名」） |
| `version` | `主版號.次版號.修訂號`。內容變更時（包括僅修改翻譯）須提升版本，已安裝的使用者才會收到更新 |
| `name`、`description` | 名稱、簡介：`{ "zh-hant": …, "zh-hans": …, "en": …, "ja": … }`；亦可僅寫繁體中文 |
| `author` | 作者 |
| `category` | `sensor`（感測器）、`display`（顯示）、`motor`（馬達）、`communication`（通訊）、`other`（其他） |
| `app` | 需要的平台版本。使用某一版本新增的寫法時，寫 `>=` 該版本（未寫或範圍過舊時，檢查會提醒）：1.1.0 新增 `requires`、埠選單（`field_port`）、`{名稱\|腳位}`；1.2.0 新增程式碼產生標準（見「產生程式碼」）；1.3.0 新增 C++（`cpp`）。條件可以空白分隔：`">=1.2.0 <2.0.0"`。擴充商店僅列出網站可使用的版本 |
| `codeTypes` | 適用的程式碼類型，例如 `["micropython"]`、`["pybricks"]`、`["micropython", "cpp"]`。每一種程式碼類型各寫一個樣板檔（`python.json`、`cpp.json`，見「產生程式碼」） |
| `requires` | 通用的擴充功能：寫需要的條件，不列板子。`{ "ports": ["i2c"] }` 表示具備這些種類之埠的板子皆可使用（種類見「接在主機的哪個埠」）；積木的埠選單使用的種類會自動計入。不需要任何埠時（例如僅使用網路）寫 `{}`，每塊支援 `codeTypes` 的板子皆可使用 |
| `boards` | 僅適用特定板子的擴充功能：列出板子 id，例如 `["rp2040", "rp2350"]`（見「板子有哪些埠」），僅顯示於這些板子 |

`requires`、`boards` 至少須寫一項。兩者皆寫時，僅用於列出的板子，且該板子須具備使用的埠。原始碼位置不需填寫，擴充商店依登記清單填入。

### 命名

- 積木的 `type` 以 id 開頭：`ultrasonic_distance`（id 中的 `-` 換成 `_`）。
- 文字代號以大寫的 id 開頭：`ULTRASONIC_DISTANCE`；分類名稱為 `CAT_ULTRASONIC`。
- 範例的 id 以 id 加 `-` 開頭：`ultrasonic-print`。
- `lib/` 的檔名不得與其他擴充功能相同（主機上皆放在專案資料夾的 `lib/`，會互相覆蓋），建議以 id 開頭。
- 設定值的鍵以 id 加 `.` 開頭：`ultrasonic.unit`。

### 積木：blocks/

`definitions.json` 為 [Blockly 的 JSON 積木定義](https://developers.google.com/blockly/guides/create-custom-blocks/define/structure)，文字寫成 `%{BKY_代號}`：

```json
[
  {
    "type": "ultrasonic_distance",
    "message0": "%{BKY_ULTRASONIC_DISTANCE}",
    "args0": [
      { "type": "field_port", "name": "TRIG", "kind": "gpio" },
      { "type": "field_port", "name": "ECHO", "kind": "gpio" }
    ],
    "output": "Number",
    "colour": "#0EA5A4"
  }
]
```

`msg/zh-hant.json`（其他語言使用同一組代號）：

```json
{ "CAT_ULTRASONIC": "超音波", "ULTRASONIC_DISTANCE": "超音波距離（公分） Trig %1 Echo %2" }
```

`field_port` 為埠選單，選項依學生專案的板子列出（見「接在主機的哪個埠」）。

`toolbox.json` 為積木清單；每個積木皆須列入，使用者才能找到：

```json
[{ "kind": "block", "type": "ultrasonic_distance" }]
```

埠選單請勿在 `toolbox.json` 設定預設值：每塊板子的埠不同，未設定時為第一個。

積木定義中平台使用的欄位（平台 1.2.0；Blockly 不使用這些欄位）：

| 欄位 | 說明 |
|---|---|
| `icon` | 積木最前方的圖示，路徑相對於 `blocks/`（例如 `"icons/sonar.svg"`，SVG 或 PNG）。原本的 `message0`、`args0` 依序往後移一號，翻譯文字不需包含圖示 |
| `entry` | 入口積木：`"start"`（程式開始時）、`"event"`（條件成立時）、`"message"`（收到廣播時）。入口積木不得有上接口與輸出，須有下接口 |
| `loop` | `true`：迴圈積木（多工時每次迭代讓出執行時間） |

### 產生程式碼：blocks/generator/python.json

擴充功能僅能以 JSON 樣板描述，不能包含 JavaScript。樣板檔依程式碼類型的產生器命名：`micropython`、`pybricks` 為 `python.json`，`cpp` 為 `cpp.json`（見下方「C++」）。每個積木一個樣板：

```json
{
  "ultrasonic_distance": {
    "imports": ["from hcsr04 import HCSR04"],
    "globals": { "sonar_{TRIG}": "sonar_{TRIG} = HCSR04(trigger_pin={TRIG}, echo_pin={ECHO})" },
    "device": "超音波感測器",
    "code": "sonar_{TRIG}.distance_cm()",
    "output": true
  }
}
```

| 欄位 | 說明 |
|---|---|
| `code` | 產生的程式碼。可上下連接的積木於結尾自動換行；可包含多行（`\n`）。入口積木為觸發條件或廣播名稱（見「多工與事件」）；僅提供設定值或送出廣播的積木可省略 |
| `output` | `true`：取值積木（積木定義含 `output`） |
| `order` | 取值積木的運算優先順序，決定放入其他運算時是否加括號，預設 `FUNCTION_CALL`。名稱與 Blockly 官方 Python 產生器的 Order 相同：`ATOMIC`、`FUNCTION_CALL`、`MEMBER`、`MULTIPLICATIVE`、`ADDITIVE`、`RELATIONAL`、`LOGICAL_NOT`、`LOGICAL_AND`、`LOGICAL_OR`、`NONE` 等 |
| `imports` | 匯入，置於程式最前面，同一行只出現一次。每一項為整行的字串，或 `{ "from": "模組", "import": "名稱" }`（1.2.0：同一模組合併為一行 `from 模組 import a, b`） |
| `globals` | 1.2.0：全域物件、常數 `{ 鍵: 程式碼 }`，置於匯入之後，同一個鍵只出現一次 |
| `functions` | 1.2.0：輔助函式 `{ 鍵: 程式碼 }`，同一個鍵只出現一次 |
| `setup` | 程式開始時執行一次的程式碼 `{ 鍵: 程式碼 }`，同一個鍵只出現一次。Python 中與 `globals` 置於同一處；1.2.0 以前亦用於建立物件，仍可使用 |
| `inputs` | 輸入的設定：`{ 名稱: { "order": …, "default": … } }`。`order` 為放入此處的運算優先順序（預設 `NONE`），`default` 為未接積木時使用的程式碼（預設 `None`） |
| `map` | 將下拉選項的值換成其他程式碼：`{ "DIR": { "left": "LEFT", "right": "RIGHT" } }` |
| `provides` | 1.2.0：提供設定值 `{ 鍵: 程式碼 }`（見「設定值」） |
| `device` | 1.2.0：埠佔用。此積木的埠選單所選的埠登記為該裝置；同一個埠被不同裝置使用時，積木顯示警告 |
| `broadcast` | 1.2.0：送出廣播，值為廣播名稱的運算式，例如 `"{MSG\|str}"` |
| `multitask` | 1.2.0：多工時改用的欄位，例如 `{ "code": "await …" }`（見「多工與事件」） |
| `defaults`（檔案層級，與積木的樣板並列） | 1.2.0：設定值的預設值 `{ 鍵: 程式碼 }` |

佔位符（各欄位的字串皆可使用；包在積木裡的積木僅限 `code`）：

| 寫法 | 代換為 |
|---|---|
| `{名稱}` | 欄位的值，或接在輸入上的積木產生的程式碼 |
| `{名稱\|str}` | 欄位的值寫成字串常值（加上引號） |
| `{名稱\|腳位}` | 埠選單所選的埠接到的腳位，例如 `{BUS\|sda}`（見「接在主機的哪個埠」） |
| `{名稱}`（包積木的地方） | 包在裡面的積木（`input_statement`），僅限 `code`，自動縮排；無積木時補 `pass` |
| `{await}` | 1.2.0：多工且以非同步實作時為 `await `，其餘為空字串 |
| `{@鍵}` | 1.2.0：設定值；鍵可包含其他佔位符，例如 `{@mysensor.unit.{PORT}}` |
| `{{`、`}}` | 大括號本身（例如 Python 的 dict） |

上例的超音波在 `TRIG` 選 GP2、`ECHO` 選 GP3 時，產生 `sonar_2 = HCSR04(trigger_pin=2, echo_pin=3)` 與 `sonar_2.distance_cm()`。

#### 設定值（1.2.0）

設定積木（例如「OLED 對比設定」）只提供設定值、不產生程式碼；其他積木以 `{@鍵}` 讀取。設定積木可放在程式的任何位置；未放置時使用 `defaults`。

```json
{
  "defaults": { "oled.contrast": "255" },
  "oled_contrast": { "provides": { "oled.contrast": "{VALUE}" } },
  "oled_text": {
    "setup": { "oled_{BUS}_contrast": "oled_{BUS}.contrast({@oled.contrast})" },
    "code": "oled_show(oled_{BUS}, {LINE}, {TEXT})"
  }
}
```

- 鍵以擴充功能的 id 開頭（`oled.`），避免與其他積木包衝突。
- 同一個鍵由多個設定積木提供時，以最先建立者為準，並在這些積木上顯示警告。

#### 多工與事件（1.2.0）

畫布上有兩個以上的入口積木（例如兩個「當程式開始時」），或包含 `"entry": "event"`、`"entry": "message"` 的積木時，程式以多工組合，各入口同時執行。目前支援多工的程式碼類型為 `pybricks`（每個入口為一個 `async def`，以 `multitask()` 同時執行）；不支援的程式碼類型，事件與廣播入口積木不產生程式碼，並在積木上顯示警告。

- 需要等待完成的指令寫 `{await}`，例如 `"code": "{await}motor.run_time(500, 1000)"`。
- 寫法差異較大時，以 `"multitask"` 覆寫：

  ```json
  "ticker_wait": {
    "code": "while not _ticker_due():\n    pass",
    "multitask": {
      "imports": [{ "from": "pybricks.tools", "import": "wait" }],
      "code": "while not _ticker_due():\n    await wait(10)"
    }
  }
  ```

- 事件入口積木的 `code` 為觸發條件（運算式）：條件由不成立變為成立時執行一次。
- 廣播入口積木的 `code` 為廣播名稱（運算式，例如 `"{MSG|str}"`）；送出廣播的積木寫 `"broadcast": "{MSG|str}"`。

### 接在主機的哪個埠：field_port

接線的積木（感測器、馬達、螢幕）請勿自行撰寫腳位的下拉選單：每塊板子的腳位不同。請使用埠選單 `field_port`，僅寫種類 `kind`，選項由網站依學生專案的板子列出：

| `kind` | 內容 | `{名稱}` 代換為 | `{名稱\|腳位}` 可用的腳位 |
|---|---|---|---|
| `gpio` | 數位腳位 | `Pin()` 的編號，例如 `2` | 無 |
| `analog` | 類比輸入 | `ADC()` 的編號 | 無 |
| `i2c` | I2C 匯流排 | 匯流排編號，例如 `0` | `sda`、`scl` |
| `uart` | 序列埠 | 匯流排編號 | `tx`、`rx` |
| `spi` | SPI 匯流排 | 匯流排編號 | `sck`、`mosi`、`miso` |
| `motor`、`sensor`、`digitalIn`、`digitalOut` | 主機的接頭 | 該主機自己的值，例如 `A`、`1` | `signal1`、`signal2`…（主機有提供時） |

- **通用腳位**（前五種）：每塊主機的意義相同，撰寫一次即可用於每塊具備該種埠的主機；`extension.json` 寫 `requires`。
- **主機的接頭**：各家主機的意義不同。直接使用 `{PORT}` 的值時，擴充功能是為特定主機撰寫的，`extension.json` 須寫 `boards`；未寫 `boards` 時檢查會提醒（`⚠`）。以 `{PORT|signal1}` 取得接頭內的腳位時，須該主機有提供這些腳位。
- 擴充功能使用的種類，板子皆須具備，擴充功能才會出現在該板子的專案中；使用 `{名稱|腳位}` 時，板子另須提供該種埠的腳位。

I2C 的例子（OLED 螢幕；`requires` 寫 `{ "ports": ["i2c"] }`，積木有 `{ "type": "field_port", "name": "BUS", "kind": "i2c" }` 與一個輸入 `T`）：

```json
{
  "oled_text": {
    "imports": ["from machine import I2C, Pin", "from ssd1306 import SSD1306_I2C"],
    "globals": { "oled_{BUS}": "oled_{BUS} = SSD1306_I2C(128, 64, I2C({BUS}, sda=Pin({BUS|sda}), scl=Pin({BUS|scl})))" },
    "code": "oled_{BUS}.text(str({T}), 0, 0)\noled_{BUS}.show()",
    "inputs": { "T": { "default": "''" } }
  }
}
```

在 I2C0 接 GP4、GP5 的板子上產生 `oled_0 = SSD1306_I2C(128, 64, I2C(0, sda=Pin(4), scl=Pin(5)))`。

#### C++（1.3.0）

`codeTypes` 含 `cpp` 時，撰寫 `blocks/generator/cpp.json`，欄位與 `python.json` 相同。平台產生 Arduino 程式：`setup` 區段置於 `setup()` 開頭，`loop` 區段置於 `loop()`。

```json
{
  "sonar_distance": {
    "output": true,
    "functions": {
      "sonar_read_cm": "float sonar_read_cm(int trig, int echo)\n{\n  pinMode(trig, OUTPUT);\n  pinMode(echo, INPUT);\n  digitalWrite(trig, LOW);\n  delayMicroseconds(2);\n  digitalWrite(trig, HIGH);\n  delayMicroseconds(10);\n  digitalWrite(trig, LOW);\n  return pulseIn(echo, HIGH, 30000) / 58.0;\n}"
    },
    "device": "超音波感測器",
    "code": "sonar_read_cm({TRIG}, {ECHO})"
  }
}
```

- `imports` 寫整行，例如 `"#include <Wire.h>"`；`{ "from", "import" }` 僅適用於 Python。
- 需要序列埠時，以鍵 `Serial.begin` 加入 `"setup": { "Serial.begin": "Serial.begin(115200);" }`，與平台的「輸出到主控台」共用，不會重複初始化。
- 輸入未接積木、樣板也沒有寫 `default` 時，依輸入的型別使用 `0`、`false` 或 `""`。
- `order` 使用 C 的名稱，例如 `EQUALITY`、`RELATIONAL`、`ADDITION`。
- `lib/` 的 Python 函式庫不適用於 C++；C++ 的輔助程式寫在 `functions`。

#### 板子有哪些埠

| 板子 id | 板子 | 程式碼類型 | 埠 |
|---|---|---|---|
| `rp2040` | O Bricks RP2040（Raspberry Pi Pico / Pico W） | `micropython` | `motor`：A～D；`sensor`：1～4（選單顯示 Port1～Port4） |
| `rp2350` | O Bricks RP2350（Raspberry Pi Pico 2 / Pico 2 W） | `micropython` | 同上 |
| `arduino-uno-r3` | Arduino Uno R3（開發中） | `cpp` | `gpio`：D2～D13；`analog`：A0～A5；`i2c`：0（SDA 18、SCL 19）；`uart`：0；`spi`：0 |

`pybricks` 的擴充功能請以 `requires` 撰寫（不列 `boards`），即適用網站上每塊 Pybricks 的板子；檢查時於範例主機 PyHub 上進行。`cpp` 的擴充功能同樣以 `requires` 撰寫，檢查時於標準測試板（C++）上進行。

O Bricks 主機的通用腳位（`gpio`、`i2c` 等）整理中，加入後將更新本表；以通用腳位撰寫的擴充功能屆時會自動出現在 O Bricks 的專案，不需修改。

### lib/

`lib/` 中的檔案會上傳至主機上專案資料夾的 `lib/`，程式可直接 `from hcsr04 import HCSR04`。`.py` 檔會檢查語法。

### 範例：samples/

範例於 O Bricks 編輯器中製作、匯出為 `.obk`，放入 `samples/`，並撰寫 `samples.json`：

```json
[
  {
    "id": "ultrasonic-print",
    "file": "print-distance.obk",
    "level": "basic",
    "name": { "zh-hant": "輸出距離", "en": "Print the distance" },
    "desc": { "zh-hant": "每 0.2 秒將量到的距離輸出到主控台。", "en": "Print the measured distance to the console every 0.2 seconds." }
  }
]
```

### 多語言

介面支援繁體中文（`zh-hant`）、简体中文（`zh-hans`）、English（`en`）、日本語（`ja`）。缺少翻譯不視為錯誤，檢查僅提醒：README 缺少的語言顯示 `README.md`，其他文字依序改用其他語言。腳位名稱（GP2）、型號（HC-SR04）不需翻譯。

---

## 二、自行檢查

與登記、上架時的檢查相同：格式、命名、在每塊可使用此擴充功能的板子上建立每個積木、產生程式碼、Python 語法、開啟範例。需要 [Node.js](https://nodejs.org/) 22 以上與 git。

```bash
git clone https://github.com/Antontek/extension-market.git
cd extension-market
npm ci --prefix tools
node tools/obricks-market-tools.mjs check ../ext-你的擴充 --market https://raw.githubusercontent.com/Antontek/extension-market/index/index.json
```

`--market` 與擴充商店上既有的擴充功能比對 `lib/` 的檔名；`--verbose` 印出產生的程式碼。檢查時，積木會先排成可執行的程式（接在「當程式開始時」下方、取值積木放入「輸出到主控台」）再產生程式碼。

檢查工具附有數塊板子的描述（主機目錄，執行時列於開頭），擴充功能在其中每塊可使用的板子上檢查：

| 板子 | 用途 |
|---|---|
| O Bricks RP2040、RP2350 | 實際的主機（僅包含埠的描述，不含連線的程式） |
| XBot | 開發套件的範例主機（程式碼類型 `xbot-python`），並非實際產品 |
| PyHub | 開發套件的範例主機（程式碼類型 `pybricks`），並非實際產品；`pybricks` 的擴充功能、多工與事件於此檢查 |
| 標準測試板 | 並非實際硬體：具備 9 種埠且皆提供腳位（編號為虛構）。以通用腳位撰寫的擴充功能在此通過檢查，即表示未使用不存在的寫法 |

- 沒有任何可檢查的板子時視為失敗，並說明缺少的條件（例如種類寫錯、`boards` 列出的板子皆不在主機目錄中）。
- 產生的程式中仍有未代換的 `{名稱|腳位}` 亦視為失敗：該板子未提供此腳位。
- 通過檢查僅表示寫法正確；擴充功能在網站上出現於哪些板子，請參考「板子有哪些埠」。

### 在編輯器中試用

上架前可先安裝在自己的瀏覽器，連接主機試用積木：

1. 將擴充功能的資料夾壓縮成 zip。最上層為 `extension.json`，或外面多包一層資料夾亦可（例如 GitHub repo 的「Code → Download ZIP」）。
2. 在 O Bricks 編輯器開啟「擴充商店」，按「**安裝自己的擴充**」，選擇此 zip。
3. 安裝後顯示於擴充商店最上方的「自己安裝的」，專案同樣由積木分類列的「＋ 擴充」加入。

- 安裝時進行格式檢查（檢查工具的第一部分：名稱前綴、積木清單、文字、產生程式碼的樣板、範例），未通過時列出原因；在每塊板子上建立積木與檢查 Python 語法，請使用上方的指令。
- 網站上沒有板子可使用此擴充功能時（板子、程式碼類型、使用的埠不符）無法安裝，並列出原因。例如僅使用 `gpio` 的擴充功能，須待 O Bricks 主機提供通用腳位後才能安裝；在此之前請以上方的指令在標準測試板上檢查。
- 修改後在詳細頁按「重新選檔案」即更新內容，不需提升版本號。
- 與擴充商店上的擴充功能 id 相同時（例如測試自己擴充功能的新版），會取代商店的版本；可在商店那一項的詳細頁改回商店的版本。
- 此方式僅安裝於該瀏覽器，未經擴充商店審核。不打算上架、僅供自己或學校使用的擴充功能，亦可以此方式安裝。

### 在 GitHub 上自動檢查

在擴充功能的 repo 加入 `.github/workflows/check.yml`，每次推送時自動檢查：

```yaml
name: 檢查
on: [push, pull_request]
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: Antontek/extension-market@main
```

---

## 三、登記（第一次）

1. 擴充功能的 repo 須為**公開**，且最上層有 `extension.json`。
2. 建立與 `version` 相同的 tag 並推送：`git tag v1.0.0 && git push origin v1.0.0`。
3. Fork 本 repo，在 `registry.json` 的最後加入一行，提交 PR：
   ```json
   { "id": "你的擴充 id", "repo": "你的帳號/repo 名稱" }
   ```
   PR **僅修改 `registry.json`**。
4. PR 會自動檢查最新的 tag，結果顯示於 PR 的「Checks」頁。第一次提交 PR 者，須待維護者核准執行後才開始檢查。
5. 檢查通過後，維護者審閱內容（說明、積木、範例、`lib/` 的程式是否適合兒童使用）再合併。
6. 合併後數分鐘內上架。

id 的規則：

- 不得與已登記者重複。
- 不得以 `ob` 或 `ob-` 開頭：會與 O Bricks 自己的 `ob_` 積木衝突。
- 以 `obricks`、`antontek` 開頭者保留給官方擴充功能。

## 四、發布新版

1. 修改內容，提升 `extension.json` 的 `version`（`1.0.1` → `1.0.2`）。
2. 推送，並建立相同的 tag：`git tag v1.0.2 && git push origin v1.0.2`。
3. 每小時檢查一次新的 tag，通過即上架，不需再提交 PR。

規則：

- tag 為 `v1.0.2` 或 `1.0.2`，須與 `extension.json` 的 `version` 相同，`id` 亦須與登記者相同。
- 版本須比已上架的最新版新。
- 已上架的版本**不再變更**：已上架的 tag 被移動或刪除時，擴充商店仍保留原本的內容。需要修正時，請提升版本號並建立新的 tag。
- 未通過的 tag 不會重試：修正後同樣須提升版本號並建立新的 tag。

未上架的原因請查閱 `index` 分支的紀錄：`https://github.com/Antontek/extension-market/blob/index/logs/<id>.txt`

---

## 五、維護

- **合併登記的 PR 前**：確認 PR 僅修改 `registry.json`（修改其他檔案時，檢查結果會提醒）、檢查通過、內容已審閱。
- **下架**：在該筆加入 `"disabled": "原因"`，合併後即自擴充商店移除，id 仍保留。直接刪除該筆時，id 可再由他人登記。
- **重新打包**：於 Actions 頁執行「打包擴充商店」（平常每小時自動執行；`registry.json`、`tools/`、`scripts/` 合併至 main 時亦會執行）。
- **`tools/`** 為自動產生：平台變更擴充功能的格式、板子或積木時更新，請勿手動修改。本 repo 為公開，因此僅包含主機目錄的板子描述（見「自行檢查」的表格），不含各家主機的連線與韌體程式。
- GitHub 會停用超過 60 天沒有任何變動之公開 repo 的排程，屆時須於 Actions 頁重新啟用。
