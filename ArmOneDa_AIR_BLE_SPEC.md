# アームワンダAIR BLE通信仕様 / ArmOneDa AIR BLE Communication Spec

アームワンダAIR (ArmOneDa AIR) は、重度肢体不自由のある子どもが楽器演奏を楽しめるよう開発されたアーム型演奏補助ロボットです。
スイッチ操作でアームを動かし、鍵盤やシンバルなどを叩いて演奏します。
BLE GATT を使ってスマートフォン・タブレットからアームの操作やスイッチ設定の変更が行えます。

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

| コマンド | 内容 |
|---------|------|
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
| `#AMOCFGRESET!` | スイッチ設定を工場出荷値にリセット |

---

### レスポンス一覧（デバイス → アプリ、TX Characteristic Notify）

| レスポンス | 内容 |
|-----------|------|
| `#AMOVERRES:<version>,<caps>!` | ファームウェアバージョンと機能フラグ |
| `#AMOCFGRESOK!` | 設定リセット完了通知 |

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

## 4. 設定変更コマンド

> **ファームウェア v1.2.0 以降が必要です。** 設定変更コマンドはレスポンスを TX Characteristic（Notify）で返します。旧バージョンでは使用できません。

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

| ビット | 値 | 機能 |
|--------|-----|------|
| bit0 | `0x01` | 連打速度可変ボリューム搭載（`ENABLE_RENDA_SPEED_ADJUST`） |
| bit1 | `0x02` | EyeMoT 入力対応（`ENABLE_EYEMOT_INPUT`） |

---

### AMOCFGRESET — 設定リセット

```
#AMOCFGRESET!
```

SW1 / SW2 の設定を工場出荷値に戻し、EEPROM に保存します。
完了後、LED が 2 回点滅し、`#AMOCFGRESOK!` を返します。

#### 工場出荷値

| | arm | mode | dir | op | timer_ms | speed_ms |
|-|-----|------|-----|----|----------|---------|
| SW1 | 3（両方） | 1（単打） | 0（正転） | 0（ダイレクト） | 1000 | 0（最速） |
| SW2 | 3（両方） | 2（連打） | 0（正転） | 0（ダイレクト） | 0 | 0（最速） |

---

## 5. 実装サンプル (Web Bluetooth API / JavaScript)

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
  } else if (line === '#AMOCFGRESOK!') {
    console.log('Config reset complete');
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

---

## 6. 注意事項

- **iOS / iPadOS**: Safari は Web Bluetooth API 非対応。**[Bluefy](https://apps.apple.com/jp/app/bluefy-web-ble-browser/id1492822055)** アプリ（App Store）を使用してください。
- **Android / Windows**: Chrome ブラウザで Web Bluetooth API が使用できます。
- デバイス名末尾4文字（MACアドレス下位2バイト）で個体を識別できます。
- TX Characteristic（Notify）はファームウェア v1.2.0 以降が必要です。旧バージョンでは設定変更機能は使用できません。
- 物理スイッチが操作された場合、BLE からの AMOS1 / AMOR1 入力はリセットされます（物理スイッチ優先）。
- AMOS1 / AMOR1 の操作は、物理スイッチ SW1 / SW2 の設定（arm / dir / op / speed_ms 等）とは独立して動作します。

---

## 7. 参考

- アームワンダAIR 紹介: https://protopedia.net/prototype/4204
- コントローラ WebApp: https://ogimo-tech.github.io/ArmOneDa_controller/
- スイッチ設定 WebApp: https://ogimo-tech.github.io/ArmOneDa_controller/settings.html
