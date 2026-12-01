# Introduction to Large Language Models

Catatan belajar modul **Introduction to Large Language Models** dari program **IBM SkillsBuild**. Materi asli berbahasa Inggris, tetapi seluruh catatan di repositori ini ditulis ulang dalam Bahasa Indonesia agar lebih mudah dipelajari dan diulang kembali.

Repositori ini mencakup tiga topik utama: gambaran umum LLM dan use case bisnisnya, jenis serta fungsi model IBM Granite, dan teknik prompting yang efektif—ditutup dengan simulasi di IBM watsonx Prompt Lab.

## Tujuan Pembelajaran

Setelah menyelesaikan modul ini, diharapkan mampu:

1. **Mengidentifikasi use case utama** large language models, terutama dalam konteks bisnis.
2. **Mengategorikan fungsi model IBM Granite** (Instruct, Code, Multilingual, Japanese, Guardian).
3. **Menjelaskan teknik prompting yang efektif** untuk mengarahkan LLM pada tugas yang ditargetkan.

## Struktur Direktori

```text
Introduction to LLM/
├── Modul Overview/                          # Pengantar dan tujuan modul
│   ├── About this module.md
│   └── Learning Objectives.md
├── Lesson 1 - Overview LLM/                 # Konsep dasar dan use case bisnis
│   ├── What are LLM.md
│   ├── Business use cases of LLMs.md
│   └── Examples-Business use cases of LLMs.md
├── Lesson 2-Type Of IBM Granite Models/     # Keluarga model IBM Granite
│   ├── Introduction to IBM Granite models.md
│   ├── Features.md
│   └── Function.md
├── Lesson 3-Effective Prompting Technique/  # Prompting dan tantangannya
│   ├── Prompting in LLM.md
│   ├── Steps for creating effective prompts.md
│   └── Common prompting challenges and solutions.md
├── Simulation-Crafting Product Blog Post/   # Praktik di IBM watsonx Prompt Lab
│   └── About this simulation.md
└── Wrap-up/                                 # Rangkuman akhir modul
    └── Points.md
```

## Daftar Materi

### Modul Overview

| Catatan | Isi |
| --- | --- |
| [About this module](Modul%20Overview/About%20this%20module.md) | Peran LLM di dunia bisnis, manfaat, dan cakupan modul. |
| [Learning Objectives](Modul%20Overview/Learning%20Objectives.md) | Tiga kompetensi akhir dan kaitannya dengan struktur modul. |

### Lesson 1 — Overview LLM

| Catatan | Isi |
| --- | --- |
| [What are LLM](Lesson%201%20-%20Overview%20LLM/What%20are%20LLM.md) | Definisi LLM, empat kemampuan utama (NLP, summarization, translation, content generation), dan manfaat bisnis. |
| [Business use cases of LLMs](Lesson%201%20-%20Overview%20LLM/Business%20use%20cases%20of%20LLMs.md) | Enam use case utama: virtual assistant, sentiment analysis, personalization, question answering, code generation, dan text extraction. |
| [Examples — Business use cases of LLMs](Lesson%201%20-%20Overview%20LLM/Examples-Business%20use%20cases%20of%20LLMs.md) | Studi kasus NetWiz: penerapan LLM lintas departemen di perusahaan e-commerce. |

### Lesson 2 — Type of IBM Granite Models

| Catatan | Isi |
| --- | --- |
| [Introduction to IBM Granite models](Lesson%202-Type%20Of%20IBM%20Granite%20Models/Introduction%20to%20IBM%20Granite%20models.md) | Alasan keberadaan Granite serta karakteristik scalability, precision, dan customization. |
| [Features](Lesson%202-Type%20Of%20IBM%20Granite%20Models/Features.md) | Empat fitur utama: Open, Trusted, Targeted, dan Empowering. |
| [Function](Lesson%202-Type%20Of%20IBM%20Granite%20Models/Function.md) | Lima jenis model Granite beserta contoh penerapannya. |

### Lesson 3 — Effective Prompting Technique

| Catatan | Isi |
| --- | --- |
| [Prompting in LLM](Lesson%203-Effective%20Prompting%20Technique/Prompting%20in%20LLM.md) | Definisi prompt, fungsi, dan perbedaan vague vs. well-constructed prompt. |
| [Steps for creating effective prompts](Lesson%203-Effective%20Prompting%20Technique/Steps%20for%20creating%20effective%20prompts.md) | Empat langkah menyusun prompt, few-shot prompting, dan iterative prompting. |
| [Common prompting challenges and solutions](Lesson%203-Effective%20Prompting%20Technique/Common%20prompting%20challenges%20and%20solutions.md) | Masalah umum (vague prompts, complex language, ambiguity) dan solusinya. |

### Simulation & Wrap-up

| Catatan | Isi |
| --- | --- |
| [About this simulation](Simulation-Crafting%20Product%20Blog%20Post/About%20this%20simulation.md) | Latihan menulis blog produk di IBM watsonx Prompt Lab dengan IBM Granite. |
| [Points](Wrap-up/Points.md) | Rangkuman empat poin penting dan pencapaian tujuan pembelajaran. |

## Format Catatan

Setiap file ditulis dalam Markdown dengan struktur yang konsisten:

- **YAML frontmatter** berisi `title`, `date`, dan `tags`.
- **Key Points** — inti materi dalam bentuk poin singkat.
- **Notes** — penjelasan lengkap, sering dilengkapi tabel dan contoh.
- **Summary** — rangkuman satu paragraf di akhir catatan.

Format ini memudahkan pencarian cepat saat mengulang materi maupun saat menghubungkan catatan antarlesson.

## Tag yang Digunakan

`learning` · `ibm-skill-build` · `large-language-models` · `artificial-intelligence` · `business-use-cases` · `case-study` · `ibm-granite` · `enterprise-ai` · `prompt-engineering` · `few-shot-prompting` · `ibm-watsonx`

## Cara Menggunakan

1. Clone repositori:
   ```bash
   git clone git@github.com:Yamastio/Introduction-to-LLM-.git
   ```
2. Buka foldernya di editor Markdown favorit, atau sebagai *vault* di [Obsidian](https://obsidian.md) agar frontmatter dan tag dapat dimanfaatkan.
3. Ikuti urutan baca: **Modul Overview → Lesson 1 → Lesson 2 → Lesson 3 → Simulation → Wrap-up**.

## Alur Belajar Singkat

| Tahap | Fokus | Hasil |
| --- | --- | --- |
| Lesson 1 | Apa itu LLM dan penerapannya di bisnis | Memahami kemampuan dan use case LLM |
| Lesson 2 | Model IBM Granite dan spesialisasinya | Mampu memilih model sesuai kebutuhan |
| Lesson 3 | Teknik prompting | Mampu menyusun prompt yang jelas dan efektif |
| Simulation | Praktik di watsonx Prompt Lab | Mampu menyempurnakan prompt secara iteratif |
| Wrap-up | Rangkuman | Menguasai tiga tujuan pembelajaran modul |

---

*Catatan pembelajaran pribadi dari modul IBM SkillsBuild — Introduction to Large Language Models.*
