---
title: Agent Change Request
document_id: TPL-016
template_id: TPL-016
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
tags: ['ai-office', 'templates', 'agents', 'change-request']
---

# Agent Change Request

## 1. Purpose

- **AM-C12:** Status operasional hanya boleh diklaim atas evidence aktual; klasifikasi authoritative Planned atau Pending Verification pada GOV-002 **tidak** diubah tanpa bukti.
- **AM-C34:** Hubungan dengan Revision Proposal (TPL-010).
- **AM-C35:** Klasifikasi cakupan perubahan dan sumber otoritatif.
- **AM-C36:** Integritas baseline perubahan.
- **AM-C37:** Implementasi dan rollback.
- **AM-C38:** Bukti perubahan pasca-approval.
- **AM-C39:** Identitas dan SSOT Change Request (AD-03, AD-05, AD-07).


Agent Change Request mendokumentasikan **usulan perubahan** terhadap agent tanpa melakukan perubahan runtime secara otomatis.

- Perubahan dapat mencakup role, profile configuration, skills, tool access, resource boundaries, atau operational instructions.
- **Tidak** memberikan permission untuk menerapkan perubahan.
- Perubahan governance, approved agent documents, atau authority mengikuti **Revision Proposal** ([[05-Templates/Knowledge-Management/Revision-Proposal|Revision Proposal]] — TPL-010) bila berlaku.
- **TPL-010 restriction:** official revision proposal hanya untuk target dengan organizational ID; GOV-008 path-based revision improvement masih pending — **jangan** menghindari governance revision requirements melalui change request.
- `change_status` **berbeda** dari `status` dokumen dan dari `implementation_status` pelaksanaan.



### Batasan governance (berlaku untuk master dan instance)

Pernyataan mengenai capability status, setup actor, registry availability, dan implementation readiness yang menggambarkan Phase 3 preparation baseline merupakan konteks historis, bukan permanent governance requirement. Verifikasi keadaan aktual terhadap GOV-002, applicable governance, dan evidence terkini sebelum mengandalkannya. Perubahan keadaan teknis tidak dengan sendirinya mengubah organizational authority atau governance yang berlaku.

- **AM-C12:** Klaim status kapabilitas mengikuti klasifikasi authoritative pada [[03-Hermes/Governance/Information-Architecture|Information Architecture]] (GOV-002) — Planned, Pending Verification, Available, atau Operational. Batas governance permanen di bawah ini **tetap berlaku** dan tidak bergantung pada status implementasi.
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
- Namespace Change Request **belum** ditetapkan; **jangan** menggunakan prefix `REV-NNNNNN` untuk Change Request kecuali dokumen tersebut benar-benar Revision Proposal.
- Official instance creation **menunggu** valid governance basis; jangan membuat instance resmi tanpa identity dan otorisasi yang sah.


## 2. Usage Instructions

1. Baca master sesuai **Gate 1 — Master Template** pada bagian 7.
2. Ekstrak **Generated Metadata blueprint** (bagian 4), **Required Sections** (bagian 5), dan **applicable optional sections** (bagian 6) yang memang relevan. **Jangan** menyalin seluruh isi master ke instance.
3. Isi metadata dan konten instance dari **fakta aktual** — jangan membawa frontmatter master, approval master, Usage Instructions, atau Validation Checklist internal.
4. Isi `author` dengan **pembuat aktual instance**, `source_template_id` dengan **ID master yang benar-benar digunakan**, `source_template_version` dengan **versi master yang benar-benar digunakan**, serta `created_at` dan `updated_at` dengan **tanggal aktual** (GOV-008).
5. **AM-C11:** `reviewer` boleh dicatat setelah review assignment yang sah; reviewer, author, recorder, dan publisher **bukan** otomatis approver. `approved_by` dan `approved_at` hanya atas **actual document approval** instance. Instance **tidak** mewarisi approval master (GOV-004, GOV-005).
6. **AM-C34:** Jika target yang akan diubah adalah approved organizational document, buat **Revision Proposal** terpisah (TPL-010) — Change Request **tidak** menggantikannya. Catat referensinya pada `revision_proposal_references`.
7. **AM-C35:** Untuk setiap resource yang terdampak, tentukan **authoritative source** aktual dan bedakan dari dokumen ini. Change Request mendokumentasikan **usulan**, bukan konfigurasi runtime otoritatif.
8. **AM-C36:** Verifikasi baseline target sebelum perubahan diterapkan, dan catat hasilnya pada `baseline_verified_at`.
9. **AM-C37:** Lengkapi Implementation Plan dan Validation/Rollback Plan. **Rencana rollback bukan otorisasi rollback.**
10. Validasi instance terhadap **Gate 2 — Generated Document** pada bagian 7, lalu simpan pada Target SSOT.

**Jangan** mengubah master ini saat menghasilkan instance. **Jangan** mewariskan approval, author, identifier, atau timestamp master ke instance.


## 3. Target SSOT

**Owner-approved target (AD-03, AD-05, AD-07) — not implemented at Phase 3 preparation baseline; verify actual implementation before official use:** `03-Hermes/Agent-Registry/{Agent-ID}/Change-Requests/`.

- Folder dikelompokkan berdasarkan **Agent ID** (`AGT-NNN`) — bukan display name atau runtime profile name (AD-01).
- **Namespace Change Request belum ditetapkan.** Path-based identity tetap **proposed design** (AD-05), bukan active governance policy.
- **Official instance creation menunggu valid governance basis** — termasuk resolution identitas (`document_id` vs entity ID, AD-04) dan infrastruktur alokasi identifier (AD-06).
- **Jangan** menggunakan prefix `REV-NNNNNN` untuk Change Request kecuali dokumen tersebut benar-benar Revision Proposal (GOV-008, TPL-010).
- Dokumen proyek di `02-Projects/` hanya menyimpan **referensi** ke record operasional agent, bukan duplikasi record (AD-03, AD-07).
- **Obsidian vault** menyimpan organizational change request (selective documentation — AD-07).
- **GitHub Project Repository** menyimpan engineering evidence dan konfigurasi engineering sesuai GOV-002.
- Workspace menyimpan temporary artifacts — bukan SSOT record resmi.

## 4. Generated Metadata

Blueprint — **bukan** metadata dokumen siap publikasi. `document_id` instance mengikuti GOV-008, bukan namespace `TPL`. **Jangan** memasukkan identitas, approval, author, atau timestamp master sebagai nilai aktual instance.

```yaml
title: null
document_id: null
document_type: agent_change_request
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
# --- konteks change ---
agent_id: null
requested_by: null
change_status: null
target_resource_reference: null
baseline_reference: null
baseline_verified_at: null
approval_references: []
revision_proposal_references: []
implementation_status: null
implementation_references: []
```

Aturan pengisian:

- `agent_id` — hanya terisi bila benar-benar dialokasikan (`AGT-NNN`); **jangan** mengarang.
- `change_status` — status proses perubahan yang diminta; **berbeda** dari `status` dokumen (document lifecycle GOV-004) dan dari `implementation_status`.
- `target_resource_reference` — sumber otoritatif aktual dari resource yang akan berubah; penentuan authoritative source mengikuti klasifikasi AM-C35.
- `baseline_reference` — revisi, versi, atau konfigurasi aktual yang menjadi titik acuan perubahan.
- `baseline_verified_at` — timestamp aktual (ISO 8601, Asia/Jakarta) saat baseline diverifikasi; `null` bila belum diverifikasi.
- `revision_proposal_references` — array referensi Revision Proposal (TPL-010) yang berlaku bila target merupakan approved organizational document; `[]` bila tidak ada.
- `implementation_status` — metadata eksekusi dengan nilai yang mengikuti konvensi `implementation_status` pada [[05-Templates/Knowledge-Management/Revision-Proposal|Revision Proposal]] (TPL-010). **Bukan** status lifecycle GOV-004 dan **bukan** pembuktian keberhasilan.
- `implementation_references` — array referensi tertaut ke bukti pelaksanaan; `[]` bila belum ada.
- Nilai tunggal yang belum tersedia → `null`; koleksi kosong → `[]`.

### AM-C35 — Change scope classification

Untuk setiap resource yang terdampak, tentukan **authoritative source**. Change Request mendokumentasikan **usulan perubahan**, bukan konfigurasi runtime otoritatif.

| Resource type | Authoritative source | Peran Change Request |
|---|---|---|
| Identitas organisasional dan role | Agent Profile (TPL-011) | Merujuk perubahan; tidak menduplikasi profile |
| Delegated authority | Delegation Record (TPL-013) | Merujuk perubahan; tidak membuat delegasi |
| Konfigurasi runtime | Hermes Profiles | Merujuk konfigurasi aktual; tidak menduplikasi konfigurasi |
| Instruksi aktif | Instruksi runtime/profile | Merujuk instruksi yang akan berubah |
| Prosedur reusable | Hermes Skills | Merujuk skill yang akan berubah |
| Memori individual | Hermes Memory | Merujuk memori yang akan berubah |
| Konfigurasi engineering | GitHub Project Repository | Merujuk perubahan engineering; engineering SSOT tetap di repository |
| Konfigurasi credential | Authorized secret mechanism | **Tidak** menulis raw credential, secret value, atau token |

Aturan:

- Jangan menulis raw credential, secret value, token, atau private key pada instance mana pun.
- Hanya referensikan **nama** secret atau mechanism yang sah bila relevan; nilainya tidak pernah didokumentasikan di vault.
- Pemisahan **organizational authority** (kebijakan) dari **technical access** (runtime dan tooling) mengikuti GOV-006.

### AM-C36 — Baseline integrity verification

Sebelum implementasi, verifikasi dan catat:

1. **Identitas target** — resource yang diubah benar-benar yang dimaksud (agent, profile, skill, repository, atau credential mechanism).
2. **Revisi dan konfigurasi baseline** — `baseline_reference` menunjuk state aktual yang dapat diperiksa kembali.
3. **Scope approval** — approval yang ada mencakup perubahan yang diusulkan.
4. **Resource dependen** — resource lain yang bergantung pada target dan ikut terdampak.
5. **Constraint** — batasan, validitas, dan dependensi yang berlaku.

Catat timestamp verifikasi aktual pada `baseline_verified_at`.

- Perubahan HEAD repository secara umum **tidak otomatis** membatalkan baseline target — yang relevan adalah perubahan pada resource target itu sendiri.
- Jika isi atau konfigurasi target berubah setelah approval, **hentikan** implementasi, lakukan **reassessment**, dan dapatkan **approval baru** bila diperlukan (GOV-004, GOV-005, GOV-008).
- Perubahan material pada scope, resource, atau constraint memerlukan reassessment dan approval baru; perubahan non-material tetap harus tercatat.

## 5. Required Sections

1. **Change Summary**
2. **Target Agent and Baseline** — identitas target, `baseline_reference`, `baseline_verified_at`, dan hasil verifikasi (AM-C36).
3. **Background and Justification**
4. **Proposed Changes** — dirinci pada Change Scope Matrix.
5. **Authority and Access Impact**
6. **Runtime Configuration Impact**
7. **Memory and Knowledge Impact**
8. **Risks and Mitigation**
9. **Implementation Plan** — prasyarat, **authorized executor**, urutan langkah, dan titik henti (AM-C37).
10. **Validation and Rollback Plan** — kriteria validasi, **rencana rollback**, penanganan **partial failure**, dan **escalation** (AM-C37).
11. **Review Findings (kondisional)**
12. **Approval Decision (kondisional)**
13. **Linked Execution Evidence (kondisional)** — bukti eksekusi aktual terpisah dari baseline keputusan (AM-C38).

### Change Scope Matrix (wajib bila ada perubahan yang diusulkan)

Matriks berikut dapat dipakai ulang pada instance. Kolom `Change reference` memakai **local references** — bukan organizational identifier baru.

| Change reference | Target resource | Current state | Proposed state | Impact |
|---|---|---|---|---|
| (contoh ilustratif) | (contoh ilustratif) | (contoh ilustratif) | (contoh ilustratif) | (contoh ilustratif) |

**Contoh di atas hanya ilustrasi** dan tidak boleh terbawa sebagai actual change pada instance. Template ini **tidak** memuat actual change maupun actual proposal untuk dokumen existing.

Aturan pengisian:

- **Target resource** — nama resource yang dapat dilokalisasi dan, bila relevan, **authoritative source**-nya (AM-C35).
- **Current state** — state aktual pada baseline yang terverifikasi.
- **Proposed state** — state yang diminta; belum ada jaminan bahwa state ini akan diterapkan.
- **Impact** — dampak terhadap governance, runtime, resource lain, dan consumer downstream.

### AM-C37 — Implementation, validation, dan rollback

Isi Implementation Plan (bagian 9) dan Validation and Rollback Plan (bagian 10) sebagai berikut:

- **Implementation prerequisites** — prasyarat yang harus terpenuhi sebelum eksekusi dimulai (baseline terverifikasi, approval sah, akses resource tersedia, keamanan terpenuhi).
- **Authorized executor** — pihak yang **benar-benar** berwenang menjalankan implementasi, beserta dasar kewenangannya. Executor tidak otomatis berarti approver.
- **Risk assessment** — risiko menerapkan, risiko tidak menerapkan, dan mitigasi masing-masing.
- **Validation criteria** — kriteria yang terukur secara objektif dan menunjukkan perubahan berhasil; bedakan dari verification report.
- **Rollback plan** — langkah pemulihan yang **direncanakan** beserta prasyarat dan otorisasinya.
- **Partial failure** — penanganan bila hanya sebagian perubahan yang berhasil: cara mendeteksi, cara menghentikan langkah tersisa, dan cara merekam hasil parsial.
- **Escalation** — kondisi yang menghentikan pekerjaan dan mengeskalasi, serta ke siapa.

Aturan:

- **Rencana rollback bukan otorisasi rollback.** Pelaksanaan rollback memerlukan kewenangan terpisah kecuali sudah tercakup eksplisit dalam approval yang berlaku.
- **Jangan** mengimplementasikan usulan perubahan sebagai bagian dari pembuatan instance Change Request.
- Publikasi Git **bukan** approval maupun bukti keberhasilan (GOV-004).

### AM-C38 — Post-approval change evidence

Pisahkan lapisan berikut; jangan menggabungkannya:

| Lapisan | Arti | Sumber |
|---|---|---|
| Proposal | Usulan perubahan | Change Request itu sendiri |
| Approval | Keputusan atas proposal | Approval record atau evidence terpisah |
| Implementation | Realisasi perubahan | `implementation_status` dan `implementation_references` |
| Publication | Publikasi hasil | `implementation_references` |
| Verification | Hasil verifikasi aktual | Linked execution evidence |
| Rollback result | Hasil rollback bila terjadi | Linked execution evidence |

Aturan:

- **Approval dokumen tidak membuktikan implementation success.** `status: approved` tidak boleh disimpulkan berarti perubahan sudah diterapkan.
- `implementation_status` tidak disimpulkan dari `status` dokumen dan tidak disimpulkan dari `approval_references`.
- Gunakan **linked execution evidence** terpisah untuk mencatat realisasi, executor, hasil verifikasi, outstanding issues, dan timestamp aktual.
- **Approved change baseline dipertahankan** — jangan menimpa record change yang sudah approved untuk mencatat hasil eksekusi. Gunakan linked evidence atau authorized revision workflow (GOV-004).
- Jangan overwrite approved change records tanpa lifecycle yang diotorisasi.

## 6. Optional Sections

- **Alternative Options**
- **Related Revision Proposals**
- **Impact on Dependent Resources** — resource lain yang bergantung pada target dan harus diverifikasi ulang setelah perubahan.
- **Migration and Transition Notes** — urutan transisi bila perubahan memerlukan bertahap.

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

### Change request checks

- [ ] Perubahan pada approved governance tidak dilakukan melalui change request saja — gunakan TPL-010 bila berlaku.
- [ ] `implementation_status` tidak disimpulkan dari approval dokumen.
- [ ] Linked Execution Evidence hanya bila pelaksanaan benar-benar terjadi.
- [ ] `change_status` tidak tertukar dengan `status` dokumen atau `implementation_status`.
- [ ] Tidak ada prefix `REV-NNNNNN` yang dipakai pada Change Request yang bukan Revision Proposal.

### AM-C11 — Approval metadata checks

- [ ] `reviewer` dicatat hanya setelah penugasan review yang sah diberikan.
- [ ] Reviewer, author, recorder, dan publisher **tidak** diperlakukan sebagai approver otomatis.
- [ ] `approved_by` dan `approved_at` tetap `null` sebelum approval sah instance.
- [ ] Instance tidak mewarisi approval, author, identifier, atau timestamp master.

### AM-C34 — Revision proposal checks

- [ ] Target berupa approved organizational document → Revision Proposal terpisah dibuat; Change Request tidak menggantikannya.
- [ ] `revision_proposal_references` menunjuk proposal yang benar-benar ada, atau `[]` bila tidak berlaku.
- [ ] Target tanpa organizational ID tidak dipaksa menggunakan TPL-010; pending governance improvement dilaporkan, bukan dielakkan.

### AM-C35 — Change scope checks

- [ ] Setiap baris Change Scope Matrix menentukan authoritative source resource yang terpengaruh.
- [ ] Tidak ada konfigurasi runtime otoritatif yang diduplikasi di dalam instance.
- [ ] Tidak ada raw credential, token, atau secret value di dalam instance.

### AM-C36 — Baseline integrity checks

- [ ] `baseline_reference` menunjuk state aktual yang dapat diperiksa kembali.
- [ ] `baseline_verified_at` terisi atas timestamp verifikasi aktual — bukan perkiraan.
- [ ] Identitas target, scope approval, resource dependen, dan constraint sudah diverifikasi sebelum implementasi.
- [ ] Perubahan material sejak approval memicu reassessment dan approval baru bila diperlukan.

### AM-C37 — Implementation and rollback checks

- [ ] Implementation prerequisites teridentifikasi.
- [ ] Authorized executor teridentifikasi beserta dasar kewenangannya.
- [ ] Risk assessment mencakup risiko menerapkan dan risiko tidak menerapkan.
- [ ] Validation criteria terukur dan dapat diverifikasi.
- [ ] Rollback plan ada dan **tidak** diperlakukan sebagai otorisasi rollback.
- [ ] Partial failure dan escalation terdokumentasikan.

### AM-C38 — Post-approval evidence checks

- [ ] Proposal, approval, implementation, publication, verification, dan rollback result dibedakan.
- [ ] `implementation_status` dan `implementation_references` terisi hanya atas bukti aktual.
- [ ] Approved change baseline tidak ditimpa untuk mencatat hasil eksekusi.

### AM-C39 — Identity and SSOT checks

- [ ] Instance disimpan pada lokasi Change-Requests yang ditentukan bagian 3 — bila governance basis sah tersedia.
- [ ] Official instance creation **menunggu** valid governance basis; draft tidak diperlakukan sebagai record resmi.
- [ ] Namespace Change Request tidak dikarang; tidak ada identifier baru yang dialokasikan.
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
- [[05-Templates/Knowledge-Management/Revision-Proposal|Revision Proposal]] (`TPL-010`) — workflow revisi approved organizational document; restriction target organizational ID
- [[05-Templates/Agent-Management/Agent-Profile|Agent Profile]] (`TPL-011`) — authoritative source identitas organisasional dan role
- [[05-Templates/Agent-Management/Delegation-Record|Delegation Record]] (`TPL-013`) — authoritative source delegated authority
- [[05-Templates/Agent-Management/Approval-Record|Approval Record]] (`TPL-014`) — authoritative source keputusan approval
- [[03-Hermes/Governance/Authorization-Evidence/Template-Phase-3-Authorization|Template Phase 3 Authorization]] — bukti otorisasi pembuatan draft master; path eksplisit: `03-Hermes/Governance/Authorization-Evidence/Template-Phase-3-Authorization.md`
- [[03-Hermes/Governance/Authorization-Evidence/Template-Phase-3-Approval|Template Phase 3 Approval]] — bukti keputusan Owner dan scope koreksi Phase 3 (AM-C01–AM-C45, AD-01–AD-08); path eksplisit: `03-Hermes/Governance/Authorization-Evidence/Template-Phase-3-Approval.md`. Evidence ini berbeda dari creation authorization dan tidak dengan sendirinya merupakan final master approval, execution authorization, atau publication authorization.
- [[03-Hermes/Governance/Authorization-Evidence/Template-Phase-3-Final-Approval|Template Phase 3 Final Approval]] — Final master approval evidence; bukan authorization untuk tindakan atau publikasi di luar scope keputusan yang tercatat.
