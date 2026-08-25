<div align="center">

# Melih Dereli

### Software · AI · Data

**Building products to understand systems deeply.**

[LinkedIn](https://www.linkedin.com/in/melihdrl) · [Medium](https://medium.com/@drlmelih8)

</div>

---

## How I Build

Ürün geliştirirken yalnızca çalışan bir özellik çıkarmaya değil, sistemin tamamının nasıl birlikte çalıştığını anlamaya odaklanıyorum.

Bir projeyi mümkün olduğunca şu katmanlar üzerinden düşünmeye çalışıyorum:

```mermaid
flowchart LR
    UI["Interface"]
    APP["Application"]
    DOMAIN["Domain"]
    DATA["Data"]
    AI["AI / Intelligence"]
    QUALITY["Quality"]

    UI --> APP
    APP --> DOMAIN
    DOMAIN --> DATA
    APP --> AI

    QUALITY -.-> UI
    QUALITY -.-> APP
    QUALITY -.-> DOMAIN
    QUALITY -.-> DATA
    QUALITY -.-> AI
```

<table>
<tr>
<td width="33%" valign="top">

### Interface

Kullanıcının sistemle etkileşim kurduğu katman.

`React`
`Next.js`
`TypeScript`

</td>

<td width="33%" valign="top">

### Application

Kullanıcı aksiyonlarını gerçek ürün akışlarına dönüştüren katman.

`APIs`
`Authentication`
`Business Flows`

</td>

<td width="33%" valign="top">

### Domain

Ürünün kurallarının ve davranışlarının yaşadığı yer.

`Business Logic`
`Planning`
`Validation`

</td>
</tr>

<tr>
<td width="33%" valign="top">

### Data

Sistemin durumunu güvenilir şekilde taşıyan katman.

`PostgreSQL`
`Supabase`
`SQL`
`RLS`

</td>

<td width="33%" valign="top">

### Intelligence

Ürünün AI veya veri ile güçlenen kısmı.

`LLM`
`RAG`
`ML`
`Data`

</td>

<td width="33%" valign="top">

### Quality

Sistemin sadece çalışmasını değil, güvenilir çalışmasını hedefleyen katman.

`Testing`
`Type Safety`
`Migrations`
`CI`

</td>
</tr>
</table>

---

## Product Architecture Mindset

Bir özellik geliştirirken mümkün olduğunca şu akışı korumaya çalışıyorum:

```text
Problem
   ↓
User Flow
   ↓
Domain Rules
   ↓
Data Model
   ↓
API / Application Logic
   ↓
Interface
   ↓
Tests
   ↓
Observe & Improve
```

Özellikle AI içeren sistemlerde:

```text
Input
  ↓
Interpret
  ↓
Preview
  ↓
Validate
  ↓
Confirm
  ↓
Apply
```

gibi kontrol edilebilir ve kullanıcı onayını koruyan akışlar oluşturmaya çalışıyorum.

---

## What I Care About

<table>
<tr>
<td width="50%" valign="top">

**Architecture**

Bir feature'ın hangi katmanda yaşaması gerektiğini anlamak.

**Data Integrity**

Verinin yalnızca saklanmasını değil, doğru sınırlar içinde korunmasını sağlamak.

**Explicit State Changes**

Özellikle AI destekli sistemlerde görünmez veya kontrolsüz mutation'lardan kaçınmak.

</td>

<td width="50%" valign="top">

**Testing**

Sadece happy-path değil, yanlış kullanıcı, stale state ve duplicate action gibi edge-case'leri de doğrulamak.

**Product Thinking**

Teknik kararların kullanıcı deneyimine nasıl yansıdığını anlamak.

**Iteration**

İlk çalışan çözümü son çözüm olarak kabul etmemek.

</td>
</tr>
</table>

---

## Selected Systems

<table>
<tr>
<td width="50%" valign="top">

### KPSS Koçu

**Product Architecture / Software / AI**

Adaptif çalışma planlama, görev yönetimi, çalışma oturumları ve AI destekli koçluğu aynı ürün altında birleştiren sistem.

Odaklandığım alanlar:

`Domain Logic`
`PostgreSQL / RLS`
`Safe Mutations`
`Testing`
`Planning Systems`

[Repository →](https://github.com/Melihll/kpss)

</td>

<td width="50%" valign="top">

### MERCEK

**AI / Software / Product**

İş ilanları ve kariyer verilerini analiz ederek kullanıcıya anlamlı çıktı üretmeye odaklanan AI destekli sistem.

Odaklandığım alanlar:

`LLM Systems`
`Backend Architecture`
`Structured Output`
`Data Processing`

[Repository →](https://github.com/Melihll/mercek-career)

</td>
</tr>

<tr>
<td width="50%" valign="top">

### RAGsherlock

**AI Architecture / Retrieval**

RAG ve agent tabanlı sistemlerin nasıl birlikte çalıştığını anlamak için geliştirdiğim deneysel sistem.

Odaklandığım alanlar:

`RAG`
`LangGraph`
`Retrieval`
`Vector Databases`

[Repository →](https://github.com/Melihll/RAGsherlock)

</td>

<td width="50%" valign="top">

### F1 Pit Stop Prediction

**Data / Machine Learning**

Yarış verilerini kullanarak pit-stop kararlarını tahmin etmeye yönelik ML sistemi.

Odaklandığım alanlar:

`Feature Engineering`
`Model Evaluation`
`XGBoost`
`Data Analysis`

[Repository →](https://github.com/Melihll/f1-pitstop-prediction)

</td>
</tr>
</table>

---

## Stack by Layer

<div align="center">

| Layer         | Tools                        |
| ------------- | ---------------------------- |
| **Interface** | React · Next.js · TypeScript |
| **Backend**   | Python · FastAPI · APIs      |
| **Data**      | PostgreSQL · Supabase · SQL  |
| **AI**        | LLM · RAG · LangGraph · ML   |
| **Quality**   | Git · Testing · Docker · CI  |

</div>

---

## Current Direction

```text
Build real products
        ↓
Understand the architecture
        ↓
Find weak points
        ↓
Improve the system
        ↓
Learn the underlying concepts
        ↓
Build better
```

<div align="center">

**Software · AI · Data**

[GitHub](https://github.com/Melihll) · [LinkedIn](https://www.linkedin.com/in/melihdrl) · [Medium](https://medium.com/@drlmelih8)

</div>
