---
title: Agent Execution Report
document_id: TPL-015
template_id: TPL-015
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
tags: ['ai-office', 'templates', 'agents', 'execution']
---

# Agent Execution Report

## 1. Purpose

- **AM-C29–C33:** Verification, acceptance, authority validity, results/evidence matrix, reporting timestamps, execution report SSOT (AD-03, AD-05, AD-07).


Agent Execution Report mendokumentasikan **realisasi pekerjaan** berdasarkan actual execution evidence (GOV-003, GOV-006).

- **Assigned work ≠ authorized execution ≠ reported result ≠ verified result ≠ publication ≠ acceptance decision.**
- **Planned action ≠ actual execution ≠ failed/partial execution ≠ verified result ≠ proposed follow-up.**
- **Bukan** approval record; **bukan** live task SSOT.
- Ringkasan aman — jangan raw execution log, raw secret, atau transcript tidak perlu.
- Laporkan perubahan file, commit, tools, dan artifacts hanya bila relevan dan **benar-benar** digunakan.
- **Execution completion tidak otomatis berarti deliverable accepted.**
- Field operasional dan konteks eksekusi pada instance merupakan **snapshot**, bukan live task state — verifikasi status aktual pada sistem yang berwenang bila diperlukan.
- Gunakan laporan bertanggal; **jangan** overwrite existing approved report otomatis; gunakan linked evidence, follow-up report, atau authorized revision workflow.
- Operational task SSOT target adalah **Hermes Kanban** setelah integrasi diverifikasi (GOV-002 pada preparation baseline — **Pending Verification**). Jangan mengklaim Kanban sudah operational.



### Batasan governance (berlaku untuk master dan instance)

Pernyataan mengenai capability status, setup actor, registry availability, dan implementation readiness yang menggambarkan Phase 3 preparation baseline merupakan konteks historis, bukan permanent governance requirement. Verifikasi keadaan aktual terhadap GOV-002, applicable governance, dan evidence terkini sebelum mengandalkannya. Perubahan keadaan teknis tidak dengan sendirinya mengubah organizational authority atau governance yang berlaku.

- Organizational Owner tetap strategic authority.
- **AM-C12 — Current State vs Permanent Governance:** Bedakan ketentuan governance yang berlaku dari keadaan implementasi capability yang dapat berubah. Gunakan [[03-Hermes/Governance/Information-Architecture|Information Architecture]] (GOV-002) sebagai referensi otoritatif capability classification dan verifikasi keadaan aktual berdasarkan evidence yang relevan.
- Gunakan empat capability classifications GOV-002 berikut tanpa menyamakan maknanya:

| Classification | Makna |
|---|---|
| Operational | Workflow atau fungsi telah digunakan dan diverifikasi |
| Available | Kemampuan atau tooling tersedia tanpa klaim integrasi penuh |
| Pending Verification | Keadaan aktual belum diuji atau diverifikasi |
| Planned | Future improvement |

- Untuk Admin Agent activation, Hermes Kanban integration, individual agent memory isolation, runtime access enforcement, multi-agent coordination, dan capability lain yang relevan, periksa klasifikasi GOV-002 yang berlaku. Jangan mengklaim capability telah operational tanpa evidence yang memadai.
- Capability classification menggambarkan keadaan berdasarkan evidence, bukan pemberian organizational authority, execution authorization, atau technical permission.
- Bedakan kondisi capability pada saat eksekusi, kondisi yang tercatat pada governance reference, dan kondisi saat laporan dibuat apabila berbeda. Dokumentasikan perbedaan dan keterbatasan evidence tanpa mengubah governance melalui Execution Report.
- Verifikasi setup actor dan authorized executor berdasarkan GOV-005, GOV-006, serta authorization yang berlaku pada saat eksekusi. Hermes default menjalankan fungsi setup berdasarkan kewenangan yang berlaku; jangan mengasumsikan kewenangan tersebut permanen atau berpindah otomatis kepada future agent roles.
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
- Official instance creation **menunggu** valid governance basis; jangan membuat instance resmi tanpa identity dan otorisasi yang sah.


## 2. Usage Instructions

1. Baca master sesuai **Gate 1 — Master Template** pada bagian 7.
2. Ekstrak **Generated Metadata blueprint** (bagian 4), **Required Sections** (bagian 5), dan **applicable optional sections** (bagian 6) yang memang relevan. **Jangan** menyalin seluruh isi master ke instance.
3. Isi metadata dan konten instance dari **fakta aktual** — jangan membawa frontmatter master, approval master, Usage Instructions, atau Validation Checklist internal.
4. Isi `author` dengan **pembuat aktual instance**, `source_template_id` dengan **ID master yang benar-benar digunakan**, `source_template_version` dengan **versi master yang benar-benar digunakan**, serta `created_at` dan `updated_at` dengan **tanggal aktual** (GOV-008).
5. **AM-C11:** `reviewer` boleh dicatat setelah review assignment yang sah; reviewer, author, recorder, dan publisher **bukan** otomatis approver. `approved_by` dan `approved_at` hanya atas **actual document approval** instance. Instance **tidak** mewarisi approval master (GOV-004, GOV-005).
6. **AM-C32:** Bedakan `started_at`/`completed_at` (eksekusi), `verified_at` (verifikasi), `reporting_period_start`/`reporting_period_end` (periode laporan), `snapshot_timestamp` (snapshot isi laporan), dan `created_at` (pembuatan dokumen). Gunakan filename bertanggal dengan suffix collision-safe bila perlu.
7. Validasi instance terhadap **Gate 2 — Generated Document** pada bagian 7, lalu simpan pada Target SSOT.

**Jangan** mengubah master ini saat menghasilkan instance. **Jangan** mewariskan approval, author, identifier, atau timestamp master ke instance.


## 3. Target SSOT

**Owner-approved (AD-03, AD-05, AD-07) — not implemented at Phase 3 preparation baseline; verify actual implementation before official use:** `03-Hermes/Agent-Registry/{Agent-ID}/Execution-Reports/` dengan filename bertanggal (mis. `YYYY-MM-DD-Agent-Execution-Report.md`, suffix collision-safe bila perlu).

- **Non-project execution** boleh `project_id: null`.
- Gunakan **native task/execution references** bila tersedia pada sistem sumber.
- **Obsidian vault** menyimpan organizational execution report (selective documentation — AD-07).
- **Hermes Kanban** = target live task SSOT setelah verifikasi (GOV-002); jangan mengklaim sudah operational.
- **Workspace** menyimpan temporary artifacts — bukan SSOT laporan resmi.
- **GitHub Project Repository** menyimpan engineering evidence sesuai GOV-002.
- Dokumen proyek di `02-Projects/` hanya menyimpan **referensi**, bukan duplikasi record operasional.
- Path-based identity tetap **proposed design** (AD-05); penggunaan resmi menunggu governance basis yang sah.
- Cross-reference ke [[05-Templates/Agent-Management/Agent-Assignment|Agent Assignment]] (`TPL-012`), [[05-Templates/Agent-Management/Delegation-Record|Delegation Record]] (`TPL-013`), dan [[05-Templates/Agent-Management/Approval-Record|Approval Record]] (`TPL-014`) melalui `assignment_reference`, `delegation_references`, dan `approval_references`.

### AD-06 — Registry Infrastructure Boundary

AD-06 menetapkan tiga registry terpisah sebagai Owner-approved implementation design. Registry berfungsi sebagai allocation index dan authoritative record reference, bukan pengganti SSOT entitas.

| Registry | Namespace | Target registry path |
|---|---|---|
| Agent Registry | AGT | `03-Hermes/Agent-Registry/Agent-Registry.md` |
| Delegation Registry | DEL | `03-Hermes/Governance/Delegations/Delegation-Registry.md` |
| Approval Registry | APR | `03-Hermes/Governance/Approvals/Approval-Registry.md` |

Aturan penggunaan:

- Desain registry di atas belum diimplementasikan pada Phase 3 preparation baseline. Verifikasi keadaan aktual sebelum penggunaan resmi.
- Approval atas master template atau target storage design tidak mengotorisasi pembuatan registry, folder infrastructure, registry entry, atau alokasi identifier.
- Implementasi registry dan allocation mechanism memerlukan otorisasi terpisah serta pemenuhan governance prerequisites sesuai GOV-008.
- Gunakan Agent ID, assignment reference, delegation reference, dan approval reference berdasarkan record yang benar-benar tersedia dan berlaku. Jangan mengarang identifier atau referensi untuk melengkapi laporan.
- Pertahankan Bootstrap Authorization Evidence sesuai AD-08 sampai APR infrastructure diverifikasi dan transisi diotorisasi Owner.
- Path-based identity tetap proposed design sesuai AD-05; jangan menggunakan nama file atau path sebagai pengganti mandatory `document_id` tanpa governance basis yang sah.
- Tunda pembuatan official instance apabila identity atau applicable infrastructure prerequisites belum terpenuhi. Penggunaan resmi memerlukan master approved yang berlaku; master draft hanya dapat digunakan untuk review atau simulasi terotorisasi.
- Pembuatan Execution Report tidak mengaktifkan agent, memberikan delegation authority, mengubah permission, atau membuktikan infrastructure telah operational.

## 4. Generated Metadata

Blueprint — **bukan** metadata dokumen siap publikasi. `document_id` instance mengikuti GOV-008, bukan namespace `TPL`. **Jangan** memasukkan identitas, approval, author, atau timestamp master sebagai nilai aktual instance.

```yaml
title: null
document_id: null
document_type: agent_execution_report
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
# --- konteks eksekusi ---
agent_id: null
project_id: null
task_reference: null
assignment_reference: null
execution_status: null
started_at: null
completed_at: null
verification_status: null
verified_at: null
acceptance_decision: null
acceptance_references: []
publication_status: null
reporting_period_start: null
reporting_period_end: null
snapshot_timestamp: null
approval_references: []
delegation_references: []
evidence_references: []
```

## 5. Required Sections

1. **Execution Summary**
2. **Assignment Reference**
3. **Execution Authority at Time of Execution** — otoritas, approval, dan delegasi yang **benar-benar berlaku** saat eksekusi dimulai/dilanjutkan; laporan **tidak** memberikan otorisasi melanjutkan pekerjaan.
4. **Authorized Scope**
5. **Planned Activities**
6. **Actual Activities** — termasuk partial completion bila relevan.
7. **Partial and Failed Outcomes** — isi eksplisit bila ada; jangan mengklaim sukses penuh tanpa bukti.
8. **Deliverable Results**
9. **Validation and Verification** — hasil verifikasi terpisah dari reported result.
10. **Acceptance Decision** — keputusan penerimaan deliverable; terpisah dari execution completion.
11. **Resource Changes** — file diubah, commit, artifact, tools, publication, unexpected changes, rollback atau recovery bila relevan; **tanpa** raw secret.
12. **Risks and Blockers**
13. **Authority Expiry or Revocation During Execution** — bila berlaku: waktu kejadian, aksi terdampak, safe stop, hasil parsial, blocker, dan escalation (AM-C30).
14. **Deviations from Plan**
15. **Outstanding Actions**
16. **Evidence References**

### Activity Results Matrix (wajib bila ada aktivitas terencana)

Gunakan tabel berikut; duplikasi atau perluas baris sesuai kebutuhan:

| Activity reference | Planned activity | Actual result | Verification | Evidence |
|--------------------|------------------|---------------|--------------|----------|
| | | | | |

## 6. Optional Sections

- **Follow-up Assignment References**
- **Supporting Artifacts Index**
- **Publication and Distribution Record**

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


### Execution report checks

- [ ] **AM-C12:** Capability classification mengikuti GOV-002 yang berlaku; Operational, Available, Pending Verification, dan Planned tidak disamakan. Klaim keadaan aktual didukung evidence yang relevan, dan capability availability tidak dianggap sebagai organizational authorization atau technical permission.
- [ ] **AD-06:** Registry dan target storage design tidak dianggap implemented tanpa evidence. Applicable identity, allocation, infrastructure, dan authorization prerequisites terpenuhi sebelum official instance dibuat; tidak ada identifier atau reference yang dikarang, registry yang dibuat tanpa otorisasi, atau penggunaan path-based identity tanpa governance basis yang sah.
- [ ] `execution_status` tidak tertukar dengan `status` dokumen.
- [ ] `verification_status` dan `verified_at` tidak tertukar dengan `execution_status` atau completion.
- [ ] `acceptance_decision` tidak disamakan dengan execution completion atau `publication_status`.
- [ ] `reporting_period_start`/`reporting_period_end` dan `snapshot_timestamp` tidak tertukar dengan `started_at`/`completed_at` atau `created_at`.
- [ ] Activity Results Matrix terisi untuk aktivitas material; tidak mengarang hasil.
- [ ] Authority expiry/revocation didokumentasikan bila terjadi selama eksekusi.
- [ ] Tidak mengarang progress, completion, testing, publication, atau acceptance.
- [ ] Tidak overwrite approved report tanpa revision workflow terotorisasi.
- [ ] Tidak ada raw secret atau transcript tidak perlu.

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
- [[05-Templates/Agent-Management/Agent-Assignment|Agent Assignment]] (`TPL-012`)
- [[05-Templates/Agent-Management/Delegation-Record|Delegation Record]] (`TPL-013`)
- [[05-Templates/Agent-Management/Approval-Record|Approval Record]] (`TPL-014`)
- [[03-Hermes/Governance/Authorization-Evidence/Template-Phase-3-Authorization|Template Phase 3 Authorization]] — bukti otorisasi pembuatan draft master; path eksplisit: `03-Hermes/Governance/Authorization-Evidence/Template-Phase-3-Authorization.md`
- [[03-Hermes/Governance/Authorization-Evidence/Template-Phase-3-Approval|Template Phase 3 Approval]] — bukti keputusan Owner atas correction scope dan target finalisasi Phase 3 (AM-C01–AM-C45, AD-01–AD-08); path eksplisit: `03-Hermes/Governance/Authorization-Evidence/Template-Phase-3-Approval.md`. Evidence ini berbeda dari creation authorization di atas dan tidak dengan sendirinya membuktikan final approval atau publication. Gunakan metadata aktual serta applicable final approval dan publication evidence untuk memverifikasi masing-masing keadaan tersebut. Pelaksanaan remediation, final approval, publication, dan infrastructure implementation mengikuti otorisasi masing-masing yang berlaku.
- [[03-Hermes/Governance/Authorization-Evidence/Template-Phase-3-Final-Approval|Template Phase 3 Final Approval]] — Final master approval evidence; bukan authorization untuk tindakan atau publikasi di luar scope keputusan yang tercatat.
