---
title: "Langkah Menyusun Prompt yang Efektif"
date: 2026-12-01
tags:
  - learning
  - ibm-skill-build
  - prompt-engineering
  - few-shot-prompting
---

# Langkah Menyusun Prompt yang Efektif

## Key Points

- Prompt yang baik memuat instruksi yang jelas dan spesifik.
- Empat langkah: tentukan tugas, berikan detail spesifik, sertakan contoh, gunakan bahasa sederhana dan langsung.
- Memberi contoh input–output disebut **Few-Shot Prompting**.
- Detail kriteria mengurangi ambiguitas saat AI mengklasifikasi atau memilih kategori.
- Prompt tidak harus sempurna sejak awal; perbaiki secara berulang (*iterative prompting*).

## Notes

### Prinsip Dasar

Prompt yang terlalu umum berisiko menghasilkan jawaban tidak relevan. Prompt yang terstruktur memberikan arahan lebih tepat kepada AI.

### 1. Define the Task Clearly

Jelaskan secara langsung apa yang ingin dikerjakan LLM.

**Contoh:**

> Classify the following review as positive, negative, or neutral.

Artinya: klasifikasikan ulasan berikut menjadi positif, negatif, atau netral.

**Tujuan:** agar AI memahami tugas utama yang harus dilakukan.

### 2. Be Specific

Tambahkan detail atau penjelasan tentang kriteria yang digunakan.

**Contoh:**

> Classify the following review as positive, negative, or neutral. 'Positive' indicates satisfaction, 'negative' indicates dissatisfaction, and 'neutral' means mixed or no strong sentiment.

Artinya:

- **Positive** = menunjukkan kepuasan.
- **Negative** = menunjukkan ketidakpuasan.
- **Neutral** = perasaan campuran atau tidak memiliki sentimen kuat.

**Tujuan:** mengurangi ambiguitas dan membantu AI membedakan setiap kategori.

### 3. Include Examples

Berikan contoh input dan output yang diharapkan agar AI memiliki gambaran hasil yang benar.

| Customer Review | Classification |
| --- | --- |
| Great product, very happy! | Positive |
| I didn't like the product. | Negative |
| It was okay, but not great. | Neutral |

**Tujuan:** membantu AI memahami pola dan format jawaban yang diinginkan.

Teknik memberikan contoh dalam prompt dikenal sebagai **Few-Shot Prompting**.

### 4. Use Simple and Direct Language

Gunakan bahasa yang mudah dipahami, tidak bertele-tele, dan tidak ambigu.

**Contoh prompt akhir:**

> Classify the following review as positive, negative, or neutral. 'Positive' means satisfaction, 'negative' means dissatisfaction, and 'neutral' means mixed feelings.
>
> Example:
>
> - "Great product, very happy!" → Positive
> - "I didn't like the product." → Negative
> - "It was okay, but not great." → Neutral

**Tujuan:** memastikan AI memahami instruksi tanpa kebingungan.

### Ringkasan Empat Langkah

| Langkah | Prinsip | Tujuan |
| --- | --- | --- |
| 1. Define the Task Clearly | Tentukan tugas | AI memahami pekerjaan yang diminta |
| 2. Be Specific | Berikan detail | Mengurangi ambiguitas |
| 3. Include Examples | Sertakan contoh | Memberikan gambaran output |
| 4. Simple and Direct Language | Bahasa sederhana | Menghindari kesalahpahaman |

### Iterative Prompting

Membuat prompt yang efektif adalah proses penyempurnaan bertahap. Evaluasi output, lalu perbaiki prompt sampai hasilnya sesuai kebutuhan.

## Summary

Prompt efektif disusun melalui empat langkah: menetapkan tugas secara jelas, menambahkan kriteria spesifik, menyertakan contoh input–output (few-shot prompting), dan memakai bahasa sederhana serta langsung. Karena prompt jarang langsung sempurna, evaluasi dan perbaikan berulang menjadi bagian penting dari proses.
