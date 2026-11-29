
**Course:** 01219325 Software Development Security  
**Source:** `After Midterm/References/Lec 11 Database Encryption.pdf`  
**Lab:** [[Lab 7 - Database Encryption (Restaurant API)]] · PDF `After Midterm/References/Lab 7 - Database Encryption.pdf`

## Outline

1. Data at rest vs in transit
2. Storing symmetric keys safely
3. Database security basics (beyond encryption)
4. Two encryption styles: TDE / file-level vs column-level
5. TDE examples (MySQL, H2, cloud RDS)
6. Column-level encryption in the app (Lab 7)
7. Choosing between them

---

## 1. Secured data: at rest and in transit

Encrypt data **at rest** and **in transit** (often with **symmetric** crypto for bulk data).

| Where | Threat | Typical control |
| --- | --- | --- |
| **At rest** | Stolen disk, stolen DB file, stolen backup | **Database encryption** (this lecture) |
| **In transit** | Network eavesdropping / MITM | **SSL / TLS** (see [[14.2 - Transport Layer Security & Digital Certificates]]) |

> [!info] Lab framing (OWASP A04 Cryptographic Failures)
> - Data can leak **in transit**, **at rest**, or **in use** (memory)
> - This topic is **at rest**: if someone gets the stored bytes, they should not read sensitive fields as plain text

---

## 2. Storage of symmetric keys

Challenge of symmetric crypto: **where do the keys live?**

Deck rules:

- **Never store an encryption key on the same system as the encrypted data** when you can avoid it
- For sensitive keys, consider **split knowledge**: two people each hold half of the key and must cooperate to rebuild it
- Use **key vaults** / secrets management

> [!tip] Lab practice vs production
> - Lab: `db.secret=${DB_SECRET}` in `.env` (git-ignored)
> - Better: secrets manager (e.g. HashiCorp Vault, cloud KMS) — often covered in DevSecOps

---

## 3. Database security (MySQL docs angle)

Encryption is one layer. Deck also lists:

| Practice | Idea |
| --- | --- |
| Run DB as a **normal user**, not root | Limit blast radius of compromise |
| **Grants** for fine-grained access | Who may read/write which tables |
| Encrypt the database (**at rest**) | This lecture |
| Encrypted connections (**SSL/TLS**) | Protect client ↔ DB traffic |

---

## 4. Two ways to encrypt a database

| Approach | Where encryption happens | App code change? |
| --- | --- | --- |
| **Transparent Data Encryption (TDE)** / file-level | DBMS encrypts files on disk | Usually **no** — config only |
| **Column-level encryption** | Application encrypts chosen fields before write | **Yes** — encrypt/decrypt in code |

> [!info] Two ways, two attackers (Lab 7)
> - **TDE:** protects against someone who **steals the file, disk, or backup**. Does **not** protect against someone who can **query** the DB — the DBMS decrypts for them
> - **Column-level:** DB only stores ciphertext — even a **DBA** or **SQL injection** attacker sees ciphertext. Key lives with the **app**, not in the DB

### Hashing ≠ encryption

| | Hash (e.g. password Argon2id) | Encryption (e.g. name AES) |
| --- | --- | --- |
| Direction | **One-way** — verify, never recover | **Two-way** — recover with the key |
| Use when | You only need to **check** (passwords) | You need the **original** value again (PII names) |

---

## 5. Transparent Data Encryption (TDE)

### What it is

- Encrypts database **files on disk** (“data at rest”)
- **Real-time** encrypt on write / decrypt on read through the DBMS
- Helps against **physical theft** of storage / offline access to raw files or backups
- Vendors: Oracle, Microsoft, IBM, … — usually **config + key management**
- **Transparent to applications** — no app rewrite

### What you see

| Who / how | What they see |
| --- | --- |
| Attacker opens the **raw DB file** without DBMS | Encrypted gibberish |
| Developer / attacker queries through the **DBMS** with credentials | **Decrypted** data (DBMS unlocks it) |

So TDE is **not** a substitute for AuthZ or for hiding data from DBAs.

### Examples from the deck / lab

**MySQL** — add encryption when creating/altering schema or table (needs **keyring** in real deployments; lab often skips installing it):

```sql
SET GLOBAL default_table_encryption=ON;

CREATE SCHEMA test DEFAULT ENCRYPTION = 'Y';
CREATE TABLE t1 (c1 INT) ENCRYPTION = 'Y';
ALTER TABLE t1 ENCRYPTION = 'Y';
```

Check:

```sql
SELECT TABLE_SCHEMA, TABLE_NAME, CREATE_OPTIONS
FROM INFORMATION_SCHEMA.TABLES
WHERE CREATE_OPTIONS LIKE '%ENCRYPTION%';
```

**H2** — `CIPHER` on the JDBC URL + **file password** and **user password** in one field (space-separated):

```properties
spring.datasource.url=jdbc:h2:mem:restaurant;CIPHER=AES
spring.datasource.username=test
spring.datasource.password=filepwd userpwd
```

> [!warning] Lab caveat on `h2:mem`
> - In-memory DBs have **no file on disk**, so `CIPHER` does not really protect at-rest files
> - Lab uses it to show **syntax** and two-password login
> - Real at-rest H2: e.g. `jdbc:h2:file:./data/restaurant;CIPHER=AES`

H2 console: JDBC URL must include `;CIPHER=AES`; password = `filepwd userpwd`. Data appears **already decrypted** in the console.

**Cloud file-level (deck):** Amazon **AWS RDS** — check **Enable encryption** (keys via **AWS KMS**). Still transparent to the app.

**PostgreSQL (lab):** native TDE often via **third-party** extensions (e.g. EDB, Percona) — not a single built-in checkbox like some commercial DBs.

---

## 6. Column-level encryption (application-level)

### What it is

- App encrypts **specific columns** (PII / sensitive fields) before insert/update, decrypts on read
- **DBMS-independent**
- Whether you use the DBMS UI or not, stored values stay **ciphertext**
- Even a **database administrator** cannot read the original PII without the app key

### Lab 7 pattern (Spring / JPA)

1. Mark the field: `@Convert(converter = AttributeEncryptor.class)` on e.g. `User.name`
2. Implement `AttributeConverter<String, String>`:
   - `convertToDatabaseColumn` → **encrypt** (write)
   - `convertToEntityAttribute` → **decrypt** (read)
3. Use AES (lab) + Base64 so ciphertext fits in a string column
4. Key from env: `db.secret=${DB_SECRET}` (length **16 or 32** for AES-128/256)

> [!info] Why encrypt `name` but not password / username (lab)
> - **`name`:** need the original later → encrypt
> - **`password`:** already **hashed** (Argon2id) → no decrypt needed
> - **`username`:** used in `findByUsername` / unique index → encrypted values are hard to search/sort/index usefully → left plain in the lab

After enabling converters, **clear old plain-text rows** and sign up again — decrypting old plain text as ciphertext fails (often **500** on login).

> [!warning] Lab crypto is for teaching
> - `"AES"` alone often means **ECB** — same plaintext → same ciphertext (pattern leak)
> - Shared `Cipher` instance is **not thread-safe**
> - Prefer AES-GCM + random IV, UTF-8, null-safe converters, and a real vault for keys in production

---

## 7. Summary — which to choose

| | **TDE / file-level** | **Column-level** |
| --- | --- | --- |
| Protects against | Physical theft of files / disks / backups | Unauthorized **queries** (DBA, SQLi) seeing PII |
| App changes | None (config) | Required |
| Who decrypts | DBMS | Application |
| Search/sort on field | Normal | Hard on encrypted columns |
| Performance | DBMS cost | App crypto cost |
| DBMS-specific? | Yes | No |

Deck: choose based on threat — **theft of media** vs **unauthorized access inside the database**.

Lab best practice: **use both** when you can — stolen files **and** DB-level access covered.

---

## Takeaways

- At rest ≠ in transit — DB encryption vs TLS answer different threats  
- Keep keys **away** from the data (vaults, split knowledge, env/KMS)  
- **TDE** = transparent, protects offline files; DBMS users still see plain data  
- **Column encryption** = app-level ciphertext in the table; admins see ciphertext; needs code + careful key handling  
- **Hash** passwords; **encrypt** values you must read back  
- Lab 7: H2/MySQL/RDS TDE demos + JPA `@Convert` for `name`
