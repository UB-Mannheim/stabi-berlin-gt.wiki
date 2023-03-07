Welcome to the stabi-berlin-gt wiki!

## How to use manual transcriptions and OCR results from eScriptorium for presentation

See also [documentation for digi-gt](https://github.com/UB-Mannheim/digi-gt/wiki#alto-export-aus-escriptorium-und-verwendung-f%C3%BCr-pr%C3%A4sentation).

Export manual transcriptions for all images in eScriptorium. Unzip the exported ZIP file and place the included ALTO files (*.xml) into a new subdirectory `gt`.

Export OCR results for all images in eScriptorium. Unzip the exported ZIP file and place the included ALTO files (*.xml) into a new subdirectory `alto`.

```
Fix OCR results.
find * -name "*.xml"|xargs grep -l -E "Äͤ|Öͤ|Üͤ|äͤ|öͤ|üͤ"|xargs perl -pi -e 's/Äͤ/Aͤ/g; s/Öͤ/Oͤ/g; s/Üͤ/Uͤ/g; s/äͤ/aͤ/g; s/öͤ/oͤ/g; s/üͤ/uͤ/g; s/ůͤ/uͦ/g' alto/*.xml

# Remove GT files without GT.
rm -f $(grep -L 'CONTENT="..*"' gt/*)
```

Go to presentation at http://resolver.staatsbibliothek-berlin.de/SBB00018A0E00010000 and look in the [bibliographic data](https://digital.staatsbibliothek-berlin.de/werkansicht?PPN=PPN813172837&view=overview-info) for the link to the [METS file](https://content.staatsbibliothek-berlin.de/dc/PPN813172837.mets.xml). Download the METS file.