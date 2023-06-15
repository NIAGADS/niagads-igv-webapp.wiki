- [ ] Do we need to use `lodash`? **TODO**: Review and replace with JavaScript native alternatives when possible; unless the JavaScript native solution is less elegant
  * This article may be of use: [Lodash in 2022](https://nicozerpa.com/lodash-underscore-necessary-or-obsolete/)

- [ ] Familiarize yourself with the IGV Parsers, see for example:
  * https://github.com/igvteam/igv.js/blob/f96c5914e2068f1947f7fc46f0c7f945dbf6580d/js/gwas/gwasParser.js#L4
  * https://github.com/igvteam/igv.js/blob/f96c5914e2068f1947f7fc46f0c7f945dbf6580d/js/gbk/genbank.js#L31


- [x] Familiarize yourself with [Canvas](https://eloquentjavascript.net/17_canvas.html) and then the [`canvas2svg`](https://github.com/igvteam/igv.js/blob/1ad464e6ee8e4ea222dc4d975b38a9449fe3e552/js/canvas2svg.js) converter used by `igv.js` to render the genome browser view port and draw tracks.
  * Some additional (possible useful) links:
    * https://blog.logrocket.com/svg-vs-canvas/
    * https://www.w3schools.com/html/html5_canvas.asp
    * https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial
    * https://github.com/gliffy/canvas2svg : possibly allow you to play w/canvas & canvas2svg outside of the igv project

- [x] Explore the code custom tracks (`VariantServiceTrack` and `GWASServiceTrack`).  Be able to describe the general structure and give a brief outline of how they work

- [x] what's the difference between the `useEffect` and `useLayoutEffect`?
  * review hooks; focus on `useState`, `useMemo`, `useCallback` & the two above
  * some reading about `memoization`
    * [code camp - useMemo and useCallback](https://www.freecodecamp.org/news/memoization-in-javascript-and-react/)
    * [memoization & performance](https://blog.bitsrc.io/understanding-memoization-in-javascript-to-improve-performance-2763ab107092)
    * [useMemo vs React.memo](https://blog.logrocket.com/react-memo-vs-usememo/)





