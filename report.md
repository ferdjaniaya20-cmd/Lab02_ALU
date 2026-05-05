# Lab 02 Report — 4-bit ALU Design

> **Instructions:** Fill in every section. Delete placeholder text and replace
> with your own work. Embed your screenshots using Markdown image syntax.

---

## Student Information

| Field | Value |
|-------|-------|
| **Ayaterrahmane Ferdjani** | *(اكتب اسمك الكامل هنا باللغة الإنجليزية)* |
| **242439386707** | *(اكتب رقمك الجامعي هنا)* |
| **06** | *(اكتب رقم شعبتك هنا)* |
| **05/05/2026** | 2026-05-05 |

---

## Part 1 — ALU Operations Summary Table

Fill in the "Actual Result" column from your simulation:

| Opcode | Operation | A (binary) | B (binary) | Expected Result | Actual Result | Match? |
|:------:|:---------:|:----------:|:----------:|:---------------:|:-------------:|:------:|
| `000` | Add | `0101` | `0011` | `1000` | `1000` | Yes |
| `000` | Add | `1111` | `0001` | `0000`, Carry=1 | `0000`, Carry=1 | Yes |
| `001` | Sub | `0101` | `0011` | `0010` | `0010` | Yes |
| `001` | Sub | `0011` | `0011` | `0000`, Zero=1 | `0000`, Zero=1 | Yes |
| `010` | Mul | `0011` | `0010` | `0110` | `0110` | Yes |
| `010` | Mul | `0100` | `0011` | `1100` | `1100` | Yes |
| `011` | AND | `1010` | `1100` | `1000` | `1000` | Yes |
| `011` | AND | `1111` | `0000` | `0000`, Zero=1 | `0000`, Zero=1 | Yes |
| `100` | OR  | `1010` | `0101` | `1111` | `1111` | Yes |
| `100` | OR  | `0000` | `0000` | `0000`, Zero=1 | `0000`, Zero=1 | Yes |
| `101` | XOR | `1111` | `1111` | `0000`, Zero=1 | `0000`, Zero=1 | Yes |
| `101` | XOR | `1010` | `0101` | `1111` | `1111` | Yes |

---

## Part 2 — Full Adder Truth Table

Fill in the output columns (Sum, Cout) from your simulation or derivation:

| A | B | Cin | Sum | Cout |
|:-:|:-:|:---:|:---:|:----:|
| 0 | 0 |  0  |  0  |  0   |
| 0 | 0 |  1  |  1  |  0   |
| 0 | 1 |  0  |  1  |  0   |
| 0 | 1 |  1  |  0  |  1   |
| 1 | 0 |  0  |  1  |  0   |
| 1 | 0 |  1  |  0  |  1   |
| 1 | 1 |  0  |  0  |  1   |
| 1 | 1 |  1  |  1  |  1   |

---

## Part 3 — Questions

**Q1:** How does changing the `Sub` control signal from `0` to `1` convert the
adder into a subtractor? Explain step by step with a numerical binary example
(use A=5=`0101` and B=3=`0011`).

> Setting `Sub` to `1` transforms the adder into a subtractor by applying the Two's Complement technique internally. Each bit of B is flipped through the XOR gates — so `0011` turns into `1100` — and simultaneously, a `1` is injected into the carry-in of the least significant Full Adder, which is equivalent to adding 1 to the flipped value. Taking the example A=5 (`0101`) and B=3 (`0011`): the circuit performs `0101` + `1100` + `1`, producing `10010`. The fifth bit (carry) is discarded, and the remaining four bits `0010` represent the decimal value 2, confirming that the subtraction 5−3 is correct.

---

**Q2:** In your ALU, what is the purpose of the **Zero Flag**?
Give a real-world CPU use case where the Zero Flag is essential (e.g., in
an `if` statement or a loop condition).

> The purpose of the Zero Flag is to signal when the result produced by the ALU equals zero (`0000`). A practical CPU scenario where this flag is critical is the evaluation of equality conditions like `if (a == b)`. The processor computes `a − b`, and if the outcome is zero, the Zero Flag is raised to `1`, telling the control unit that both values match. Based on this flag, the CPU decides whether to branch into a specific section of the program or continue executing sequentially.

---

**Q3:** Why does binary multiplication produce more bits than addition?
How does your 4-bit multiplier handle the case where the full result
doesn't fit in 4 bits?

> The reason multiplication yields more bits than addition is mathematical: the product of two n-bit numbers can occupy up to 2n bits (e.g., two 4-bit numbers could require 8 bits). In our design, the 4-bit multiplier deals with this by keeping only the lower 4 bits of the product and discarding any higher-order bits. This means the output is accurate only when the true product does not exceed 15 (`1111`); any result larger than that will be truncated and therefore incorrect.

---

**Q4:** What happens in your ALU when Opcode = `011` (AND) and one operand
is `0000`? Write out the result for A=`1111`, B=`0000`.
What is the practical use of this behaviour in real programs?

> Performing AND between any value and `0000` always produces `0000`, because every bit position requires both inputs to be `1` in order to output `1`. So for A=`1111`, B=`0000`, each of the four AND gates outputs `0`, giving a final result of `0000`. In real-world software, this property is exploited in bit-masking techniques — for example, a programmer can selectively clear certain bits in a register by ANDing it with a mask that has `0`s in the positions to be cleared and `1`s elsewhere.

---

## Part 4 — Circuit Screenshots

Replace the image paths below with your actual screenshot filenames.

### Half Adder
![Half Adder simulation](screenshots/Half_Adder_test.png)

### Full Adder
![Full Adder simulation](screenshots/Full_Adder_test.png)

### 4-bit Adder — A=5, B=3 (result should be 8)
![Add 5+3](screenshots/Add_5plus3.png)

### 4-bit Subtractor — A=5, B=3 (result should be 2)
![Sub 5-3](screenshots/Sub_5minus3.png)

### Complete ALU — Addition A=5, B=3, Opcode=000
![ALU Add](screenshots/ALU_Add_5plus3.png)

### Complete ALU — XOR A=1111, B=1111, Opcode=101 (Zero Flag = 1)
![ALU XOR Zero](screenshots/ALU_XOR_zero.png)

*(Add more screenshots as needed)*

---

## Part 5 — Reflection

Write a minimum of **100 words** answering: What was the most challenging part
of building the ALU? What design decision surprised you? What would you add or
improve if you had more time?

> Constructing this 4-bit ALU provided a deep understanding of how individual logic gates combine to form a complete computational unit. The most difficult part of the process was the multiplier module: routing partial products correctly and chaining the carry signals across multiple adder stages demanded careful attention to every connection. What surprised me the most was how the same adder hardware doubles as a subtractor with minimal extra logic — toggling the XOR gates and the carry-in is all it takes to perform Two's Complement subtraction, which is an incredibly efficient reuse of resources. Given additional time, I would extend the data path to 8 bits for greater precision and add an Overflow Flag that detects when a signed arithmetic result exceeds the representable range, making the ALU more robust for real-world applications.

---

*Lab 02 | Computer Organization & Digital Design*