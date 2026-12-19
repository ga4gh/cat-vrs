.. _Examples:

Examples
!!!!!!!!

Each example's page details where the example was sourced from, how each property was populated, and includes both JSON and YAML versions of the example inline.

In addition, :ref:`BRAF V600 (annotated) <BrafV600Annotated>` and :ref:`TP53 Loss (annotated) <Tp53CopyLossAnnotated>` have been written with inline comments in the YAML version of the example. They may be particularly helpful when initiating to this specification.

.. rubric:: By Constraint

.. list-table::
   :header-rows: 1

   * - Constraint
     - Representative examples
   * - :ref:`Adjacency <AdjacencyConstraint>`
     - | :ref:`?::ZNF384(ncbi:171017) <AdjacencyFusionEx3>`
       | :ref:`BCR(ncbi:613)::ABL1(ncbi:25) <AdjacencyFusionEx1>`
       | :ref:`FGFR2(hgnc:3689)::v <AdjacencyFusionEx4>`
       | :ref:`v::NTRK1(hgnc:8031) <AdjacencyFusionEx2>`
   * - :ref:`Copy Change <CopyChangeConstraint>`
     - | :ref:`GRCh38/hg38 7p22.1(chr7:5905831-6014161)x3 <CategoricalCnvEx2>`
       | :ref:`TP53 Loss <Tp53CopyLoss>`
   * - :ref:`Copy Count <CopyCountConstraint>`
     - | :ref:`GRCh38 Xp22.31(chrX:6978350-7594949)x3 <CategoricalCnvEx3>`
       | :ref:`GRCh38/hg38 7p22.1(chr7:5905831-6014161)x3 <CategoricalCnvEx1>`
   * - :ref:`Defining Allele <DefiningAlleleConstraint>`
     - | :ref:`EGFR L858R <ProteinSequenceConsequenceEx1>`
       | :ref:`NC_000001.11:g.1699974C>G <CanonicalAlleleEx2>`
       | :ref:`NM_004958.4(MTOR):c.5992_5993del (p.Met1998fs) <CanonicalAlleleEx1>`
       | :ref:`NM_004985.5(KRAS):c.34G>T (p.Gly12Cys) <OncogenicityPathogenicityVariantEx1>`
       | :ref:`NM_007294.4(BRCA1):c.5503C>T (p.Arg1835Ter) <PathogenicityVariantEx2>`
       | :ref:`NM_007294.4(BRCA1):c.5558dup (p.Tyr1853Ter) <ProteinSequenceConsequenceEx2>`
       | :ref:`PIK3CA p.R38H <FunctionVariantEx3>`
   * - :ref:`Defining Location <DefiningLocationConstraint>`
     - | :ref:`BRAF V600 <BrafV600>`
       | :ref:`GRCh38 Xp22.31(chrX:6978350-7594949)x3 <CategoricalCnvEx3>`
       | :ref:`GRCh38/hg38 7p22.1(chr7:5905831-6014161)x3 (copy count) <CategoricalCnvEx1>`
       | :ref:`GRCh38/hg38 7p22.1(chr7:5905831-6014161)x3 (copy change) <CategoricalCnvEx2>`
       | :ref:`TP53 Loss <Tp53CopyLoss>`
   * - :ref:`Feature Context <FeatureContextConstraint>`
     - | :ref:`BRCA1 likely pathogenic variants <PathogenicityVariantEx1>`
       | :ref:`BRCA2 loss of function variants <FunctionVariantEx2>`
       | :ref:`KRAS oncogenic variants <OncogenicityVariantEx1>`
       | :ref:`NRAS functionally normal variants <FunctionVariantEx1>`
       | :ref:`PIK3CA p.R38H <FunctionVariantEx3>`
       | :ref:`TP53 Loss <Tp53CopyLoss>`
   * - :ref:`Function <FunctionConstraint>`
     - | :ref:`BRCA2 loss of function variants <FunctionVariantEx2>`
       | :ref:`NRAS functionally normal variants <FunctionVariantEx1>`
       | :ref:`PIK3CA p.R38H <FunctionVariantEx3>`
   * - :ref:`Oncogenicity <OncogenicityConstraint>`
     - | :ref:`KRAS oncogenic variants <OncogenicityVariantEx1>`
       | :ref:`NM_004985.5(KRAS):c.34G>T (p.Gly12Cys) <OncogenicityPathogenicityVariantEx1>`
   * - :ref:`Pathogenicity <PathogenicityConstraint>`
     - | :ref:`BRCA1 likely pathogenic variants <PathogenicityVariantEx1>`
       | :ref:`NM_004985.5(KRAS):c.34G>T (p.Gly12Cys) <OncogenicityPathogenicityVariantEx1>`
       | :ref:`NM_007294.4(BRCA1):c.5503C>T (p.Arg1835Ter) <PathogenicityVariantEx2>`
   * - None
     - :ref:`t(2;15)(q23.1;q25.3) <DescribedVariantEx1>`

.. rubric:: Composite Categorical Variants

- :ref:`BCR::ABL1 and ABL1 p.T315I <CompositeEx1>`
- :ref:`Hormone Receptor Positive <CompositeEx2>`
- :ref:`KIT p.D816V negative <CompositeEx3>`
- :ref:`KRAS and NRAS wild type <CompositeEx4>`
- :ref:`TP53 wild type <CompositeEx5>`
- :ref:`TP53 wild type and MDM2 amplification <CompositeEx6>`
- :ref:`NOT KIT D816V AND ( KIT V560G OR KIT D816Y OR KIT D816F ) <CompositeEx7>`

.. rubric:: Compound Heterozygotes

- :ref:`NM_000094.4(COL7A1):c.[425A>G];[4333G>A] <CompoundHetEx1>`
- :ref:`NM_003661.3:c.[1024A>G;1152T>G];[1164_1169delTTATAA] <CompoundHetEx2>`

.. rubric:: Star Alleles and Diplotypes

- :ref:`CYP2C9*2 <StarAlleleEx1>`
- :ref:`CYP2C19*1/*17 <DiplotypeEx1>`
