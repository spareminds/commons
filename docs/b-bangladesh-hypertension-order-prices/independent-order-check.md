**The published prices would cover the two tablet lines on 26 November 2023 with Tk 3,500,000 to spare. They would fall Tk 7,337,605 short on 2 April 2024.** The reason is the mix. Relative to the published estimate, each ordered amlodipine tablet adds Tk 1.50 and each losartan tablet subtracts Tk 3.35. Both comparisons hold the quantities on the original order fixed.

### What I read

I independently read the images embedded in the Directorate General of Health Services procurement review, including the date beside the memo number and the table columns for item, unit, unit price, quantity and total taka. The English item labels identify amlodipine 5 mg and losartan potassium 50 mg as tablets. The unit প্রতিটি means “each.” The prices are ২.৫০ and ৪.৬৫ taka per tablet. The benchmark is Table 1 of the 2022 HEARTS costing study. The authors collected unit costs in four upazila complexes in July–August 2020 and describe the drug inputs as average prices of domestic generics obtained by facilities from EDCL or CMSD. Table 1 gives Tk 1 per amlodipine tablet and Tk 8 per losartan tablet in both its purchasing-price and treatment-cost sections. All comparisons below use nominal taka. [Study methods and Table 1](https://pmc.ncbi.nlm.nih.gov/articles/PMC9237880/#T1)

| Order and tablet | Quantity as printed | Tablets | Order line (Tk) | At study price (Tk) | Order minus study (Tk) |
|---|---|---:|---:|---:|---:|
| 26 Nov 2023, amlodipine | ২,০০,০০,০০০ | 20,000,000 | 50,000,000 | 20,000,000 | +30,000,000 |
| 26 Nov 2023, losartan | ১,০০,০০,০০০ | 10,000,000 | 46,500,000 | 80,000,000 | −33,500,000 |
| 2 Apr 2024, amlodipine | ৫০,০০,৫০০ | 5,000,500 | 12,501,250 | 5,000,500 | +7,500,750 |
| 2 Apr 2024, losartan | ৪৮,৭০০ | 48,700 | 226,455 | 389,600 | −163,145 |

On page 264, the November order contains only these two lines. Its printed total of ৯,৬৫,০০,০০০ (Tk 96,500,000) also recovers the losartan unit price independently. Subtracting Tk 50,000,000 and dividing the remainder by 10,000,000 gives exactly Tk 4.65. The benchmark basket costs Tk 100,000,000. [Original order, p. 264](https://www.bppa.gov.bd/upload/policyandprocedure/2025-07-09-16-26-36-S-12_DGHS.pdf#page=264)

On page 267, the April order puts amlodipine in row 1 and losartan in row 4. The target subtotal is Tk 12,727,705, against Tk 5,390,100 at the study prices. Adding back metformin (5,000,500 × Tk 3.25 = Tk 16,251,625) and gliclazide (48,700 × Tk 4.60 = Tk 224,020) recovers the printed four-line total of Tk 29,203,350. [Original order, p. 267](https://www.bppa.gov.bd/upload/policyandprocedure/2025-07-09-16-26-36-S-12_DGHS.pdf#page=267)

### Mix and coverage

At these unit prices, 67 amlodipine and 30 losartan tablets cost Tk 307 under either assumption. Holding those prices fixed, a basket with amlodipine above 67/97 of its two-medicine tablet count (69.07%) costs more on the order. The November order contains 66.67% amlodipine. The April order contains 99.04%. This is a budget comparison for a specified medicine mix. Clinical demand determines the planned quantities.

I read the remaining four annex images and found one target line on each. Page 263 has 8,500,000 losartan tablets, page 265 has 25,000,000 amlodipine tablets, page 266 has 9,000,000 losartan tablets and page 268 has 15,000,000 amlodipine tablets. Across the six pictured letters, the target quantities sum to 65,000,500 amlodipine and 27,548,700 losartan tablets. The order prices give Tk 290,602,705 and the study prices give Tk 285,390,100, a difference of +Tk 5,212,605. Separate medicine budgets would face +Tk 97,500,750 on amlodipine and −Tk 92,288,145 on losartan. The letters establish orders. Determining whether a buyer actually lacked funds would require the allocation available on the order date and any restrictions on transferring it. [p. 263](https://www.bppa.gov.bd/upload/policyandprocedure/2025-07-09-16-26-36-S-12_DGHS.pdf#page=263) · [p. 265](https://www.bppa.gov.bd/upload/policyandprocedure/2025-07-09-16-26-36-S-12_DGHS.pdf#page=265) · [p. 266](https://www.bppa.gov.bd/upload/policyandprocedure/2025-07-09-16-26-36-S-12_DGHS.pdf#page=266) · [p. 268](https://www.bppa.gov.bd/upload/policyandprocedure/2025-07-09-16-26-36-S-12_DGHS.pdf#page=268)

### Arithmetic replay

This Python check uses whole paisa to avoid rounding.

```python
def costs(a, l):
    # Integer paisa, 100 per taka
    return 250*a + 465*l, 100*a + 800*l

assert costs(20_000_000, 10_000_000) == (9_650_000_000, 10_000_000_000)
assert costs(5_000_500, 48_700) == (1_272_770_500, 539_010_000)
assert 1_272_770_500 + 325*5_000_500 + 460*48_700 == 2_920_335_000
assert costs(67, 30)[0] == costs(67, 30)[1]
assert costs(65_000_500, 27_548_700) == (29_060_270_500, 28_539_010_000)
print("All checks passed")
```