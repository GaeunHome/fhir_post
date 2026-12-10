# 將資料格式轉換為 FHIR 格式並透過 API 傳值

[![Python](https://img.shields.io/badge/Python-3-3776AB)](https://www.python.org/)
[![FHIR](https://img.shields.io/badge/FHIR-R4-E44D26)](https://www.hl7.org/fhir/)

112學年度第1學期「資訊管理專題」（MI652L）練習：把一般表單格式的病人資料轉換成 FHIR R4 的 `Patient` 資源，再透過 REST API 傳送到 FHIR 伺服器。

## 專案簡介

FHIR（Fast Healthcare Interoperability Resources）是 HL7 制定的醫療資料交換標準，用來交換電子健康紀錄，確保不同系統之間資料的互通與一致。本專案練習 FHIR 的「寫入」端：

1. 準備一份扁平的表單資料（姓名、性別、生日、地址、緊急聯絡人）。
2. 依 FHIR 規範組成巢狀的 `Patient` JSON。
3. 以 HTTP POST 傳送到 HAPI FHIR 公用測試伺服器，伺服器回應 `201 Created` 即表示新增成功。

## 系統設計

```
form_data（dict）
   │ convert_to_fhir()
   ▼
FHIR Patient（JSON）
   │ send_fhir_data()：POST http://hapi.fhir.org/baseR4/Patient
   ▼
HAPI FHIR 伺服器 ──▶ 201 Created
```

| 函式 | 說明 |
|------|------|
| `convert_to_fhir(data)` | 將表單欄位對應到 Patient 資源 |
| `send_fhir_data(fhir_data)` | 以 `Content-Type: application/json` 送出，依狀態碼印出成功或失敗 |

### 欄位對應

| 表單欄位 | FHIR Patient 欄位 |
|----------|-------------------|
| `identifier` | `identifier[0].value` |
| `lastName` / `firstName` | `name[0].family` / `name[0].given[0]`（`given` 是字串陣列） |
| `gender`、`birthDate` | `gender`、`birthDate` |
| `addressLine`、`city`、`state`、`postalCode` | `address[0]`（`use: home`） |
| `contactLastName`、`contactFirstName`、`contactFullName` | `contact[0].name` 的 `family`、`given[0]`、`text` |
| `contactPhone` | `contact[0].telecom[0]`（`system: phone`） |

緊急聯絡人的關係使用 HL7 代碼表 `v2-0131` 的 `C`（Emergency contact）。

其他資源（例如 Practitioner、Appointment）也可以用相同方式，依 FHIR 規範的欄位格式組成後傳送。

## 專案結構

```
fhir_post/
├── src/
│   └── post_patient.py   # 將表單資料轉成 FHIR Patient 並傳送
├── requirements.txt
├── .gitignore
└── README.md
```

## 執行方式

```bash
pip install -r requirements.txt
python src/post_patient.py
```

執行後會印出傳送結果與轉換後的 FHIR JSON。

> 資料會傳到 HAPI FHIR 公用測試伺服器（<https://hapi.fhir.org/>），任何人都能查詢，範例請使用虛構資料。
