
You will protect data stored in the database in two ways: **Transparent Data Encryption (TDE)** and **column-level encryption**.

---

## Big picture first

> [!info] Why encrypt the database (OWASP A04 Cryptographic Failures)
> 
> Data can be exposed in three places: **in transit** (over the network), **at rest** (stored in the database file), and **in use** (in the app's memory). This lab is about **data at rest**: if someone gets the data, they should not be able to read it. Sensitive fields (like a user's name) should never be stored as plain text.

> [!info] Two ways, two different attackers
> 
> - **TDE (Transparent Data Encryption):** the **database engine** encrypts its files on disk. It protects against someone who **steals the file, the disk or a backup**. It does _not_ protect against someone who can query the database, because the DBMS decrypts for them.
> - **Column-level encryption:** your **app** encrypts chosen columns _before_ sending them to the database, and decrypts when reading. The database only ever stores ciphertext, so even a DBA or a SQL injection attacker sees encrypted data. The key lives in the app, not in the database.

> [!info] Hashing is not encryption
> 
> - **Hash (the password column, Argon2id):** one way. You can check a password against it but never get the password back.
> - **Encryption (the name column):** two way. With the key you get the original back.
> 
> Use a hash when you only need to _verify_ (passwords). Use encryption when you need the original value again (names).

---

## I. Transparent Data Encryption (TDE)

TDE is **database dependent**: every DBMS does it differently.

### H2 Encryption

**Step 1:** Add the `CIPHER` option to the database URL. You also give H2 **two passwords in one field**: a _file password_ (to encrypt/decrypt the database file), a **space**, then the normal _user password_.

```properties
# H2 Datasource
spring.datasource.url=jdbc:h2:mem:restaurant;CIPHER=AES
spring.datasource.driver-class-name=org.h2.Driver
spring.datasource.username=test
spring.datasource.password=filepwd userpwd
```

Since Lab 3 your values come from `.env` and profiles, so the same thing looks like this:

```properties
# .env
SPRING_DATASOURCE_URL=jdbc:h2:mem:restaurant;CIPHER=AES
SPRING_DATASOURCE_USERNAME=test
SPRING_DATASOURCE_PASSWORD=filepwd userpwd
```

```properties
# application.properties
spring.profiles.active=test
```

The `test` profile (`application-test.properties`) already has the H2 driver, dialect and console settings from Lab 3.

> [!warning] Fixed from the lab `spring.datasource.driver.class.name` is a typo. The correct key is `spring.datasource.driver-class-name` (Spring ignores the lab's version and detects the driver itself).

> [!warning] `jdbc:h2:mem` has no file to encrypt `mem` means the database lives only in RAM and is wiped when the app stops. Nothing is written to disk, so there is no file for `CIPHER` to protect. The lab uses `mem` to show the **syntax** and the two-password login. To really encrypt at rest, use a file database, for example `jdbc:h2:file:./data/restaurant;CIPHER=AES`.

> [!tip] Lab passwords are examples `filepwd userpwd` is only for practice. Real passwords belong in `.env` (git-ignored) and should be long and random.

**Step 2:** Run the application (with the `test` profile active, so it uses H2).

**Step 3:** Open the H2 console at `http://localhost:8090/h2-console` and log in with:

- **Driver Class:** `org.h2.Driver`
- **JDBC URL:** `jdbc:h2:mem:restaurant;CIPHER=AES` (change the default URL, it must include `;CIPHER=AES`)
- **User Name:** `test`
- **Password:** `filepwd userpwd` (both passwords, with the space)

Run `SELECT * FROM USER_INFO;`. You see the data **already decrypted**.

**Step 4:** Keep in mind what file-level encryption does and doesn't do:

```
Attacker steals the database file   ->  sees encrypted gibberish   (protected)
Developer logs in through the DBMS  ->  DBMS decrypts, sees data   (NOT protected)
```

TDE protects the file **at rest**. Anyone who connects through the DBMS with valid credentials sees the plain data, which is why the H2 console shows decrypted rows.

### MySQL Encryption

> [!tip] Optional for you Your app uses PostgreSQL, and `mysql_restaurant` is stopped. Read this part, and only run it if you start that container (`docker start mysql_restaurant`).

**Step 5:** MySQL has three ways to turn encryption on (the lab says two but lists three):

1. Set the global default so **all new tables** are encrypted:

```sql
SET GLOBAL default_table_encryption=ON;
```

2. Add the option when you create a schema or a table:

```sql
CREATE SCHEMA test DEFAULT ENCRYPTION = 'Y';
CREATE TABLE t1 (c1 INT) ENCRYPTION = 'Y';
```

3. Alter an existing table:

```sql
ALTER TABLE t1 ENCRYPTION = 'Y';
```

**Step 6:** MySQL needs a **keyring plugin** to store the encryption key. **This lab skips it**, but a production server must have one.

> [!info] Why a keyring matters Encrypting data is only as safe as the key. The keyring keeps the key somewhere separate from the data files. Without one, MySQL typically refuses to create encrypted tables and gives an error about a missing master key.

**Step 7:** Check which tables are encrypted:

```sql
SELECT TABLE_SCHEMA, TABLE_NAME, CREATE_OPTIONS
FROM INFORMATION_SCHEMA.TABLES
WHERE CREATE_OPTIONS LIKE '%ENCRYPTION%';
```

Each encrypted table shows `ENCRYPTION='Y'` in `CREATE_OPTIONS`.

**Step 8:** Just like H2, when you `SELECT` from these tables you see **decrypted** data. The DBMS decrypts for you.

### PostgreSQL Encryption

**Step 9:** Standard PostgreSQL has **no built-in TDE**. It comes from third-party products or extensions:

- **EDB** (enterprise PostgreSQL): https://www.enterprisedb.com/blog/everything-need-know-postgres-data-encryption
- **Percona** (`pg_tde` extension): https://docs.percona.com/pg-tde/

Your Docker `postgres` image is the standard one, so TDE isn't available to you. That is why **column-level encryption (Part II)** is the one you will actually build.

**Step 10:** Same rule as before: TDE encrypts the database **file at rest**. An attacker with just the file sees encrypted data, but a developer who connects through PostgreSQL sees decrypted data.

---

## II. Column-Level Encryption

We use the `@Convert` annotation and an `AttributeConverter` class:

- **On write:** the converter encrypts the value before it goes to the database.
- **On read:** the converter decrypts the value after it comes back.
- It is **DBMS independent**, so it works with H2, MySQL or PostgreSQL.
- Even a developer using the DBMS sees the **encrypted** value, not the original.

**Step 1:** Any database works. Keep using PostgreSQL.

> [!warning] Clear the old users first Your `user_info` table already holds plain-text names (`jenny`, `boss`). After this lab, reading them makes the app try to decrypt plain text, which fails, and **login returns a 500**. Empty the table, then sign up again (and re-promote Boss as in Lab 3):
> 
> ```bash
> docker exec -it postgres_restaurant psql -U pattrick -d postgres -c "DELETE FROM user_info;"
> ```

![[Lab7/column_level_encryption.png]]

**Step 2:** Mark which attribute to encrypt in the `User` entity. We encrypt `name` only.

```diff
+import jakarta.persistence.Convert;
+import ku.restaurant.security.AttributeEncryptor;

 @Entity
 @Table(name = "user_info")
 public class User {

     @Id
     @GeneratedValue
     private UUID id;

     @Column(unique = true)
     private String username;

     private String password;

-    private String name;
+    @Convert(converter = AttributeEncryptor.class)
+    private String name;

     private String role;
     private Instant createdAt;
```

> [!info] Why `name` and not the others
> 
> - **`name`:** personal data that the app must read back, so it is encrypted (two way).
> - **`password`:** already hashed with Argon2id. It never needs to be turned back into the original, so encrypting it adds nothing.
> - **`username`:** the app searches by it (`findByUsername`, unique). An encrypted column can't be searched, sorted or indexed in a useful way, so the lab leaves it readable.

**Step 3:** Create `AttributeEncryptor` in the `security` package.

```java
package ku.restaurant.security;

import jakarta.annotation.PostConstruct;
import jakarta.persistence.AttributeConverter;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Component;

import javax.crypto.BadPaddingException;
import javax.crypto.Cipher;
import javax.crypto.IllegalBlockSizeException;
import javax.crypto.spec.SecretKeySpec;
import java.security.InvalidKeyException;
import java.security.Key;
import java.util.Base64;

@Component
public class AttributeEncryptor implements AttributeConverter<String, String> {

    @Value("${db.secret}")
    private String SECRET;

    private static final String AES = "AES";

    private Key key;
    private Cipher cipher;

    @PostConstruct
    public void init() throws Exception {
        key = new SecretKeySpec(SECRET.getBytes(), AES);
        cipher = Cipher.getInstance(AES);
    }

    @Override
    public String convertToDatabaseColumn(String attribute) {
        try {
            cipher.init(Cipher.ENCRYPT_MODE, key);
            return Base64
                    .getEncoder()
                    .encodeToString(cipher.doFinal(attribute.getBytes()));
        } catch (IllegalBlockSizeException | BadPaddingException
                 | InvalidKeyException e) {
            throw new IllegalStateException(e);
        }
    }

    @Override
    public String convertToEntityAttribute(String dbData) {
        try {
            cipher.init(Cipher.DECRYPT_MODE, key);
            return new String(
                    cipher.doFinal(
                            Base64.getDecoder().decode(dbData)));
        } catch (InvalidKeyException | BadPaddingException
                 | IllegalBlockSizeException e) {
            throw new IllegalStateException(e);
        }
    }
}
```

> [!info] How it works
> 
> - **`@Component`:** Spring creates this object for us.
> - **`implements AttributeConverter<String, String>`:** Hibernate calls it automatically for every column marked with `@Convert`.
> - **`convertToDatabaseColumn()`:** called when **writing** to the database. Encryption happens here.
> - **`convertToEntityAttribute()`:** called when **reading**. Decryption happens here.
> - **`Cipher` (`javax.crypto`) with `"AES"`:** the encryption algorithm. **`Base64`** turns the encrypted bytes into text, so they fit in a normal text column.
> - **`SECRET`:** the key. For AES it must be **16 or 32 characters** (16 = AES-128, 32 = AES-256). It is read from the property `db.secret`, which comes from `.env`.

> [!warning] Fixed from the lab The PDF breaks `AttributeConverter<String, String>` and the `{` onto separate lines. It is one line.

> [!warning] Weaknesses in the lab's version The lab's class works for practice, but has real problems:
> 
> - **`"AES"` alone means AES in ECB mode.** The same name always gives the **same** ciphertext, which leaks patterns (two users with the same name are visibly identical). Real code uses **AES-GCM with a random IV**.
> - **One shared `Cipher` object** is not thread-safe. Two requests at once can corrupt each other or throw errors.
> - **A `null` name** crashes it (`NullPointerException`).
> - `getBytes()` without a charset depends on the machine. Use UTF-8 explicitly.
> 
> The hardened version below fixes all four.

### Hardened version (optional, replaces the lab's class)

```java
package ku.restaurant.security;

import jakarta.annotation.PostConstruct;
import jakarta.persistence.AttributeConverter;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Component;

import javax.crypto.Cipher;
import javax.crypto.spec.GCMParameterSpec;
import javax.crypto.spec.SecretKeySpec;
import java.nio.charset.StandardCharsets;
import java.security.GeneralSecurityException;
import java.security.SecureRandom;
import java.util.Base64;

@Component
public class AttributeEncryptor implements AttributeConverter<String, String> {

    private static final String ALGORITHM = "AES/GCM/NoPadding";
    private static final int IV_LENGTH = 12;     // bytes
    private static final int TAG_LENGTH = 128;   // bits

    @Value("${db.secret}")
    private String secret;

    private SecretKeySpec key;
    private final SecureRandom random = new SecureRandom();

    @PostConstruct
    public void init() {
        byte[] bytes = secret.getBytes(StandardCharsets.UTF_8);
        if (bytes.length != 16 && bytes.length != 24 && bytes.length != 32)
            throw new IllegalStateException("db.secret must be 16, 24 or 32 characters");
        key = new SecretKeySpec(bytes, "AES");
    }

    @Override
    public String convertToDatabaseColumn(String attribute) {
        if (attribute == null) return null;
        try {
            byte[] iv = new byte[IV_LENGTH];
            random.nextBytes(iv);                       // new random IV every time

            Cipher cipher = Cipher.getInstance(ALGORITHM);
            cipher.init(Cipher.ENCRYPT_MODE, key, new GCMParameterSpec(TAG_LENGTH, iv));
            byte[] encrypted = cipher.doFinal(attribute.getBytes(StandardCharsets.UTF_8));

            byte[] result = new byte[iv.length + encrypted.length];   // IV + ciphertext
            System.arraycopy(iv, 0, result, 0, iv.length);
            System.arraycopy(encrypted, 0, result, iv.length, encrypted.length);
            return Base64.getEncoder().encodeToString(result);
        } catch (GeneralSecurityException e) {
            throw new IllegalStateException("Encryption failed", e);
        }
    }

    @Override
    public String convertToEntityAttribute(String dbData) {
        if (dbData == null) return null;
        try {
            byte[] data = Base64.getDecoder().decode(dbData);

            Cipher cipher = Cipher.getInstance(ALGORITHM);
            cipher.init(Cipher.DECRYPT_MODE, key, new GCMParameterSpec(TAG_LENGTH, data, 0, IV_LENGTH));
            byte[] decrypted = cipher.doFinal(data, IV_LENGTH, data.length - IV_LENGTH);
            return new String(decrypted, StandardCharsets.UTF_8);
        } catch (GeneralSecurityException e) {
            throw new IllegalStateException("Decryption failed", e);
        }
    }
}
```

What changed and why:

- **GCM + random IV:** the same name encrypts differently every time, and GCM also detects tampering. The IV is stored in front of the ciphertext, so it can be read back.
- **A new `Cipher` per call:** safe with many requests at once.
- **Null checks** and **UTF-8**.
- **Key length check at startup:** a wrong key fails when the app starts, not on the first signup.

</details>

**Step 4:** Add the key to `application.properties` and `.env`.

```properties
# application.properties
db.secret=${DB_SECRET}
```

```properties
# .env
DB_SECRET=YOUR_KEY
```

The key must be 16 or 32 characters. The lab suggests trying `F3229A0B371ED2D9441B830D21A390C3`.

> [!info] Key management
> 
> - That key is printed in the lab handout, so treat it as **public**. For anything real, make your own: `openssl rand -hex 16` prints 32 characters.
> - **Never reuse** `jwt.secret` as `db.secret`.
> - **If you lose or change the key, existing encrypted data can't be read.** Back the key up somewhere separate from the database.
> - `.env` is already in `.gitignore`, so the key stays out of git. A secrets manager such as HashiCorp Vault is the proper production answer (a topic for the DevSecOps course).

**Step 5:** Run the application and sign up. Then look in the database. The `name` column is **encrypted even when you use the DBMS**. It is only decrypted inside your app.

Sign up (**POST** `http://localhost:8090/api/auth/signup`). Remember the Lab 4 rules: name letters only, password at least 8 characters.

```json
{ "name": "Jenny", "username": "jenny", "password": "pr3ttypr3tty" }
```

**PostgreSQL** (your container user is `pattrick`, not the lab's `manager`):

```bash
docker exec -it postgres_restaurant psql -U pattrick -d postgres -c "SELECT * FROM user_info;"
```

**MySQL**

```bash
docker exec -it mysql_restaurant mysql -u root -p
```

```sql
use restaurant;
SELECT * FROM user_info;
```

**H2:** open `http://localhost:8090/h2-console/` and run `SELECT * FROM USER_INFO;`.

You should see something like this (from the lab):

```
 name                      | password                                  | role      | username
---------------------------+-------------------------------------------+-----------+---------
 Rirzbb95PzJPjNpR3EkLrA==  | $argon2id$v=19$m=16384,t=2,p=1$d2uoMCi... | ROLE_USER | jenny
```

![[Lab7/env_db_secret.png]]

- **`name`:** unreadable Base64 text. This is the encryption.
- **`password`:** an Argon2id hash. This is hashing, which is a different thing.
- **`username`, `role`:** plain text, because the app searches by them.

> [!tip] Check that decryption works too Log in as Jenny (**POST** `/api/auth/login`). Loading the user reads the `name` column, so a successful login proves the app decrypts it correctly. If decryption failed you would get a 500.

---

## TDE vs column-level: summary

- **TDE:** protects the **file, disk and backups**. The DBMS decrypts for anyone who connects. No code changes. Different for each DBMS.
- **Column-level:** protects against **anyone with database access** (a DBA, SQL injection). Works on any DBMS. The app holds the key. Encrypted columns can't be searched or sorted, and it needs code.
- **Best practice:** use both, so that stolen files **and** database-level access are covered.

## Common problems

- **Login returns 500 after adding `@Convert`:** old rows contain plain-text names. Run `DELETE FROM user_info;` and sign up again.
- **`Could not resolve placeholder 'db.secret'`:** `DB_SECRET` is missing from `.env`, or `db.secret=${DB_SECRET}` is missing from `application.properties`.
- **`Invalid AES key length`:** the key isn't 16, 24 or 32 characters. Check for spaces or a missing character.
- **`NullPointerException` in the converter:** a `null` name. Use the hardened version, which handles `null`.
- **H2 console says `Wrong user name or password`:** the JDBC URL must include `;CIPHER=AES`, and the password field needs both passwords with a space between them.
- **H2 data disappears when you restart:** `jdbc:h2:mem` is in-memory by design.
- **MySQL `ENCRYPTION='Y'` errors:** no keyring is loaded (Step 6). The lab skips it.
- **`psql: role "manager" does not exist`:** use your own username (`pattrick`), not the lab's.
- **The name looks readable in the database:** the `@Convert` line is missing on `name`, or you are looking at a row created before you added it.