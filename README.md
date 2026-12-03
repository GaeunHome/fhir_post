# 將資料格式轉換為 FHIR 格式並透過 API 傳值

[![Python](https://img.shields.io/badge/Python-3-3776AB)](https://www.python.org/)
[![FHIR](https://img.shields.io/badge/FHIR-R4-E44D26)](https://www.hl7.org/fhir/)

## 專案描述

將資料轉換為 FHIR 標準格式，並透過 API 傳送至 FHIR 伺服器。

## 使用方式

1. **使用公用伺服器傳值**

   將資料傳入以下 URL：
   ```
   http://hapi.fhir.org/baseR4/Patient
   ```

2. **以 Patient 資料表為例**

   - 其他資料表需根據 FHIR 規定格式傳送指定值。
   - 確保資料符合 FHIR 標準，以便正確傳輸和解析。

> **注意：** FHIR（Fast Healthcare Interoperability Resources）是一種用於交換電子健康記錄的標準，確保資料的互操作性和一致性。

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

> 程式會把範例資料傳到 HAPI FHIR 公用測試伺服器，傳送的資料任何人都看得到，請勿放入真實個資。
