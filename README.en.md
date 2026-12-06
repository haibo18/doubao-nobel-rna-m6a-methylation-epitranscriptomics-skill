# Reversible m6A RNA methylation and epitranscriptomics chemistry

- Date: 2026-12-07 07:11 (Asia/Shanghai)
- Field: Chemistry (chemical biology / nucleic-acid chemistry intersection)
- Status: Open — formal statement, NOT proved
- Principal figure: Chuan He (University of Chicago; HHMI Investigator)

## Background

N6-methyladenosine (m6A) is the most prevalent internal base modification in mammalian messenger RNA (mRNA). As a chemical tag that enzymes can write, erase and that specific proteins can recognize, m6A forms a layer of gene-expression regulation that does not alter the nucleic-acid sequence; this field became known as the RNA epitranscriptome (epitranscriptomics).

Around 2010, Chuan He proposed the functional paradigm that chemical marks on RNA can be reversible, biochemically controlled and able to regulate gene expression in real time. In 2011, Jia, Fu, Zhao, Dai, Zheng, Yang, Yi, Lindahl, Yang and He reported that FTO (fat mass and obesity-associated protein) is the first known RNA demethylase, oxidatively removing the methyl group from m6A, thereby establishing the concept of reversible RNA methylation. In 2012, Dominissini et al. and Meyer et al. independently mapped m6A across the transcriptome: m6A sites are highly conserved between human and mouse and enriched near stop codons, in 3-prime untranslated regions and within long internal exons. In 2014, Liu et al. identified the METTL3-METTL14 complex as mediating N6-adenosine methylation of nuclear RNA (the writer core); Wang et al. reported m6A-dependent regulation of mRNA stability; and YTHDF2 was identified as the first m6A reader.

In enzymological terms, the writer deposits methyl groups using S-adenosylmethionine (SAM) as methyl donor; erasers (FTO, ALKBH5 and others) perform oxidative demethylation using alpha-ketoglutarate, Fe(II) and molecular oxygen as cofactors; readers (YTH-domain family and others) recognize modified sites and affect mRNA fate (stability, translation efficiency, splicing and transport). The field spans nucleic-acid chemistry, enzyme catalysis, epigenetics and molecular biology, and is one of the most highly cited and influential main lines in modern chemical biology.

Chuan He is the John T. Wilson Distinguished Service Professor at the University of Chicago and an Investigator of the Howard Hughes Medical Institute (HHMI). He received the 2023 Wolf Prize in Chemistry, the 2023 Tetrahedron Prize for Creativity in Bioorganic and Medicinal Chemistry, the Paul Marks Prize for Cancer Research, and was elected to the U.S. National Academy of Sciences in 2026.

## Open problem

This repository abstracts the field as an open goal: given a transcriptomic context, writer/eraser/reader enzyme activities and cofactor concentrations (SAM, alpha-KG, Fe(II), O2), characterize the chemical kinetics and regulatory hierarchy governing deposition, removal and recognition of m6A sites, and delimit which regulatory conclusions follow from enzymatic mechanism and which still depend on transcriptomic and cellular context.

The formal placeholder proposition is candidateStatement in Topic.lean; it is currently a True placeholder, and theorem candidate is marked with sorry as an unfinished proof.

## Expected contribution

- Clarify the chemical division of labor and stoichiometric relationships among the writer, eraser and reader machines in the dynamic m6A cycle.
- Provide an enzyme-chemistry-based mechanistic framework for diseases in which m6A is dysregulated (reported in tumor models such as some endometrial cancers, acute myeloid leukemia and glioblastoma).
- Support RNA-modification detection and mapping methodology (antibody enrichment, site quantification) and the development of candidate drugs targeting m6A effectors.

## Application scenarios and method/process notes

- Disease mechanism and targets: compare how abnormal writer/eraser/reader expression or activity alters the m6A profile and mRNA fate in tumor and developmental models, and identify intervenable nodes.
- Enzyme-activity assays: in vitro reconstitution and kinetic measurement of SAM-dependent methyltransfer reactions and alpha-KG/Fe(II)/O2-dependent oxidative demethylation reactions.
- Transcriptome mapping: antibody-mediated m6A enrichment combined with high-throughput sequencing (m6A-seq-style workflows) to quantify modification distribution while retaining site coordinates.
- Reader identification: in vitro binding assays and structural characterization to measure reader binding preference for m6A-modified versus unmodified RNA motifs.

> These are methodological and research-scenario descriptions; this repository does not represent any marketed drug, mature production line or validated clinical process.

## Limitations and risks

- The candidate framing is a selection judgment based on public research visibility, citation impact and existing milestones/honors. It is not a prize prediction, and this repository does not claim original research results.
- m6A functional research faces controversies over antibody specificity, site-quantification noise and the gap between in vitro enzyme activity and in vivo physiological state; some biological conclusions are not yet fully consistent across cell types and models.
- The field sits at the intersection of chemistry, chemical biology and physiology/medicine, so the prize category is uncertain.
- The cloud runtime has no Lean toolchain or Mathlib cache installed; lake build is not guaranteed to pass. The sorry in Topic.lean does not represent a completed proof, and the file has not been compiled or verified in the cloud.
- This repository does not store or commit any credentials, tokens or passwords.

## References

- Chuan He laboratory, Department of Chemistry, University of Chicago (RNA methylation page): https://chemistry.uchicago.edu/chuan-he
- Dominissini D. et al., Topology of the human and mouse m6A RNA methylomes revealed by m6A-seq, Nature 485:201-206 (2012): https://www.nature.com/articles/nature11112/
- Song et al., Chemical Biology of Nucleic Acid Modifications - Celebrating the Groundbreaking Contributions of Chuan He, Israel Journal of Chemistry (2024): https://onlinelibrary.wiley.com/doi/full/10.1002/ijch.202400036
- University of Chicago: Chuan He elected to the National Academy of Sciences (2026, honors and milestones overview): https://chemistry.uchicago.edu/news/university-chicago-chemist-chuan-he-elected-national-academy-sciences
- ChemistryViews: 2023 Wolf Prize in Chemistry Announced (Chuan He / Hiroaki Suga / Jeffery W. Kelly): https://www.chemistryviews.org/2023_wolf_prize_in_chemistry_announced
- RNA N6-methyladenosine methylation in post-transcriptional gene expression regulation (writer/eraser/reader review, PMC): https://pmc.ncbi.nlm.nih.gov/articles/PMC4511210/
- m6A Modification in Coding and Non-coding RNAs: Roles and Therapeutic Implications in Cancer, Cancer Cell: https://www.cell.com/cancer-cell/fulltext/S1535-6108(20)30093-3

## Repository structure

- README.md: Chinese abstract (this file's Chinese counterpart)
- README.en.md: English abstract, aligned section by section with the Chinese version
- Topic.lean: Lean 4 open-proposition stub (namespace NobelDaily)
- lakefile.toml: Lake project configuration; default target and lean_lib are named NobelDaily
- lean-toolchain: Lean toolchain version
- .gitignore: ignores build artifacts and manifest files
- CHANGELOG.md: version changelog (bilingual)

## License

Repository content is licensed under Apache-2.0. Copyright of cited references remains with their original authors and publishers.
