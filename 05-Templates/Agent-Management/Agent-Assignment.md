---
title: Agent Assignment
document_id: TPL-012
template_id: TPL-012
document_type: template
category: agent-management
version: "1.0.0"
status: approved
owner: owner
author: hermes-default
reviewer: owner
approved_by: owner
approved_at: 2026-11-27T13:06:00+07:00
created_at: 2026-11-26
updated_at: 2026-11-27
tags: ['ai-office', 'templates', 'agents', 'assignment']
---

# Agent Assignment

## 1. Purpose

Agent Assignment mendokumentasikan **penugasan pekerjaan** kepada agent tanpa memberikan kewenangan tambahan secara otomatis.

Mengikuti GOV-005 dan GOV-006.

- **Task assignment ≠ delegation.** Assignment mencatat penugasan; delegasi memerlukan Delegation Record terpisah bila authority diperlukan.
- **Proposed assignment ≠ authorized assignment ≠ actual completion.**
- Penugasan hanya dapat dijalankan dalam batas authority dan runtime permission yang **benar-benar berlaku**.
- Operational task SSOT adalah **Hermes Kanban** setelah integrasi diverifikasi (GOV-002 pada preparation baseline — **Pending Verification**). Jangan mengklaim Kanban sudah operational.
- GOV-008 **belum** menetapkan namespace ID khusus assignment; **jangan** mengalokasikan identifier baru untuk instance assignment.
- **AM-C10:** Target path per AD-03 (bagian 3).

### AM-C07 — Assignment Authority and Execution Scope

Setiap instance wajib mendokumentasikan secara eksplisit:

| Elemen | Apa yang dicatat |
|--------|------------------|
| Pihak penugas aktual | Siapa yang memberikan penugasan |
| Dasar kewenangan penugas | Otoritas organisasi yang **benar-benar berlaku** pada penugas |
| Agent yang ditugaskan | Identitas agent penerima penugasan |
| Referensi delegasi dan approval | Record delegasi atau approval yang applicable, bila ada |
| Tujuan dan deliverable yang diharapkan | Objektif pekerjaan dan keluaran yang diminta |
| Ruang lingkup tindakan dan resource | Tindakan dan resource yang **diotorisasi** — bukan asumsi dari role |
| Kendala dan larangan | Batasan eksplisit serta tindakan yang dilarang |
| Persyaratan approval tambahan | Approval lain yang masih diperlukan sebelum atau selama eksekusi |
| Prasyarat runtime | Kondisi teknis yang harus terpenuhi sebelum eksekusi (profil, skill, akses, verifikasi GOV-002) |
| Ketergantungan | Pekerjaan, dokumen, atau keputusan lain yang menjadi prasyarat |
| Penerimaan dan eskalasi | Siapa menerima hasil; ke mana eskalasi bila authority atau prasyarat tidak memadai |

Aturan wajib:

- **Assignment tidak otomatis menciptakan authority.**
- **Assignment tidak otomatis mengonfigurasi runtime permission.**
- Agent yang ditugaskan hanya boleh mengeksekusi dalam **authority yang valid dan applicable** serta **prasyarat runtime yang terverifikasi**.
- Authority yang hilang atau tidak memadai **wajib** memicu penghentian pekerjaan dan eskalasi — bukan eksekusi lanjutan atas asumsi.

### Batasan governance (berlaku untuk master dan instance)

Pernyataan mengenai capability status, setup actor, registry availability, dan implementation readiness yang menggambarkan Phase 3 preparation baseline merupakan konteks historis, bukan permanent governance requirement. Verifikasi keadaan aktual terhadap GOV-002, applicable governance, dan evidence terkini sebelum mengandalkannya. Perubahan keadaan teknis tidak dengan sendirinya mengubah organizational authority atau governance yang berlaku.

- **AM-C12:** Klaim status kapabilitas mengikuti klasifikasi authoritative pada [[03-Hermes/Governance/Information-Architecture|Information Architecture]] (GOV-002) — **Operational**, **Available**, **Pending Verification**, atau **Planned** sebagai klasifikasi terpisah. **Jangan** menyamakan **Planned** dengan **Pending Verification**. Jangan memperkenalkan status kapabilitas baru di luar klasifikasi GOV-002. **Hermes Kanban Integration** pada GOV-002 di preparation baseline berstatus **Pending Verification**, sedangkan **Multi-Agent Coordination** berstatus **Planned** — verifikasi operational **wajib** sebelum mengandalkan Kanban atau koordinasi multi-agent sebagai dasar penugasan atau pelacakan task. Jangan mengimplikasikan enforcement otomatis atas organizational assignment authority.
- Organizational Owner tetap strategic authority.
- **Admin Agent activation:** verifikasi actual operational state pada [[03-Hermes/Governance/Information-Architecture|Information Architecture]] (GOV-002); jangan menyamakan status Planned dengan operational.
- **Hermes Kanban integration, individual agent memory isolation, runtime access enforcement:** verifikasi actual status pada GOV-002 — jangan mengklaim operational tanpa evidence.
- Pada Phase 3 preparation baseline, Hermes default menjalankan fungsi setup berdasarkan otorisasi yang berlaku. Verifikasi setup actor, authorized executor, dan resource access terhadap GOV-005, GOV-006, serta applicable authorization sebelum tindakan dilakukan. Kewenangan setup tidak otomatis bersifat permanen atau berpindah kepada future agent roles.
- Target role matrix di policy **bukan** active delegation.
- Assignment **tidak** otomatis memberikan delegasi.
- Delegasi **tidak** otomatis memberikan technical permission runtime.
- Approval **tidak** otomatis memberikan execution authority.
- Dokumentasi **tidak** otomatis mengubah runtime.
- Entri registry **tidak** otomatis berarti aktivasi agent.
- Supporting evidence **tidak** membuktikan autentikasi identitas independen.

### Pembatasan identitas dan instance

- Master `TPL` dipertahankan. Blueprint `null` = placeholder draft, bukan izin official instance `document_id` null.
- `document_id` = entity ID **belum** active policy (AD-04). Path identity entity operasional **belum** active policy (AD-05).
- Official instance ditunda hingga identity + infrastructure prerequisites terselesaikan.


## 2. Usage Instructions

1. Baca master sesuai **Gate 1 — Master Template** pada bagian 7.
2. Ekstrak **Generated Metadata blueprint** (bagian 4), **Required Sections** (bagian 5), dan **applicable optional sections** (bagian 6) yang memang relevan. **Jangan** menyalin seluruh isi master ke instance.
3. Isi metadata dan konten instance dari **fakta aktual** — jangan membawa frontmatter master, approval master, Usage Instructions, atau Validation Checklist internal.
4. Isi `author` dengan **pembuat aktual instance**, `source_template_id` dengan **ID master yang benar-benar digunakan**, `source_template_version` dengan **versi master yang benar-benar digunakan**, serta `created_at` dan `updated_at` dengan **tanggal aktual** (GOV-008).
5. **AM-C11:** `reviewer` setelah review assignment sah; bukan otomatis approver. `approved_by`/`approved_at` hanya actual document approval instance. Instance tidak mewarisi approval master (GOV-004, GOV-005).
6. **AM-C09:** Untuk pekerjaan non-project, gunakan `project_id: null`. `project_id` hanya terisi dengan identitas proyek yang **benar-benar terdaftar**. `task_reference` hanya merujuk identitas task native yang **aktual** pada sistem sumber.
7. Validasi instance terhadap **Gate 2 — Generated Document** pada bagian 7, lalu simpan pada Target SSOT.

**Jangan** mengubah master ini saat menghasilkan instance. **Jangan** mewariskan approval, author, identifier, atau timestamp master ke instance.


## 3. Target SSOT

**Owner-approved (AD-03, AD-07) — not implemented at Phase 3 preparation baseline; verify actual implementation before official use:** `03-Hermes/Agent-Registry/{Agent-ID}/Assignments/`. Selective documentation. Kanban = target task SSOT setelah verifikasi (GOV-002). Project docs = references only. Assignment namespace belum ditetapkan; AD-05 proposed.

Supporting organizational assignment records **bukan** live task management system duplikat; Kanban tetap SSOT task live bila dan hanya bila operational terverifikasi.

## 4. Generated Metadata

Blueprint — **bukan** metadata dokumen siap publikasi. `document_id` instance mengikuti GOV-008, bukan namespace `TPL`. **Jangan** memasukkan identitas, approval, author, atau timestamp master sebagai nilai aktual instance.

```yaml
title: null
document_id: null
document_type: agent_assignment
category: agent-management
version: "0.1.0"
status: draft
owner: null
author: null
reviewer: null
approved_by: null
approved_at: null
created_at: null
updated_at: null
tags: []
source_template_id: null
source_template_version: null
# --- konteks assignment ---
agent_id: null
project_id: null
task_reference: null
assigned_by: null
assignment_status: null
delegation_references: []
approval_references: []
assigned_at: null
due_at: null
```

### AM-C09 — Project and Native Task Identity

| Field | Aturan |
|-------|--------|
| `project_id` | `null` untuk penugasan non-project. Bila berlaku proyek, hanya identitas proyek yang **terdaftar aktual** — jangan mengalokasikan atau menebak ID. |
| `task_reference` | Hanya identitas task **native aktual** dari sistem sumber (mis. Kanban) bila tersedia dan terverifikasi. |

Aturan tambahan:

- Template ini **tidak** mengalokasikan, menebak, atau membuat identifier baru.
- Bila integrasi Kanban tidak tersedia atau belum diverifikasi operational (GOV-002 pada preparation baseline — **Pending Verification**), **jangan** memalsukan task reference; catat keterbatasan secara transparan pada instance.
- Referensi **unknown**, **unavailable**, atau **not-applicable** diperlakukan sesuai governance yang berlaku — dengan penjelasan eksplisit, bukan placeholder palsu.

## 5. Required Sections

1. **Assignment Summary**
2. **Assigned Agent and Assigning Authority**
3. **Objective**
4. **Task Scope**
5. **Out of Scope**
6. **Input References**
7. **Deliverables**
8. **Acceptance Criteria**
9. **Dependencies and Constraints**
10. **Required Authority and Delegation**
11. **Reporting and Escalation**
12. **Execution Outcomes and Completion Evidence**

### AM-C08 — Execution outcome guidance (required prose)

Label outcome berikut bersifat **deskriptif** untuk dokumentasi instance — **bukan** enum lifecycle baru. Batas document lifecycle (GOV-004) tetap berlaku pada field `status` dokumen; `assignment_status` pada konteks operasional terpisah dari lifecycle dokumen.

**Pemisahan dimensi wajib (AM-C08):**

- **Assignment completion** — penugasan dicapai atau ditutup menurut konteks penugasan.
- **Reported execution outcome** — apa yang dilaporkan pelaksana atau sistem pelaporan.
- **Verified execution outcome** — hasil yang diverifikasi terpisah dengan evidence.
- **Deliverable acceptance** — keputusan penerimaan deliverable oleh pihak berwenang.
- **Publication** — publikasi ke SSOT yang berlaku, bila applicable.

**Completion tidak otomatis berarti acceptance.** Acceptance memerlukan keputusan atau verifikasi tersendiri sesuai kewenangan.

Untuk dokumentasi eksekusi lengkap, gunakan [[05-Templates/Agent-Management/Agent-Execution-Report|Agent Execution Report]] (TPL-015); **jangan** menduplikasi seluruh isi laporan eksekusi pada assignment.

| Outcome (deskriptif) | Panduan dokumentasi |
|----------------------|---------------------|
| **Completed** | Deliverable aktual yang selesai; bukti penyelesaian; bedakan dari acceptance bila belum terjadi. |
| **Partially completed** | Bagian yang selesai; sisa pekerjaan; hasil parsial dan evidence-nya. |
| **Blocked** | Pemblokir; pekerjaan yang terdampak; ketergantungan; resolusi yang diperlukan. |
| **Failed** | Bukti kegagalan; dampak; persyaratan recovery; eskalasi bila applicable. |
| **Cancelled** | Alasan; keputusan pembatalan yang diotorisasi; penanganan pekerjaan yang belum selesai. |
| **Reassigned** | Reassignment yang diotorisasi; referensi penugasan pengganti; bukti handover. |
| **Escalated** | Alasan; isu yang belum terselesaikan; penerima eskalasi; tindakan yang masih pending. |

## 6. Optional Sections

- **Related Assignments**
- **Follow-up Actions**

## 7. Validation Checklist

Manual sebelum publikasi instance. Pemeriksaan ad-hoc — **bukan** automated governance validation.

### Gate 1 — Master Template

- [ ] Master `approved` → penggunaan resmi.
- [ ] Penggunaan master mengikuti status lifecycle aktual:
  master `draft` hanya untuk review atau simulasi terotorisasi;
  penggunaan resmi memerlukan master `approved` yang berlaku
  serta pemenuhan seluruh applicable governance prerequisites.
- [ ] Master `archived` → hanya referensi historis, bukan penggunaan resmi baru.

### Gate 2 — Generated Document

Nilai `null`, koleksi kosong, conditional section, atau pencatatan limitation pada draft tidak menghapus requirement identitas, reference, evidence, metadata, maupun authorization yang diwajibkan governance pada tahap penggunaan yang berlaku.

Apabila mandatory requirement belum terpenuhi, jangan memalsukan nilai atau menganggap limitation sebagai pengganti pemenuhan requirement. Tunda lifecycle transition, official use, atau dependent action yang mensyaratkan requirement tersebut sampai prasyarat yang berlaku terpenuhi.

Ketentuan ini tidak menjadikan seluruh optional fields mandatory, tidak menetapkan namespace atau skema referensi baru, dan tidak menggantikan keputusan authorized approver.

- [ ] `draft` — boleh belum lengkap, dengan penjelasan pada bagian yang belum terisi.
- [ ] `in_review` — memenuhi persyaratan review.
- [ ] `pending_approval` — memenuhi persyaratan pengajuan keputusan.
- [ ] `approved` — metadata lengkap dan approval sah sesuai kewenangan.
- [ ] `archived` — pengarsipan terotorisasi.

### Provenance dan metadata

- [ ] `author` = pembuat aktual instance.
- [ ] `created_at` dan `updated_at` = tanggal aktual (Asia/Jakarta; GOV-008).
- [ ] `source_template_id` = ID master yang benar-benar digunakan.
- [ ] `source_template_version` = versi master yang benar-benar digunakan.
- [ ] Approval metadata hanya terisi atas keputusan sah.
- [ ] Field entity/operational tidak tertukar dengan `status` dokumen (GOV-004).
- [ ] Tidak ada kredensial atau raw secret.
- [ ] Mandatory identity, references, evidence, dan authorization requirements telah terpenuhi untuk lifecycle transition atau penggunaan resmi yang dimaksud; draft placeholders dan documented limitations tidak diperlakukan sebagai pengganti requirement tersebut.


### Assignment checks

- [ ] **AM-C07:** Pihak penugas, dasar authority, agent, referensi delegasi/approval, scope, kendala, prasyarat runtime, dan tanggung jawab acceptance/escalation terdokumentasi.
- [ ] **AM-C08:** Outcome dan exceptions terdokumentasi dengan evidence; pemisahan completion, reported/verified outcome, acceptance, dan publication tercermin.
- [ ] **AM-C09:** `project_id` null untuk non-project; tidak ada ID atau task reference yang ditebak atau dipalsukan.
- [ ] **AM-C12:** Klaim kapabilitas (Kanban, multi-agent, runtime enforcement) selaras klasifikasi GOV-002 — tidak mengklaim operational tanpa verifikasi.
- [ ] `assignment_status` tidak tertukar dengan `status` dokumen.
- [ ] Completion Evidence diisi hanya bila completion benar-benar terjadi atau tahap relevan dicapai.
- [ ] Tidak ada klaim delegasi hanya dari assignment.

## 8. Governance References

- [[03-Hermes/Governance/Agent-Access-Policy|Agent Access Policy]] (GOV-006)
- [[03-Hermes/Governance/Approval-Policy|Approval Policy]] (GOV-005)
- [[03-Hermes/Governance/Document-Lifecycle|Document Lifecycle]] (GOV-004)
- [[03-Hermes/Governance/Information-Architecture|Information Architecture]] (GOV-002)
- [[03-Hermes/Governance/Naming-Conventions|Naming Conventions]] (GOV-008)
- [[03-Hermes/Governance/Knowledge-Management-Policy|Knowledge Management Policy]] (GOV-003)
- [[03-Hermes/Governance/Authorization-Evidence/README|Authorization Evidence]]
- [[05-Templates/Template-Standard|Template Standard]]

## Dokumen terkait

- [[05-Templates/Template-Registry|Template Registry]] — alokasi identifier master
- [[03-Hermes/Governance/Authorization-Evidence/Template-Phase-3-Authorization|Template Phase 3 Authorization]] — bukti otorisasi **pembuatan** draft master; path eksplisit: `03-Hermes/Governance/Authorization-Evidence/Template-Phase-3-Authorization.md`
- [[03-Hermes/Governance/Authorization-Evidence/Template-Phase-3-Approval|Template Phase 3 Approval]] — bukti **approval** koreksi dan scope finalisasi (AM-C01–AM-C45, AD-01–AD-08); path eksplisit: `03-Hermes/Governance/Authorization-Evidence/Template-Phase-3-Approval.md`. Record approval **berbeda** dari creation authorization di atas. Status dan versi master mengikuti frontmatter aktual. Final master approval dan publication authority merupakan keputusan terpisah yang harus dapat ditelusuri ke evidence yang berlaku.
- [[03-Hermes/Governance/Authorization-Evidence/Template-Phase-3-Final-Approval|Template Phase 3 Final Approval]] — Final master approval evidence; bukan authorization untuk tindakan atau publikasi di luar scope keputusan yang tercatat.
