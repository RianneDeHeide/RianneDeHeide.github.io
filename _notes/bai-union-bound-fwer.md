---
title: "Where Does the Union Bound Go? Best-Arm Identification and Strong FWER Control"
authors: "Rianne de Heide"
status: "arXiv preprint, 20 August 2026"
publication_date: "2026-08-20"
pdf_url: "/BAI_unionbound_FWER_note.pdf"
---

<p><a href="{{ '/BAI_unionbound_FWER_note.pdf' | relative_url }}"><b>PDF</b></a> &nbsp;|&nbsp; <a href="https://arxiv.org/abs/2608.19903" target="_blank" rel="noopener"><b>arXiv</b></a> &nbsp;|&nbsp; <a href="{{ '/BAI_unionbound_NeurIPS2026_poster.pdf' | relative_url }}"><b>Poster (NeurIPS 2026)</b></a></p>
<h2>About</h2>
<p>I formulate fixed-confidence best-arm identification as a strong familywise error rate (FWER) problem in two ways. If the null hypotheses are of the form “arm <i>i</i> is not best”, exactly <i>K</i>−1 are true. If they are of the form “arm <i>i</i> is best”, exactly one is true, so the partitioning principle applies. In the latter formulation a union bound can reappear when the single true null is tested by means of pairwise comparisons.</p>
<p>I presented a poster on this work at the <a href="https://e-values-workshop.github.io/" target="_blank" rel="noopener">E-Values: From Statistics to ML workshop</a> at NeurIPS in Paris on 13 December 2026.</p>
<h2>Abstract</h2>
<p>In fixed-confidence best-arm identification, proofs often use a union bound across the competing arms. From a multiple-testing point of view this can look puzzling: if the best arm is unique, only one hypothesis of the form “arm <i>i</i> is best” can be true. Why then should there be a Bonferroni-type factor of <i>K</i>−1? The answer is that there are two natural ways to orient the hypotheses.
In one orientation, best-arm identification is literally a strong familywise-error-rate (FWER) problem with <i>K</i>−1 true nulls. In the opposite orientation, exactly one null is true, but a pairwise implementation can falsely reject that one null through any of <i>K</i>−1 comparisons. Thus the multiplicity has not disappeared; it just pops up in different places. This note makes the equivalence explicit in the terminology of both communities.</p>
<h2>Keywords and connections</h2>
<p>Best-arm identification; pure exploration; ranking and selection; multiple comparisons with the best; strong FWER; familywise error rate; Bonferroni; union bound; sequential testing.</p>
