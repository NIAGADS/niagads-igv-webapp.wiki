- [x] **TODO**: Add the reference tracks (genome and gene) to the Genome Browser configuration options
  * `IGVBrowser` component takes a `genome` option.  Based on its value, query the [data/_igvGenomes.ts](https://github.com/NIAGADS/niagads-igv-webapp/blob/main/data/_igvGenomes.ts) file to retrieve the reference genome information and then map to the data structure required by `igv`
  * Hint: search the `GenomicsDBWebsite` project (`*.tsx` files) for **referenceTrackConfig**

- [X] **TODO**: Add some track configurations to the `config` object in [data/_tracks.ts](https://github.com/NIAGADS/niagads-igv-webapp/blob/main/data/_tracks.ts)
  * Visit the [NIAGADS Genome Browser](https://www.niagads.org/genomics/app/visualizations/browser) and use the development/debugger tools to scrape track configs for the following tracks:
    * ADSP 17K Variants
    * IGAP 2019 GWAS Track
    * at least 2 ENCODE tracks

- [x] Try to search for a gene in the location search box (e.g., `ABCA7` or `PICALM`).  Does it work or is there a `CORS` error?

  * There is a CORS error; see issue [#6](/NIAGADS/niagads-igv-webapp/issues/6) - assigned to @fossilfriend

- [ ] Explore the code custom tracks (`VariantServiceTrack` and `GWASServiceTrack`).  Be able to describe the general structure and give a brief outline of how they work

- [ ] Do we need to use `lodash`? **TODO**: Review and replace with JavaScript native alternatives when possible; unless the JavaScript native solution is less elegant
  * This article may be of use: [Lodash in 2022](https://nicozerpa.com/lodash-underscore-necessary-or-obsolete/)

- [X] **TODO**: issue [#5](/NIAGADS/niagads-igv-webapp/issues/5)

- [ ] Familiarize yourself with the [IGV documentation](https://github.com/igvteam/igv.js/wiki)
  * we are using `API 2.0`
  * Read the following sections, paying close attention to configuration options & compare against the `NIAGADS IGVBrowser` code and/or review the [IGV Examples](https://igv.org/web/release/2.15.5/examples/)
    * Browser Creation
    * Browser API
    * Events
