<div align="center">
  
#### Department of Computer Science and Engineering, Jagannath University <br> 
**M.Sc. in CSE Professional Program** Mid-Term Examination 2026 (18B)<br>
**Course Code:** CSE-5310  &emsp;**Course Title:** Internet Security and Policy<br>
**Time:** 1 hour &emsp;**Total Marks:** 20 <br>
   <i>**Instruction:** Answer the following questions.</i>
  
</div>

---

## Question 1

### 1(a) Differentiate between asymmetric and symmetric cryptography with examples. [2 points]

**Symmetric cryptography** uses the same shared secret key for encryption and decryption. Both communicating parties must possess the secret key and protect it from unauthorized access.

**Example:** AES (Advanced Encryption Standard) and DES (Data Encryption Standard).

**Asymmetric cryptography** uses a mathematically related pair of keys: a public key and a private key. The public key may be distributed openly, while the private key must remain secret. Depending on the scheme, asymmetric cryptography supports encryption, key establishment, and digital signatures.

**Example:** RSA and elliptic-curve cryptography (ECC).

| Feature | Symmetric cryptography | Asymmetric cryptography |
|---|---|---|
| Keys | One shared secret key | Public key and private key |
| Speed | Generally fast | Generally slower |
| Key distribution | Secret key must be shared securely | Public key can be distributed openly; private key remains secret |
| Main uses | Bulk data encryption | Key establishment and digital signatures; also encryption in suitable schemes |
| Examples | AES, DES | RSA, ECC |

**Conclusion:** Symmetric cryptography is efficient for encrypting large amounts of data. Asymmetric cryptography helps solve key-distribution and digital-signature problems. Real systems often combine both methods.

### 1(b) Discuss the roles of ARP and ICMP protocols with proper explanation. [3 points]

#### 1. ARP — Address Resolution Protocol

ARP is used in an IPv4 local area network to discover the MAC address associated with a known IPv4 address. An Ethernet frame needs a destination MAC address for delivery on the local link.

**ARP operation:**

1. The sender checks its ARP cache for the destination IPv4-to-MAC mapping.
2. If no valid mapping exists, the sender broadcasts an ARP Request asking which device owns the target IPv4 address.
3. The device whose IPv4 address matches sends an ARP Reply containing its MAC address.
4. The sender stores the mapping in its ARP cache and uses the MAC address to construct the Ethernet frame.

**Example:** A host knows that the local destination IP is `192.168.1.10`, but does not know its MAC address. ARP discovers the corresponding MAC address.

```text
Host A                         Local network                    Host B
  |                                                               |
  |---- ARP Request: Who has 192.168.1.10? (broadcast) ---------->|
  |                                                               |
  |<--- ARP Reply: 192.168.1.10 is at AA:BB:CC:DD:EE:FF ----------|
  |                                                               |
  |---- Ethernet frame to AA:BB:CC:DD:EE:FF --------------------->|
```

**Important:** ARP resolves addresses on the local IPv4 link. If the destination is on another network, the sender normally resolves the MAC address of its default gateway, not the remote host.

#### 2. ICMP — Internet Control Message Protocol

ICMP is a network-layer control protocol used by IP devices to report delivery problems and provide diagnostic information. It does not carry application data like TCP or UDP.

**Main functions:**

- Reports errors such as Destination Unreachable.
- Reports Time Exceeded, which is important for tools such as `traceroute`.
- Supports Echo Request and Echo Reply messages used by `ping`.
- Helps network administrators diagnose connectivity and routing problems.

**Example:** When a user runs `ping 8.8.8.8`, the computer sends an ICMP Echo Request. If the destination responds, an ICMP Echo Reply is returned.

```text
Computer A                                      Destination
    |                                                |
    |---------- ICMP Echo Request ------------------>|
    |                                                |
    |<--------- ICMP Echo Reply ---------------------|
    |                                                |
    |       Connectivity response received           |
```

**Difference:** ARP discovers a local-link MAC address from an IPv4 address. ICMP reports IP-level errors and supports network diagnostics.

### 1(c) State the RSA algorithm with its proper step-by-step method to generate an asymmetric key. [3 points]

RSA is an asymmetric cryptographic algorithm. It uses a public key and a private key that are mathematically related.
#### Step 1 — Choose two distinct prime numbers

For a small illustrative example, choose:

$$
p = 61, \quad q = 53
$$

#### Step 2 — Calculate the modulus

$$
n = p \times q = 61 \times 53 = 3233
$$

The modulus ($n$) is used in both the public and private keys.

#### Step 3 — Calculate Euler's totient

Because $p$ and $q$ are distinct primes:

$$
\begin{aligned}
\phi(n) &= (p - 1)(q - 1) \\
&= (61 - 1)(53 - 1) \\
&= 60 \times 52 \\
&= 3120
\end{aligned}
$$

#### Step 4 — Choose the public exponent

Choose $e$ such that $1 < e < \phi(n)$ and $\gcd(e, \phi(n)) = 1$.

Choose:

$$
e = 17
$$

Since $\gcd(17, 3120) = 1$, this is valid.

#### Step 5 — Calculate the private exponent

Find $d$ such that:

$$
e \times d \equiv 1 \pmod{\phi(n)}
$$

For this example:

$$
\begin{aligned}
17 \times 2753 &= 46801 \\
46801 &= 15(3120) + 1
\end{aligned}
$$

Therefore:

$$
17 \times 2753 \equiv 1 \pmod{3120}
$$

So:

$$
d = 2753
$$

#### Step 6 — Form the keys

* **Public key:** $(e, n) = (17, 3233)$
* **Private key:** $(d, n) = (2753, 3233)$

#### RSA key-generation diagram

```text
       Choose two distinct primes p and q
                     |
                     v
                 Calculate n = pq
                     |
                     v
             Calculate phi(n)
                     |
                     v
       Choose e with gcd(e, phi(n)) = 1
                     |
                     v
       Find d such that ed = 1 mod phi(n)
                     |
                     v
               Form the key pair
                  /       \
                 v         v
            Public key  Private key
               (e,n)      (d,n)
```

#### Encryption and decryption

For a message represented by an integer $M$, where $0 \leq M < n$:

**Encryption:**

$$
C = M^e \bmod n
$$

**Decryption:**

$$
M = C^d \bmod n
$$

**Small numerical demonstration:** Let $M = 65$.

Encrypting:

$$
C = 65^{17} \bmod 3233 = 2790
$$

Decrypting:

$$
M = 2790^{2753} \bmod 3233 = 65
$$


The original message is recovered.

**Conclusion:** RSA generates a public/private key pair using prime numbers, Euler's totient, a public exponent, and its modular multiplicative inverse. The small numbers above are for classroom demonstration only; real RSA uses much larger keys and secure encoding/padding.

### 1(d) Explain the operation of TCP hijacking and Man-in-the-Middle attack with diagrams. [2 points]

#### 1. TCP Hijacking

TCP hijacking is an attack in which an attacker takes over or injects data into an established TCP session between legitimate endpoints. The attacker may exploit intercepted or predictable session information, including TCP sequence and acknowledgment numbers.

**Operation:**

1. A client and server establish a TCP connection.
2. An attacker obtains or predicts information needed to inject packets into that session.
3. The attacker sends forged TCP segments that appear to belong to the established connection.
4. If the attack succeeds, unauthorized data or commands may be accepted as part of the session.

```text
Client <====== Established TCP session ======> Server
                         ^
                         |
                 Forged TCP segment
                         |
                      Attacker
```

**Example:** An attacker attempts to inject unauthorized commands into an inadequately protected remote terminal session.

#### 2. Man-in-the-Middle (MITM) Attack

A Man-in-the-Middle attack occurs when an attacker positions themselves between two communicating parties and secretly relays, observes, or modifies their communication.

**Operation:**

1. The client attempts to communicate with a server.
2. The attacker places themselves in the communication path.
3. The attacker relays traffic between the client and server.
4. If the communication is not properly authenticated and protected, the attacker may read or modify information.

```text
Client                 Attacker                 Server
  |                       |                       |
  |------ Message ------->|                       |
  |                       |------ Message ------->|
  |                       |                       |
  |                       |<----- Response -------|
  |<----- Response -------|                       |
```

**Example:** An attacker on an insecure public Wi-Fi network attempts to intercept a user's communication with a website.

**Difference:** TCP hijacking targets an existing TCP session and attempts to take it over or inject traffic. MITM is a broader interception position in which an attacker relays or modifies communication between parties.

---

## Question 2
### 2(a) Convert the right 32 bits of the first-round input into the proper expanded form so that it can be operated on with the corresponding DES round key. The given right half is `D6FC27XX`, where `XX` is the last two digits of the student's ID. [2 points]

**Given:**

Last two digits of the ID:

$$
XX = 39
$$

Therefore:

$$
R = \texttt{D6FC2739}
$$

#### Step 1 — Convert hexadecimal to binary

| Hex digit | Binary |
| :--- | :--- |
| `D` | `1101` |
| `6` | `0110` |
| `F` | `1111` |
| `C` | `1100` |
| `2` | `0010` |
| `7` | `0111` |
| `3` | `0011` |
| `9` | `1001` |

Thus:

```text
D6FC2739 = 1101 0110 1111 1100 0010 0111 0011 1001
```

The 32-bit input is:

```text
11010110111111000010011100111001
```

#### Step 2 — Apply the DES Expansion (E) table

The standard DES expansion table selects and repeats boundary bits to expand 32 bits into 48 bits.

| Row | E-table positions |
| :--- | :--- |
| 1 | 32, 1, 2, 3, 4, 5 |
| 2 | 4, 5, 6, 7, 8, 9 |
| 3 | 8, 9, 10, 11, 12, 13 |
| 4 | 12, 13, 14, 15, 16, 17 |
| 5 | 16, 17, 18, 19, 20, 21 |
| 6 | 20, 21, 22, 23, 24, 25 |
| 7 | 24, 25, 26, 27, 28, 29 |
| 8 | 28, 29, 30, 31, 32, 1 |

Applying these positions to the 32-bit input gives:

```text
111010 101101 011111 111000
000100 001110 100111 110011
```

#### Step 3 — Convert the 48-bit result to hexadecimal

```text
1110 1010 1101 0111 1111 1000
0001 0000 1110 1001 1111 0011
```

Therefore:

$$
\boxed{E(R) = \texttt{EAD7F810E9F3}}
$$

**Final answer:**

$$
\boxed{\texttt{EAD7F810E9F3}}
$$

The expanded 48-bit value is now ready to be XORed with the first DES round key $K_1$.

### 2(b) Explain the basics of the SHA-512 algorithm with a proper diagram. [2 points]

SHA-512 (Secure Hash Algorithm 512) is a cryptographic hash function that converts a message of arbitrary length into a fixed-length 512-bit message digest.

**Main characteristics:**

- **Digest/output size:** 512 bits
- **Message block size:** 1024 bits
- **Word size:** 64 bits
- **Compression rounds:** 80
- **One-way property:** Designed for one-way hashing; it is not an encryption algorithm and has no decryption key.

#### SHA-512 processing diagram

```text
                 Original Message
                        |
                        v
                Message Padding
       (1 bit + zero bits + 128-bit length)
                        |
                        v
             Padded 1024-bit message blocks
                 M1, M2, ... , MN
                        |
                        v
             Initial Hash State (IV)
                        |
                        v
       Process each block sequentially:
          +-------------------------------+
          | Create the 80-word schedule   |
          | Perform 80 compression rounds |
          | Add working variables to the  |
          | current hash state            |
          +-------------------------------+
                        |
                        v
             Updated hash state
             (used for the next block)
                        |
                       ...
                        |
                        v
                Final 512-bit digest
```

#### SHA-512 processing steps

**Step 1 — Padding**

Append one `1` bit to the message, then append enough `0` bits so that the message length is $896 \bmod 1024$. Finally, append the original message length as a 128-bit integer.

**Step 2 — Divide into blocks**

Divide the padded message into 1024-bit blocks ($M_1$, $M_2$, ......, $M_N$).

**Step 3 — Prepare the message schedule**

Each block is divided into sixteen 64-bit words. These are expanded into eighty 64-bit words:

$$
W_0, W_1, \ldots, W_{79}
$$

For \(t=16,\ldots,79\), the schedule is expanded as:

$$
W_t = \sigma_1(W_{t-2}) + W_{t-7} + \sigma_0(W_{t-15}) + W_{t-16}
\pmod{2^{64}}
$$

The small-sigma functions are:

$$
\begin{aligned}
\sigma_0(x) &= ROTR^1(x) \oplus ROTR^8(x) \oplus SHR^7(x) \\
\sigma_1(x) &= ROTR^{19}(x) \oplus ROTR^{61}(x) \oplus SHR^6(x)
\end{aligned}
$$

Here, `ROTR` means right rotation and `SHR` means logical right shift.

**Step 4 — Initialize the working variables**

SHA-512 uses eight 64-bit working variables, conventionally named:

$$
a, b, c, d, e, f, g, h
$$

They are initialized from the current eight-word hash state ($H_0$ through $H_7$).

**Step 5 — Perform 80 compression rounds**

The rounds use:

- Bitwise XOR ($\oplus$), AND ($\land$), and NOT ($\neg$).
- Right rotations and logical shifts.
- Modular addition modulo $2^{64}$.
- The message schedule words $W_t$.
- Fixed round constants $K_t$.

Two important logical functions are:

$$
\begin{aligned}
Ch(x, y, z) &= (x \land y) \oplus (\neg x \land z) \\
Maj(x, y, z) &= (x \land y) \oplus (x \land z) \oplus (y \land z)
\end{aligned}
$$

The round calculations include:

$$
\begin{aligned}
T_1 &= h + \Sigma_1(e) + Ch(e, f, g) + K_t + W_t \\
T_2 &= \Sigma_0(a) + Maj(a, b, c)
\end{aligned}
$$

The large-sigma functions are:

$$
\begin{aligned}
\Sigma_0(x) &= ROTR^{28}(x) \oplus ROTR^{34}(x) \oplus ROTR^{39}(x) \\
\Sigma_1(x) &= ROTR^{14}(x) \oplus ROTR^{18}(x) \oplus ROTR^{41}(x)
\end{aligned}
$$

For each round, the working variables are updated using $T_1$ and $T_2$. All additions are performed modulo $2^{64}$.


**Step 6 — Update the hash state**

After 80 rounds, the eight working variables are added component-wise to the previous eight-word hash state, with each addition performed modulo \(2^{64}\). The resulting state is used to process the next message block.

**Step 7 — Produce the digest**

The final eight 64-bit words are concatenated:

$$
8 \times 64 = 512\text{ bits}
$$


#### SHA-512 diagram

```text
              Input Message
                    |
                    v
             Message Padding
                    |
                    v
          Divide into 1024-bit blocks
                    |
                    v
       Initialize the 512-bit hash state (IV)
                    |
                    v
       For each block, in sequence:
          - Create 80-word schedule
          - Perform 80 compression rounds
          - Add working variables to state
                    |
                    v
          Final 512-bit Message Digest
```

**Conclusion:** SHA-512 provides a fixed 512-bit digest and is used for integrity checking and other security applications. It does not encrypt data or allow the original message to be recovered.

### 2(c) Discuss the role of permutation in cryptography and network security. State the operations needed in a single DES round when the output of initial permutation is `F23DDC2E3F4D7A9` (hexadecimal). [3 points]

#### A. Role of permutation

A permutation is a rearrangement of the positions of bits according to a defined mapping.

In cryptographic algorithms, permutations help create **diffusion** by spreading the influence of input bits across different output positions.

Examples in DES:

1. **Initial Permutation (IP):** Rearranges the 64 plaintext bits before the 16 DES rounds.
2. **Expansion Permutation (E):** Expands a 32-bit right half into 48 bits, repeating selected bits.
3. **P permutation:** Rearranges the 32-bit output of the S-boxes.
4. **Final Permutation (FP):** Applies the inverse of IP after the rounds.

A permutation alone does not provide confidentiality. It is one component of a larger cryptographic construction.

> **Clarification:** DES IP and FP are fixed, publicly specified tables; they are not secret permutation keys. The DES round key is generated separately from the encryption key.

#### B. Calculate one DES round

**Given value:**

```text
F23DDC2E3F4D7A9
```

The supplied value has 15 hexadecimal digits, but DES requires 64 bits (16 hexadecimal digits). Based on the correction supplied (the missing digit is `0`), this solution assumes that the zero belongs at the beginning. The corrected value is therefore:

$$
\boxed{\texttt{0F23DDC2E3F4D7A9}}
$$


This is treated as the 64-bit output of the Initial Permutation (IP), as stated in the question.

#### Step 1 — Divide the IP output into two 32-bit halves

```text
0F23DDC2 E3F4D7A9
```

Therefore:

$$
\begin{aligned}
L_0 &= \texttt{0F23DDC2} \\
R_0 &= \texttt{E3F4D7A9}
\end{aligned}
$$


#### Step 2 — Expand the right half from 32 bits to 48 bits

Given:

$$
R_0 = \texttt{E3F4D7A9}
$$


Binary representation:

```text
11100011111101001101011110101001
```

Apply the DES E-expansion table:

```text
111100 000111 111110 101001
011010 101111 110101 010011
```

Convert to hexadecimal:

$$
\boxed{E(R_0) = \texttt{F07FA96AFD53}}
$$


#### Step 3 — XOR the expanded right half with the first round key

Let the 48-bit first-round key be $K_1$. Define $X$ as the XOR result:

$$
\begin{aligned}
X &= E(R_0) \oplus K_1 \\
  &= \texttt{F07FA96AFD53} \oplus K_1
\end{aligned}
$$

The numerical XOR result cannot be determined unless the actual 48-bit $K_1$
 is supplied.

#### Step 4 — Apply the eight S-boxes

Divide the 48-bit XOR result into eight groups of six bits. Each group is processed by its corresponding DES S-box:

$$
48\text{ bits} \longrightarrow 32\text{ bits}
$$


#### Step 5 — Apply the DES P permutation

Rearrange the 32 S-box output bits using the standard DES P permutation table:

| Row | P-table positions |
|---|---|
| 1 | 16, 7, 20, 21 |
| 2 | 29, 12, 28, 17 |
| 3 | 1, 15, 23, 26 |
| 4 | 5, 18, 31, 10 |
| 5 | 2, 8, 24, 14 |
| 6 | 32, 27, 3, 9 |
| 7 | 19, 13, 30, 6 |
| 8 | 22, 11, 4, 25 |

#### Step 6 — Calculate the new left and right halves

The DES Feistel round equations are:
$$
\begin{aligned}
L_1 &= R_0 \\
R_1 &= L_0 \oplus P(S(E(R_0) \oplus K_1))
\end{aligned}
$$


Thus:
$$
\begin{aligned}
L_1 &= \texttt{E3F4D7A9} \\
R_1 &= \texttt{0F23DDC2} \oplus P(S(\texttt{F07FA96AFD53} \oplus K_1))
\end{aligned}
$$

#### Single-round DES diagram

```text
R0 -------------------------------> L1
 |
 v
Expansion E (32 bits -> 48 bits)
 |
 v
XOR with round key K1
 |
 v
Eight S-boxes (48 bits -> 32 bits)
 |
 v
P permutation
 |
 v
XOR with L0 -----------------------> R1
```

**Final numerical result possible from the supplied information:**

$$
\begin{aligned}
L_1 &= \texttt{E3F4D7A9} \\
E(R_0) &= \texttt{F07FA96AFD53}
\end{aligned}
$$

The final value of $R_1$ requires the missing 48-bit first-round key $K_1$. It would be incorrect to invent a round key or claim a complete numerical DES round without it. Also, confirm that the missing `0` belongs at the beginning of the original 15-digit value; if the instructor intended the zero in another position, the two 32-bit halves and subsequent calculations will change.


### 2(d) Discuss any three of the following four topics. [3 points]

The examination asks for **any three**. All four are explained below for preparation.

#### I. Eavesdropping

Eavesdropping is a passive security attack in which an unauthorized person secretly listens to or monitors communication to obtain confidential information.

**Example:** Capturing unencrypted usernames and passwords transmitted over an insecure public network.

**Effects:**

- Privacy violation.
- Credential theft.
- Disclosure of confidential information.

**Prevention:** Use encryption such as TLS/HTTPS, secure Wi-Fi, and properly authenticated communication.

#### II. Distributed Denial of Service (DDoS)

A Distributed Denial of Service attack occurs when many compromised devices send excessive traffic or requests to a target server or network.

The objective is to exhaust resources such as bandwidth, connection capacity, or processing power, making the service unavailable to legitimate users.

**Example:** A botnet sends a very large number of requests to an online banking website, preventing genuine customers from accessing it.

**Prevention:** Traffic filtering, rate limiting, DDoS mitigation services, and resilient network architecture.

#### III. Euler's Phi Function

Euler's Phi Function, written as $\phi(n)$, counts the positive integers from $1$ to $n$ that are relatively prime to $n$.

Two numbers are relatively prime if their greatest common divisor (GCD) is $1$.

For a prime number $p$:

$$
\phi(p) = p - 1
$$

For two distinct primes $p$ and $q$:

$$
\phi(pq) = (p - 1)(q - 1)
$$

**Example:**

Let $n = 15$.

The positive integers not greater than $15$ and relatively prime to $15$ are:

$$
1, 2, 4, 7, 8, 11, 13, 14
$$

There are eight such numbers. Therefore:

$$
\boxed{\phi(15) = 8}
$$

**Importance:** Euler's Phi Function is used in RSA key generation to calculate the modulus-related totient and determine the relationship between the public and private exponents.

#### IV. Compromise

A security compromise occurs when a system, account, device, or confidential information is exposed to unauthorized access or control.

**Examples:**

- A stolen password compromises a user account.
- Malware compromises a computer.
- Unauthorized database access compromises personal information.
- A leaked private key compromises a cryptographic identity.

**Effects:**

- Loss of confidentiality.
- Unauthorized modification of data.
- Service disruption.
- Financial and reputational damage.

**Prevention:** Strong authentication, least-privilege access control, timely patching, endpoint protection, encryption, and monitoring.

---

# Final Numerical Answer Sheet

| Question | Personalized result |
|---|---|
| Q2(a) — DES expansion of `D6FC2739` | `EAD7F810E9F3` |
| Q2(c) — Corrected IP output | `0F23DDC2E3F4D7A9` |
| Q2(c) — Left half (L_0) | `0F23DDC2` |
| Q2(c) — Right half (R_0) | `E3F4D7A9` |
| Q2(c) — Expanded right half (E(R_0)) | `F07FA96AFD53` |
| Q2(c) — First-round left output (L_1) | `E3F4D7A9` |
| Q2(c) — First-round right output (R_1) | Requires the 48-bit round key (K_1) |

# Important Formulas for Revision

**RSA key generation:**

$$
\begin{aligned}
n &= pq \\
\phi(n) &= (p - 1)(q - 1) \\
e \times d &\equiv 1 \pmod{\phi(n)}
\end{aligned}
$$

**RSA encryption:**

$$
C = M^e \bmod n
$$

**RSA decryption:**

$$
M = C^d \bmod n
$$

**DES expansion:**

$$
32\text{ bits} \rightarrow 48\text{ bits}
$$

**DES S-box substitution:**

$$
48\text{ bits} \rightarrow 32\text{ bits}
$$

**DES round:**

$$
\begin{aligned}
L_1 &= R_0 \\
R_1 &= L_0 \oplus P(S(E(R_0) \oplus K_1))
\end{aligned}
$$

**SHA-512:**

$$
\begin{aligned}
\text{Digest size} &= 512\text{ bits} \\
\text{Block size} &= 1024\text{ bits} \\
\text{Rounds} &= 80
\end{aligned}
$$


---

# References for Further Study

1. NIST, *FIPS 46-3: Data Encryption Standard* (historical DES specification; withdrawn).
2. NIST, *FIPS 180-4: Secure Hash Standard*.
3. NIST, *FIPS 197: Advanced Encryption Standard* (for comparison with AES concepts).
4. IETF, *RFC 8017: PKCS #1 — RSA Cryptography Specifications*.
5. RFC 826, *An Ethernet Address Resolution Protocol*.
6. RFC 792, *Internet Control Message Protocol*.
