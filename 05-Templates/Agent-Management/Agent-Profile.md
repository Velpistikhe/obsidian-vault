---
title: Agent Profile
document_id: TPL-011
template_id: TPL-011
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
tags: ['ai-office', 'templates', 'agents', 'profile']
---

# Agent Profile

## 1. Purpose

Agent Profile mendokumentasikan **identitas organisasional dan tanggung jawab** agent yang terdaftar.

Mengikuti [[03-Hermes/Governance/Naming-Conventions|Naming Conventions]] (GOV-008) dan [[03-Hermes/Governance/Agent-Access-Policy|Agent Access Policy]] (GOV-006).

- **Organizational Agent Profile ≠ Hermes runtime profile.** Profile vault adalah dokumentasi registrasi organisasional; konfigurasi runtime berada di Hermes Profiles (GOV-002).
- Pembuatan atau pembaruan profile **tidak** membuat, mengaktifkan, atau mengubah runtime agent.
- `status` (document lifecycle) **berbeda** dari `agent_status` (operational/registration context) dan dari `activation_status` bila digunakan.

- **AM-C01:** Authoritative organizational identity record (AD-01).
- **AM-C05:** `agent_id` hanya jika dialokasikan; `document_id` vs `agent_id` unresolved (AD-04).
- **AM-C06:** Registry = allocation index (AD-06).
- `agent_id` mengikuti pola `AGT-NNN` — **hanya** melalui workflow alokasi terotorisasi; template ini tidak mengalokasikan ID.
- Agent Registry (`03-Hermes/Agent-Registry/`) menyimpan identity index organisasional; registry entry **tidak** otomatis berarti aktivasi.
- **Intended role** (dokumentasi) harus dibedakan dari **actual runtime capabilities** yang diverifikasi terpisah.

### AM-C02 — Authority separation

Lima lapisan berikut **harus dibedakan** pada instance; peran atau hubungan pelaporan **tidak** otomatis memberikan lapisan otoritas lainnya.

| Lapisan | Makna | Memberikan lapisan lain? |
|---------|-------|---------------------------|
| Organizational role and responsibility | Peran dan tanggung jawab yang disetujui secara organisasi | Tidak |
| Reporting relationship | Siapa melapor kepada siapa secara organisasi | Tidak |
| Delegated authority | Otoritas yang didelegasikan melalui record delegasi yang sah | Tidak otomatis dari role atau reporting |
| Configured runtime permission | Izin atau batasan yang dikonfigurasi pada profil atau tooling runtime | Tidak otomatis dari delegasi organisasi; **tidak** membuktikan otoritas organisasi |
| Actual execution authority | Kewenangan aktual untuk mengeksekusi tindakan pada konteks tertentu | Memerlukan otorisasi yang berlaku **dan** prasyarat runtime yang terpenuhi |

Aturan:

- Dokumentasi role atau reporting **bukan** bukti delegated authority, configured permission, atau execution authority.
- Configured runtime permission **bukan** bukti organizational authority.
- Eksekusi aktual memerlukan otorisasi yang applicable serta bukti verifikasi terpisah bila dipersyaratkan.

### AM-C04 — Tahapan aktivasi agent

Delapan tahap berikut **berurutan dan terpisah**. Label tahap bersifat deskriptif, **bukan** enum lifecycle baru (selaras tahapan onboarding pada master terkait; TPL-017 merupakan master template terkait, bukan otoritas governance independen; penggunaannya mengikuti status lifecycle aktual dan governance yang berlaku).

| Tahap | Cakupan | Keluaran | Mengotorisasi aktivasi? |
|-------|---------|----------|-------------------------|
| 1. Organizational registration | Agent Profile dan alokasi `agent_id` bila applicable | Record identitas organisasional | Tidak |
| 2. Runtime profile creation | Profil Hermes | Profil tersedia | Tidak |
| 3. Runtime configuration | Instruksi, model, provider, tools, skills | Profil terkonfigurasi | Tidak |
| 4. Readiness assessment | Assessment kesiapan | Assessment dan daftar blocker | Tidak |
| 5. Activation recommendation | Rekomendasi tertulis assessor | Rekomendasi | Tidak |
| 6. Owner activation decision | Keputusan Owner | Record keputusan | Kewenangan aktivasi **hanya** dalam scope keputusan |
| 7. Authorized activation execution | Pelaksanaan oleh authorized executor | Bukti pelaksanaan | Tidak menggantikan tahap 6 |
| 8. Post-activation verification | Verifikasi hasil aktual | Bukti verifikasi dengan evidence aktual | Tidak |

Registration, creation, configuration, readiness, dan recommendation **tidak** mengotorisasi aktivasi. Keputusan Owner pada tahap 6 harus dibedakan dari execution authority pada tahap 7. Aktivasi hanya boleh dilaksanakan oleh executor yang secara eksplisit diotorisasi, dalam approved action, resource, scope, constraints, dan applicable validity, setelah seluruh technical prerequisites terpenuhi. Approval keputusan aktivasi dan execution authorization dapat dicatat dalam evidence yang sama apabila masing-masing kewenangan dinyatakan secara eksplisit dan governance yang berlaku memperbolehkannya; jangan mengasumsikan execution authority hanya dari keputusan aktivasi. Tahap 7 yang selesai **belum** berarti tahap 8 terverifikasi.

### AM-C04 — Deactivation dan revocation

| Langkah | Makna | Otomasi? |
|---------|-------|----------|
| Authorized deactivation or revocation decision | Keputusan Owner atau otoritas yang sah untuk menonaktifkan atau mencabut | Keputusan terdokumentasi **tidak** otomatis menonaktifkan profil runtime |
| Withdrawal of applicable organizational authority | Pencabutan otoritas organisasi yang masih berlaku | Memerlukan record yang applicable |
| Safe stopping of dependent work | Penghentian aman pekerjaan yang bergantung pada agent | Manual sampai mekanisme terpusat terverifikasi |
| Authorized technical access removal | Penghapusan atau pembatasan akses teknis sesuai otorisasi | Memerlukan eksekutor terotorisasi; **tidak** mengikuti otomatis dari keputusan dokumen saja |
| Actual verification | Bukti bahwa akses dan status runtime sesuai keputusan | Wajib evidence aktual |
| Partial failure and escalation | Kegagalan sebagian atau kebutuhan eskalasi | Catat scope yang gagal; eskalasi ke Owner |

Keputusan deactivation atau revocation yang tercatat pada vault **tidak** otomatis menonaktifkan Hermes runtime profile atau menghapus configured access. Verifikasi aktual wajib.

### Batasan governance (berlaku untuk master dan instance)

Pernyataan mengenai capability status, setup actor, registry availability, dan implementation readiness yang menggambarkan Phase 3 preparation baseline merupakan konteks historis, bukan permanent governance requirement. Verifikasi keadaan aktual terhadap GOV-002, applicable governance, dan evidence terkini sebelum mengandalkannya. Perubahan keadaan teknis tidak dengan sendirinya mengubah organizational authority atau governance yang berlaku.

- **AM-C12:** Klaim status kapabilitas mengikuti klasifikasi authoritative pada [[03-Hermes/Governance/Information-Architecture|Information Architecture]] (GOV-002) — **Operational**, **Available**, **Pending Verification**, atau **Planned** sebagai klasifikasi terpisah. **Jangan** menyamakan **Planned** dengan **Pending Verification**. Jangan memperkenalkan status kapabilitas baru di luar klasifikasi GOV-002.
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

**Owner-approved target (AD-01, AD-06) — not implemented at Phase 3 preparation baseline; verify actual implementation before official use:** `03-Hermes/Agent-Registry/{Agent-ID}/Agent-Profile.md`; registry `03-Hermes/Agent-Registry/Agent-Registry.md`. Folder by `AGT-NNN`, not display/runtime name. Registry = allocation index, not full profile copy. Official instance menunggu governance basis (AD-05).

## 4. Generated Metadata

Blueprint — **bukan** metadata dokumen siap publikasi. `document_id` instance mengikuti GOV-008, bukan namespace `TPL`. **Jangan** memasukkan identitas, approval, author, atau timestamp master sebagai nilai aktual instance.

```yaml
title: null
document_id: null
document_type: agent_profile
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
# --- konteks agent ---
agent_id: null
agent_name: null
role: null
agent_status: null
runtime_profile_reference: null
supervisor_reference: null
assigned_project_references: []
delegation_references: []
approval_references: []
```


### AM-C03 — Four-layer resource access

| Resource | Intended | Authorized | Configured | Verified effective | Evidence | Verified at |
|----------|----------|------------|------------|--------------------|----------|-------------|

Tanpa credential values. Configured ≠ verified.

**Applicability guidance** — setiap baris resource pada instance wajib memuat evidence spesifik resource dan `Verified at` bila verified effective diklaim. Keputusan not-applicable memerlukan penjelasan.

| Kategori resource | Pembedaan yang wajib | Evidence yang diharapkan |
|-------------------|----------------------|---------------------------|
| Shared Knowledge Base | Intended vs authorized publish/read; configured path atau skill; verified effective akses aktual | Referensi vault path, hasil pull/publish terotorisasi, atau bukti baca tanpa secret |
| Workspace | Intended working area vs authorized scope | Path workspace, bukti checkout atau akses tanpa credential |
| Project repositories | Intended branch/scope vs configured remote access | Referensi repo; tidak menulis token |
| Tools | Tool yang diizinkan vs yang dikonfigurasi pada profil | Daftar tool aktual; uji minimal bila critical |
| Skills | Skill yang diizinkan vs yang terpasang | Path skill; verifikasi load bila diperlukan |
| Individual memory | Isolasi yang diharapkan vs konfigurasi aktual | Status GOV-002 pada preparation baseline (Pending Verification); verifikasi keadaan aktual; bukan klaim operational tanpa bukti |
| External services and APIs | Layanan yang diizinkan vs koneksi terkonfigurasi | Nama layanan dan mekanisme otorisasi; **tanpa** nilai kredensial |
| Credentials and authorized secret mechanisms | Mekanisme yang diotorisasi vs yang dikonfigurasi | Hanya referensi ke vault atau secret store; **tanpa** raw credentials |
| Kanban and multi-agent coordination | Koordinasi yang direncanakan vs integrasi aktual | Status GOV-002 untuk Hermes Kanban Integration dan Multi-Agent Coordination; not-applicable bila agent tidak berpartisipasi — jelaskan |

## 5. Required Sections

1. **Agent Identity**
2. **Role and Responsibilities**
3. **Organizational Reporting**
4. **Operating Scope**
5. **Authority and Delegation References**
6. **Resource and Access Boundaries**
7. **Runtime Profile Reference**
8. **Skills and Capability References**
9. **Memory Isolation Requirements**
10. **Activation Readiness**
11. **Approval and Change History**

## 6. Optional Sections

- **Related Documents**
- **Runtime Configuration Change Log**
- **Risk and Compliance Notes**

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


### Agent Profile checks

- [ ] `agent_id` hanya terisi bila benar-benar dialokasikan (`AGT-NNN`).
- [ ] `agent_status` tidak tertukar dengan `status` dokumen.
- [ ] Tidak ada klaim permission, delegasi, atau aktivasi tanpa bukti.
- [ ] `runtime_profile_reference` merujuk konfigurasi runtime yang benar-benar ada — bukan placeholder operasional.
- [ ] Pemisahan AM-C02 (role, reporting, delegasi, configured permission, execution authority) tercermin pada konten instance.
- [ ] Baris four-layer access (AM-C03) memuat evidence dan timestamp verifikasi bila verified effective diklaim.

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
