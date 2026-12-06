# アームワンダAIR BLE通信仕様 / ArmOneDa AIR BLE Communication Spec

アームワンダAIR (ArmOneDa AIR) は、重度肢体不自由のある子どもが楽器演奏を楽しめるよう開発されたアーム型演奏補助ロボットです。
スイッチ操作でアームを動かし、鍵盤やシンバルなどを叩いて演奏します。
BLE GATT を使ってスマートフォン・タブレットからアームの操作が行えます。スイッチ設定の変更は、設定 WebApp から行います（設定を変えるコマンドは公開していません）。

---

## 1. BLE 接続情報

| 項目 | 値 |
|------|-----|
| デバイス名プレフィックス | `ArmOneDa-BLE-XXXX` ※末尾4文字はデバイス固有の識別子 |
| Service UUID | `A6B00001-0EDA-4B52-8E2D-9B1C3D4E5F60` |
| RX Characteristic UUID | `A6B00002-0EDA-4B52-8E2D-9B1C3D4E5F60` |
| TX Characteristic UUID | `A6B00003-0EDA-4B52-8E2D-9B1C3D4E5F60` |
| RX プロパティ | Write / Write Without Response（アプリ → デバイス） |
| TX プロパティ | Notify（デバイス → アプリ） |

> **注意:** TX Characteristic はファームウェア v1.2.0 以降で追加されました。旧バージョンでは RX のみ利用可能です。

> **同時接続:** ファームウェア v1.6.3 以降（V2基板は v2.1.3 以降）は、アプリから **2台まで** 同時に接続できます（例: 設定 WebApp と自作アプリ）。それより前の版は1台までです。2台つないだときの注意は「6. 注意事項」を見てください。

---

## 2. コマンド仕様

### 基本フォーマット

```
# + <命令コード> + !
```

| フィールド | 内容 |
|-----------|------|
| `#` | スタートマーカー（固定） |
| `<命令コード>` | 命令の種別とパラメータ（下記参照） |
| `!` | エンドマーカー（固定） |

**エンコード: UTF-8 テキスト**

---

### コマンド一覧（アプリ → デバイス）

<!-- api:commands -->
| コマンド | 内容 |
| --- | --- |
| `#AMOS1ON!` | アーム1：単打 正転 ON |
| `#AMOS1REV!` | アーム1：単打 逆転 ON |
| `#AMOS1OFF!` | アーム1：単打 OFF |
| `#AMOS1SW!` | アーム1：単打 ラッチ切替（ON↔OFF トグル） |
| `#AMOR1ON!` | アーム1：連打 正転 ON |
| `#AMOR1REV!` | アーム1：連打 逆転 ON |
| `#AMOR1OFF!` | アーム1：連打 OFF |
| `#AMOR1SW!` | アーム1：連打 ラッチ切替（ON↔OFF トグル） |
| `#AMOH1AD<value>!` | アーム1：角度指定モード 角度設定（value = 整数、センターからの相対角度） |
| `#AMOH1OFF!` | アーム1：角度指定モード 解除 |
| `#AMOA1OFF!` | アーム1：全入力リセット（AMOS1/AMOR1/AMOH1 すべて停止） |
| `#AMOVERGET!` | ファームウェアバージョン取得要求 |
| `#AMOSWLISTEN:<0\|1>!` | スイッチ入力の通知を始める／続ける（1）、やめる（0）。応答なし（詳細は §4） |
<!-- /api:commands -->

---

### レスポンス一覧（デバイス → アプリ、TX Characteristic Notify）

<!-- api:responses -->
| レスポンス | 内容 |
| --- | --- |
| `#AMOVERRES:<version>,<caps>!` | ファームウェアバージョンと機能フラグ |
| `#AMOSWEV:<sw>,<state>,<on>!` | スイッチ入力の通知（`#AMOSWLISTEN:1!` を送っている間だけ届く、詳細は §4） |
<!-- /api:responses -->

---

## 3. アーム操作コマンド

### AMOS1 — 単打操作

アーム1 を **単打モード**（1回打鍵）で動かします。
物理スイッチの設定（SW1/SW2）に関係なく、常に単打動作を行います。

| コマンド | 動作 |
|---------|------|
| `#AMOS1ON!` | 正転方向にアームを動かす（押している間 ON） |
| `#AMOS1REV!` | 逆転方向にアームを動かす（押している間 ON） |
| `#AMOS1OFF!` | アームを停止・戻す |
| `#AMOS1SW!` | ラッチ切替（送るたびに ON / OFF を交互に切り替え） |

> `AMOS1ON` / `AMOS1REV` はダイレクト動作です。`AMOS1OFF` を送信するまで ON 状態が継続します。

---

### AMOR1 — 連打操作

アーム1 を **連打モード**（自動繰り返し打鍵）で動かします。
連打速度は設定された連打 SwConfig の `speed_ms` を参照します。

| コマンド | 動作 |
|---------|------|
| `#AMOR1ON!` | 正転方向に連打開始（送信し続けている間 ON） |
| `#AMOR1REV!` | 逆転方向に連打開始（送信し続けている間 ON） |
| `#AMOR1OFF!` | 連打停止 |
| `#AMOR1SW!` | ラッチ切替（送るたびに ON / OFF を交互に切り替え） |

---

### AMOH1 — 角度指定モード

アーム1 を指定角度で固定します。

```
#AMOH1AD<value>!
```

| フィールド | 内容 |
|-----------|------|
| `<value>` | センター位置からの相対角度（整数、負値＝逆転方向）。例: `-90` 〜 `+90` |

```
#AMOH1OFF!
```
角度指定モードを解除し、通常動作に戻します。

**例**
```
#AMOH1AD45!   → センターから +45° の位置で固定
#AMOH1AD-30!  → センターから -30° の位置で固定
#AMOH1OFF!    → 角度指定モード解除
```

---

### AMOA1OFF — 全入力リセット

```
#AMOA1OFF!
```

AMOS1 / AMOR1 / AMOH1 のすべての BLE 制御入力をリセットし、アームを停止します。

---

### 無限回転モードのとき

> **ファームウェア v1.6.2 以降（V2基板は v2.1.2 以降）。** 対応しているかは、`#AMOVERRES` の caps の bit5（`0x20`）で判定します。

本体の動き方（通常／無限回転）は、設定 WebApp で切り替えます。無限回転モードでは、360度サーボで回転台・車輪などを回し続けます。このとき、アーム操作コマンドは次のように動きます。

| コマンド | 動き |
|---------|------|
| `#AMOS1ON!` / `#AMOR1ON!` | 正回転（速さは本体のボリューム1） |
| `#AMOS1REV!` / `#AMOR1REV!` | 逆回転（速さは本体のボリューム2） |
| `#AMOS1OFF!` / `#AMOR1OFF!` | その操作で始めた回転を止める |
| `#AMOS1SW!` / `#AMOR1SW!` | ON↔OFF トグル（ON のときは正回転） |
| `#AMOA1OFF!` | すべて止める |
| `#AMOH1AD<value>!` / `#AMOH1OFF!` | 無視（角度指定はできません） |

- 単打（AMOS1）と連打（AMOR1）は別々に持ちます。正回転と逆回転が同時に効いているときは止まります。
- 物理スイッチ（SW1=正回転、SW2=逆回転）が効いている間（押している間・ラッチ中・タイマー中）は、BLE の指示よりスイッチを優先します。

---

## 4. 情報の取得と通知

> **ファームウェア v1.2.0 以降が必要です。** この節のコマンドは、レスポンスや通知を TX Characteristic（Notify）で返します。旧バージョンでは使用できません。

### AMOVERGET — バージョン取得

```
#AMOVERGET!
```

ファームウェアバージョンと機能フラグを取得します。

#### レスポンスフォーマット

```
#AMOVERRES:<version>,<caps>!
```

| フィールド | 内容 |
|-----------|------|
| `<version>` | バージョン文字列（例: `1.3.0`） |
| `<caps>` | 機能フラグ（整数、ビットフィールド） |

#### caps ビット定義

<!-- api:caps -->
| ビット | 値 | 機能 |
| --- | --- | --- |
| bit0 | `0x01` | 連打速度可変ボリューム搭載（`ENABLE_RENDA_SPEED_ADJUST`） |
| bit1 | `0x02` | EyeMoT 入力対応（`ENABLE_EYEMOT_INPUT`） |
| bit4 | `0x10` | スイッチ入力の通知に対応（`#AMOSWLISTEN` / `#AMOSWEV`）。このビットが立っているときだけ `#AMOSWLISTEN` を送ってください |
| bit5 | `0x20` | 無限回転モードに対応（無限回転のときの動きは §3）。v1.6.2 以降、V2基板は v2.1.2 以降 |
<!-- /api:caps -->

> 表にないビットは、設定 WebApp 用の機能です。立っていても無視してください。

---

### AMOSWLISTEN / AMOSWEV — スイッチ入力の通知

> **対応ファームウェア:** 2モジュール版（BLEモジュール＋Nano）は Nano の v1.6.1 以降、V2基板は v2.1.1 以降。対応しているかは、`#AMOVERRES` の caps の bit4（`0x10`）で判定します。

本体につないだスイッチ1・2の「押した」「離した」を、アプリへ通知します。通知を受けている間も、スイッチはいつも通りアームを動かします（通知は動作を変えません）。

#### 開始・停止（アプリ → デバイス）

```
#AMOSWLISTEN:<mode>!
```

| `<mode>` | 意味 |
|----------|------|
| `0` | 通知をやめる |
| `1` | 通知を始める／続ける |
| その他 | 無視する |

- 応答はありません。電源投入直後は通知しません。設定は保存されません。
- **2秒ごとに `#AMOSWLISTEN:1!` を送り直してください。** デバイスは、最後に受け取ってから5秒たつと自動で通知をやめます（やめるとき何も送りません）。アプリが閉じられても固まっても通知が止まり、あとでつないだ別のアプリへ流れ続けることがありません。
- 通知していない状態から `1` を受けると、押されている、または効いているスイッチの状態をすぐ通知します（ラッチがONのまま、など）。通知中に受けた `1` は、期限を延ばすだけです。
- アプリは、通知をやめたとき・切断したときに、入力も効きもすべて `0` として扱ってください。

#### 通知（デバイス → アプリ）

```
#AMOSWEV:<sw>,<state>,<on>!
```

| 項目 | 値 |
|------|----|
| `<sw>` | `1`＝スイッチ1、`2`＝スイッチ2（知らない番号は無視してください） |
| `<state>` | 入力。`1`＝押している、`0`＝押していない |
| `<on>` | 効き。`1`＝そのスイッチの設定がいま効いている、`0`＝効いていない |

- 入力（`state`）は、物理スイッチ（EyeMoT 対応ビルドでは EyeMoT も合わせたもの）の押下状態で、チャタリング（約20ms）を除いた値です。アプリは、`0`→`1` を「押した」、`1`→`0` を「離した」とみなします。
- 効き（`on`）は、設定 WebApp で決めたスイッチの操作方式を当てはめた結果です。
  - Hold：押している間だけ `1`。
  - ラッチ：押すたびに `1` と `0` が入れ替わる。
  - タイマー：押してから設定した時間の間だけ `1`。時間が来て `0` に戻ったときも通知されます（このとき入力は `0` のまま）。
  - 効きは「そのスイッチの設定」が効いているかで、アームを実際に動かしているとは限りません。両方のスイッチが同じアームを動かす設定なら、スイッチ1が優先されます。
- 通知は、入力か効きが前回通知した値と変わったときに、スイッチごとに1行送られます。送れなかったときは次の周回で送り直すので、最後の状態は必ず届きます（待っている間に押してすぐ離した場合、その1回は届かないことがあります）。
- 1行は最大15文字で、BLE の標準の大きさ（20バイト）に収まります。

---

## 5. 実装サンプル (Web Bluetooth API / JavaScript)

このコードをそのまま動かせるページ: [sample.html](sample.html)（https://ogimo-tech.github.io/ArmOneDa_controller/sample.html）

```javascript
const SERVICE_UUID = 'a6b00001-0eda-4b52-8e2d-9b1c3d4e5f60';
const RX_CHAR_UUID = 'a6b00002-0eda-4b52-8e2d-9b1c3d4e5f60';
const TX_CHAR_UUID = 'a6b00003-0eda-4b52-8e2d-9b1c3d4e5f60';
const DEVICE_NAME_PREFIX = 'ArmOneDa-BLE-';

let rxChar, txChar;

// BLE 接続
async function connect() {
  const device = await navigator.bluetooth.requestDevice({
    filters: [{ namePrefix: DEVICE_NAME_PREFIX }],
    optionalServices: [SERVICE_UUID]
  });
  const server  = await device.gatt.connect();
  const service = await server.getPrimaryService(SERVICE_UUID);
  const chars   = await service.getCharacteristics();

  rxChar = chars.find(c => c.properties.write || c.properties.writeWithoutResponse);

  // TX（Notify）は旧ファームウェアでは存在しない場合がある
  try {
    txChar = await service.getCharacteristic(TX_CHAR_UUID);
    await txChar.startNotifications();
    txChar.addEventListener('characteristicvaluechanged', onNotify);
  } catch (e) {
    console.warn('TX Characteristic not found (old firmware):', e);
    txChar = null;
  }
}

// コマンド送信
async function sendCommand(cmd) {
  if (!rxChar) return;
  await rxChar.writeValue(new TextEncoder().encode(cmd));
}

// Notify 受信
function onNotify(event) {
  const line = new TextDecoder().decode(event.target.value);
  if (line.startsWith('#AMOVERRES:')) {
    const [version, caps] = line.slice(11, -1).split(',');
    console.log('Version:', version, 'Caps:', parseInt(caps));
  }
}

// 使用例
await connect();
await sendCommand('#AMOS1ON!');          // 単打 正転 ON
await sendCommand('#AMOS1OFF!');         // 単打 OFF
await sendCommand('#AMOR1SW!');          // 連打 ラッチ切替
await sendCommand('#AMOH1AD45!');        // 角度指定 +45°
await sendCommand('#AMOH1OFF!');         // 角度指定解除
await sendCommand('#AMOVERGET!');        // バージョン取得（レスポンスは onNotify で受信）
```

### スイッチ入力の通知を受ける（caps の bit4 があるときだけ）

上の `onNotify` の中で `handleSwitchLine(line)` を呼び、`#AMOVERRES` を受けたら `startSwitchListen(caps)` を呼びます。上の `connect()` の中（`device.gatt.connect()` の前）には、切断を受ける次の1行を足します。

```javascript
device.addEventListener('gattserverdisconnected', () => { rxChar = null; stopSwitchListen(false); });
```

```javascript
const SWLISTEN_MS = 2000;   // 本体は最後の受信から5秒で通知をやめるので、2秒ごとに送り直す
let listenTimer = null;
const swState = { 1: { pressed: false, on: false }, 2: { pressed: false, on: false } };

function startSwitchListen(caps) {
  if (!(caps & 16) || listenTimer) return;          // bit4 (0x10) がなければ送らない
  // 先に :0 で止めてから :1 にする。直前の通知が5秒以内だと本体はまだ通知中で、:1 だけでは今の状態が届かない
  sendCommand('#AMOSWLISTEN:0!');
  sendCommand('#AMOSWLISTEN:1!');
  listenTimer = setInterval(() => sendCommand('#AMOSWLISTEN:1!'), SWLISTEN_MS);
}

function stopSwitchListen(notifyDevice = true) {    // 画面を隠すとき・切断したとき（切断時は false: もう書けない）
  if (listenTimer) {
    clearInterval(listenTimer); listenTimer = null;
    if (notifyDevice) sendCommand('#AMOSWLISTEN:0!');
  }
  for (const sw of [1, 2]) swState[sw] = { pressed: false, on: false };   // 止めたら全部 0 とみなす
}

function handleSwitchLine(line) {
  if (!line.startsWith('#AMOSWEV:') || !listenTimer) return;   // 止めた後に遅れて届いた通知は捨てる
  const [sw, state, on] = line.slice(9, -1).split(',').map(Number);
  if (sw !== 1 && sw !== 2) return;                 // 知らない番号は無視
  const was = swState[sw].pressed;
  swState[sw] = { pressed: state === 1, on: on === 1 };
  if (!was && state === 1) console.log('SW' + sw + ' pressed, on =', on);
  if (was && state === 0) console.log('SW' + sw + ' released');
}
```

---

## 6. 注意事項

- **iOS / iPadOS**: Safari は Web Bluetooth API 非対応。**[Bluefy](https://apps.apple.com/jp/app/bluefy-web-ble-browser/id1492822055)** アプリ（App Store）を使用してください。
- **Android / Windows**: Chrome ブラウザで Web Bluetooth API が使用できます。
- デバイス名末尾4文字（MACアドレス下位2バイト）で個体を識別できます。
- TX Characteristic（Notify）はファームウェア v1.2.0 以降が必要です。旧バージョンでは、応答を返すコマンド（`#AMOVERGET` など）は使用できません。
- 物理スイッチが操作された場合、BLE からの AMOS1 / AMOR1 入力はリセットされます（物理スイッチ優先）。
- AMOS1 / AMOR1 の操作は、物理スイッチ SW1 / SW2 の設定（arm / dir / op / speed_ms 等）とは独立して動作します。
- 2台つながっているとき（v1.6.3 以降、V2基板は v2.1.3 以降）、デバイスの応答（`#AMOVERRES` など）は両方のアプリに届きます。もう一方のアプリが問い合わせた応答も届くので、自分が問い合わせを送ったあとに届いた応答だけを使ってください。
- 2台から来た命令は、届いた順に処理します。もう一方のアプリが送った `#AMOA1OFF!` などでもアームは止まります。
- caps の bit5 がある本体は、設定 WebApp で無限回転モードに切り替えられます。無限回転モードのとき、AMOS1 / AMOR1 は振る代わりに回り続けます（§3 の「無限回転モードのとき」）。
- スイッチ入力の通知（`#AMOSWLISTEN` / `#AMOSWEV`）は、Nano v1.6.1 以降（2モジュール版）と V2基板 v2.1.1 以降が対応しています。`#AMOVERRES` の caps の bit4（`0x10`）を確かめてから使ってください。
- 通知を受け続けるには、2秒ごとに `#AMOSWLISTEN:1!` を送り直します（5秒途切れると本体が通知をやめます）。通知を受けている間も、スイッチはいつも通りアームを動かします。スイッチを押した瞬間にアームは必ず動くので、アプリからアームへ同じ動きの命令を重ねて送らないでください。

---

## 7. 参考

- アームワンダAIR 紹介: https://www.ogimo-tech.com/arm-oneda/
- コントローラ WebApp: https://www.ogimo-tech.com/arm-oneda/app/
- スイッチ設定 WebApp: https://www.ogimo-tech.com/arm-oneda/app/settings.html
