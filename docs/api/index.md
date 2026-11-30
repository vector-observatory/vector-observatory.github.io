# Interface

The Vector Observatory interface is `malariagen_data`, an open-source Python package to explore, visualise and analyse mosquito genomic data. It is cloud-native, so analyses run from a standard laptop and open cloud resources.

It can be installed with:

```bash
pip install malariagen_data
```

## Anopheles

For Anopheles, `malariagen_data` gives access to sample metadata and single nucleotide polymorphism (SNP) data for all six species groups, with analyses including allele frequencies, Principal Component Analysis (PCA), diversity and Fixation Index (Fst). Further functionalities, available for some species groups, are described below. The source code, documentation and releases are available on [GitHub](https://github.com/malariagen/malariagen-data-python), in the [library docs](https://malariagen.github.io/malariagen-data-python/latest/) and on [PyPI](https://pypi.org/project/malariagen-data/).

### An. gambiae complex

For the *An. gambiae* complex, `malariagen_data` also provides haplotype and copy number variant (CNV) data, with genome-wide selection scans, haplotype clustering, inversion karyotypes, phenotype data and the Integrative Genomics Viewer (IGV). Full details are in the [Ag3 API documentation](https://malariagen.github.io/malariagen-data-python/latest/Ag3.html).

### An. funestus subgroup

For the *An. funestus* subgroup, `malariagen_data` also provides haplotype and CNV data, with genome-wide selection scans, haplotype clustering and IGV, and is supported by a new advanced training module. Full details are in the [Af1 API documentation](https://malariagen.github.io/malariagen-data-python/latest/Af1.html).

### An. stephensi

For *An. stephensi*, `malariagen_data` provides the core functions shared across all species groups and described in the Anopheles section above, with new data releases in preparation. Full details are in the [As1 API documentation](https://malariagen.github.io/malariagen-data-python/latest/As1.html).

### An. minimus

For *An. minimus*, `malariagen_data` provides the core functions shared across all species groups and described in the Anopheles section above, together with IGV. Full details are in the [Amin1 API documentation](https://malariagen.github.io/malariagen-data-python/latest/Amin1.html).

### An. dirus

For the *An. dirus* complex, `malariagen_data` provides the core functions shared across all species groups and described in the Anopheles section above, together with IGV. Full details are in the [Adir1 API documentation](https://malariagen.github.io/malariagen-data-python/latest/Adir1.html).

### An. darlingi

For *An. darlingi*, `malariagen_data` provides the core functions shared across all species groups and described in the Anopheles section above. Full details are in the [Adar1 API documentation](https://malariagen.github.io/malariagen-data-python/latest/Adar1.html).

## Aedes

For Aedes, genomic data resources are in preparation, extending the Vector Observatory to additional mosquito-borne disease vectors. Interface details will be shared here as these datasets are released.
