# DNA Reverse Complement Generator

## Overview

This project implements a simple **Bioinformatics tool in Java** that generates the **reverse complement of a DNA sequence**.

In molecular biology, DNA strands follow complementary base pairing rules:

* **A (Adenine) pairs with T (Thymine)**
* **C (Cytosine) pairs with G (Guanine)**

The reverse complement of a DNA sequence is obtained by:

1. Reversing the sequence.
2. Replacing each nucleotide with its complementary base.

This operation is commonly used in:

* DNA sequencing
* Genome analysis
* Primer design
* Molecular biology research

---

## Features

* Accepts DNA sequence as input from the user
* Converts sequence to uppercase automatically
* Generates the reverse complement of the sequence
* Handles unknown nucleotides using `N`

---

## Example

### Input

```
ATGCCGTA
```

### Output

```
Reverse Complement: TACGGCAT
```

---

## Project Structure

```
bioinformatics-sequence-analysis
│
├── ReverseComplementDNA.java
└── README.md
```

---

## Requirements

* Java JDK 8 or later
* Any Java IDE (IntelliJ IDEA, Eclipse, VS Code)

---

## How to Run

### Compile the program

```
javac ReverseComplementDNA.java
```

### Run the program

```
java ReverseComplementDNA
```

---

## Applications in Bioinformatics

* DNA sequence analysis
* Genome assembly
* Primer design
* Comparative genomics

---

## Author

Ashwini Sharma
MSc Bioinformatics
