---
title: Delegation Record
document_id: TPL-013
template_id: TPL-013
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
tags: ['ai-office', 'templates', 'agents', 'delegation']
---

# Delegation Record

## 1. Purpose

- **AM-C13–C20:** Centralized delegation records (AD-02); granted_by/granted_to (AM-C14); validity, subdelegation, revocation; SSOT.


Delegation Record mendokumentasikan **authority yang benar-benar didelegasikan** sesuai GOV-005 dan GOV-006.

- `delegation_id` mengikuti `DEL-NNNNNN` (GOV-008) — dialokasikan hanya melalui workflow terotorisasi; template **tidak** menciptakan delegasi aktual.
- `delegation_status` **berbeda** dari `status` dokumen.
- Delegasi hanya berlaku dalam authority pihak yang memberikan.
- **AM-C18 — Subdelegation Boundary:** Subdelegation tidak berlaku secara default; hanya diperbolehkan apabila secara eksplisit diotorisasi dan tidak melebihi delegasi asal (GOV-005, GOV-006).
- Authorized actions, authorized resources, scope, constraints, dan validity subdelegation tidak boleh melampaui authority yang masih berlaku pada parent delegation.
- Verifikasi basis authority, izin subdelegation, dan applicable parent delegation sebelum memberikan atau menggunakan subdelegation.
- Dokumentasikan `parent_delegation_reference` bila berlaku sesuai AM-C15. Jika referensi atau evidence yang diwajibkan belum tersedia, tunda tindakan yang bergantung pada authority tersebut.
- Perubahan, expiry, atau revocation pada parent delegation memerlukan pemeriksaan ulang terhadap keberlakuan dependent subdelegation. Jangan mengasumsikan technical permission telah berubah tanpa execution dan verification evidence.
- Delegasi organisasional **bukan** technical permission runtime.
- Jika delegasi expired atau revoked, dependent actions harus dihentikan secara aman — **tanpa** mengklaim technical revocation terjadi tanpa execution dan verification evidence.

### AM-C15 — Delegation Authority Chain

Setiap instance wajib mengidentifikasi **dasar otoritas** yang berlaku bagi delegasi. Field blueprint `authority_source_references` dan `parent_delegation_reference` mendukung dokumentasi; **wajib diisi pada instance** bila policy atau authorization basis yang berlaku menetapkan referensi wajib.

| Elemen | Apa yang dicatat |
|--------|------------------|
| Pihak yang mendelegasikan (`granted_by`) | Identitas pihak yang memberikan delegasi |
| Basis authority pemberi delegasi | Otoritas organisasi yang **benar-benar berlaku** pada pemberi pada saat delegasi |
| `authority_source_references` | Record approval, kebijakan, atau authorization evidence yang **applicable** — path eksplisit atau referensi yang dapat diverifikasi |
| `parent_delegation_reference` | Delegasi induk bila delegasi merupakan rantai lanjutan — **null** bila tidak berlaku |
| `approval_references` | Keputusan approval yang mendukung delegasi bila applicable |

Aturan wajib:

- Bila [[03-Hermes/Governance/Approval-Policy|Approval Policy]] (GOV-005), [[03-Hermes/Governance/Agent-Access-Policy|Agent Access Policy]] (GOV-006), atau authorization basis yang berlaku **mengharuskan** referensi, instance **wajib** mencantumkannya — **jangan** mengganti dengan asumsi atau identitas palsu.
- **Jangan** menciptakan identifier, namespace, atau skema referensi mandatory yang **belum** disetujui governance.
- Referensi yang hilang, schema yang belum ditetapkan, atau bukti yang tidak tersedia **wajib** dilaporkan sebagai **limitation** pada instance — bukan diisi dengan placeholder otoritatif.
- Pencatatan limitation tidak menggantikan pemenuhan referensi otoritas yang diwajibkan. Tunda penggunaan resmi atau tindakan yang bergantung pada otoritas tersebut sampai persyaratan yang berlaku terpenuhi.
- Delegasi **hanya** dalam lingkup authority pihak `granted_by` yang masih berlaku.

### AM-C16 — Delegation Scope and Preconditions

Delegated authority pada instance **wajib** mengidentifikasi secara eksplisit:

| Elemen | Apa yang dicatat |
|--------|------------------|
| Authorized actions | Tindakan yang diotorisasi — daftar atau deskripsi terbatas yang dapat diverifikasi |
| Authorized resources | Resource spesifik (path, repo, vault area, tool, skill, dll.) — **bukan** asumsi seluruh proyek |
| Authorized scope | Ruang lingkup delegasi dan batasannya |
| Applicable constraints | Kendala operasional, larangan, dan syarat kepatuhan |
| Operational preconditions | Prasyarat organisasi sebelum eksekusi (approval lanjutan, registrasi, dll.) |
| Runtime prerequisites | Profil, permission terkonfigurasi, verifikasi GOV-002, dan bukti teknis lain yang harus terpenuhi |

Aturan wajib:

- **Penugasan proyek saja tidak mengotorisasi setiap resource dalam proyek tersebut.**
- **Delegasi organisasional tidak secara independen menetapkan technical permission runtime.**
- Eksekusi hanya dalam **authorized actions**, **authorized resources**, dan **constraints** yang terdokumentasi serta dalam **validity** yang berlaku.
- Authority atau prasyarat yang tidak memadai **wajib** memicu penghentian aman dan eskalasi — bukan eksekusi lanjutan.

### AM-C19 — Revocation and Technical Access

Aspek berikut harus dibedakan. Dokumentasi instance wajib membedakan keputusan organisasi dari pelaksanaan dan verifikasi teknis. Urutan pelaksanaan mengikuti otorisasi, kebutuhan penghentian aman, dan prasyarat yang berlaku.

| Langkah | Makna | Execution and verification boundary |
|---------|-------|----------|
| Authorized revocation decision | Keputusan yang sah untuk mencabut atau menarik delegasi | Keputusan terdokumentasi **tidak** otomatis mencabut permission runtime |
| Organizational withdrawal of delegated authority | Pencabutan otoritas organisasi yang masih berlaku | Memerlukan record delegasi atau approval yang applicable |
| Safe cessation of affected work | Penghentian aman pekerjaan yang bergantung pada delegasi | Manual atau terotorisasi sampai mekanisme terpusat terverifikasi |
| Technical permission removal | Penghapusan atau pembatasan akses teknis sesuai otorisasi | Memerlukan eksekutor terotorisasi; **tidak** mengikuti otomatis dari keputusan dokumen saja |
| Verification of actual removal result | Bukti bahwa akses dan status runtime sesuai keputusan | Wajib evidence aktual; boleh **pending**, **incomplete**, atau **partial** bila belum diverifikasi |

Aturan wajib:

- Keputusan revocation **tidak** otomatis membuktikan technical permission removal.
- **Jangan** menyatakan implementasi revocation **selesai penuh** tanpa evidence applicable.
- Cantumkan `revocation_references` bila approval atau authorization evidence applicable tersedia — **jangan** mengarang identifier atau skema yang tidak didukung governance.
- Field `revocation_references` pada blueprint mendukung jejak bukti; keterbatasan schema dilaporkan tanpa menambah field mandatory yang tidak disetujui.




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

**Owner-approved (AD-02, AD-06) — not implemented at Phase 3 preparation baseline; verify actual implementation before official use:** `03-Hermes/Governance/Delegations/{Delegation-ID}.md`; registry `03-Hermes/Governance/Delegations/Delegation-Registry.md`.

### AM-C20 — Delegation Historical Integrity

- Pertahankan riwayat delegasi yang expired atau revoked sesuai GOV-005 dan GOV-006.
- Jangan menghapus atau menimpa record delegasi historis sehingga riwayat authority, scope, constraints, validity, atau revocation hilang.
- Catat alasan revocation, pihak yang mencabut, dan timestamp aktual apabila relevan, berdasarkan evidence yang benar-benar tersedia.
- Gunakan authorized revision workflow, linked evidence, atau mekanisme pencatatan yang berlaku tanpa menghilangkan riwayat sebelumnya.
- Optional Historical Delegation Chain merupakan bagian tambahan untuk penyajian konteks; sifat optional bagian tersebut tidak menghapus kewajiban preservation terhadap actual delegation history.
- Preservation record tidak membuktikan bahwa delegated authority masih berlaku atau technical permission masih efektif.

## 4. Generated Metadata

Blueprint — **bukan** metadata dokumen siap publikasi. `document_id` instance mengikuti GOV-008, bukan namespace `TPL`. **Jangan** memasukkan identitas, approval, author, atau timestamp master sebagai nilai aktual instance.

```yaml
title: null
document_id: null
document_type: delegation_record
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
# --- konteks delegasi ---
delegation_id: null
granted_by: null
granted_to: null
authority_source_references: []
parent_delegation_reference: null
delegation_status: null
authorized_actions: []
authorized_resources: []
scope_constraints: null
valid_from: null
valid_until: null
subdelegation_allowed: null
approval_references: []
revocation_references: []
```


### AM-C17 — Delegation Validity and Effective Time

Pemisahan dimensi wajib:

| Dimensi | Makna |
|---------|-------|
| Organizational approval decision time | Waktu keputusan approval organisasi yang mendukung delegasi (bila applicable) |
| Delegation effective time | Waktu delegasi **berlaku** bagi pihak yang menerima (`valid_from` dan konteks efektif) |
| Applicable validity period | Periode berlakunya delegasi (`valid_from`, `valid_until`) |
| Instance document approval metadata | Metadata approval dokumen instance; hanya berdasarkan persetujuan dokumen instance yang sah. |
| Master template approval metadata | Metadata approval master template; tidak diwariskan sebagai approval instance atau keputusan delegasi. |
| Configured technical permissions | Permission yang dikonfigurasi pada runtime — **tidak** otomatis sama dengan delegasi organisasi |
| Verified runtime capability | Kapabilitas aktual yang diverifikasi dengan evidence terpisah |

Aturan wajib:

- **`valid_from` atau `valid_until` yang kosong tidak berarti authority tanpa batas.** Interpretasi unlimited **wajib** dihindari; catat keterbatasan bila field belum dapat diisi sesuai fakta.
- **Jangan** membuat efektivitas organisasional secara otomatis bergantung pada verifikasi teknis **kecuali** governance yang disetujui secara eksplisit menetapkan dependensi tersebut.
- Eksekusi teknis **wajib** menghormati otorisasi organisasi yang berlaku **dan** technical prerequisites yang terpisah.
- **Jangan** melemahkan persyaratan pencatatan hanya karena schema blueprint tidak memiliki field ideal; laporkan governance atau schema limitation tanpa menciptakan field mandatory yang tidak disetujui.
- Validity memakai ISO 8601 + timezone (GOV-008) bila nilai diisi.

## 5. Required Sections

1. **Delegation Summary**
2. **Delegating Authority**
3. **Delegate Identity**
4. **Authorized Actions**
5. **Authorized Resources**
6. **Scope and Constraints**
7. **Validity and Conditions**
8. **Prohibited Actions**
9. **Subdelegation Rules**
10. **Runtime Permission Boundary**
11. **Revocation and Expiry**
12. **Evidence and Traceability**

## 6. Optional Sections

- **Historical Delegation Chain**
- **Related Approval Records**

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


### Delegation checks

- [ ] **AM-C15:** Basis authority, `authority_source_references`, dan rantai delegasi (`parent_delegation_reference` bila berlaku) terdokumentasi; limitation dilaporkan bila referensi wajib belum tersedia.
- [ ] **AM-C16:** Authorized actions, authorized resources, scope, constraints, operational preconditions, dan runtime prerequisites teridentifikasi; tidak ada asumsi scope proyek penuh.
- [ ] **AM-C17:** Pemisahan waktu keputusan, efektif, validity, approval instance, configured permission, dan verified capability tercermin; `valid_from`/`valid_until` kosong tidak ditafsirkan sebagai unlimited.
- [ ] **AM-C19:** Revocation membedakan keputusan, withdrawal organisasi, penghentian aman, technical removal, dan verifikasi aktual; tidak mengklaim penyelesaian penuh tanpa evidence.
- [ ] `delegation_id` terisi hanya bila benar-benar dialokasikan.
- [ ] `subdelegation_allowed` default `null` atau false semantics — bukan true tanpa keputusan eksplisit.
- [ ] **AM-C18:** Subdelegation hanya digunakan apabila diotorisasi secara eksplisit, tidak melampaui parent delegation, dan authority yang menjadi dasarnya masih berlaku.
- [ ] **AM-C20:** Expired atau revoked delegation history dipertahankan; perubahan dan revocation dapat ditelusuri tanpa menghapus riwayat authority sebelumnya.
- [ ] Validity memakai ISO 8601 + timezone (GOV-008).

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
- [[03-Hermes/Governance/Authorization-Evidence/Template-Phase-3-Approval|Template Phase 3 Approval]] — bukti **approval** koreksi dan scope finalisasi (AM-C01–AM-C45, AD-01–AD-08); path eksplisit: `03-Hermes/Governance/Authorization-Evidence/Template-Phase-3-Approval.md`. Record approval **berbeda** dari creation authorization di atas. Status dan versi master mengikuti frontmatter aktual. Final master approval dan publication authority merupakan keputusan terpisah yang harus dapat ditelusuri ke evidence yang berlaku. Bukti approval ini tidak merupakan otorisasi publikasi kandidat; publication authorization memerlukan keputusan terpisah yang berlaku.
- [[03-Hermes/Governance/Authorization-Evidence/Template-Phase-3-Final-Approval|Template Phase 3 Final Approval]] — Final master approval evidence; bukan authorization untuk tindakan atau publikasi di luar scope keputusan yang tercatat.
