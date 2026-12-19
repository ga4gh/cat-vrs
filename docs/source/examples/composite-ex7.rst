:orphan:

.. _CompositeEx7:

:doc:`← Back to Examples </examples/index>`

NOT KIT D816V AND ( KIT V560G OR KIT D816Y OR KIT D816F )
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!

.. rubric:: Source

This example represents the CIViC molecular profile `NOT KIT D816V AND ( KIT V560G OR KIT D816Y OR KIT D816F ) <https://civicdb.org/molecular-profiles/4355/summary>`_ (``civic.mpid:4355``). It shows a negated :ref:`Categorical Variant Criterion <CategoricalVariantCriterion>` combined with a nested :ref:`Composite Categorical Variant <CompositeCategoricalVariant>` that groups alternative alleles with an **OR** ``operator``.

Each Defining Allele was generated on NP_000213.1, the protein product of the MANE Select transcript for *KIT* (NM_000222.3), using the VICC `Variation Normalizer <https://github.com/cancervariants/variation-normalization>`_.

.. rubric:: :ref:`Constraints <Constraint>`

This :ref:`CompositeCategoricalVariant` utilizes the following Constraints:

- :ref:`Defining Allele Constraint <DefiningAlleleConstraint>`

.. rubric:: Properties

``id``: catvrs.composite.example:7
  This identifier was arbitrarily set for the purposes of this documentation.

``type``: CompositeCategoricalVariant
  This value is required by the specification for all :ref:`Composite Categorical Variant <CompositeCategoricalVariant>` objects.

``name``: NOT KIT D816V AND ( KIT V560G OR KIT D816Y OR KIT D816F )
  This field was populated with the name of the corresponding CIViC molecular profile.

``description``: An optional field to describe this Composite Categorical Variant.
  This field was populated with an example value.

``aliases``: null
  No aliases included.

``extensions``: null
  No :ref:`extensions <Extension>` included.

``mappings``: civic.mpid:4355
  A single :ref:`mapping <ConceptMapping>` with an ``exactMatch`` relation to `CIViC molecular profile 4355 <https://civicdb.org/molecular-profiles/4355/summary>`_.

.. rubric:: Elements

The following elements are joined with an **AND** ``operator``:

- `KIT D816V <https://civicdb.org/variants/65/summary>`_ (``civic.vid:65``), which is **absent** within its :ref:`Categorical Variant Criterion <CategoricalVariantCriterion>`.
- KIT V560G OR KIT D816Y OR KIT D816F, a nested :ref:`Composite Categorical Variant <CompositeCategoricalVariant>` (``catvrs.composite.example:7.1``).

The nested Composite Categorical Variant joins the following elements with an **OR** ``operator``, each **present** within its :ref:`Categorical Variant Criterion <CategoricalVariantCriterion>`:

- `KIT V560G <https://civicdb.org/variants/972/summary>`_ (``civic.vid:972``)
- `KIT D816Y <https://civicdb.org/variants/984/summary>`_ (``civic.vid:984``)
- `KIT D816F <https://civicdb.org/variants/4419/summary>`_ (``civic.vid:4419``)

.. rubric:: Full example: JSON

.. literalinclude:: ../../../examples/json/composite-ex7.json
  :language: json

.. rubric:: Full example: YAML

.. literalinclude:: ../../../examples/yaml/composite-ex7.yaml
  :language: yaml
