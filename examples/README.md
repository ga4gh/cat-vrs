# Examples - Categorical Variant Representation Specification

This README is automatically generated from the [Makefile](./Makefile) and [an accompanying Python script](./generate_readme.py). **Please edit examples in [YAML](./yaml/)** When ready to compile, run the Makefile to generate both the [JSON versions](./json/) and this README. From this directory:

```bash
make all
```

## Examples by Constraint

A Constraint is a rule or set of rules that must be satisfied for a CategoricalVariant to be considered valid. Constraint sub classes are only used in CategoricalVariant objects.

| Constraint | Representative examples |
| --- | --- |
| AdjacencyConstraint | [?::ZNF384(ncbi:171017)](json/adjacencyFusion-ex3.json), [BCR(ncbi:613)::ABL1(ncbi:25)](json/adjacencyFusion-ex1.json), [BCR::ABL1 and ABL1 p.T315I](json/composite-ex1.json), [FGFR2(hgnc:3689)::v](json/adjacencyFusion-ex4.json), [v::NTRK1(hgnc:8031)](json/adjacencyFusion-ex2.json) |
| CopyChangeConstraint | [GRCh38/hg38 7p22.1(chr7:5905831-6014161)x3 (copy change)](json/categoricalCnv-ex2.json), [TP53 Loss](json/tp53-copy-loss.json), [TP53 Loss (annotated)](json/tp53-copy-loss.annotated.json), [TP53 wild type and MDM2 amplification](json/composite-ex6.json) |
| CopyCountConstraint | [GRCh38 Xp22.31(chrX:6978350-7594949)x3](json/categoricalCnv-ex3.json), [GRCh38/hg38 7p22.1(chr7:5905831-6014161)x3 (copy count)](json/categoricalCnv-ex1.json) |
| DefiningAlleleConstraint | [BCR::ABL1 and ABL1 p.T315I](json/composite-ex1.json), [CYP2C19*1/*17](json/diplotype-1.json), [CYP2C9*2](json/star-allele-1.json), [EGFR L858R](json/proteinSequenceConsequence-ex1.json), [KIT p.D816V negative](json/composite-ex3.json), [NC_000001.11:g.1699974C>G](json/canonicalAllele-ex2.json), [NM_000094.4(COL7A1):c.[425A>G];[4333G>A]](json/compound-het-1.json), [NM_003661.3:c.[1024A>G;1152T>G];[1164_1169delTTATAA]](json/compound-het-2.json), [NM_004958.4(MTOR):c.5992_5993del (p.Met1998fs)](json/canonicalAllele-ex1.json), [NM_004985.5(KRAS):c.34G>T (p.Gly12Cys)](json/oncogenicityPathogenicityVariant-ex1.json), [NM_007294.4(BRCA1):c.5503C>T (p.Arg1835Ter)](json/pathogenicityVariant-ex2.json), [NM_007294.4(BRCA1):c.5558dup (p.Tyr1853Ter)](json/proteinSequenceConsequence-ex2.json), [NOT KIT D816V AND ( KIT V560G OR KIT D816Y OR KIT D816F )](json/composite-ex7.json), [PIK3CA p.R38H](json/functionVariant-ex3.json) |
| DefiningLocationConstraint | [BRAF V600](json/braf-v600.json), [BRAF V600 (annotated)](json/braf-v600.annotated.json), [GRCh38 Xp22.31(chrX:6978350-7594949)x3](json/categoricalCnv-ex3.json), [GRCh38/hg38 7p22.1(chr7:5905831-6014161)x3 (copy change)](json/categoricalCnv-ex2.json), [GRCh38/hg38 7p22.1(chr7:5905831-6014161)x3 (copy count)](json/categoricalCnv-ex1.json), [KRAS and NRAS wild type](json/composite-ex4.json), [TP53 Loss](json/tp53-copy-loss.json), [TP53 Loss (annotated)](json/tp53-copy-loss.annotated.json), [TP53 wild type](json/composite-ex5.json), [TP53 wild type and MDM2 amplification](json/composite-ex6.json) |
| FeatureContextConstraint | [BRCA1 likely pathogenic variants](json/pathogenicityVariant-ex1.json), [BRCA2 loss of function variants](json/functionVariant-ex2.json), [Hormone Receptor Positive](json/composite-ex2.json), [KRAS oncogenic variants](json/oncogenicityVariant-ex1.json), [NRAS functionally normal variants](json/functionVariant-ex1.json), [PIK3CA p.R38H](json/functionVariant-ex3.json), [TP53 Loss](json/tp53-copy-loss.json), [TP53 Loss (annotated)](json/tp53-copy-loss.annotated.json), [TP53 wild type](json/composite-ex5.json), [TP53 wild type and MDM2 amplification](json/composite-ex6.json) |
| FunctionConstraint | [BRCA2 loss of function variants](json/functionVariant-ex2.json), [NRAS functionally normal variants](json/functionVariant-ex1.json), [PIK3CA p.R38H](json/functionVariant-ex3.json) |
| OncogenicityConstraint | [KRAS oncogenic variants](json/oncogenicityVariant-ex1.json), [NM_004985.5(KRAS):c.34G>T (p.Gly12Cys)](json/oncogenicityPathogenicityVariant-ex1.json) |
| PathogenicityConstraint | [BRCA1 likely pathogenic variants](json/pathogenicityVariant-ex1.json), [NM_004985.5(KRAS):c.34G>T (p.Gly12Cys)](json/oncogenicityPathogenicityVariant-ex1.json), [NM_007294.4(BRCA1):c.5503C>T (p.Arg1835Ter)](json/pathogenicityVariant-ex2.json) |
| None | [t(2;15)(q23.1;q25.3)](json/describedVariant-ex1.json) |
