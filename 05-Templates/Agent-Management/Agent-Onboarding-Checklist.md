---
title: Agent Onboarding Checklist
document_id: TPL-017
template_id: TPL-017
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
tags: ['ai-office', 'templates', 'agents', 'onboarding']
---

# Agent Onboarding Checklist

## 1. Purpose

- **AM-C40:** Pemisahan tahapan onboarding.
- **AM-C41:** Readiness matrix sembilan kolom.
- **AM-C42:** Cakupan readiness assessment.
- **AM-C43:** Mandatory blockers dan dasar readiness.
- **AM-C44:** Bukti approval, aktivasi, dan verifikasi pasca-aktivasi.
- **AM-C45:** Integritas historis dan SSOT.


Agent Onboarding Checklist memverifikasi **kesiapan sebelum aktivasi** — bukan bukti aktivasi agent.

- **Checklist lengkap bukan agent aktif.** Aktivasi membutuhkan keputusan Owner dan runtime readiness yang diverifikasi.
- Outcome checklist (`Planned`, `Pending verification`, `Verified`, `Failed`, `Not applicable`) adalah **label hasil**, bukan governance lifecycle baru.
- Jangan mengklaim memory isolation, runtime enforcement, multi-agent coordination, atau Kanban integration **operational** tanpa bukti.
- Checklist adalah **organizational assessment evidence** (AD-07), bukan konfigurasi runtime live yang otoritatif.


### Tahapan onboarding (AM-C40)

Delapan tahap berikut **berurutan dan terpisah**. Nama tahap pada tabel ini adalah label deskriptif, **bukan** enum lifecycle baru.

| Tahap | Cakupan | Keluaran | Kewenangan yang diberikan |
|---|---|---|---|
| 1. Organizational registration | Agent Profile dan alokasi `agent_id` | Record identitas organisasional | Tidak ada |
| 2. Runtime profile creation | Profil Hermes | Profil tersedia | Tidak ada |
| 3. Runtime configuration | Instruksi, model, provider, tools, skills | Profil terkonfigurasi | Tidak ada |
| 4. Readiness assessment | Checklist ini | Assessment dan daftar blocker | Tidak ada |
| 5. Activation recommendation | Rekomendasi tertulis dari assessor | Rekomendasi | Tidak ada |
| 6. Owner activation decision | Keputusan Owner | Record keputusan | Kewenangan aktivasi dalam scope |
| 7. Authorized activation execution | Pelaksanaan oleh authorized executor | Bukti pelaksanaan | Tidak ada |
| 8. Post-activation verification | Verifikasi hasil aktual | Bukti verifikasi | Tidak ada |

Aturan:

- Registration, configuration, readiness, dan recommendation **tidak** mengaktifkan agent.
- Hanya keputusan Owner pada tahap 6 yang memberi kewenangan aktivasi, dan hanya dalam scope yang disetujui.
- Tahap 7 memerlukan **authorized executor** yang secara eksplisit diotorisasi, dalam approved action, resource, scope, constraints, dan applicable validity, setelah seluruh technical prerequisites terpenuhi. Keputusan Owner pada tahap 6 harus dibedakan dari execution authority. Keduanya dapat dicatat dalam evidence yang sama apabila masing-masing kewenangan dinyatakan secara eksplisit dan governance yang berlaku memperbolehkannya. Kepemilikan checklist, readiness recommendation, atau keputusan aktivasi saja tidak membuktikan execution authority.
- Tahap 7 yang selesai **belum** berarti tahap 8 telah terverifikasi.


### Batasan governance (berlaku untuk master dan instance)

Pernyataan mengenai capability status, setup actor, registry availability, dan implementation readiness yang menggambarkan Phase 3 preparation baseline merupakan konteks historis, bukan permanent governance requirement. Verifikasi keadaan aktual terhadap GOV-002, applicable governance, dan evidence terkini sebelum mengandalkannya. Perubahan keadaan teknis tidak dengan sendirinya mengubah organizational authority atau governance yang berlaku.

- **AM-C12:** Klaim status kapabilitas mengikuti klasifikasi authoritative pada [[03-Hermes/Governance/Information-Architecture|Information Architecture]] (GOV-002) — Planned, Pending Verification, Available, atau Operational. Batas governance permanen di bawah **tetap berlaku** dan tidak bergantung pada status implementasi.
- Organizational Owner tetap strategic authority.
- **Admin Agent activation:** verifikasi actual operational state pada [[03-Hermes/Governance/Information-Architecture|Information Architecture]] (GOV-002); jangan menyamakan status Planned dengan operational.
- **Hermes Kanban integration, individual agent memory isolation, runtime access enforcement, multi-agent coordination:** verifikasi actual status pada GOV-002 — jangan mengklaim operational tanpa evidence.
- Pada Phase 3 preparation baseline, Hermes default menjalankan fungsi setup berdasarkan otorisasi yang berlaku. Verifikasi setup actor, authorized executor, dan resource access terhadap GOV-005, GOV-006, serta applicable authorization sebelum tindakan dilakukan. Kewenangan setup tidak otomatis bersifat permanen atau berpindah kepada future agent roles.
- Target role matrix di policy **bukan** active delegation.
- Assignment **tidak** otomatis memberikan delegasi.
- Delegasi **tidak** otomatis memberikan technical permission runtime.
- Approval **tidak** otomatis memberikan execution authority.
- Dokumentasi **tidak** otomatis mengubah runtime.
- Entri registry **tidak** otomatis berarti aktivasi agent.
- Supporting evidence **tidak** membuktikan autentikasi identitas independen.

### Batasan identitas dan instance

- Master `TPL` dipertahankan. Blueprint `null` = placeholder draft, bukan izin official instance `document_id` null.
- `document_id` = entity ID **belum** active policy (AD-04). Path identity entity operasional **belum** active policy (AD-05).
- Official instance creation **menunggu** valid governance basis; jangan membuat instance resmi tanpa identity dan otorisasi yang sah.


## 2. Usage Instructions

1. Baca master sesuai **Gate 1 — Master Template** pada bagian 7.
2. Ekstrak **Generated Metadata blueprint** (bagian 4), **Required Sections** (bagian 5), dan **applicable optional sections** (bagian 6) yang memang relevan. **Jangan** menyalin seluruh isi master ke instance.
3. Isi metadata dan konten instance dari **fakta aktual** — jangan membawa frontmatter master, approval master, Usage Instructions, atau Validation Checklist internal.
4. Isi `author` dengan **pembuat aktual instance**, `source_template_id` dengan **ID master yang benar-benar digunakan**, `source_template_version` dengan **versi master yang benar-benar digunakan**, serta `created_at` dan `updated_at` dengan **tanggal aktual** (GOV-008).
5. **AM-C11:** `reviewer` boleh dicatat setelah review assignment yang sah; reviewer, author, recorder, dan publisher **bukan** otomatis approver. `approved_by` dan `approved_at` hanya atas **actual document approval** instance. Instance **tidak** mewarisi approval master (GOV-004, GOV-005).
6. **AM-C40:** Isi bagian Onboarding Stage Coverage dengan **fakta aktual** pada tahap yang benar-benar dicapai. Tahap yang belum dicapai dicatat sebagai belum terisi beserta alasannya — **jangan** mengisi tahap berikutnya secara asumsi.
7. **AM-C43:** Readiness tidak boleh disimpulkan dari persentase checklist yang terisi. Mandatory blocker yang berlaku harus diselesaikan dan diverifikasi ulang sebelum rekomendasi positif diberikan.
8. **AM-C44:** Isi `activation_approval_references`, `activation_evidence_references`, dan `post_activation_verification_references` hanya atas bukti yang benar-benar ada.
9. **AM-C45:** Simpan sebagai snapshot bertanggal; jangan menimpa assessment historis yang sudah disetujui.
10. Validasi instance terhadap **Gate 2 — Generated Document** pada bagian 7, lalu simpan pada Target SSOT.

**Jangan** mengubah master ini saat menghasilkan instance. **Jangan** mewariskan approval, author, identifier, atau timestamp master ke instance.


## 3. Target SSOT

**Owner-approved target (AD-03, AD-05, AD-07) — not implemented at Phase 3 preparation baseline; verify actual implementation before official use:** `03-Hermes/Agent-Registry/{Agent-ID}/Onboarding/`.

- Gunakan **dated snapshot** dengan filename collision-safe, misalnya `YYYY-MM-DD-Agent-Onboarding-Checklist.md`; tambahkan suffix bila nama tersebut sudah dipakai.
- **Jangan** menimpa assessment historis yang sudah disetujui. Perubahan material memerlukan snapshot baru beserta re-verification yang berlaku.
- Checklist adalah **organizational assessment evidence**, bukan authoritative live runtime configuration. Konfigurasi runtime tetap berada di Hermes Profiles; rekam hanya **referensi** ke sana.
- Dokumen proyek di `02-Projects/` hanya menyimpan **referensi**, bukan duplikasi record (AD-03, AD-07).
- **Namespace instance belum ditetapkan.** Path-based identity tetap **proposed design** (AD-05); **official instance creation menunggu valid governance basis**, termasuk resolution identitas (`document_id` vs entity ID, AD-04) dan infrastruktur alokasi identifier (AD-06).

## 4. Generated Metadata

Blueprint — **bukan** metadata dokumen siap publikasi. `document_id` instance mengikuti GOV-008, bukan namespace `TPL`. **Jangan** memasukkan identitas, approval, author, atau timestamp master sebagai nilai aktual instance.

```yaml
title: null
document_id: null
document_type: agent_onboarding_checklist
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
# --- konteks onboarding ---
agent_id: null
runtime_profile_reference: null
onboarding_status: null
readiness_status: null
checked_at: null
snapshot_timestamp: null
approval_references: []
evidence_references: []
activation_approval_references: []
activation_evidence_references: []
post_activation_verification_references: []
```

Aturan pengisian:

- `agent_id` — hanya terisi bila benar-benar dialokasikan (`AGT-NNN`); **jangan** mengarang.
- `runtime_profile_reference` — menunjuk konfigurasi runtime yang benar-benar ada, bukan placeholder operasional.
- `checked_at` — timestamp aktual (ISO 8601, Asia/Jakarta) saat readiness check dilakukan; `null` bila belum dilakukan.
- `snapshot_timestamp` — timestamp aktual saat isi instance dicapture; berbeda dari `checked_at` bila assessment disusun dari snapshot terdahulu.
- `activation_approval_references` — referensi keputusan Owner atas aktivasi; `[]` bila belum ada keputusan.
- `activation_evidence_references` — referensi bukti pelaksanaan aktivasi; `[]` bila aktivasi belum dijalankan.
- `post_activation_verification_references` — referensi bukti verifikasi pasca-aktivasi; `[]` bila verifikasi belum dilakukan.
- Nilai tunggal yang belum tersedia → `null`; koleksi kosong → `[]`.

## 5. Required Sections

1. **Agent Identity Verification**
2. **Onboarding Stage Coverage** — posisi aktual tiap tahap pada tabel AM-C40: tahap mana yang sudah dicapai, sedang berjalan, atau belum dimulai.
3. **Approved Role and Responsibility**
4. **Runtime Profile Readiness**
5. **Model and Provider Readiness**
6. **Knowledge Base Access**
7. **Workspace Access**
8. **Memory Isolation**
9. **Skills Readiness**
10. **Tool and Resource Boundaries**
11. **Delegation and Approval Readiness**
12. **Security and Secret Handling**
13. **Operational Testing**
14. **Readiness Findings and Blockers**
15. **Activation Decision Reference**

### Cakupan readiness assessment (AM-C42)

Setiap area di bawah wajib dinilai **bila applicable**. Area yang tidak applicable memerlukan alasan tertulis.

| Area readiness | Required section | Catatan pembeda |
|---|---|---|
| Organizational identity and role | 1, 3 | Identitas dan role dibedakan dari authority |
| Authority and delegation | 11 | Assignment bukan delegasi |
| Runtime profile and model | 4, 5 | Konfigurasi belum berarti terverifikasi |
| Instructions, skills and tools | 9, 10 | Ketersediaan bukan otorisasi penggunaan |
| Shared knowledge and workspace | 6, 7 | Akses baca tidak berarti hak tulis |
| Repository access | 10 | Branch dan scope dibatasi |
| Individual memory and isolation | 8 | Isolasi mengikuti status aktual GOV-002 |
| Credentials and access security | 12 | Nilai credential tidak pernah ditulis |
| Functional and security testing | 13 | Hasil diuji, bukan asumsi |
| Kanban and multi-agent coordination | 10, 13 | Status aktual mengikuti GOV-002 |
| Failure handling and escalation | 13, 14 | Eskalasi manual sampai ada mekanisme terpusat |

Untuk setiap resource, bedakan empat tingkat akses: **intended**, **authorized**, **configured**, dan **verified effective**. Gunakan tabel four-layer resource access pada [[05-Templates/Agent-Management/Agent-Profile|Agent Profile]] (`TPL-011`) — jangan duplikasi tabel tersebut. Configured bukan verified.

### Readiness Matrix (AM-C41)

Gunakan matriks berikut pada instance. Kolom `Check reference` memakai **local references** — bukan organizational identifier baru.

| Check reference | Requirement | Applicability | Criticality | Result | Evidence | Verified at | Blocker notes | Responsible |
|---|---|---|---|---|---|---|---|---|
| (contoh ilustratif) | (contoh ilustratif) | (contoh ilustratif) | (contoh ilustratif) | Planned | null | null | null | null |

Baris di atas **hanya ilustrasi** — jangan terbawa sebagai hasil aktual.

- **Applicability** — `Applicable` atau `Not applicable`. Penentuan `Not applicable` memerlukan alasan tertulis pada kolom **Blocker notes** atau catatan terpisah.
- **Criticality** — `Mandatory` atau `Recommended`.
- **Result** — label hasil yang didukung: `Planned`, `Pending verification`, `Verified`, `Failed`, `Not applicable`. Label ini **bukan** enum lifecycle baru.
- **Verified at** — timestamp aktual saat check diverifikasi, ISO 8601 dengan zona waktu Asia/Jakarta. Kosongkan bila belum diverifikasi.

### Mandatory blockers dan dasar readiness (AM-C43)

- **Readiness tidak ditentukan oleh persentase checklist yang terisi.** Checklist yang lengkap namun masih memiliki mandatory blocker yang berlaku **tidak** menghasilkan rekomendasi positif.
- Setiap applicable mandatory check harus mencapai `Verified` berdasarkan evidence yang relevan sebelum rekomendasi readiness positif diberikan. Result `Planned`, `Pending verification`, `Failed`, atau result yang belum diisi merupakan blocker sampai check diselesaikan dan diverifikasi atau diverifikasi ulang sesuai kondisi aktual.
- Penentuan `Not applicable` untuk mandatory check memerlukan **justifikasi** yang tercatat.
- Rekomendasi readiness **bukan** authorization aktivasi — hanya keputusan Owner pada tahap 6 tabel AM-C40 yang memberi kewenangan tersebut.

## 6. Optional Sections

- **Remediation Plan**
- **Post-activation Follow-up**
- **Prior Assessment Comparison** — perbandingan dengan snapshot sebelumnya dan alasan re-verification (AM-C45).
- **Related Assessments**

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


### Onboarding checks

- [ ] Checklist tidak disamakan dengan aktivasi agent.
- [ ] Activation Decision Reference hanya merujuk keputusan yang benar-benar ada.
- [ ] Tidak mengklaim integrasi atau enforcement operational tanpa bukti.

### AM-C11 — Approval metadata checks

- [ ] `reviewer` dicatat hanya setelah penugasan review yang sah diberikan.
- [ ] Reviewer, author, recorder, dan publisher **tidak** diperlakukan sebagai approver otomatis.
- [ ] `approved_by` dan `approved_at` tetap `null` sebelum approval sah instance.
- [ ] Instance tidak mewarisi approval, author, identifier, atau timestamp master.

### AM-C12 — Capability status checks

- [ ] Status kapabilitas yang dirujuk mengikuti klasifikasi authoritative GOV-002 dan tidak diubah tanpa evidence.
- [ ] Tidak ada klaim enforcement, isolation, atau integrasi sebagai operational tanpa bukti.
- [ ] Batas governance permanen dinyatakan utuh dan tidak bergantung pada status implementasi.

### AM-C40 — Stage separation checks

- [ ] Tahap 1 sampai 8 pada tabel AM-C40 dibedakan; tahap yang belum dicapai dicatat sebagai belum terisi.
- [ ] Registration, configuration, readiness, dan recommendation tidak diperlakukan sebagai aktivasi.
- [ ] Tidak ada enum lifecycle baru yang ditetapkan pada instance.

### AM-C41 — Readiness matrix checks

- [ ] Readiness Matrix memakai sembilan kolom sesuai header pada bagian 5.
- [ ] Setiap baris memiliki `Applicability`, `Criticality`, dan `Result` yang sah.
- [ ] Baris ilustratif tidak terbawa sebagai hasil aktual.

### AM-C42 — Coverage checks

- [ ] Seluruh area readiness pada tabel cakupan dinilai atau diberi alasan `Not applicable`.
- [ ] Tingkat akses intended, authorized, configured, dan verified effective dibedakan.
- [ ] Tidak ada raw credential, token, atau secret value di dalam instance.

### AM-C43 — Blocker checks

- [ ] Readiness tidak disimpulkan dari persentase kelengkapan checklist.
- [ ] Seluruh applicable mandatory checks telah mencapai `Verified` berdasarkan evidence aktual sebelum rekomendasi readiness positif; tidak ada mandatory check dengan result `Planned`, `Pending verification`, `Failed`, atau belum terisi.
- [ ] Penentuan `Not applicable` memiliki justifikasi tercatat.
- [ ] Rekomendasi readiness tidak diperlakukan sebagai authorization aktivasi.

### AM-C44 — Activation evidence checks

- [ ] `activation_approval_references`, `activation_evidence_references`, dan `post_activation_verification_references` hanya berisi bukti yang benar-benar ada.
- [ ] Approval aktivasi, bukti eksekusi, dan bukti verifikasi pasca-aktivasi dibedakan.
- [ ] `checked_at` dan `snapshot_timestamp` memakai timestamp aktual — bukan perkiraan.
- [ ] Tidak ada status aktivasi yang dikarang.

### AM-C45 — Historical integrity checks

- [ ] Snapshot disimpan dengan filename bertanggal dan collision-safe.
- [ ] Assessment historis yang sudah disetujui tidak ditimpa; perubahan material memakai snapshot baru.
- [ ] Checklist diperlakukan sebagai organizational assessment evidence, bukan konfigurasi runtime otoritatif.
- [ ] Dokumen proyek hanya berisi referensi, bukan duplikasi record.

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
- [[05-Templates/Agent-Management/Agent-Profile|Agent Profile]] (`TPL-011`) — authoritative source identitas organisasional dan role
- [[05-Templates/Agent-Management/Agent-Change-Request|Agent Change Request]] (`TPL-016`) — workflow usulan perubahan terhadap agent
- [[03-Hermes/Governance/Authorization-Evidence/Template-Phase-3-Authorization|Template Phase 3 Authorization]] — bukti otorisasi pembuatan draft master; path eksplisit: `03-Hermes/Governance/Authorization-Evidence/Template-Phase-3-Authorization.md`
- [[03-Hermes/Governance/Authorization-Evidence/Template-Phase-3-Approval|Template Phase 3 Approval]] — bukti keputusan Owner dan scope koreksi Phase 3 (AM-C01–AM-C45, AD-01–AD-08); path eksplisit: `03-Hermes/Governance/Authorization-Evidence/Template-Phase-3-Approval.md`. Evidence ini berbeda dari creation authorization dan tidak dengan sendirinya merupakan final master approval, execution authorization, atau publication authorization.
- [[03-Hermes/Governance/Authorization-Evidence/Template-Phase-3-Final-Approval|Template Phase 3 Final Approval]] — Final master approval evidence; bukan authorization untuk tindakan atau publikasi di luar scope keputusan yang tercatat.
