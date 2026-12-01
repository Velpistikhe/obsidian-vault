---
title: Approval Record
document_id: TPL-014
template_id: TPL-014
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
tags: ['ai-office', 'templates', 'agents', 'approval']
---

# Approval Record

## 1. Purpose

- **AM-C21–C28:** Centralized approval records; decision vs document; validity; implementation evidence; AD-08 bootstrap.


Approval Record mendokumentasikan **keputusan pihak berwenang** terhadap tindakan, dokumen, atau resource tertentu (GOV-005).

- `approval_id` mengikuti `APR-NNNNNN` (GOV-008) — **jangan** mengarang; pembuatan master **tidak** mengaktifkan Approval Record infrastructure.
- `decision` **berbeda** dari `status` document lifecycle, validity authorization, dan implementation status.
- **Reviewer ≠ approver** (kecuali ditugaskan secara eksplisit dan sah).
- Approval **tidak** otomatis berarti execution atau publication.
- Material change terhadap action, resource, scope, baseline, atau constraints membutuhkan reassessment (GOV-005).
- Bootstrap Authorization Evidence tetap berlaku sampai infrastructure diverifikasi dan transisi diotorisasi.



### AM-C22 — Decision vs Document Approval

Approval Record membedakan keputusan terhadap permintaan approval dari lifecycle dan approval dokumen record itu sendiri.

| Dimensi | Field | Makna |
|---|---|---|
| Approval decision | `decision` | Keputusan pihak berwenang terhadap permintaan approval: approved, rejected, atau revise (GOV-005) |
| Document lifecycle | `status` | Status lifecycle dokumen record sesuai GOV-004 |
| Document approval metadata | `approved_by`, `approved_at` | Persetujuan sah terhadap dokumen instance itu sendiri |
| Authorization validity | `authorization_status`, `valid_from`, `valid_until` | Keberlakuan otorisasi berdasarkan keputusan, scope, constraints, dan validity yang berlaku |
| Implementation status | `implementation_status` | Keadaan aktual pelaksanaan tindakan berdasarkan evidence |

Aturan wajib:

- Keputusan approval yang tercatat tidak otomatis mengubah status dokumen record menjadi `approved`.
- Dokumen record yang masih `draft` tidak dengan sendirinya membatalkan keputusan sah yang didokumentasikan; keberlakuan keputusan tetap mengikuti otoritas, evidence, scope, constraints, dan validity yang berlaku.
- Persetujuan dokumen record tidak otomatis berarti permintaan tindakan di dalamnya disetujui.
- Jangan mengisi `approved_by` atau `approved_at` berdasarkan keputusan terhadap tindakan saja, kecuali terdapat approval sah terhadap dokumen record itu sendiri.
- Keputusan approval tidak membuktikan execution, implementation, publication, atau technical permission telah terjadi.
- Gunakan nilai status berdasarkan governance yang berlaku; jangan menciptakan enum atau lifecycle baru untuk mengisi keterbatasan schema.

### AM-C23 — Separation of Duties

Dokumentasikan pihak yang menjalankan masing-masing peran berdasarkan fakta dan kewenangan aktual.

| Peran | Tanggung jawab |
|---|---|
| Requester (`requested_by`) | Mengajukan permintaan keputusan |
| Author / Recorder (`author` dan identitas recorder yang relevan) | Menyiapkan dokumen atau mencatat keputusan aktual |
| Reviewer (`reviewer`) | Melakukan review berdasarkan assignment yang sah; bukan approver otomatis |
| Authorized Approver (`authorized_approver`) | Pihak yang berwenang memberikan keputusan terhadap permintaan approval |
| Document Approver (`approved_by`) | Pihak yang benar-benar memberikan approval sah terhadap dokumen record itu sendiri |
| Executor | Melaksanakan tindakan dalam execution authorization yang berlaku |
| Publisher | Melaksanakan publikasi dalam publication authorization yang berlaku |

Aturan wajib:

- Bedakan proposal, review, approval, execution, dan publication authority sesuai GOV-005 dan GOV-006.
- Reviewer tidak memperoleh approval authority hanya karena ditugaskan melakukan review.
- `authorized_approver` mengidentifikasi pihak berwenang; penetapan field tersebut tidak membuktikan keputusan telah diberikan.
- Keputusan aktual harus dapat ditelusuri kepada pihak yang benar-benar memberikan keputusan sah.
- Untuk tindakan yang memerlukan Owner approval, jangan menggantinya dengan persetujuan pihak lain tanpa dasar kewenangan yang sah.
- Perangkapan peran hanya diperbolehkan apabila kewenangan untuk setiap peran terpenuhi dan tidak bertentangan dengan governance yang berlaku.
- Recorder tidak menjadi approver hanya karena mencatat keputusan. Executor dan publisher tidak memperoleh approval authority hanya karena memiliki akses teknis.
- Agent tidak boleh memberikan approval atas perluasan kewenangannya sendiri.
- Jika blueprint tidak memiliki field khusus untuk suatu peran atau evidence yang diperlukan, dokumentasikan fakta pada section instance yang relevan tanpa menciptakan field mandatory atau identifier yang belum disetujui.

### Batasan governance (berlaku untuk master dan instance)

Pernyataan mengenai capability status, setup actor, registry availability, dan implementation readiness yang menggambarkan Phase 3 preparation baseline merupakan konteks historis, bukan permanent governance requirement. Verifikasi keadaan aktual terhadap GOV-002, applicable governance, dan evidence terkini sebelum mengandalkannya. Perubahan keadaan teknis tidak dengan sendirinya mengubah organizational authority atau governance yang berlaku.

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
6. Validasi instance terhadap **Gate 2 — Generated Document** pada bagian 7, lalu simpan pada Target SSOT.

**Jangan** mengubah master ini saat menghasilkan instance. **Jangan** mewariskan approval, author, identifier, atau timestamp master ke instance.


## 3. Target SSOT

**Owner-approved (AD-02, AD-06, AD-08) — not implemented at Phase 3 preparation baseline; verify actual implementation before official use:** `03-Hermes/Governance/Approvals/{Approval-ID}.md`; registry `03-Hermes/Governance/Approvals/Approval-Registry.md`. Bootstrap until APR transition.

## 4. Generated Metadata

Blueprint — **bukan** metadata dokumen siap publikasi. `document_id` instance mengikuti GOV-008, bukan namespace `TPL`. **Jangan** memasukkan identitas, approval, author, atau timestamp master sebagai nilai aktual instance.

```yaml
title: null
document_id: null
document_type: approval_record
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
# --- konteks approval ---
approval_id: null
requested_by: null
authorized_approver: null
decision: null
decision_at: null
recorded_at: null
authorized_action: null
authorized_resource: null
scope_constraints: null
baseline_reference: null
baseline_verified_at: null
valid_from: null
valid_until: null
authorization_status: null
revocation_references: []
implementation_status: null
implementation_references: []
evidence_references: []
```

### AM-C25 — Decision Timestamp and Evidence

Pisahkan waktu keputusan, waktu pencatatan, dan metadata waktu dokumen.

| Field | Makna |
|---|---|
| `decision_at` | Waktu aktual keputusan terhadap permintaan approval diberikan |
| `recorded_at` | Waktu aktual keputusan dicatat dalam Approval Record |
| `approved_at` | Waktu approval sah terhadap dokumen record itu sendiri, apabila diberikan |
| `created_at` | Tanggal pembuatan awal dokumen instance |
| `updated_at` | Tanggal pembaruan terakhir dokumen instance |

Aturan wajib:

- Gunakan timestamp aktual yang dapat ditelusuri dengan format ISO 8601 dan timezone sesuai GOV-008.
- Catat `decision_at` berdasarkan evidence keputusan aktual; jangan menggunakan waktu pencatatan sebagai pengganti waktu keputusan yang tidak diketahui.
- Jika original decision time tidak diketahui atau tidak dapat dibuktikan, pertahankan `decision_at: null` dan dokumentasikan limitation beserta evidence yang tersedia. Hal ini tidak menggantikan persyaratan timestamp yang diwajibkan untuk penggunaan resmi.
- Gunakan system clock aktual untuk `recorded_at` ketika pencatatan dilakukan, bukan untuk merekonstruksi waktu keputusan historis yang tidak diketahui.
- Jangan mengisi `approved_at` hanya karena terdapat keputusan approval terhadap tindakan atau resource.
- `evidence_references` hanya menunjuk evidence yang benar-benar tersedia dan relevan terhadap keputusan yang dicatat.
- Pertahankan keterbatasan evidence; supporting documentation dan referensi Git tidak otomatis membuktikan autentikasi independen identitas approver.
- Jangan mengarang timestamp, approval identifier, keputusan, atau evidence untuk memenuhi kelengkapan metadata. Tunda official use apabila persyaratan yang berlaku belum terpenuhi.

### AM-C24 — Approval Baseline Integrity

- Dokumentasikan target resource, approved action, applicable scope, constraints, dan baseline yang relevan terhadap keputusan approval.
- Gunakan `baseline_reference` untuk referensi versi, revisi, konfigurasi, atau keadaan aktual resource yang menjadi dasar keputusan.
- Isi `baseline_verified_at` berdasarkan waktu verifikasi aktual; pertahankan `null` apabila verifikasi belum dilakukan.
- Sebelum pelaksanaan, verifikasi bahwa target resource dan applicable authorization basis masih sesuai dengan approval yang berlaku.
- Perubahan material memerlukan reassessment sesuai GOV-005. Apabila perubahan melampaui approval awal, hentikan tindakan terdampak secara aman dan peroleh approval baru sebelum melanjutkan.
- Perubahan repository HEAD saja tidak otomatis membatalkan approval apabila tidak mengubah target, applicable baseline, scope, atau constraints yang disetujui. Dokumentasikan hasil assessment berdasarkan evidence.
- Ketentuan material change tidak mengurangi persyaratan Owner approval terhadap seluruh perubahan approved project scope.
- Approval Record tidak menggantikan pemeriksaan baseline dan execution authorization pada saat tindakan benar-benar dilaksanakan.

### AM-C26 — Approval Validity and Revocation

- Bedakan keputusan approval dari keberlakuan authorization yang dihasilkan oleh keputusan tersebut.
- Gunakan `authorization_status`, `valid_from`, dan `valid_until` berdasarkan fakta, kondisi, dan validity yang berlaku; nilai kosong tidak membuktikan authorization tanpa batas.
- Verifikasi bahwa authorization masih berlaku sebelum tindakan dimulai atau dilanjutkan, termasuk scope, constraints, authority basis, dan applicable validity.
- Jika authorization expired, revoked, tidak jelas, atau tidak lagi mencakup tindakan yang dimaksud, hentikan tindakan terdampak secara aman dan lakukan eskalasi sesuai GOV-005.
- Jangan melanjutkan dependent action sampai applicable authorization dan technical prerequisites kembali terpenuhi. Approval baru diperlukan apabila authorization sebelumnya tidak lagi mencakup tindakan.
- Gunakan `revocation_references` untuk evidence pencabutan yang benar-benar tersedia dan applicable; jangan mengarang identifier, keputusan, atau timestamp.
- Keputusan pencabutan authorization tidak secara otomatis menghapus technical permission. Catat pelaksanaan dan verifikasi technical revocation secara terpisah bila berlaku.
- Pertahankan riwayat keputusan dan pencabutan tanpa menghilangkan approval evidence sebelumnya; ikuti authorized revision atau record preservation workflow yang berlaku.

### AM-C27 — Implementation Evidence and Traceability

- Bedakan approval decision, authorized execution, reported implementation, verified result, dan publication.
- `implementation_status` menggambarkan keadaan pelaksanaan berdasarkan evidence yang tersedia, bukan status document lifecycle atau bukti approval baru.
- Gunakan `implementation_references` untuk menautkan actual Execution Report, Change Request implementation evidence, atau supporting artifacts yang relevan.
- Evidence pelaksanaan harus dapat ditelusuri ke approved action, authorized resource, applicable scope, constraints, baseline, dan authorization yang berlaku pada saat eksekusi.
- Dokumentasikan hasil partial, failed, blocked, atau belum terverifikasi sesuai fakta; jangan menyimpulkan implementasi selesai hanya karena approval diberikan.
- Bedakan laporan pelaksana dari hasil verifikasi aktual. Jangan mengklaim publication, acceptance, atau keberhasilan teknis tanpa evidence yang relevan.
- Approval Record tetap menjadi record keputusan. Gunakan Agent Execution Report (TPL-015) atau Agent Change Request (TPL-016) untuk dokumentasi pelaksanaan yang relevan tanpa menduplikasi seluruh record operasional.
- Pencatatan implementation evidence tidak memberikan authorization untuk tindakan lanjutan, retry, recovery, rollback, atau publication.

## 5. Required Sections

1. **Approval Request**
2. **Requesting Party**
3. **Authorized Approver**
4. **Target Resource and Baseline**
5. **Proposed Action**
6. **Scope and Constraints**
7. **Impact and Risk**
8. **Review Findings (kondisional sesuai tahap)**
9. **Actual Decision (kondisional sesuai tahap)**
10. **Conditions and Validity**
11. **Evidence and Traceability**
12. **Execution Authorization Boundary**

## 6. Optional Sections

- **Revocation and Expiry History**
- **Related Delegations**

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


### Approval checks

- [ ] **AM-C22:** Keputusan approval, document lifecycle, document approval metadata, authorization validity, dan implementation status dibedakan; tidak ada approval atau implementation status yang disimpulkan tanpa evidence.
- [ ] **AM-C23:** Requester, recorder, reviewer, authorized approver, document approver, executor, dan publisher dibedakan sesuai peran yang berlaku; tidak ada asumsi kewenangan atau self-grant authority.
- [ ] **AM-C25:** `decision_at`, `recorded_at`, dan `approved_at` memiliki makna terpisah; timestamp mengikuti fakta dan evidence aktual, serta limitation dicatat tanpa mengarang waktu keputusan.
- [ ] **AM-C24:** Baseline dan target resource diverifikasi terhadap approval yang berlaku; material change dinilai ulang dan tindakan di luar scope approval dihentikan sampai approval baru diperoleh.
- [ ] **AM-C26:** Authorization validity dan applicable revocation evidence diperiksa; expired, revoked, atau insufficient authorization tidak digunakan untuk melanjutkan dependent action.
- [ ] **AM-C27:** Implementation status didukung evidence yang dapat ditelusuri ke approval dan scope yang berlaku; execution, verification, acceptance, serta publication tidak disimpulkan hanya dari keputusan approval.
- [ ] `decision` tidak tertukar dengan `status` dokumen.
- [ ] Review Findings dan Actual Decision diisi sesuai tahap — tidak mengarang keputusan.
- [ ] `evidence_references` hanya berisi bukti yang benar-benar ada.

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
- [[03-Hermes/Governance/Authorization-Evidence/Template-Phase-3-Approval|Template Phase 3 Approval]] — bukti **approval** koreksi dan scope finalisasi (AM-C01–AM-C45, AD-01–AD-08); path eksplisit: `03-Hermes/Governance/Authorization-Evidence/Template-Phase-3-Approval.md`. Record approval berbeda dari creation authorization di atas. Status dan versi master mengikuti frontmatter aktual. Final master approval dan publication authority merupakan keputusan terpisah yang harus dapat ditelusuri ke evidence yang berlaku. Bukti approval ini tidak merupakan otorisasi publikasi kandidat; publication authorization memerlukan keputusan terpisah yang berlaku.
- [[03-Hermes/Governance/Authorization-Evidence/Template-Phase-3-Final-Approval|Template Phase 3 Final Approval]] — Final master approval evidence; bukan authorization untuk tindakan atau publikasi di luar scope keputusan yang tercatat.
