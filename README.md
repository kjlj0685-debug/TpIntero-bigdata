# 📊 TP08: Simulating MapReduce Jobs – Log Analysis

## 🎓 معلومات عامة

* **الجامعة:** University of El Oued
* **التخصص:** Master 2 I2A – Big Data
* **المقياس:** Big Data
* **العمل:** TP08 – Simulating MapReduce on Google Colab

---

## 🎯 الهدف من العمل

فهم طريقة عمل **MapReduce** من خلال محاكاته باستعمال Python على Google Colab، بدون الحاجة إلى Hadoop أو Spark.

---

## 📂 وصف التمرين (Log Analysis)

تم إعطاؤنا ملف يحتوي على سجلات HTTP، كل سطر فيه:

Date, Time, IP, Method, URL, Status, ResponseSize

### 🔹 المطلوب:

حساب **عدد الطلبات لكل HTTP Status Code** (مثل 200، 404، 500) باستعمال مراحل MapReduce:

* Map
* Shuffle (Group)
* Reduce

---

## ⚙️ منهجية الحل

### 1️⃣ Map Phase

* قراءة كل سطر من الملف
* استخراج **Status Code**
* إرجاع زوج (Status, 1)

---

### 2️⃣ Shuffle Phase

* تجميع القيم حسب نفس الـ Status
* مثال:

  * 200 → [1,1,1,1]
  * 404 → [1,1]

---

### 3️⃣ Reduce Phase

* حساب مجموع القيم لكل Status:

  * 200 → 4
  * 404 → 2

---

## 🧪 النتيجة

مثال على المخرجات:

```
HTTP 200: 8 requests
HTTP 403: 2 requests
HTTP 404: 4 requests
HTTP 500: 3 requests
```

---

## ⚠️ مشاكل واجهتنا

* قراءة سطر العنوان (Header) كأنه بيانات
  ✔️ تم حلها بتجاهل السطر الذي يحتوي على "Status"

---

## ⭐ Bonus Exploration

### ✅ 1. Count Requests per URL

* تم تعديل mapper لاستخراج URL بدل Status

---

###  2. Total Response Size per Status

* تم حساب مجموع حجم الاستجابة (Response Size) لكل Status Code

---

### ✅ 3. Errors Only (status ≠ 200)

* تم تحليل الطلبات التي تحتوي على أخطاء فقط (404، 500، 403...)

---

## 🧠 ما تم تعلمه

* مفهوم MapReduce
* تقسيم المعالجة إلى مراحل (Map / Group / Reduce)
* كيفية تحليل ملفات Log
* محاكاة الأنظمة الموزعة باستخدام Python

---

## 🛠️ الأدوات المستعملة

* Python
* Google Colab

---

## 📌 الخلاصة

تمكنا من تطبيق مفهوم MapReduce بنجاح لتحليل بيانات حقيقية (Web Logs)، وفهم كيفية معالجة البيانات الكبيرة بطريقة منظمة.

---
