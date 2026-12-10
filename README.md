# daikikumakura.r-universe.dev

Registry for [Daiki Kumakura's R-universe](https://daikikumakura.r-universe.dev).
`packages.json` lists the R packages built there:

- [pkident](https://github.com/DaikiKumakura/pkident): structural and practical identifiability for PK/PD ODE models built on rxode2
- [rsemflow](https://github.com/DaikiKumakura/rsemflow): downstream bulk RNA-seq analysis of RSEM gene-level results
- [retiaudit](https://github.com/DaikiKumakura/retiaudit): inspect Python selection hints for reticulate without starting Python
- [bulkdeconv](https://github.com/DaikiKumakura/bulkdeconv): estimate cell-type composition or abundance from tumor bulk RNA-seq
- [rsemverse](https://github.com/DaikiKumakura/rsemverse): read RSEM gene-level results as a gene-by-sample table
- [bayespk](https://github.com/DaikiKumakura/bayespk): Bayesian population pharmacokinetics without writing Stan
- [superslim](https://github.com/DaikiKumakura/superslim): predict mean transcriptome responses to gene knockdown with compact pretrained models (R interface in `r/`)
- [geneticPoS](https://github.com/DaikiKumakura/geneticPoS): relate cis-pQTL MR and colocalization results to historical drug development benchmarks
- [geneticValidity](https://github.com/DaikiKumakura/geneticValidity): show published genetic target validity scores (ML-GPS, RareGPS) beside geneticPoS launch proportions
- [pkpdspace](https://github.com/DaikiKumakura/pkpdspace): compare dosing strategies across whole families of PK/PD models

Install any of them with
`install.packages("<package>", repos = c("https://daikikumakura.r-universe.dev", "https://cloud.r-project.org"))`.
The universe shows package versions, available builds and installation instructions.

More about the software: <https://daikikumakura.github.io/software.html>
