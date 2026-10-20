# Publishing

To publish HTML and PDF, these tools are required:

- `Java 25` (with JAVA_HOME set), get it from <https://adoptium.net/> 
- `XEP`, get it from <https://renderx.com> 
- `typesbook`, install with `npm i -g typesbook`

`typesbook` is used to merge all the XML files that form the spec into one large document before generating HTML and PDF outputs.

`lib/saxon.jar` is used with Java to transform XML into HTML and FO formats.

`XEP` is used to convert FO files into PDF format. As an alternative, [Apache FOP](https://xmlgraphics.apache.org/fop/) can be used to convert FO files into PDF.

- Run `merge.sh` to generate the extended version of XLIFF 2.3
- Run `merge-core.sh` to generate the core version of XLIFF 2.3

Generated HTML and PDF files are saved in  `out/html` and `out/pdf` directories respectively. Copy them to /xliff-23 folder for uploading to GitHub.