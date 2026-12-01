---
title: "Tantangan Umum dalam Prompting dan Solusinya"
date: 2026-12-01
tags:
  - learning
  - ibm-skill-build
  - prompt-engineering
---

# Tantangan Umum dalam Prompting dan Solusinya

## Key Points

- Tiga tantangan umum: vague prompts, complex language, dan ambiguity.
- Penyebabnya sering kali instruksi terlalu umum, bahasa rumit, dan kalimat bermakna ganda.
- **Vague prompts** → tambahkan detail, konteks, dan format output.
- **Complex language** → gunakan bahasa sederhana, langsung, dan fokus pada tujuan.
- **Ambiguity** → jelaskan tugas dan format output secara eksplisit.
- Prompt efektif menggabungkan **clarity**, **context**, dan **examples**.
- Tugas kompleks dapat dipecah menjadi beberapa langkah (*task decomposition*).

## Notes

### Gambaran Umum

Dalam membuat prompt untuk LLM, beberapa tantangan dapat membuat AI menghasilkan jawaban yang tidak sesuai harapan. Penyebab umumnya adalah instruksi terlalu umum, bahasa yang rumit, dan kalimat yang memiliki banyak interpretasi.

### 1. Vague Prompts

**Masalah:** prompt terlalu umum sehingga AI harus menebak kebutuhan pengguna. Jawaban bisa terlalu luas, kurang lengkap, atau tidak sesuai tujuan.

**Kurang efektif:**

> Summarize this email.

**Efektif:**

> Summarize this customer service email into three main points, including the customer's complaint, the main issue, and the requested solution.

**Solusi:**

- berikan detail tugas yang jelas;
- sertakan konteks yang diperlukan;
- tentukan hasil atau format output yang diinginkan.

### 2. Complex Language

**Masalah:** kalimat terlalu kompleks, istilah teknis yang tidak perlu, atau instruksi bertele-tele membuat AI sulit menangkap inti permintaan.

**Kurang efektif:**

> Generate an extensive and comprehensive promotional description utilizing sophisticated linguistic expressions to emphasize the superiority of this smartphone.

**Efektif:**

> Write a simple and engaging product description for this smartphone. Highlight its camera, battery life, and performance.

**Solusi:**

- gunakan bahasa sederhana dan langsung;
- hindari instruksi yang terlalu panjang;
- gunakan istilah yang mudah dipahami;
- fokus pada tujuan utama.

### 3. Ambiguity

**Masalah:** prompt memiliki makna tidak jelas sehingga AI dapat menafsirkannya dengan berbagai cara.

**Kurang efektif:**

> Make this research article better.

**Efektif:**

> Summarize this climate change research article into five bullet points. Focus on the research objectives, methodology, key findings, and conclusions.

**Solusi:**

- jelaskan tugas secara eksplisit;
- tentukan format output;
- sebutkan informasi yang harus menjadi fokus;
- hindari kata-kata yang memiliki banyak interpretasi.

### Ringkasan Tantangan

| Tantangan | Permasalahan | Solusi |
| --- | --- | --- |
| Vague Prompts | Instruksi terlalu umum | Tambahkan detail dan konteks |
| Complex Language | Bahasa terlalu rumit | Gunakan bahasa sederhana |
| Ambiguity | Instruksi memiliki banyak interpretasi | Perjelas tujuan dan format output |

### Elemen Prompt Efektif

1. **Clarity:** instruksi jelas dan mudah dipahami.
2. **Context:** informasi cukup agar AI memahami situasi.
3. **Examples:** contoh untuk memperjelas hasil yang diharapkan.

Selain itu, tugas kompleks dapat dipecah menjadi beberapa langkah (*task decomposition*), kategori diperjelas, dan format output ditentukan.

## Summary

Prompt yang tidak efektif biasanya terlalu umum, terlalu rumit, atau ambigu. Solusinya adalah memperjelas tugas, memberi konteks yang cukup, menyertakan contoh, dan menentukan format output. Dengan menggabungkan clarity, context, dan examples—serta memecah tugas kompleks—LLM lebih mungkin menghasilkan jawaban yang relevan dan konsisten.
