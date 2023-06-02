- [x] Add the reference tracks (genome and gene) to the Genome Browser configuration options
  * `IGVBrowser` component takes a `genome` option.  Based on its value, query the [data/_igvGenomes.ts](https://github.com/NIAGADS/niagads-igv-webapp/blob/main/data/_igvGenomes.ts) file to retrieve the reference genome information and then map to the data structure required by `igv`
  * Hint: search the `GenomicsDBWebsite` project (`*.tsx` files) for **referenceTrackConfig**

- [ ] Add some track configurations to the `config` object in [data/_tracks.ts](https://github.com/NIAGADS/niagads-igv-webapp/blob/main/data/_tracks.ts)
  * Visit the [NIAGADS Genome Browser](https://www.niagads.org/genomics/app/visualizations/browser) and use the development/debugger tools to scrape track configs for the following tracks:
    * ADSP 17K Variants
    * IGAP 2019 GWAS Track
    * at least 2 ENCODE tracks

- [x] Try to search for a gene in the location search box (e.g., `ABCA7` or `PICALM`).  Does it work or is there a `CORS` error?

> CORS error! @fossilfriend will make a work-around

- [ ] Explore the code custom tracks (`VariantServiceTrack` and `GWASServiceTrack`).  Be able to describe the general structure and give a brief outline of how they work

- [ ] Do we need to use `lodash`? Review and replace with JavaScript native alternatives when possible; unless the JavaScript native solution is less elegant
  * This article may be of use: [Lodash in 2022](https://nicozerpa.com/lodash-underscore-necessary-or-obsolete/)

- [ ] see issue [#5](/NIAGADS/niagads-igv-webapp/issues/5)