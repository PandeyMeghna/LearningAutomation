# Password Storage: Hashing, Salting and Modern Practice

Up: [Authentication & Authorization](README.md)

## Table of Contents

- [What Is This About?](#what-is-this-about)
- [1. The Problem First: The Database Gets Stolen](#1-the-problem-first-the-database-gets-stolen)
- [2. A Simple Analogy: The Meat Grinder](#2-a-simple-analogy-the-meat-grinder)
- [3. Hashing vs Encryption](#3-hashing-vs-encryption)
- [4. What Is a Salt?](#4-what-is-a-salt)
- [5. Why the Algorithm Must Be Slow](#5-why-the-algorithm-must-be-slow)
- [6. Sign-Up and Login, Step by Step](#6-sign-up-and-login-step-by-step)
- [7. What the Users Table Looks Like](#7-what-the-users-table-looks-like)
- [8. C# Examples](#8-c-examples)
  - [Example 1: ASP.NET Core Identity's PasswordHasher](#example-1-aspnet-core-identitys-passwordhasher)
  - [Example 2: PBKDF2 by hand, to see each step](#example-2-pbkdf2-by-hand-to-see-each-step)
- [9. Other Protections Around Passwords](#9-other-protections-around-passwords)
- [10. Common Mistakes](#10-common-mistakes)
- [11. Where Used in Real Projects](#11-where-used-in-real-projects)
- [12. And When You Use Entra ID?](#12-and-when-you-use-entra-id)
- [13. Interview Questions](#13-interview-questions)
  - [Q1. How should passwords be stored in a database?](#q1-how-should-passwords-be-stored-in-a-database)
  - [Q2. Why not encrypt passwords instead of hashing them?](#q2-why-not-encrypt-passwords-instead-of-hashing-them)
  - [Q3. What is a salt and why is it needed?](#q3-what-is-a-salt-and-why-is-it-needed)
  - [Q4. Why is SHA-256 not good enough for passwords?](#q4-why-is-sha-256-not-good-enough-for-passwords)
  - [Q5. What is a pepper?](#q5-what-is-a-pepper)
  - [Q6. How do you upgrade old password hashes to a stronger algorithm?](#q6-how-do-you-upgrade-old-password-hashes-to-a-stronger-algorithm)

---

## What Is This About?

If your application has its **own** login (not Entra ID or Google), you must keep users' passwords somewhere so you can check them later. The modern rule is simple: **you never store the password itself, not even encrypted.** You store a **hash**: a one-way "fingerprint" of the password, mixed with a random **salt** and produced by a deliberately **slow** algorithm such as **Argon2id**, **bcrypt** or **PBKDF2**.

At login you don't "decrypt" anything. You hash what the user typed in the same way and compare the two fingerprints.

This note explains why each piece (hash, salt, slowness) exists, shows the sign-up and login steps, gives C# code, and lists the mistakes that show up again and again in data breaches.

---

## 1. The Problem First: The Database Gets Stolen

Assume the worst: an attacker copies your whole `Users` table (SQL injection, a leaked backup, a careless admin).

| How you stored passwords | What the attacker gets |
|---|---|
| **Plain text** | Every password, instantly. People reuse passwords, so their email and bank accounts are at risk too. |
| **Encrypted** | Also needs the key, which usually sits on the same server. Get the key and every password comes back. |
| **Unsalted fast hash** (MD5, SHA-1, SHA-256) | Looks safe, but common passwords are cracked in seconds with precomputed tables and GPUs. |
| **Salted slow hash** (Argon2id, bcrypt, PBKDF2) | Each guess costs real time, one user at a time. Strong passwords stay safe; weak ones take much longer to find. |

Good password storage is about making the stolen table **as useless as possible**.

---

## 2. A Simple Analogy: The Meat Grinder

- A **hash** is like a meat grinder: you can turn a steak into mince, but you can't turn mince back into a steak. Same steak in → same mince out.
- A **salt** is a random spice mix added per user. Two users with the same steak (same password) still end up with different-looking mince.
- A **slow algorithm** is a grinder that deliberately takes a moment per steak. Fine for one login; awful for an attacker who wants to grind billions of guesses.

---

## 3. Hashing vs Encryption

| | Hashing | Encryption |
|---|---|---|
| Direction | **One-way**: can't be reversed | **Two-way**: decrypt with the key |
| Needs a key | No | Yes, and the key must be protected |
| Used for | **Passwords**, file integrity | Data you need back later (credit card numbers, documents) |
| Login check | Hash the typed password and compare | Not needed for passwords |

You never need the user's original password back, so **hashing** is the right tool.

---

## 4. What Is a Salt?

A **salt** is a random value (for example 16 bytes) generated **per user** at sign-up and stored next to the hash.

```text
Without salt:
  ravi:  hash("Password123")          = ef92b778...
  meena: hash("Password123")          = ef92b778...   ← same! attacker cracks both at once

With salt:
  ravi:  hash("Password123" + "x7Kp") = 91ac04d2...
  meena: hash("Password123" + "Q2mz") = 4e1f88b7...   ← different
```

What the salt protects against:

- **Rainbow tables**: huge precomputed lists of `password → hash`. With a random salt per user they're useless.
- **Spotting duplicates**: you can't see which users share a password.
- **Cracking everyone at once**: the attacker must attack each user separately.

The salt is **not a secret**. It's stored in the database, often inside the hash string itself.

---

## 5. Why the Algorithm Must Be Slow

General hash functions like SHA-256 are designed to be **fast**. A modern GPU can try **billions** of SHA-256 guesses per second. Password hashing algorithms are designed to be **slow and tunable**:

| Algorithm | Notes | Typical setting (check OWASP for current values) |
|---|---|---|
| **Argon2id** | Modern first choice. Uses lots of **memory**, which makes GPU attacks expensive | m = 19 MiB, t = 2, p = 1 (or more) |
| **bcrypt** | Proven and widely used. Input limited to 72 bytes | cost (work factor) 10 or higher |
| **PBKDF2** (HMAC-SHA256/512) | Built into .NET; used by ASP.NET Core Identity | Hundreds of thousands of iterations |
| **scrypt** | Memory-hard, like Argon2 | |

About **100 ms** per hash is nothing for one user logging in, but it turns "crack a million passwords in a minute" into "years".

The settings (cost, iterations, memory) are stored with the hash, so you can **raise them later** as computers get faster.

---

## 6. Sign-Up and Login, Step by Step

```mermaid
sequenceDiagram
    participant U as User
    participant API as Your API
    participant DB as Database

    Note over U,DB: Sign-up
    U->>API: email + password (over HTTPS)
    API->>API: salt = random 16 bytes
    API->>API: hash = Argon2id(password, salt, settings)
    API->>DB: INSERT email, "algorithm$settings$salt$hash"
    Note over API: The plain password is thrown away

    Note over U,DB: Login
    U->>API: email + password
    API->>DB: SELECT PasswordHash WHERE Email = ...
    DB-->>API: "algorithm$settings$salt$hash"
    API->>API: hash again with the SAME salt + settings
    API->>API: compare (constant-time)
    API-->>U: match → signed in, else "invalid email or password"
```

**Sign-up:**
1. The user sends the password over **HTTPS**.
2. The server generates a random **salt**.
3. The server computes **hash = slowHash(password, salt)**.
4. It stores **only** the hash (with the salt and settings). The password itself is discarded.

**Login:**
1. The user sends the password.
2. The server loads the stored hash string and reads the salt and settings from it.
3. It hashes the typed password the same way.
4. Same result → correct password. It compares in **constant time** so timing doesn't leak anything.

---

## 7. What the Users Table Looks Like

```sql
CREATE TABLE Users (
    Id              INT IDENTITY PRIMARY KEY,
    Email           NVARCHAR(256) NOT NULL UNIQUE,
    PasswordHash    NVARCHAR(500) NOT NULL,   -- algorithm + settings + salt + hash in one string
    FailedLogins    INT NOT NULL DEFAULT 0,   -- for lockout
    LockoutEndUtc   DATETIME2 NULL,
    CreatedAt       DATETIME2 NOT NULL
);
```

| Id | Email | PasswordHash |
|---|---|---|
| 1 | meena@x.com | `$argon2id$v=19$m=65536,t=3,p=4$c2FsdHNhbHQ$h4shh4sh...` |
| 2 | ravi@x.com | `$2b$12$Kx9mQe...` (bcrypt, cost 12) |

Reading the Argon2id string: `$argon2id` (algorithm) `$v=19` (version) `$m=65536,t=3,p=4` (memory, iterations, parallelism) `$c2FsdHNhbHQ` (salt) `$h4sh...` (hash). Because everything is inside one string, a **separate salt column is not needed**.

---

## 8. C# Examples

### Example 1: ASP.NET Core Identity's PasswordHasher

The easiest correct option in .NET. It uses **PBKDF2 with HMAC-SHA512**, a random salt and a high iteration count, and packs everything into one string.

```csharp
using Microsoft.AspNetCore.Identity;

var hasher = new PasswordHasher<AppUser>();
var user   = new AppUser { Email = "meena@x.com" };

// Sign-up
user.PasswordHash = hasher.HashPassword(user, "MyPass@123");
// → "AQAAAAIAAYagAAAAE..."  (format marker + settings + salt + hash, Base64)

// Login
var result = hasher.VerifyHashedPassword(user, user.PasswordHash, typedPassword);

if (result == PasswordVerificationResult.Success) { /* signed in */ }
else if (result == PasswordVerificationResult.SuccessRehashNeeded)
{
    // Correct password, but stored with older/weaker settings → upgrade it now
    user.PasswordHash = hasher.HashPassword(user, typedPassword);
}
```

If you use full **ASP.NET Core Identity** (`UserManager`, `SignInManager`), this happens for you, along with lockout and password rules.

> Prefer **Argon2id** or **bcrypt**? Use a well-known library (for example `Konscious.Security.Cryptography.Argon2` or `BCrypt.Net-Next`). Never write your own hashing algorithm.

### Example 2: PBKDF2 by hand, to see each step

For learning only. In real code, use Example 1.

```csharp
using System.Security.Cryptography;

public static class Pbkdf2Password
{
    private const int SaltSize   = 16;        // 128-bit salt
    private const int HashSize   = 32;        // 256-bit hash
    private const int Iterations = 600_000;   // slow on purpose
    private static readonly HashAlgorithmName Algo = HashAlgorithmName.SHA256;

    public static string Hash(string password)
    {
        byte[] salt = RandomNumberGenerator.GetBytes(SaltSize);              // 1. random salt
        byte[] hash = Rfc2898DeriveBytes.Pbkdf2(password, salt, Iterations, Algo, HashSize); // 2. slow hash
        return $"{Iterations}.{Convert.ToBase64String(salt)}.{Convert.ToBase64String(hash)}"; // 3. store together
    }

    public static bool Verify(string password, string stored)
    {
        var parts      = stored.Split('.');
        int iterations = int.Parse(parts[0]);
        byte[] salt    = Convert.FromBase64String(parts[1]);
        byte[] expected = Convert.FromBase64String(parts[2]);

        byte[] actual = Rfc2898DeriveBytes.Pbkdf2(password, salt, iterations, Algo, expected.Length);
        return CryptographicOperations.FixedTimeEquals(actual, expected);   // constant-time compare
    }
}
```

---

## 9. Other Protections Around Passwords

Hashing protects the **stored** passwords. A real login also needs:

| Protection | What it does |
|---|---|
| **HTTPS everywhere** | The password can't be read on the network |
| **Rate limiting + account lockout** | Stops online guessing (e.g. lock for 15 min after 5 failures) |
| **MFA** | A stolen password alone is not enough |
| **Breached-password check** | Reject passwords known from leaks (e.g. the Have I Been Pwned "range" API) |
| **Sensible password rules** | Minimum length (e.g. 12+), allow long passphrases, no forced monthly changes |
| **Generic error messages** | "Invalid email or password", so attackers can't tell which emails exist |
| **Pepper** (optional) | An extra secret mixed in, kept **outside** the database (Key Vault), so a DB-only leak isn't enough |
| **Secure reset flow** | Single-use, short-lived reset links; never email the password |

---

## 10. Common Mistakes

| ❌ Mistake | ✅ Do this instead |
|---|---|
| Storing plain-text passwords | Store a salted slow hash |
| Encrypting passwords (reversible) | Hash them (one-way) |
| MD5 / SHA-1 / plain SHA-256 | Argon2id, bcrypt or PBKDF2 with high iterations |
| One salt for all users, or no salt | A new random salt per user |
| Writing your own crypto | Use ASP.NET Core Identity or a well-known library |
| Comparing hashes with `==` | Constant-time compare (`CryptographicOperations.FixedTimeEquals`) |
| Logging the request body on `/login` | Never log passwords, even by accident |
| Emailing users their password | Send a reset link instead; you shouldn't be able to know the password |

---

## 11. Where Used in Real Projects

- **An internal tool with its own login**: an ASP.NET Core app using **ASP.NET Core Identity**. `UserManager.CreateAsync(user, password)` hashes with PBKDF2; `SignInManager.PasswordSignInAsync` verifies the password and applies lockout.
- **A legacy system being modernised**: old rows have **MD5** hashes. On each successful login, the app verifies the old hash, then **re-hashes** the password with Argon2id and saves it. After a few months, accounts still on MD5 get a forced password reset.
- **Moving to Entra ID or another provider**: the hashes stay behind and are eventually deleted, because the provider can't use them. See [Migrating an existing database to Entra ID](01-OAuth-2.0-OpenID-Connect-and-Entra-ID.md#migrating-an-existing-database-to-entra-id).

---

## 12. And When You Use Entra ID?

With Entra ID (or Google, Auth0, Okta...), **your database stores no password at all**. The provider hashes and checks passwords, handles MFA and lockout, and gives your app a token. Your `Users` table only keeps an `EntraObjectId` (the `oid` claim) to link the person to your app data.

Full walk-through: [Step by Step: Entra ID in an Angular, .NET API and Database App](01-OAuth-2.0-OpenID-Connect-and-Entra-ID.md#11-step-by-step-entra-id-in-an-angular-net-api-and-database-app).

---

## 13. Interview Questions

### Q1. How should passwords be stored in a database?

> **Answer:** Never as plain text or encrypted. Store a **hash** made with a **slow, salted password-hashing algorithm** (Argon2id, bcrypt or PBKDF2 with a high iteration count), with a **unique random salt per user**. Store the algorithm settings with the hash so they can be raised later. At login, hash the typed password the same way and compare in constant time.

---

### Q2. Why not encrypt passwords instead of hashing them?

> **Answer:** Encryption is reversible. Whoever gets the key (often on the same server as the database) gets every password back. The app never needs the original password, only a way to check it, so a **one-way hash** is safer.

---

### Q3. What is a salt and why is it needed?

> **Answer:** A random value generated per user and stored with the hash. It makes identical passwords produce different hashes, which defeats **precomputed rainbow tables** and forces an attacker to crack each user separately. A salt is not secret.

---

### Q4. Why is SHA-256 not good enough for passwords?

> **Answer:** It's designed to be **fast**: GPUs can compute billions of SHA-256 hashes per second, so common passwords are found almost instantly. Password hashes need to be **slow and tunable** (and ideally memory-hard), like Argon2id, bcrypt or PBKDF2 with many iterations.

| | SHA-256 | Argon2id / bcrypt / PBKDF2 |
|---|---|---|
| Speed | Very fast (bad for passwords) | Deliberately slow |
| Tunable cost | No | Yes |
| Built-in salt handling | No | Yes |

---

### Q5. What is a pepper?

> **Answer:** An extra secret value mixed into every password hash, stored **outside** the database (for example in Azure Key Vault or an HSM). If only the database leaks, the attacker still can't check guesses without the pepper. It's an extra layer, not a replacement for salting.

---

### Q6. How do you upgrade old password hashes to a stronger algorithm?

> **Answer:** You can't convert hashes directly, because you don't know the passwords. Instead, **re-hash on login**: when a user signs in successfully with the old hash, hash the typed password with the new algorithm and save it. ASP.NET Core Identity signals this with `PasswordVerificationResult.SuccessRehashNeeded`. Users who never log in are eventually forced to reset their password. Another option is to wrap the old hash (e.g. `Argon2(oldMd5Hash)`) so every row is protected immediately.
