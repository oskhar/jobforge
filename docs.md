# **Backend Blueprint: AI Job Hunter**

Kita ubah desain sebelumnya menjadi **backend-first job intelligence system**. Tidak perlu Next.js, dashboard, atau frontend dalam tahap ini. Backend hanya bertanggung jawab mengumpulkan lowongan, menghubungkannya dengan posisi incaran dan CV yang tepat, menganalisis rekomendasi AI, serta menyediakan data untuk TUI dan web management yang akan dibuat terpisah.

Ada satu keputusan desain yang penting: **status sebuah lowongan harus dipisahkan dari status proses pengguna terhadap lowongan tersebut.**

Misalnya, satu lowongan Backend Engineer bisa relevan dengan CV Backend Developer, tetapi tidak relevan dengan CV Java Developer. Bahkan, lowongan yang sama dapat memiliki status berbeda untuk masing-masing posisi incaran. Karena itu, kita tidak boleh menyimpan status `viewed`, `applied`, atau `ignored` langsung pada tabel `jobs`.

## **1. Konsep dan alur sistem**

**AI Job Hunter Backend**

1. **Position & CV Management**

   Pengguna membuat posisi incaran dan mengunggah CV PDF untuk masing-masing posisi.
2. **Daily Job Discovery**

   Scheduler mengambil lowongan terbaru dari berbagai sumber.
3. **Job Normalization & Deduplication**

   Lowongan dibersihkan, divalidasi, dan dicegah agar tidak masuk dua kali.
4. **Position Matching**

   Sistem mencocokkan lowongan terhadap seluruh posisi incaran dan CV masing-masing.
5. **AI Recommendation**

   Sistem membuat saran perbaikan CV, highlight pengalaman, dan pendekatan email/chat.
6. **Daily TUI Data**

   Backend menyediakan daftar lowongan berdasarkan prioritas posisi, tanggal publikasi, dan status interaksi.
7. **Web Application Redirect**

   Link lowongan diarahkan ke web management milik sendiri, bukan langsung ke job portal.
8. **Application Tracking**

   Tombol Lanjut Melamar membuka URL lamaran asli dan backend mencatat prosesnya.

### **Alur hubungan antar-data**

\#chatgpt-mermaid-\_r_33q\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica,Apple Color Emoji,Arial,sans-serif,Segoe UI Emoji,Segoe UI Symbol;font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_33q\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_33q\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_33q\_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-\_r_33q\_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_33q\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_33q\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_33q\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_33q\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_33q\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_33q\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_33q\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_33q\_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_33q\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica,Apple Color Emoji,Arial,sans-serif,Segoe UI Emoji,Segoe UI Symbol;font-size:16px;}#chatgpt-mermaid-\_r_33q\_ p{margin:0;}#chatgpt-mermaid-\_r_33q\_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica,Apple Color Emoji,Arial,sans-serif,Segoe UI Emoji,Segoe UI Symbol;color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_33q\_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_33q\_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_33q\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_33q\_ .label text,#chatgpt-mermaid-\_r_33q\_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_33q\_ .node rect,#chatgpt-mermaid-\_r_33q\_ .node circle,#chatgpt-mermaid-\_r_33q\_ .node ellipse,#chatgpt-mermaid-\_r_33q\_ .node polygon,#chatgpt-mermaid-\_r_33q\_ .node path{fill:rgb(51, 24, 37);stroke:rgb(171, 79, 122);stroke-width:1px;}#chatgpt-mermaid-\_r_33q\_ .rough-node .label text,#chatgpt-mermaid-\_r_33q\_ .node .label text,#chatgpt-mermaid-\_r_33q\_ .image-shape .label,#chatgpt-mermaid-\_r_33q\_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-\_r_33q\_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-\_r_33q\_ .rough-node .label,#chatgpt-mermaid-\_r_33q\_ .node .label,#chatgpt-mermaid-\_r_33q\_ .image-shape .label,#chatgpt-mermaid-\_r_33q\_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-\_r_33q\_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_33q\_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_33q\_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_33q\_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-\_r_33q\_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-\_r_33q\_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-\_r_33q\_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_33q\_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_33q\_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-\_r_33q\_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-\_r_33q\_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_33q\_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_33q\_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica,Apple Color Emoji,Arial,sans-serif,Segoe UI Emoji,Segoe UI Symbol;font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-\_r_33q\_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_33q\_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-\_r_33q\_ .icon-shape,#chatgpt-mermaid-\_r_33q\_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-\_r_33q\_ .icon-shape p,#chatgpt-mermaid-\_r_33q\_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-\_r_33q\_ .icon-shape .label rect,#chatgpt-mermaid-\_r_33q\_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_33q\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_33q\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_33q\_ .node .neo-node{stroke:rgb(171, 79, 122);}#chatgpt-mermaid-\_r_33q\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_33q\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_33q\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_33q\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_33q\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_33q\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_33q\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_33q\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_33q\_ [data-look="neo"].node .neo-line path{stroke:rgb(171, 79, 122);filter:none;}#chatgpt-mermaid-\_r_33q\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_33q\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_33q\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_33q\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_33q\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_33q\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_33q\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_33q\_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(255, 186, 218);}#chatgpt-mermaid-\_r_33q\_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(255, 186, 218);}#chatgpt-mermaid-\_r_33q\_ .node tspan[font-weight="normal"],#chatgpt-mermaid-\_r_33q\_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-\_r_33q\_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(41, 16, 28);stroke:rgb(95, 53, 72);stroke-width:1px;}#chatgpt-mermaid-\_r_33q\_ .node rect,#chatgpt-mermaid-\_r_33q\_ .node circle,#chatgpt-mermaid-\_r_33q\_ .node ellipse,#chatgpt-mermaid-\_r_33q\_ .node polygon,#chatgpt-mermaid-\_r_33q\_ .node path{fill:rgb(77, 31, 52);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_33q\_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-\_r_33q\_ .mermaid-decision .label-container{fill:rgb(41, 16, 28);stroke:rgb(95, 53, 72);stroke-dasharray:2px,2px;}#chatgpt-mermaid-\_r_33q\_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-\_r_33q\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_33q\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica,Apple Color Emoji,Arial,sans-serif,Segoe UI Emoji,Segoe UI Symbol;}Target PositionsCV per PositionJob SourcesDaily ScraperNormalized JobsPosition Job MatchesAI AnalysisRecommendationsInteraction StateDaily TUI FeedInternal Web ManagementContinue ApplyingOriginal Application URLApplication Event Log

## **2. Keputusan arsitektur backend**

| Komponen         | Teknologi                                         |
| ---------------- | ------------------------------------------------- |
| Runtime          | Node.js                                           |
| Language         | TypeScript                                        |
| Framework        | NestJS                                            |
| ORM              | TypeORM                                           |
| Database         | PostgreSQL                                        |
| Queue            | BullMQ                                            |
| Queue storage    | Redis                                             |
| AI runtime       | Ollama                                            |
| Embedding        | BGE-M3 atau model embedding lokal yang kompatibel |
| Scraping         | Axios + Cheerio                                   |
| Browser fallback | Playwright                                        |
| PDF extraction   | `pdf-parse` atau `unpdf`                          |
| Validation       | class-validator                                   |
| Scheduler        | `@nestjs/schedule`                                |
| Logging          | Pino                                              |
| Testing          | Jest                                              |

Arsitektur menggunakan **Modular Monolith dengan Background Worker**. NestJS API dan worker boleh berjalan sebagai dua proses berbeda, tetapi tetap menggunakan satu codebase dan satu database.

```
ai-job-hunter/
├── src/
│   ├── main.ts
│   ├── app.module.ts
│   │
│   ├── common/
│   │   ├── enums/
│   │   ├── exceptions/
│   │   ├── decorators/
│   │   ├── guards/
│   │   └── utils/
│   │
│   ├── database/
│   │   ├── migrations/
│   │   └── data-source.ts
│   │
│   ├── positions/
│   ├── cvs/
│   ├── job-sources/
│   ├── scraper/
│   ├── jobs/
│   ├── matching/
│   ├── ai/
│   ├── recommendations/
│   ├── interactions/
│   ├── applications/
│   ├── daily-feed/
│   ├── scheduler/
│   ├── queue/
│   └── health/
│
├── storage/
│   ├── cvs/
│   └── generated/
│
├── test/
├── .env
├── docker-compose.yml
└── package.json
```

## **3. Database design**

Database dibagi menjadi delapan domain:

| Domain               | Tables                                   |
| -------------------- | ---------------------------------------- |
| Position management  | `target_positions`, `position_cvs`       |
| Job collection       | `job_sources`, `jobs`                    |
| AI matching          | `job_matches`, `job_requirements`        |
| AI recommendations   | `job_recommendations`                    |
| User interaction     | `job_interactions`, `interaction_events` |
| Application tracking | `applications`, `application_events`     |
| Automation           | `scraper_runs`, `scheduled_runs`         |
| AI observability     | `ai_tasks`                               |

### **3.1 Entity relationship diagram**

Perhatikan bahwa `job_matches` adalah penghubung antara posisi incaran dan lowongan. Semua status interaksi dan rekomendasi melekat pada `job_matches`, bukan langsung pada `jobs`.

\#chatgpt-mermaid-\_r_33v\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica,Apple Color Emoji,Arial,sans-serif,Segoe UI Emoji,Segoe UI Symbol;font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_33v\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_33v\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_33v\_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-\_r_33v\_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_33v\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_33v\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_33v\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_33v\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_33v\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_33v\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_33v\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_33v\_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_33v\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica,Apple Color Emoji,Arial,sans-serif,Segoe UI Emoji,Segoe UI Symbol;font-size:16px;}#chatgpt-mermaid-\_r_33v\_ p{margin:0;}#chatgpt-mermaid-\_r_33v\_ .entityBox{fill:rgb(51, 24, 37);stroke:rgb(171, 79, 122);}#chatgpt-mermaid-\_r_33v\_ .relationshipLabelBox{fill:rgb(48, 48, 48);opacity:0.7;background-color:rgb(48, 48, 48);}#chatgpt-mermaid-\_r_33v\_ .relationshipLabelBox rect{opacity:0.5;}#chatgpt-mermaid-\_r_33v\_ .labelBkg{background-color:rgba(48, 48, 48, 0.5);}#chatgpt-mermaid-\_r_33v\_ .edgeLabel{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_33v\_ .edgeLabel .label rect{fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_33v\_ .edgeLabel .label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_33v\_ .edgeLabel .label{fill:rgb(171, 79, 122);font-size:14px;}#chatgpt-mermaid-\_r_33v\_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica,Apple Color Emoji,Arial,sans-serif,Segoe UI Emoji,Segoe UI Symbol;color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_33v\_ .edge-pattern-dashed{stroke-dasharray:8,8;}#chatgpt-mermaid-\_r_33v\_ .node rect,#chatgpt-mermaid-\_r_33v\_ .node circle,#chatgpt-mermaid-\_r_33v\_ .node ellipse,#chatgpt-mermaid-\_r_33v\_ .node polygon{fill:rgb(51, 24, 37);stroke:rgb(171, 79, 122);stroke-width:1px;}#chatgpt-mermaid-\_r_33v\_ .relationshipLine{stroke:rgb(175, 175, 175);stroke-width:1px;fill:none;}#chatgpt-mermaid-\_r_33v\_ .marker{fill:none!important;stroke:rgb(175, 175, 175)!important;stroke-width:1;}#chatgpt-mermaid-\_r_33v\_ [data-look=neo].labelBkg{background-color:rgba(48, 48, 48, 0.5);}#chatgpt-mermaid-\_r_33v\_ .node .neo-node{stroke:rgb(171, 79, 122);}#chatgpt-mermaid-\_r_33v\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_33v\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_33v\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_33v\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_33v\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_33v\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_33v\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_33v\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_33v\_ [data-look="neo"].node .neo-line path{stroke:rgb(171, 79, 122);filter:none;}#chatgpt-mermaid-\_r_33v\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_33v\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_33v\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_33v\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_33v\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_33v\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_33v\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_33v\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica,Apple Color Emoji,Arial,sans-serif,Segoe UI Emoji,Segoe UI Symbol;}TARGET_POSITIONSPOSITION_CVSJOB_MATCHESJOB_SOURCESJOBSJOB_REQUIREMENTSJOB_RECOMMENDATIONSJOB_INTERACTIONSINTERACTION_EVENTSAPPLICATIONSAPPLICATION_EVENTSSCRAPER_RUNSSCHEDULED_RUNSAI_TASKSownstargetsevaluates_withpublishescontainsmatchedgeneratestrackslogscreateslogsexecutesschedulesprocesses

### **3.2&#x20;**`target_positions`

Menyimpan posisi yang ingin dilamar. Setiap posisi memiliki prioritas tersendiri.

Contoh data:

| ID | Position          | Priority | CV                    |
| -- | ----------------- | -------- | --------------------- |
| 1  | Backend Developer | 1        | backend.pdf           |
| 2  | Golang Developer  | 2        | golang.pdf            |
| 3  | Software Engineer | 3        | software-engineer.pdf |

`priority = 1` berarti posisi paling diminati.

Kolom:

| Column           | Type         | Description         |
| ---------------- | ------------ | ------------------- |
| id               | UUID         | Primary key         |
| name             | VARCHAR(150) | Nama posisi incaran |
| slug             | VARCHAR(180) | Unique identifier   |
| description      | TEXT         | Deskripsi target    |
| priority         | SMALLINT     | Urutan minat        |
| is_active        | BOOLEAN      | Apakah masih dicari |
| keywords         | JSONB        | Keyword tambahan    |
| locations        | JSONB        | Lokasi incaran      |
| employment_types | JSONB        | Jenis pekerjaan     |
| min_salary       | BIGINT       | Gaji minimum        |
| max_salary       | BIGINT       | Gaji maksimum       |
| created_at       | TIMESTAMPTZ  | Created time        |
| updated_at       | TIMESTAMPTZ  | Updated time        |

### **3.3&#x20;**`position_cvs`

Satu posisi dapat memiliki beberapa versi CV, tetapi hanya satu yang menjadi CV aktif untuk proses matching.

| Column            | Type         | Description              |
| ----------------- | ------------ | ------------------------ |
| id                | UUID         | Primary key              |
| position_id       | UUID         | FK target_positions      |
| original_filename | VARCHAR(255) | Nama file asli           |
| stored_filename   | VARCHAR(255) | Nama file di storage     |
| file_path         | TEXT         | Path lokal               |
| mime_type         | VARCHAR(100) | application/pdf          |
| file_size         | BIGINT       | Ukuran file              |
| extracted_text    | TEXT         | Isi CV hasil parsing     |
| parsed_profile    | JSONB        | Hasil ekstraksi AI       |
| is_active         | BOOLEAN      | CV yang dipakai matching |
| version           | INT          | Nomor versi              |
| created_at        | TIMESTAMPTZ  | Upload time              |

Constraint penting:

- Unique `(position_id, version)`.
- Maksimal satu CV aktif per posisi.
- File asli tidak ditimpa ketika upload versi baru.
- CV lama tetap tersedia untuk audit dan membandingkan rekomendasi.

### **3.4&#x20;**`job_sources`

Registry sumber lowongan.

| Column          | Type         | Description             |
| --------------- | ------------ | ----------------------- |
| id              | UUID         | Primary key             |
| name            | VARCHAR(100) | Greenhouse, Lever, dll. |
| source_type     | ENUM         | API, HTML, RSS          |
| base_url        | TEXT         | Base URL                |
| config          | JSONB        | Konfigurasi adapter     |
| is_enabled      | BOOLEAN      | Aktif/nonaktif          |
| rate_limit_ms   | INT          | Jeda minimum request    |
| last_success_at | TIMESTAMPTZ  | Terakhir berhasil       |
| created_at      | TIMESTAMPTZ  | Created time            |

Jangan menyimpan secret/API credential di `config` dalam bentuk plaintext. Simpan di environment atau secret store lokal.

### **3.5&#x20;**`jobs`

Menyimpan satu lowongan yang sudah dinormalisasi. Tidak bergantung pada posisi incaran tertentu.

| Column          | Type         | Description                      |
| --------------- | ------------ | -------------------------------- |
| id              | UUID         | Primary key                      |
| source_id       | UUID         | FK job_sources                   |
| external_id     | VARCHAR(255) | ID di sumber asli                |
| title           | VARCHAR(255) | Nama posisi                      |
| company_name    | VARCHAR(255) | Nama perusahaan                  |
| location        | VARCHAR(255) | Lokasi                           |
| country_code    | VARCHAR(2)   | Negara                           |
| workplace_type  | ENUM         | ONSITE, HYBRID, REMOTE, UNKNOWN  |
| employment_type | VARCHAR(50)  | FULL_TIME, CONTRACT, dll.        |
| description     | TEXT         | Deskripsi lengkap                |
| requirements    | TEXT         | Persyaratan                      |
| salary_min      | BIGINT       | Gaji minimum                     |
| salary_max      | BIGINT       | Gaji maksimum                    |
| salary_currency | VARCHAR(3)   | IDR, USD, dll.                   |
| salary_period   | VARCHAR(20)  | MONTHLY, YEARLY, dll.            |
| application_url | TEXT         | URL asli untuk melamar           |
| published_at    | TIMESTAMPTZ  | Tanggal publikasi                |
| discovered_at   | TIMESTAMPTZ  | Pertama ditemukan                |
| expires_at      | TIMESTAMPTZ  | Tanggal kedaluwarsa              |
| content_hash    | VARCHAR(64)  | Fingerprint konten               |
| status          | ENUM         | ACTIVE, EXPIRED, CLOSED, UNKNOWN |
| raw_data        | JSONB        | Payload sumber                   |
| created_at      | TIMESTAMPTZ  | Created time                     |
| updated_at      | TIMESTAMPTZ  | Updated time                     |

**Perbedaan tanggal yang wajib dipertahankan:**

- `published_at`: tanggal perusahaan memublikasikan lowongan.
- `discovered_at`: tanggal sistem pertama kali menemukan lowongan.
- `updated_at`: tanggal data lowongan terakhir diperbarui.

TUI dapat mengurutkan berdasarkan `published_at DESC`, lalu menggunakan `discovered_at DESC` sebagai fallback. Jangan menganggap lowongan yang baru ditemukan berarti baru dipublikasikan.

Unique constraint:

```
(source_id, external_id)
```

Untuk sumber yang tidak mempunyai external ID, gunakan canonical URL dan fingerprint sebagai mekanisme deduplication tambahan.

### **3.6&#x20;**`job_requirements`

Hasil ekstraksi persyaratan lowongan oleh AI.

| Column                | Type         | Description                                   |
| --------------------- | ------------ | --------------------------------------------- |
| id                    | UUID         | Primary key                                   |
| job_id                | UUID         | FK jobs                                       |
| requirement_type      | ENUM         | SKILL, EXPERIENCE, EDUCATION, LANGUAGE, OTHER |
| name                  | VARCHAR(255) | Contoh: Golang                                |
| description           | TEXT         | Penjelasan                                    |
| is_mandatory          | BOOLEAN      | Wajib atau preferred                          |
| years_required        | NUMERIC      | Pengalaman                                    |
| extraction_confidence | NUMERIC      | Confidence ekstraksi                          |
| created_at            | TIMESTAMPTZ  | Created time                                  |

Unique key dapat berupa `(job_id, requirement_type, normalized_name)` untuk menghindari duplikasi hasil ekstraksi.

### **3.7&#x20;**`job_matches`

Tabel terpenting untuk menghubungkan lowongan dan posisi incaran.

| Column                     | Type         | Description              |
| -------------------------- | ------------ | ------------------------ |
| id                         | UUID         | Primary key              |
| job_id                     | UUID         | FK jobs                  |
| position_id                | UUID         | FK target_positions      |
| cv_id                      | UUID         | FK position_cvs          |
| match_score                | NUMERIC(5,2) | Skor total               |
| skill_score                | NUMERIC(5,2) | Kecocokan skill          |
| experience_score           | NUMERIC(5,2) | Kecocokan pengalaman     |
| responsibility_score       | NUMERIC(5,2) | Kecocokan tanggung jawab |
| location_score             | NUMERIC(5,2) | Kecocokan lokasi         |
| preference_score           | NUMERIC(5,2) | Kecocokan preferensi     |
| mandatory_requirements_met | BOOLEAN      | Persyaratan wajib        |
| missing_requirements       | JSONB        | Kekurangan kandidat      |
| match_explanation          | TEXT         | Alasan kecocokan         |
| analyzed_at                | TIMESTAMPTZ  | Waktu analisis           |
| model_name                 | VARCHAR(100) | Model AI                 |
| analysis_version           | INT          | Versi algoritma          |
| created_at                 | TIMESTAMPTZ  | Created time             |
| updated_at                 | TIMESTAMPTZ  | Updated time             |

Unique constraint:

```
UNIQUE(job_id, position_id)
```

Satu lowongan boleh memiliki tiga record `job_matches` jika cocok dengan ketiga posisi yang dimiliki pengguna.

### **3.8&#x20;**`job_recommendations`

Menyimpan rekomendasi AI yang spesifik untuk kombinasi lowongan, posisi, dan CV.

| Column                   | Type         | Description                      |
| ------------------------ | ------------ | -------------------------------- |
| id                       | UUID         | Primary key                      |
| job_match_id             | UUID         | FK job_matches                   |
| cv_highlights            | JSONB        | Bagian CV yang harus ditonjolkan |
| cv_improvements          | JSONB        | Rekomendasi perbaikan            |
| missing_skills           | JSONB        | Skill yang belum dimiliki        |
| email_subject            | TEXT         | Subjek email                     |
| email_body               | TEXT         | Draft email approach             |
| chat_message             | TEXT         | Draft chat approach              |
| other_approach           | JSONB        | Rekomendasi pendekatan lain      |
| interview_talking_points | JSONB        | Poin pembicaraan                 |
| warnings                 | JSONB        | Catatan dan keterbatasan         |
| generated_at             | TIMESTAMPTZ  | Waktu dibuat                     |
| model_name               | VARCHAR(100) | Model yang digunakan             |
| prompt_version           | VARCHAR(50)  | Versi prompt                     |

Rekomendasi tidak perlu dihasilkan setiap kali TUI dibuka. Generate sekali setelah matching, simpan hasilnya, dan regenerasi hanya jika CV, lowongan, atau prompt version berubah.

### **3.9&#x20;**`job_interactions`

Mencatat status interaksi pengguna terhadap lowongan untuk posisi tertentu.

Inilah yang menjadi sumber status TUI.

| Column                   | Type        | Description               |
| ------------------------ | ----------- | ------------------------- |
| id                       | UUID        | Primary key               |
| job_match_id             | UUID        | FK job_matches, unique    |
| status                   | ENUM        | Status interaksi          |
| first_viewed_at          | TIMESTAMPTZ | Pertama dilihat           |
| recommendation_viewed_at | TIMESTAMPTZ | Rekomendasi dibuka        |
| last_viewed_at           | TIMESTAMPTZ | Terakhir dilihat          |
| applied_at               | TIMESTAMPTZ | Berhasil mengirim lamaran |
| ignored_at               | TIMESTAMPTZ | Ditandai tidak diminati   |
| notes                    | TEXT        | Catatan pengguna          |
| updated_at               | TIMESTAMPTZ | Updated time              |

Status yang saya sarankan:

```
export enum JobInteractionStatus {
  NEW = 'NEW',
  VIEWED = 'VIEWED',
  RECOMMENDATION_VIEWED = 'RECOMMENDATION_VIEWED',
  PREPARING = 'PREPARING',
  READY_TO_APPLY = 'READY_TO_APPLY',
  APPLIED = 'APPLIED',
  IGNORED = 'IGNORED',
}
```

Interpretasinya:

| Status                | Makna                              |
| --------------------- | ---------------------------------- |
| NEW                   | Belum pernah disentuh              |
| VIEWED                | Detail lowongan pernah dibuka      |
| RECOMMENDATION_VIEWED | Saran AI sudah dibaca              |
| PREPARING             | Sedang menyiapkan dokumen/approach |
| READY_TO_APPLY        | Sudah siap melamar                 |
| APPLIED               | Lamaran telah dikirim              |
| IGNORED               | Sengaja tidak dilanjutkan          |

`EXPIRED` bukan status interaksi, melainkan status lowongan. Lowongan bisa expired meskipun sebelumnya sudah dibaca atau dilamar.

### **3.10&#x20;**`interaction_events`

Jangan hanya menyimpan status terakhir. Simpan juga riwayat aktivitas.

| Column         | Type        | Description         |
| -------------- | ----------- | ------------------- |
| id             | UUID        | Primary key         |
| interaction_id | UUID        | FK job_interactions |
| event_type     | ENUM        | Jenis aktivitas     |
| metadata       | JSONB       | Detail event        |
| created_at     | TIMESTAMPTZ | Waktu event         |

Contoh event:

```
JOB_DISCOVERED
JOB_VIEWED
RECOMMENDATION_OPENED
STATUS_CHANGED
APPLICATION_PREPARED
APPLICATION_LINK_OPENED
APPLICATION_CONFIRMED
JOB_IGNORED
```

### **3.11&#x20;**`applications`

Record proses lamaran yang benar-benar dipersiapkan atau dikirim.

| Column          | Type         | Description                   |
| --------------- | ------------ | ----------------------------- |
| id              | UUID         | Primary key                   |
| job_match_id    | UUID         | FK job_matches, unique        |
| status          | ENUM         | Application status            |
| application_url | TEXT         | URL lamaran                   |
| applied_at      | TIMESTAMPTZ  | Waktu dikirim                 |
| contact_email   | VARCHAR(255) | Email perekrut, jika tersedia |
| contact_name    | VARCHAR(255) | Nama kontak                   |
| follow_up_at    | TIMESTAMPTZ  | Jadwal follow-up              |
| notes           | TEXT         | Catatan                       |
| created_at      | TIMESTAMPTZ  | Created time                  |
| updated_at      | TIMESTAMPTZ  | Updated time                  |

Status:

```
export enum ApplicationStatus {
  NOT_STARTED = 'NOT_STARTED',
  PREPARING = 'PREPARING',
  READY = 'READY',
  SUBMITTED = 'SUBMITTED',
  ASSESSMENT = 'ASSESSMENT',
  INTERVIEW = 'INTERVIEW',
  OFFER = 'OFFER',
  REJECTED = 'REJECTED',
  WITHDRAWN = 'WITHDRAWN',
}
```

### **3.12&#x20;**`application_events`

Riwayat status lamaran, misalnya:

```
APPLICATION_CREATED
DOCUMENT_GENERATED
DOCUMENT_APPROVED
APPLICATION_LINK_OPENED
APPLICATION_SUBMITTED
ASSESSMENT_RECEIVED
INTERVIEW_SCHEDULED
APPLICATION_REJECTED
```

Satu hal penting: `APPLICATION_LINK_OPENED` tidak boleh otomatis mengubah status menjadi `SUBMITTED`. Membuka halaman pendaftaran bukan berarti formulir sudah dikirim. Manusia dan asumsi otomatis memang kombinasi yang berbahaya.

### **3.13 Automation tables**

`scraper_runs`:

| Column        | Type        |
| ------------- | ----------- |
| id            | UUID        |
| source_id     | UUID        |
| status        | ENUM        |
| jobs_found    | INT         |
| jobs_inserted | INT         |
| jobs_updated  | INT         |
| error_count   | INT         |
| error_details | JSONB       |
| started_at    | TIMESTAMPTZ |
| finished_at   | TIMESTAMPTZ |

`scheduled_runs`:

| Column         | Type        |
| -------------- | ----------- |
| id             | UUID        |
| task_name      | VARCHAR     |
| scheduled_for  | TIMESTAMPTZ |
| started_at     | TIMESTAMPTZ |
| finished_at    | TIMESTAMPTZ |
| status         | ENUM        |
| result_summary | JSONB       |

`ai_tasks`:

| Column         | Type        |
| -------------- | ----------- |
| id             | UUID        |
| job_match_id   | UUID        |
| task_type      | ENUM        |
| status         | ENUM        |
| model_name     | VARCHAR     |
| prompt_version | VARCHAR     |
| attempts       | INT         |
| error_message  | TEXT        |
| started_at     | TIMESTAMPTZ |
| finished_at    | TIMESTAMPTZ |

## **4. TypeORM entity implementation**

Untuk TypeORM, saya menyarankan menggunakan `Entity` terpisah untuk setiap tabel, enum terpusat, dan migration sebagai sumber kebenaran schema. Hindari `synchronize: true` di production karena perubahan entity dapat mengubah struktur database tanpa kontrol yang cukup.

### **4.1 Enum definitions**

`src/common/enums/job.enums.ts`

```

export enum JobSourceType {
  API = 'API',
  HTML = 'HTML',
  RSS = 'RSS',
  BROWSER = 'BROWSER',
}

export enum WorkplaceType {
  ONSITE = 'ONSITE',
  HYBRID = 'HYBRID',
  REMOTE = 'REMOTE',
  UNKNOWN = 'UNKNOWN',
}

export enum JobStatus {
  ACTIVE = 'ACTIVE',
  EXPIRED = 'EXPIRED',
  CLOSED = 'CLOSED',
  UNKNOWN = 'UNKNOWN',
}

export enum JobInteractionStatus {
  NEW = 'NEW',
  VIEWED = 'VIEWED',
  RECOMMENDATION_VIEWED = 'RECOMMENDATION_VIEWED',
  PREPARING = 'PREPARING',
  READY_TO_APPLY = 'READY_TO_APPLY',
  APPLIED = 'APPLIED',
  IGNORED = 'IGNORED',
}

export enum ApplicationStatus {
  NOT_STARTED = 'NOT_STARTED',
  PREPARING = 'PREPARING',
  READY = 'READY',
  SUBMITTED = 'SUBMITTED',
  ASSESSMENT = 'ASSESSMENT',
  INTERVIEW = 'INTERVIEW',
  OFFER = 'OFFER',
  REJECTED = 'REJECTED',
  WITHDRAWN = 'WITHDRAWN',
}

export enum AIStatus {
  QUEUED = 'QUEUED',
  PROCESSING = 'PROCESSING',
  COMPLETED = 'COMPLETED',
  FAILED = 'FAILED',
}

export enum AITaskType {
  CV_PARSING = 'CV_PARSING',
  JOB_ANALYSIS = 'JOB_ANALYSIS',
  JOB_MATCHING = 'JOB_MATCHING',
  RECOMMENDATION = 'RECOMMENDATION',
  EMBEDDING = 'EMBEDDING',
}

export enum RequirementType {
  SKILL = 'SKILL',
  EXPERIENCE = 'EXPERIENCE',
  EDUCATION = 'EDUCATION',
  LANGUAGE = 'LANGUAGE',
  OTHER = 'OTHER',
}

```

### **4.2 Base entity**

Semua entity dapat menggunakan base class untuk kolom umum.

`src/database/entities/base.entity.ts`

```

import {
  PrimaryGeneratedColumn,
  CreateDateColumn,
  UpdateDateColumn,
} from 'typeorm';

export abstract class BaseEntity {
  @PrimaryGeneratedColumn('uuid')
  id: string;

  @CreateDateColumn({
    type: 'timestamptz',
    default: () => 'CURRENT_TIMESTAMP',
  })
  createdAt: Date;

  @UpdateDateColumn({
    type: 'timestamptz',
    default: () => 'CURRENT_TIMESTAMP',
  })
  updatedAt: Date;
}

```

### **4.3 TargetPosition entity**

```

import {
  Entity,
  Column,
  OneToMany,
  Index,
} from 'typeorm';
import { BaseEntity } from './base.entity';
import { PositionCV } from './position-cv.entity';
import { JobMatch } from './job-match.entity';

@Entity('target_positions')
@Index(['slug'], { unique: true })
@Index(['priority', 'isActive'])
export class TargetPosition extends BaseEntity {
  @Column({ length: 150 })
  name: string;

  @Column({ length: 180 })
  slug: string;

  @Column({ type: 'text', nullable: true })
  description: string | null;

  @Column({ type: 'smallint', default: 1 })
  priority: number;

  @Column({ default: true })
  isActive: boolean;

  @Column({ type: 'jsonb', default: () => "'[]'" })
  keywords: string[];

  @Column({ type: 'jsonb', default: () => "'[]'" })
  locations: string[];

  @Column({ type: 'jsonb', default: () => "'[]'" })
  employmentTypes: string[];

  @Column({ type: 'bigint', nullable: true })
  minSalary: string | null;

  @Column({ type: 'bigint', nullable: true })
  maxSalary: string | null;

  @OneToMany(() => PositionCV, cv => cv.position)
  cvs: PositionCV[];

  @OneToMany(() => JobMatch, match => match.position)
  matches: JobMatch[];
}

```

### **4.4 PositionCV entity**

```

import {
  Entity,
  Column,
  ManyToOne,
  JoinColumn,
  Index,
} from 'typeorm';
import { BaseEntity } from './base.entity';
import { TargetPosition } from './target-position.entity';

@Entity('position_cvs')
@Index(['positionId', 'version'], { unique: true })
export class PositionCV extends BaseEntity {
  @Column({ type: 'uuid' })
  positionId: string;

  @ManyToOne(() => TargetPosition, position => position.cvs, {
    onDelete: 'CASCADE',
  })
  @JoinColumn({ name: 'positionId' })
  position: TargetPosition;

  @Column({ length: 255 })
  originalFilename: string;

  @Column({ length: 255 })
  storedFilename: string;

  @Column({ type: 'text' })
  filePath: string;

  @Column({ length: 100 })
  mimeType: string;

  @Column({ type: 'bigint' })
  fileSize: string;

  @Column({ type: 'text', nullable: true })
  extractedText: string | null;

  @Column({ type: 'jsonb', nullable: true })
  parsedProfile: Record<string, unknown> | null;

  @Column({ default: true })
  isActive: boolean;

  @Column({ type: 'int', default: 1 })
  version: number;
}

```

Untuk menjamin hanya ada satu CV aktif per posisi, tambahkan partial unique index melalui migration PostgreSQL:

```
CREATE UNIQUE INDEX uq_position_active_cv
ON position_cvs(position_id)
WHERE is_active = TRUE;
```

### **4.5 JobSource entity**

```

import { Entity, Column, OneToMany, Index } from 'typeorm';
import { BaseEntity } from './base.entity';
import { Job } from './job.entity';

@Entity('job_sources')
@Index(['name'], { unique: true })
export class JobSource extends BaseEntity {
  @Column({ length: 100 })
  name: string;

  @Column({
    type: 'enum',
    enum: ['API', 'HTML', 'RSS', 'BROWSER'],
  })
  sourceType: string;

  @Column({ type: 'text', nullable: true })
  baseUrl: string | null;

  @Column({ type: 'jsonb', default: () => "'{}'" })
  config: Record<string, unknown>;

  @Column({ default: true })
  isEnabled: boolean;

  @Column({ type: 'int', default: 1000 })
  rateLimitMs: number;

  @Column({ type: 'timestamptz', nullable: true })
  lastSuccessAt: Date | null;

  @OneToMany(() => Job, job => job.source)
  jobs: Job[];
}

```

Pada implementasi final, gunakan enum `JobSourceType` yang telah didefinisikan, bukan array enum inline seperti contoh singkat di atas.

### **4.6 Job entity**

```

import {
  Entity, Column, ManyToOne, OneToMany,
  JoinColumn, Index,
} from 'typeorm';
import { BaseEntity } from './base.entity';
import { JobSource } from './job-source.entity';
import { JobMatch } from './job-match.entity';
import { JobRequirement } from './job-requirement.entity';
import { JobStatus, WorkplaceType } from '../../common/enums/job.enums';

@Entity('jobs')
@Index(['sourceId', 'externalId'], { unique: true })
@Index(['publishedAt'])
@Index(['status', 'publishedAt'])
@Index(['contentHash'])
export class Job extends BaseEntity {
  @Column({ type: 'uuid' })
  sourceId: string;

  @ManyToOne(() => JobSource, source => source.jobs, {
    onDelete: 'RESTRICT',
  })
  @JoinColumn({ name: 'sourceId' })
  source: JobSource;

  @Column({ length: 255, nullable: true })
  externalId: string | null;

  @Column({ length: 255 })
  title: string;

  @Column({ length: 255 })
  companyName: string;

  @Column({ length: 255, nullable: true })
  location: string | null;

  @Column({ length: 2, nullable: true })
  countryCode: string | null;

  @Column({
    type: 'enum',
    enum: WorkplaceType,
    default: WorkplaceType.UNKNOWN,
  })
  workplaceType: WorkplaceType;

  @Column({ length: 50, nullable: true })
  employmentType: string | null;

  @Column({ type: 'text' })
  description: string;

  @Column({ type: 'text', nullable: true })
  requirements: string | null;

  @Column({ type: 'bigint', nullable: true })
  salaryMin: string | null;

  @Column({ type: 'bigint', nullable: true })
  salaryMax: string | null;

  @Column({ length: 3, nullable: true })
  salaryCurrency: string | null;

  @Column({ length: 20, nullable: true })
  salaryPeriod: string | null;

  @Column({ type: 'text' })
  applicationUrl: string;

  @Column({ type: 'timestamptz', nullable: true })
  publishedAt: Date | null;

  @Column({ type: 'timestamptz', default: () => 'CURRENT_TIMESTAMP' })
  discoveredAt: Date;

  @Column({ type: 'timestamptz', nullable: true })
  expiresAt: Date | null;

  @Column({ length: 64, nullable: true })
  contentHash: string | null;

  @Column({
    type: 'enum',
    enum: JobStatus,
    default: JobStatus.ACTIVE,
  })
  status: JobStatus;

  @Column({ type: 'jsonb', default: () => "'{}'" })
  rawData: Record<string, unknown>;

  @OneToMany(() => JobRequirement, req => req.job)
  jobRequirements: JobRequirement[];

  @OneToMany(() => JobMatch, match => match.job)
  matches: JobMatch[];
}

```

### **4.7 JobMatch entity**

```

import {
  Entity, Column, ManyToOne, OneToMany,
  JoinColumn, Index,
} from 'typeorm';
import { BaseEntity } from './base.entity';
import { Job } from './job.entity';
import { TargetPosition } from './target-position.entity';
import { PositionCV } from './position-cv.entity';
import { JobRecommendation } from './job-recommendation.entity';
import { JobInteraction } from './job-interaction.entity';
import { Application } from './application.entity';

@Entity('job_matches')
@Index(['jobId', 'positionId'], { unique: true })
@Index(['positionId', 'matchScore'])
export class JobMatch extends BaseEntity {
  @Column({ type: 'uuid' })
  jobId: string;

  @ManyToOne(() => Job, job => job.matches, {
    onDelete: 'CASCADE',
  })
  @JoinColumn({ name: 'jobId' })
  job: Job;

  @Column({ type: 'uuid' })
  positionId: string;

  @ManyToOne(() => TargetPosition, position => position.matches, {
    onDelete: 'CASCADE',
  })
  @JoinColumn({ name: 'positionId' })
  position: TargetPosition;

  @Column({ type: 'uuid' })
  cvId: string;

  @ManyToOne(() => PositionCV, { onDelete: 'RESTRICT' })
  @JoinColumn({ name: 'cvId' })
  cv: PositionCV;

  @Column({ type: 'numeric', precision: 5, scale: 2 })
  matchScore: string;

  @Column({ type: 'numeric', precision: 5, scale: 2 })
  skillScore: string;

  @Column({ type: 'numeric', precision: 5, scale: 2 })
  experienceScore: string;

  @Column({ type: 'numeric', precision: 5, scale: 2 })
  responsibilityScore: string;

  @Column({ type: 'numeric', precision: 5, scale: 2 })
  locationScore: string;

  @Column({ type: 'numeric', precision: 5, scale: 2 })
  preferenceScore: string;

  @Column({ default: false })
  mandatoryRequirementsMet: boolean;

  @Column({ type: 'jsonb', default: () => "'[]'" })
  missingRequirements: Record<string, unknown>[];

  @Column({ type: 'text', nullable: true })
  matchExplanation: string | null;

  @Column({ type: 'timestamptz', nullable: true })
  analyzedAt: Date | null;

  @Column({ length: 100, nullable: true })
  modelName: string | null;

  @Column({ type: 'int', default: 1 })
  analysisVersion: number;

  @OneToMany(() => JobRecommendation, rec => rec.jobMatch)
  recommendations: JobRecommendation[];

  @OneToMany(() => JobInteraction, interaction => interaction.jobMatch)
  interactions: JobInteraction[];

  @OneToMany(() => Application, app => app.jobMatch)
  applications: Application[];
}

```

### **4.8 Recommendation entity**

```

import { Entity, Column, ManyToOne, JoinColumn, Index } from 'typeorm';
import { BaseEntity } from './base.entity';
import { JobMatch } from './job-match.entity';

@Entity('job_recommendations')
@Index(['jobMatchId', 'generatedAt'])
export class JobRecommendation extends BaseEntity {
  @Column({ type: 'uuid' })
  jobMatchId: string;

  @ManyToOne(() => JobMatch, match => match.recommendations, {
    onDelete: 'CASCADE',
  })
  @JoinColumn({ name: 'jobMatchId' })
  jobMatch: JobMatch;

  @Column({ type: 'jsonb', default: () => "'[]'" })
  cvHighlights: Record<string, unknown>[];

  @Column({ type: 'jsonb', default: () => "'[]'" })
  cvImprovements: Record<string, unknown>[];

  @Column({ type: 'jsonb', default: () => "'[]'" })
  missingSkills: Record<string, unknown>[];

  @Column({ type: 'text', nullable: true })
  emailSubject: string | null;

  @Column({ type: 'text', nullable: true })
  emailBody: string | null;

  @Column({ type: 'text', nullable: true })
  chatMessage: string | null;

  @Column({ type: 'jsonb', default: () => "'{}'" })
  otherApproach: Record<string, unknown>;

  @Column({ type: 'jsonb', default: () => "'[]'" })
  interviewTalkingPoints: string[];

  @Column({ type: 'jsonb', default: () => "'[]'" })
  warnings: string[];

  @Column({ type: 'timestamptz' })
  generatedAt: Date;

  @Column({ length: 100, nullable: true })
  modelName: string | null;

  @Column({ length: 50 })
  promptVersion: string;
}

```

### **4.9 Interaction entity**

```

import {
  Entity, Column, OneToOne,
  ManyToOne, JoinColumn, Index,
} from 'typeorm';
import { BaseEntity } from './base.entity';
import { JobMatch } from './job-match.entity';
import { JobInteractionStatus } from '../../common/enums/job.enums';

@Entity('job_interactions')
@Index(['status', 'updatedAt'])
export class JobInteraction extends BaseEntity {
  @Column({ type: 'uuid', unique: true })
  jobMatchId: string;

  @OneToOne(() => JobMatch, match => match.interactions, {
    onDelete: 'CASCADE',
  })
  @JoinColumn({ name: 'jobMatchId' })
  jobMatch: JobMatch;

  @Column({
    type: 'enum',
    enum: JobInteractionStatus,
    default: JobInteractionStatus.NEW,
  })
  status: JobInteractionStatus;

  @Column({ type: 'timestamptz', nullable: true })
  firstViewedAt: Date | null;

  @Column({ type: 'timestamptz', nullable: true })
  recommendationViewedAt: Date | null;

  @Column({ type: 'timestamptz', nullable: true })
  lastViewedAt: Date | null;

  @Column({ type: 'timestamptz', nullable: true })
  appliedAt: Date | null;

  @Column({ type: 'timestamptz', nullable: true })
  ignoredAt: Date | null;

  @Column({ type: 'text', nullable: true })
  notes: string | null;
}

```

### **4.10 Application entity**

```

import {
  Entity, Column, OneToOne,
  ManyToOne, JoinColumn, Index,
} from 'typeorm';
import { BaseEntity } from './base.entity';
import { JobMatch } from './job-match.entity';
import { ApplicationStatus } from '../../common/enums/job.enums';

@Entity('applications')
@Index(['status', 'updatedAt'])
export class Application extends BaseEntity {
  @Column({ type: 'uuid', unique: true })
  jobMatchId: string;

  @OneToOne(() => JobMatch, match => match.applications, {
    onDelete: 'RESTRICT',
  })
  @JoinColumn({ name: 'jobMatchId' })
  jobMatch: JobMatch;

  @Column({
    type: 'enum',
    enum: ApplicationStatus,
    default: ApplicationStatus.NOT_STARTED,
  })
  status: ApplicationStatus;

  @Column({ type: 'text' })
  applicationUrl: string;

  @Column({ type: 'timestamptz', nullable: true })
  appliedAt: Date | null;

  @Column({ length: 255, nullable: true })
  contactEmail: string | null;

  @Column({ length: 255, nullable: true })
  contactName: string | null;

  @Column({ type: 'timestamptz', nullable: true })
  followUpAt: Date | null;

  @Column({ type: 'text', nullable: true })
  notes: string | null;
}

```

Entity lainnya seperti `JobRequirement`, `InteractionEvent`, `ApplicationEvent`, `ScraperRun`, `ScheduledRun`, dan `AITask` mengikuti pola relasi yang sama. Gunakan UUID FK, `timestamptz`, enum terpusat, dan `jsonb` hanya untuk hasil AI atau metadata yang memang fleksibel.

**Catatan implementasi relasi:** pada kode di atas, properti `OneToMany`/`OneToOne` perlu diselaraskan dengan kardinalitas aktual saat seluruh entity diregistrasikan. Secara khusus, relasi `JobMatch` ke `JobInteraction` dan `Application` harus satu-ke-satu sesuai unique constraint di database.

## **5. Tiga endpoint utama Position & CV Management**

Ini mengikuti permintaanmu: insert posisi sekaligus upload PDF, show semua posisi, dan delete berdasarkan ID.

### **5.1 Insert posisi + upload CV**

```
POST /api/v1/positions/:positionName
Content-Type: multipart/form-data
```

Contoh:

```
POST /api/v1/positions/backend-developer
```

Form data:

| Field           | Type        | Required |
| --------------- | ----------- | -------- |
| file            | PDF         | Yes      |
| priority        | number      | Yes      |
| description     | string      | No       |
| keywords        | JSON string | No       |
| locations       | JSON string | No       |
| employmentTypes | JSON string | No       |
| minSalary       | number      | No       |
| maxSalary       | number      | No       |

Contoh response:

```
{
  "success": true,
  "data": {
    "id": "position-uuid",
    "name": "Backend Developer",
    "slug": "backend-developer",
    "priority": 1,
    "cv": {
      "id": "cv-uuid",
      "filename": "backend-developer.pdf",
      "version": 1,
      "status": "PARSING"
    }
  }
}
```

Perilaku endpoint:

1. Validasi nama posisi dan PDF.
2. Jika posisi belum ada, buat `target_positions`.
3. Jika posisi sudah ada, buat versi CV baru dan jadikan versi tersebut aktif.
4. Simpan file secara lokal.
5. Buat `ai_tasks` untuk ekstraksi CV.
6. Kembalikan ID posisi dan CV.
7. Proses parsing berjalan asynchronous.

Jika prioritas tidak dikirim, backend dapat menempatkan posisi baru di urutan terakhir.

### **5.2 Show seluruh posisi**

```
GET /api/v1/positions
```

Contoh response:

```
{
  "success": true,
  "data": [
    {
      "id": "position-uuid-1",
      "name": "Backend Developer",
      "priority": 1,
      "isActive": true,
      "activeCv": {
        "id": "cv-uuid-1",
        "filename": "backend.pdf",
        "version": 2,
        "parsed": true
      }
    },
    {
      "id": "position-uuid-2",
      "name": "Golang Developer",
      "priority": 2,
      "isActive": true,
      "activeCv": {
        "id": "cv-uuid-2",
        "filename": "golang.pdf",
        "version": 1,
        "parsed": true
      }
    },
    {
      "id": "position-uuid-3",
      "name": "Software Engineer",
      "priority": 3,
      "isActive": true,
      "activeCv": {
        "id": "cv-uuid-3",
        "filename": "software-engineer.pdf",
        "version": 1,
        "parsed": false
      }
    }
  ]
}
```

Urutkan berdasarkan `priority ASC`, bukan tanggal upload.

### **5.3 Delete posisi berdasarkan ID**

```
DELETE /api/v1/positions/:id
```

Response:

```
{
  "success": true,
  "message": "Position deleted successfully"
}
```

Aturan delete:

- Hapus posisi dan seluruh CV yang terhubung jika pengguna memang meminta penghapusan permanen.
- Jangan menghapus job source dan jobs global.
- Untuk menjaga riwayat lamaran, saya lebih menyarankan soft delete posisi menggunakan `deletedAt`.
- Jika posisi sudah mempunyai aplikasi yang dikirim, jangan melakukan cascade delete terhadap riwayat aplikasi.
- File CV yang sudah tidak direferensikan dapat dihapus melalui proses cleanup terpisah.

Saya menyarankan endpoint tambahan untuk kebutuhan operasional meskipun bukan bagian dari tiga endpoint utama:

```
GET    /api/v1/positions/:id
PATCH  /api/v1/positions/:id/priority
GET    /api/v1/positions/:id/cvs
POST   /api/v1/positions/:id/cvs
PATCH  /api/v1/positions/:id/cvs/:cvId/activate
DELETE /api/v1/positions/:id/cvs/:cvId
```

Dengan begitu, upload CV baru tidak harus membuat ulang posisi yang sama.

## **6. Daily TUI feed API**

Ini adalah endpoint yang akan dikonsumsi oleh program TUI di laptop.

TUI tidak perlu memahami proses scraping, AI, atau database. TUI cukup meminta hasil akhir dari backend.

### **6.1 Main endpoint**

```
GET /api/v1/daily-feed
```

Query parameters:

| Parameter  | Type     | Default        | Description         |
| ---------- | -------- | -------------- | ------------------- |
| date       | ISO date | Today          | Tanggal feed        |
| positionId | UUID     | All            | Filter posisi       |
| status     | string   | All            | Filter interaksi    |
| minScore   | number   | 0              | Minimum match score |
| sort       | string   | published_desc | Sorting             |
| page       | number   | 1              | Pagination          |
| limit      | number   | 50             | Jumlah data         |

Contoh:

```
GET /api/v1/daily-feed?date=2026-12-15&sort=published_desc&limit=50
```

### **6.2 Response structure**

```
{
  "success": true,
  "data": {
    "generatedAt": "2026-12-15T07:00:00Z",
    "summary": {
      "totalJobs": 42,
      "new": 25,
      "viewed": 8,
      "recommendationViewed": 5,
      "preparing": 2,
      "applied": 2
    },
    "jobs": [
      {
        "matchId": "match-uuid",
        "jobId": "job-uuid",
        "position": {
          "id": "position-uuid",
          "name": "Backend Developer",
          "priority": 1
        },
        "job": {
          "title": "Backend Engineer",
          "company": "Example Company",
          "location": "Jakarta",
          "workplaceType": "HYBRID",
          "salary": {
            "min": 10000000,
            "max": 15000000,
            "currency": "IDR",
            "period": "MONTHLY"
          },
          "publishedAt": "2026-12-14T10:00:00Z",
          "discoveredAt": "2026-12-15T02:00:00Z",
          "applicationUrl": "https://company.example/apply"
        },
        "match": {
          "score": 92.5,
          "mandatoryRequirementsMet": true,
          "missingRequirements": [],
          "explanation": "Strong backend skill compatibility"
        },
        "interaction": {
          "status": "NEW",
          "firstViewedAt": null,
          "recommendationViewedAt": null,
          "appliedAt": null
        },
        "internalUrl": "http://localhost:3000/jobs/match-uuid"
      }
    ]
  },
  "meta": {
    "page": 1,
    "limit": 50,
    "total": 42,
    "totalPages": 1
  }
}
```

### **6.3 Ranking logic**

Ada dua urutan berbeda yang perlu diperhatikan:

**Pertama: prioritas posisi.**

```
1. Backend Developer
2. Golang Developer
3. Software Engineer
```

**Kedua: urutan lowongan dalam setiap posisi.**

- Lowongan terbaru terlebih dahulu.
- Jika tanggal publikasi sama, urutkan berdasarkan tanggal ditemukan.
- Jika tanggal publikasi tidak tersedia, gunakan `discovered_at`.
- Lowongan expired tidak masuk daftar aktif secara default.

Contoh hasil TUI:

```
===============================================================
                  AI JOB HUNTER
                  15 DECEMBER 2026
===============================================================

POSITION PRIORITY
[1] Backend Developer       CV: backend.pdf
[2] Golang Developer        CV: golang.pdf
[3] Software Engineer       CV: software-engineer.pdf

===============================================================
[PRIORITY 1] BACKEND DEVELOPER
===============================================================

[NEW] [92.5%] Backend Engineer
Company : Example Company
Location: Jakarta (Hybrid)
Salary  : IDR 10-15 Million / Month
Posted  : 14 Dec 2026
Source  : Company Career Page

Apply   : http://localhost:3000/jobs/{matchId}

---------------------------------------------------------------

[RECOMMENDATION VIEWED] [86.0%] Backend Developer
Company : Another Company
Location: Remote
Salary  : Not disclosed
Posted  : 13 Dec 2026

Apply   : http://localhost:3000/jobs/{matchId}

===============================================================
[PRIORITY 2] GOLANG DEVELOPER
===============================================================

[PREPARING] [94.0%] Golang Engineer
Company : Example Tech
Location: Jakarta
Salary  : Not disclosed
Posted  : 15 Dec 2026

Apply   : http://localhost:3000/jobs/{matchId}

===============================================================
SUMMARY
===============================================================
NEW                    : 25
VIEWED                 : 8
RECOMMENDATION VIEWED  : 5
PREPARING              : 2
APPLIED                : 2

===============================================================
```

Ini adalah format data dan konsep tampilan yang nantinya dapat dibangun oleh TUI client. Tidak perlu membuat UI TUI di NestJS.

### **6.4 Query database untuk daily feed**

Contoh query menggunakan QueryBuilder:

```
const query = this.jobMatchRepository
  .createQueryBuilder('match')
  .innerJoinAndSelect('match.job', 'job')
  .innerJoinAndSelect('match.position', 'position')
  .leftJoinAndSelect('match.interactions', 'interaction')
  .where('position.isActive = :active', { active: true })
  .andWhere('job.status = :jobStatus', {
    jobStatus: JobStatus.ACTIVE,
  })
  .orderBy('position.priority', 'ASC')
  .addOrderBy('job.publishedAt', 'DESC', 'NULLS LAST')
  .addOrderBy('job.discoveredAt', 'DESC');

if (positionId) {
  query.andWhere('position.id = :positionId', { positionId });
}

if (minScore !== undefined) {
  query.andWhere('match.matchScore >= :minScore', { minScore });
}

if (status) {
  query.andWhere('interaction.status = :status', { status });
}

const [matches, total] = await query
  .skip((page - 1) * limit)
  .take(limit)
  .getManyAndCount();
```

Catatan: `interactions` sebaiknya didefinisikan sebagai relasi satu-ke-satu pada entity `JobMatch` karena hanya ada satu record interaksi per match. Sesuaikan nama relasinya di kode query.

## **7. Internal job management redirect**

Bagian ini adalah inti konsep yang kamu inginkan.

Lowongan tidak langsung mengarah ke job portal. URL yang ditampilkan pada TUI adalah URL internal milikmu.

Misalnya:

```
http://localhost:3000/jobs/abc123
```

Halaman web internal tersebut nantinya akan mengambil data:

```
GET /api/v1/job-management/:matchId
```

Response:

```
{
  "success": true,
  "data": {
    "position": {
      "name": "Backend Developer",
      "priority": 1,
      "cvFilename": "backend.pdf"
    },
    "job": {
      "title": "Backend Engineer",
      "company": "Example Company",
      "location": "Jakarta",
      "salary": "IDR 10-15 Million",
      "publishedAt": "2026-12-14T10:00:00Z",
      "originalApplicationUrl": "https://company.example/apply"
    },
    "match": {
      "score": 92.5,
      "missingRequirements": [],
      "explanation": "Strong match"
    },
    "recommendation": {
      "cvHighlights": [
        "Highlight Golang backend development experience",
        "Emphasize PostgreSQL database design"
      ],
      "cvImprovements": [
        "Clarify the scope of distributed systems experience"
      ],
      "emailSubject": "Application for Backend Engineer",
      "emailBody": "Dear Recruitment Team, ...",
      "chatMessage": "Hello, I came across your Backend Engineer opening ..."
    },
    "interaction": {
      "status": "RECOMMENDATION_VIEWED"
    }
  }
}
```

### **7.1 Interaction endpoints**

```
GET   /api/v1/job-management/:matchId

POST  /api/v1/job-management/:matchId/view

POST  /api/v1/job-management/:matchId/recommendation-viewed

PATCH /api/v1/job-management/:matchId/status

POST  /api/v1/job-management/:matchId/continue-applying

POST  /api/v1/job-management/:matchId/confirm-applied

POST  /api/v1/job-management/:matchId/ignore
```

### **7.2 Tombol Lanjut Melamar**

Endpoint:

```
POST /api/v1/job-management/:matchId/continue-applying
```

Proses backend:

1. Validasi bahwa lowongan masih aktif.
2. Pastikan job match dan posisi masih valid.
3. Buat atau ambil record `applications`.
4. Ubah interaction menjadi `READY_TO_APPLY` jika sebelumnya masih `NEW`, `VIEWED`, atau `RECOMMENDATION_VIEWED`.
5. Catat event `APPLICATION_LINK_OPENED`.
6. Kembalikan URL redirect yang sudah diverifikasi berasal dari record job.

Response:

```
{
  "success": true,
  "data": {
    "applicationId": "application-uuid",
    "status": "PREPARING",
    "redirectUrl": "https://company.example/apply"
  }
}
```

Frontend nantinya membuka `redirectUrl`.

**Penting:** membuka link tidak otomatis berarti lamaran terkirim. Setelah pengguna selesai mengirim formulir di situs perusahaan, pengguna harus menekan konfirmasi atau mengubah status melalui halaman management.

Jangan membuat endpoint redirect menerima URL bebas dari request. Itu bisa menjadi open redirect vulnerability. Backend harus mengambil URL dari tabel `jobs` dan memvalidasi skemanya hanya `https` (atau `http` untuk lingkungan development yang benar-benar diperlukan).

## **8. Scheduler dan background worker**

Scheduler bertugas menjalankan seluruh pipeline harian, bukan menjalankan scraper dan AI secara langsung dalam satu proses blocking.

### **8.1 Daily workflow**

\#chatgpt-mermaid-\_r_398\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica,Apple Color Emoji,Arial,sans-serif,Segoe UI Emoji,Segoe UI Symbol;font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_398\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_398\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_398\_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-\_r_398\_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_398\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_398\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_398\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_398\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_398\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_398\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_398\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_398\_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_398\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica,Apple Color Emoji,Arial,sans-serif,Segoe UI Emoji,Segoe UI Symbol;font-size:16px;}#chatgpt-mermaid-\_r_398\_ p{margin:0;}#chatgpt-mermaid-\_r_398\_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica,Apple Color Emoji,Arial,sans-serif,Segoe UI Emoji,Segoe UI Symbol;color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_398\_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_398\_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_398\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_398\_ .label text,#chatgpt-mermaid-\_r_398\_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_398\_ .node rect,#chatgpt-mermaid-\_r_398\_ .node circle,#chatgpt-mermaid-\_r_398\_ .node ellipse,#chatgpt-mermaid-\_r_398\_ .node polygon,#chatgpt-mermaid-\_r_398\_ .node path{fill:rgb(51, 24, 37);stroke:rgb(171, 79, 122);stroke-width:1px;}#chatgpt-mermaid-\_r_398\_ .rough-node .label text,#chatgpt-mermaid-\_r_398\_ .node .label text,#chatgpt-mermaid-\_r_398\_ .image-shape .label,#chatgpt-mermaid-\_r_398\_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-\_r_398\_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-\_r_398\_ .rough-node .label,#chatgpt-mermaid-\_r_398\_ .node .label,#chatgpt-mermaid-\_r_398\_ .image-shape .label,#chatgpt-mermaid-\_r_398\_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-\_r_398\_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_398\_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_398\_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_398\_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-\_r_398\_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-\_r_398\_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-\_r_398\_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_398\_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_398\_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-\_r_398\_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-\_r_398\_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_398\_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_398\_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica,Apple Color Emoji,Arial,sans-serif,Segoe UI Emoji,Segoe UI Symbol;font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-\_r_398\_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_398\_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-\_r_398\_ .icon-shape,#chatgpt-mermaid-\_r_398\_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-\_r_398\_ .icon-shape p,#chatgpt-mermaid-\_r_398\_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-\_r_398\_ .icon-shape .label rect,#chatgpt-mermaid-\_r_398\_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_398\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_398\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_398\_ .node .neo-node{stroke:rgb(171, 79, 122);}#chatgpt-mermaid-\_r_398\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_398\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_398\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_398\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_398\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_398\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_398\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_398\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_398\_ [data-look="neo"].node .neo-line path{stroke:rgb(171, 79, 122);filter:none;}#chatgpt-mermaid-\_r_398\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_398\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_398\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_398\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_398\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_398\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_398\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_398\_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(255, 186, 218);}#chatgpt-mermaid-\_r_398\_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(255, 186, 218);}#chatgpt-mermaid-\_r_398\_ .node tspan[font-weight="normal"],#chatgpt-mermaid-\_r_398\_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-\_r_398\_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(41, 16, 28);stroke:rgb(95, 53, 72);stroke-width:1px;}#chatgpt-mermaid-\_r_398\_ .node rect,#chatgpt-mermaid-\_r_398\_ .node circle,#chatgpt-mermaid-\_r_398\_ .node ellipse,#chatgpt-mermaid-\_r_398\_ .node polygon,#chatgpt-mermaid-\_r_398\_ .node path{fill:rgb(77, 31, 52);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_398\_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-\_r_398\_ .mermaid-decision .label-container{fill:rgb(41, 16, 28);stroke:rgb(95, 53, 72);stroke-dasharray:2px,2px;}#chatgpt-mermaid-\_r_398\_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-\_r_398\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_398\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica,Apple Color Emoji,Arial,sans-serif,Segoe UI Emoji,Segoe UI Symbol;}Daily SchedulerCreate Scheduled RunEnqueue Scraper JobsFetch Job SourcesNormalize and DeduplicatePersist JobsLoad Active Positions and CVsCreate or Update JobMatchesEnqueue AI AnalysisExtract RequirementsCalculate Match ScoresGenerate RecommendationsCreate Interaction if MissingBuild Daily FeedMark Run CompletedTUI Fetches Feed

### **8.2 Scheduler configuration**

Contoh:

```
import { Injectable } from '@nestjs/common';
import { Cron } from '@nestjs/schedule';
import { JobDiscoveryService } from './job-discovery.service';

@Injectable()
export class DailyJobScheduler {
  constructor(
    private readonly discoveryService: JobDiscoveryService,
  ) {}

  @Cron('0 7 * * *', {
    name: 'daily-job-discovery',
    timeZone: 'Asia/Jakarta',
  })
  async executeDailyDiscovery() {
    await this.discoveryService.enqueueDailyDiscovery();
  }
}
```

Jadwal pukul 07.00 WIB adalah contoh. Proses aktual berjalan di BullMQ worker.

### **8.3 Queue design**

| Queue                | Job                        |
| -------------------- | -------------------------- |
| `job-discovery`      | Memulai scraping           |
| `source-fetch`       | Mengambil lowongan         |
| `job-normalization`  | Normalisasi data           |
| `job-deduplication`  | Mengidentifikasi duplikasi |
| `job-analysis`       | Ekstraksi requirement      |
| `job-matching`       | Matching posisi dan CV     |
| `job-recommendation` | Membuat saran AI           |
| `daily-feed`         | Menyiapkan ringkasan       |
| `application-events` | Mencatat aktivitas         |

Gunakan concurrency rendah untuk queue AI agar laptop tidak kehabisan RAM. Scraping dan AI juga harus memiliki queue terpisah agar inference model yang berat tidak menghentikan proses pengambilan data.

### **8.4 Aturan idempotency**

Satu kali scheduler berjalan tidak boleh membuat lowongan atau rekomendasi duplikat.

Gunakan:

```
Job identity:
source_id + external_id

Match identity:
job_id + position_id

Recommendation identity:
job_match_id + prompt_version + analysis_version

Interaction identity:
job_match_id

Application identity:
job_match_id
```

Jika job yang sama ditemukan lagi, update informasi yang relevan tanpa mereset status interaksi pengguna.

Contohnya, lowongan yang sudah `RECOMMENDATION_VIEWED` tetap harus `RECOMMENDATION_VIEWED` setelah scraper berjalan lagi.

## **9. Modul AI dan rekomendasi**

Saya menyarankan AI tidak dipanggil hanya ketika pengguna membuka halaman web. Sebagian besar analisis harus disiapkan oleh background worker sehingga TUI dan web management bisa membaca hasil yang sudah tersedia.

### **AI processing stages**

| Stage                 | Input                  | Output                       |
| --------------------- | ---------------------- | ---------------------------- |
| CV parsing            | PDF CV                 | Structured candidate profile |
| Job parsing           | Job description        | Structured requirements      |
| Skill normalization   | Candidate + job skills | Normalized skills            |
| Matching              | CV + requirements      | Match score                  |
| CV recommendation     | CV + job               | CV improvements              |
| Email generation      | Job + profile          | Email draft                  |
| Chat generation       | Job + profile          | Chat draft                   |
| Interview preparation | Job + profile          | Talking points               |

### **AI prompt rules**

AI harus memiliki batasan berikut:

1. Tidak boleh menambahkan pengalaman yang tidak ada pada CV.
2. Tidak boleh menyebut skill sebagai dikuasai jika hanya muncul dalam job description.
3. Setiap rekomendasi CV harus mempunyai referensi ke bagian CV.
4. Bedakan required skills dengan preferred skills.
5. Tandai informasi gaji dan persyaratan yang tidak ditemukan sebagai unknown.
6. Simpan versi prompt dan model yang digunakan.
7. Simpan rekomendasi secara terpisah dari CV asli.

Contoh struktur hasil rekomendasi:

```
{
  "highlights": [
    {
      "cvSection": "experience",
      "evidence": "Developed REST APIs using Golang",
      "recommendation": "Place this experience near the top",
      "reason": "Directly relevant to the job requirement"
    }
  ],
  "improvements": [
    {
      "cvSection": "project",
      "recommendation": "Clarify database design responsibilities",
      "reason": "The job emphasizes database architecture",
      "requiresUserConfirmation": true
    }
  ],
  "missingRequirements": [
    {
      "name": "Kubernetes",
      "type": "SKILL",
      "severity": "PREFERRED",
      "candidateEvidenceFound": false
    }
  ]
}
```

## **10. Rekomendasi indeks database**

Karena TUI akan membaca data secara rutin, query feed harus efisien.

Tambahkan migration berikut:

```
CREATE INDEX idx_positions_priority
ON target_positions(priority ASC)
WHERE is_active = TRUE;

CREATE INDEX idx_jobs_active_published
ON jobs(published_at DESC NULLS LAST, discovered_at DESC)
WHERE status = 'ACTIVE';

CREATE INDEX idx_matches_position_score
ON job_matches(position_id, match_score DESC);

CREATE INDEX idx_matches_job_position
ON job_matches(job_id, position_id);

CREATE INDEX idx_interactions_status
ON job_interactions(status, updated_at DESC);

CREATE INDEX idx_applications_status
ON applications(status, updated_at DESC);

CREATE INDEX idx_scraper_runs_source_date
ON scraper_runs(source_id, started_at DESC);
```

Untuk full-text search:

```
ALTER TABLE jobs
ADD COLUMN search_vector tsvector
GENERATED ALWAYS AS (
  to_tsvector(
    'simple',
    coalesce(title, '') || ' ' ||
    coalesce(company_name, '') || ' ' ||
    coalesce(location, '') || ' ' ||
    coalesce(description, '')
  )
) STORED;

CREATE INDEX idx_jobs_search_vector
ON jobs USING GIN(search_vector);
```

Untuk PostgreSQL, gunakan migration TypeORM. Jangan membuat index yang sama berulang kali di entity decorator dan migration tanpa memastikan konsistensinya.

## **11. API backend final map**

Berikut peta endpoint keseluruhan yang akan menjadi kontrak backend untuk TUI dan web management.

| Module       | Method | Endpoint                                                |
| ------------ | ------ | ------------------------------------------------------- |
| Positions    | POST   | `/api/v1/positions/:positionName`                       |
| Positions    | GET    | `/api/v1/positions`                                     |
| Positions    | DELETE | `/api/v1/positions/:id`                                 |
| Positions    | PATCH  | `/api/v1/positions/:id/priority`                        |
| CV           | GET    | `/api/v1/positions/:id/cvs`                             |
| CV           | POST   | `/api/v1/positions/:id/cvs`                             |
| CV           | PATCH  | `/api/v1/positions/:id/cvs/:cvId/activate`              |
| Jobs         | GET    | `/api/v1/jobs`                                          |
| Jobs         | GET    | `/api/v1/jobs/:id`                                      |
| Jobs         | GET    | `/api/v1/jobs/recommended`                              |
| Feed         | GET    | `/api/v1/daily-feed`                                    |
| Management   | GET    | `/api/v1/job-management/:matchId`                       |
| Management   | POST   | `/api/v1/job-management/:matchId/view`                  |
| Management   | POST   | `/api/v1/job-management/:matchId/recommendation-viewed` |
| Management   | PATCH  | `/api/v1/job-management/:matchId/status`                |
| Management   | POST   | `/api/v1/job-management/:matchId/continue-applying`     |
| Management   | POST   | `/api/v1/job-management/:matchId/confirm-applied`       |
| Management   | POST   | `/api/v1/job-management/:matchId/ignore`                |
| Applications | GET    | `/api/v1/applications`                                  |
| Applications | GET    | `/api/v1/applications/:id`                              |
| Applications | PATCH  | `/api/v1/applications/:id/status`                       |
| Scraper      | GET    | `/api/v1/scraper/runs`                                  |
| Scraper      | POST   | `/api/v1/scraper/run`                                   |
| Scraper      | GET    | `/api/v1/scraper/health`                                |
| AI           | GET    | `/api/v1/ai/health`                                     |
| AI           | GET    | `/api/v1/ai/tasks/:id`                                  |
| AI           | POST   | `/api/v1/ai/reanalyze/:matchId`                         |
| System       | GET    | `/api/v1/health`                                        |

## **12. Roadmap implementasi backend**

Urutan implementasi yang paling masuk akal:

1. **Phase 1: Database & Position Management**
   - Setup NestJS, TypeORM, PostgreSQL.
   - Buat migration dan entity.
   - Implementasi tiga endpoint posisi.
   - Upload, validasi, penyimpanan, dan versioning CV.
   - PDF text extraction.

   Fondasi wajib
2. **Phase 2: Job Source & Scraper**
   - Source adapter interface.
   - Greenhouse, Lever, dan Ashby.
   - Normalization.
   - Deduplication.
   - Scraper run history.
   - BullMQ workers.

   Fondasi wajib
3. **Phase 3: AI & Matching Engine**
   - Ollama integration.
   - CV structured extraction.
   - Job description analysis.
   - Requirement extraction.
   - Position matching.
   - Deterministic scoring.

   Core intelligence
4. **Phase 4: Recommendation Engine**
   - CV highlight recommendations.
   - CV improvement suggestions.
   - Email approach generator.
   - Chat approach generator.
   - Recommendation versioning.

   Core intelligence
5. **Phase 5: Interaction & Application Management**
   - Interaction states.
   - Event history.
   - Internal job detail endpoint.
   - Continue applying redirect.
   - Application confirmation.

   Core workflow
6. **Phase 6: Daily Feed & Scheduler**
   - Daily scheduler.
   - Feed generation.
   - Priority-based ordering.
   - Pagination and filtering.
   - TUI-friendly response.
   - Recovery jika scheduler gagal.

   Backend siap dipakai client

## **13. Keputusan teknis final yang harus dipertahankan**

Ada beberapa hal yang menurut saya tidak boleh dikompromikan ketika mulai coding:

1. **Satu job bisa terhubung dengan banyak posisi.** Jangan duplikasi row job untuk setiap CV.
2. **Status interaksi melekat pada&#x20;**`job_match_id`**.** Dengan demikian, status lamaran untuk Backend Developer tidak mengubah status Golang Developer.
3. **Priority position menjadi sorting utama TUI.** Setelah itu, sorting lowongan berdasarkan tanggal publikasi terbaru.
4. **CV memiliki versioning.** Upload ulang tidak menghapus CV lama.
5. **Rekomendasi AI disimpan di database.** Jangan menjalankan inference setiap kali halaman dibuka.
6. **Job URL asli hanya dipakai oleh internal redirect handler.** TUI dan web management menggunakan URL internal.
7. **Klik Lanjut Melamar tidak sama dengan sudah melamar.** Status `APPLIED` hanya diberikan setelah konfirmasi pengguna.
8. **Semua scheduler dan worker harus idempotent.** Tidak boleh mereset status pengguna atau menggandakan data setiap hari.
9. **Semua data pribadi disimpan lokal.** API tidak membutuhkan layanan AI cloud.
10. **Scraper mengikuti aturan akses masing-masing website.** Tidak mengakali login, CAPTCHA, atau pembatasan akses.

**Rekomendasi saya:** implementasikan Phase 1 sampai Phase 3 lebih dahulu. Setelah tiga fase itu selesai, kamu sudah mempunyai sistem yang bisa menyimpan tiga posisi beserta tiga CV, mengambil lowongan otomatis, dan mengetahui lowongan mana yang cocok untuk masing-masing CV. Phase 4 sampai Phase 6 tinggal melengkapi pengalaman workflow yang kamu inginkan.

Dengan desain ini, TUI nantinya hanya menjadi client terminal yang membaca `/daily-feed`, sedangkan web management hanya menjadi client yang membaca dan mengubah status melalui `/job-management`. Backend tetap menjadi satu sumber kebenaran untuk seluruh proses.
