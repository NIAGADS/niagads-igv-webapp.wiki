# Setting up you development environment

## Clone the following projects from GitHub and add to your VSCode workspace

* [niagads-igv-webapp](https://github.com/NIAGADS/niagads-igv-webapp)
* [GenomicsDBWebsite](https://github.com/NIAGADS/GenomicsDBWebsite)
* [NIAGADS/igv.js](https://github.com/NIAGADS/igv.js)

> For the `GenomicsDBWebsite` project use the `main` branch.

> For the `NIAGADS/igv.js` project use the `NIAGADS-2.13.9` branch.

## Recommended VSCode Extensions

* [prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode): code formatting
* [indent-rainbow](https://marketplace.visualstudio.com/items?itemName=oderwat.indent-rainbow): helps visualize indentation levels
* [Typescript Toolbox](https://marketplace.visualstudio.com/items?itemName=DSKWRK.vscode-generate-getter-setter)
* [Better Comments](https://marketplace.visualstudio.com/items?itemName=aaron-bond.better-comments)

## Helpful Tools / Tutorials

* [JSON Editor Online](https://jsoneditoronline.org/)
* [Debugging JavaScript in the Browser Tutorial](https://javascript.info/debugging-chrome)

## Running the niagads-igv-webapp

### Development

Execute the following in the VSCode Terminal:

```
cd <project>/niagads-igv-webapp
npm install
npm start
```
> where `<project>` is the full path to the directory containing the `niagads-igv-webapp` folder

> NOTE: running it in the VSCode terminal or through the VSCode Run options will allow you to interactively `debug` your code by adding `breakpoints`, etc in VSCode itself

### "Production"

```
cd <project>/niagads-igv-webapp
npm run build
```


