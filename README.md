# GrabberLog

- [GrabberLog](#grabberlog)
  * [初始化](#初始化)
    + [參數說明](#參數說明)
  * [環境變數設定](#環境變數設定)
  * [紀錄開始](#紀錄開始)
    + [參數說明](#參數說明-1)
  * [紀錄結束 (成功)](#紀錄結束-成功)
    + [參數說明](#參數說明-2)
  * [紀錄結束 (失敗)](#紀錄結束-失敗)
    + [參數說明](#參數說明-3)
  * [額外功能](#額外功能)
    + [取得最後一筆 grabber log](#取得最後一筆-grabber-log)
      - [參數說明](#參數說明-4)
    + [取得下次抓取時間](#取得下次抓取時間)
      - [參數說明](#參數說明-5)

## 初始化
```php
use GiocoPlus\GrabberLog\GrabberLog;
```

```php
/**
 * GrabberLog constructor.
 * @param string $vendorCode
 * @param array $options
 * @throws \Exception
 */
 
$grabberLog = new GrabberLog($vendorCode, $options);
```

### 參數說明
| 參數 | 類型 | 說明 |
| - | - | - |
| $vendorCode | string | 遊戲商代碼 |
| $options | array | 請看 options 說明 |

**$options**
> 參數皆為選填

| 參數 | 類型 | 說明 |
| - | - | - |
| agent | string | 代理 |
| record_type | string | 注單類型 |
| operator_code | string | 營商代碼 |
| fail_count_notify | int | 錯誤次數達到時發送通知，通知環境請設定 `SERVICE_ENV` (未設定預設為 `unknown`)。未設定或設為 `0` 時不做頻率通知，僅在第 10 次、第 500 次以及之後每 2000 次通知 |

---

## 環境變數設定
若要啟用第三方平台通知，請在 `.env` 中設定以下變數：

```env
# 環境標記
SERVICE_ENV=local

# Discord 通知 (選填)
DISCORD_WEBHOOK_URL=https://discord.com/api/webhooks/...

# Telegram 通知 (選填)
TELEGRAM_BOT_TOKEN=123456789:ABCdefGhIJKlmNoPQRsTUVwxyZ
TELEGRAM_CHAT_ID=-100123456789
TELEGRAM_TOPIC_ID=12  # Super Group 子主題/討論串 ID (選填)
```

---

## 紀錄開始
```php
$grabberLog->running($start, $extraParams);
```
### 參數說明
| 參數 | 類型 | 說明 |
| - | - | - |
| $start | string | 紀錄開始 id or date |
| $extraParams | array | 紀錄額外搜尋條件，若有明確的結束時間陣列 key 請使用 `end`|


---


## 紀錄結束 (成功)
```php
$grabberLog->complete($extraParams);
```
> 呼叫時會自動計算並寫入 `exec_time` 欄位（單位：秒，含小數），計算自上次呼叫 `running()` 起的耗時
### 參數說明
| 參數 | 類型 | 說明 |
| - | - | - |
| $extraParams | array | 提供完成時需額外紀錄 |

---

## 紀錄結束 (失敗)
```php
$grabberLog->fail($extraParams, $options);
```
> 呼叫時會自動計算並寫入 `exec_time` 欄位（單位：秒，含小數），計算自上次呼叫 `running()` 起的耗時
### 參數說明
| 參數 | 類型    | 說明            |
| --- |-------|---------------|
| $extraParams | array | 提供完成時需額外紀錄    |
| $options | array | 請看 options 說明 |

**$extraParams**
> 參數皆為選填

| 參數            | 類型           | 說明                                 |
|---------------|--------------|------------------------------------|
| error_message | string (500) | 若有此參數，將在發送通知（Telegram / Discord）時，將錯誤訊息一併送出 |

**$options**
> 參數皆為選填

| 參數 | 類型 | 說明                              |
| --- | --- |---------------------------------|
| maintain | bool | 是否維護，此參數為 true 時，則不會計算失敗次數及發送通知。 |

---

## 額外功能
### 取得最後一筆 grabber log
```php
$grabberLog->lastLog($filter);
```
#### 參數說明
| 參數 | 類型 | 說明 |
| - | - | - |
| $filter | array | 額外搜尋條件 |

---

### 取得下次抓取時間
> 僅適用 log 內有 `start`、`end`
> 
> `nextGrabber` 返回 Carbon 物件
> 
> `nextGrabberTime` 返回 10 位 timestamp

```php
['start' => $startTime, 'end' => $endTime] = $grabberLog->nextGrabberTime(
                    $pastMinutes,
                    $longTimeRang,
                    ['bufferNowMin' => $bufferMin]
                );
```
#### 參數說明
| 參數 | 類型 | 說明 |
| - | - | - |
| $past_minutes | int | 過去分鐘數 |
| $longTimeRang | int | 最長時間範圍 (單位 min) |
| $options | array | 請看 options 說明 |

**$options**
| 參數 | 類型 | 說明 |
| - | - | - |
| bufferNowMin | int | 距離現在時間 int (單位 min)，影響結束時間(end) |
| coverTimeRang | int | 包含上次抓取時間 (單位 min) |
| lastLogFilter | array | 最後一條紀錄 filter |
