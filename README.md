# DNA-Sequence-Analyzer
My first Python Bioinformatics project for DNA sequence analysis.
# ==========================================
# PROJECT: DNA SEQUENCE ANALYZER
# Language: Python
# Field: Bioinformatics
# Created by: Biotechnology Student
# ==========================================

print("=" * 45)
print("       DNA SEQUENCE ANALYZER")
print("=" * 45)

print("\nThis program analyzes a DNA sequence.")
print("Enter only A, T, G and C nucleotides.")

# Step 1: Take DNA sequence from user
dna = input("\nEnter DNA Sequence: ").upper()
dna = dna.replace(" ", "")

# Step 2: Validate DNA sequence
if len(dna) == 0:
    print("Error: DNA sequence cannot be empty.")

elif not all(base in "ATGC" for base in dna):
    print("Error: Invalid DNA sequence!")
    print("Please enter only A, T, G and C.")

else:
    # Step 3: Calculate DNA length
    length = len(dna)

    print("\n----- DNA ANALYSIS REPORT -----")

    print("DNA Sequence:", dna)
    print("Total DNA Length:", length)

    # Step 4: Count nucleotides
    a = dna.count("A")
    t = dna.count("T")
    g = dna.count("G")
    c = dna.count("C")

    print("\nNucleotide Count:")
    print("Adenine (A):", a)
    print("Thymine (T):", t)
    print("Guanine (G):", g)
    print("Cytosine (C):", c)

    # Step 5: Calculate GC Content
    gc = g + c
    gc_content = (gc / length) * 100

    print("\nGC Content:", round(gc_content, 2), "%")

    # Step 6: Calculate AT Content
    at = a + t
    at_content = (at / length) * 100

    print("AT Content:", round(at_content, 2), "%")

    # Step 7: Calculate nucleotide frequency
    print("\nNucleotide Frequency:")

    for base in "ATGC":
        frequency = (dna.count(base) / length) * 100
        print(base, "=", round(frequency, 2), "%")

    # Step 8: Find complementary DNA
    complement = ""

    for base in dna:
        if base == "A":
            complement += "T"
                            elif base == "T":
                                complement += "A"
                            elif base == "G":
                                complement += "C"
                            elif base == "C":
                                complement += "G"
                    
                        print("\nComplementary DNA:", complement)
                    
                        # Step 9: Find reverse complement
                        reverse_complement = complement[::-1]
                    
                        print("Reverse Complement:", reverse_complement)
                    
                        # Step 10: Divide DNA into codons
                        codons = []
                    
                        for i in range(0, length, 3):
                            codon = dna[i:i+3]
                            codons.append(code
                        print("\nDNA Codons:")
                        print(" - ".join(codons))
                    
                        # Step 11: Final result
                        print("\n----- FINAL RESULT -----")
                        print("DNA analysis completed successfully!")
                        print("Total Nucleotides:", length)
                    print("GC Percentage:", round(gc_content, 2), "%")
                    
                    print("\nThank you for using DNA Analyzer!")
                    print("=" * 45)
    
