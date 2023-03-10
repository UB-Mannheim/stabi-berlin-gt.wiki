Welcome to the stabi-berlin-gt wiki of [UB Mannheim](https://www.bib.uni-mannheim.de/)!

## About this repository

This repository contains ground truth which was created during an internship.
The selected book is from the digital collections of [Staatsbibliothek zu Berlin](http://staatsbibliothek-berlin.de/).
A copy with fulltext can be regarded  [here](https://dfg-viewer.bib.uni-mannheim.de/viewer?tx_dlf%5Bid%5D=https%3A%2F%2Fub-backup.bib.uni-mannheim.de%2F~stweil%2Fgt%2Fstabi-berlin%2FPPN813172837%2Fmets) with the DFG viewer. The generated [ALTO files](https://ub-backup.bib.uni-mannheim.de/~stweil/gt/stabi-berlin/PPN813172837/alto/) are also available online.

## About the work done

All work was done using the [eScriptorium](https://gitlab.com/scripta/escriptorium/) instance of UB Mannheim.

### PAGE-Export from eScriptorium for Ground Truth

The Ground Truth done in eScriptorium ("manual") was exported from there in an ALTO XML format. 

## How to use manual transcriptions and OCR results from eScriptorium for online presentation

See also [documentation for digi-gt](https://github.com/UB-Mannheim/digi-gt/wiki#alto-export-aus-escriptorium-und-verwendung-f%C3%BCr-pr%C3%A4sentation) for similar work.

Export manual transcriptions for all images in eScriptorium. Unzip the exported ZIP file and place the included ALTO files (*.xml) into a new subdirectory `gt`.

Export OCR results for all images in eScriptorium. Unzip the exported ZIP file and place the included ALTO files (*.xml) into a new subdirectory `kraken`.

```
# Fix access rights of all ALTO files (needed for old versions of eScriptorium).
chmod +r */*.xml

# Remove empty lines in ALTO files.
perl -i -ne "tr|\r||d; next if /^\s*$/;print" */*.xml

# Fix OCR results.
grep -l -E "Äͤ|Öͤ|Üͤ|äͤ|öͤ|üͤ" kraken/*.xml | xargs perl -pi -e 's/Äͤ/Aͤ/g; s/Öͤ/Oͤ/g; s/Üͤ/Uͤ/g; s/äͤ/aͤ/g; s/öͤ/oͤ/g; s/üͤ/uͤ/g; s/ůͤ/uͦ/g'

# Remove GT files without GT.
rm -f $(grep -L 'CONTENT="..*"' gt/*.xml)

# Collect GT and OCR results in a single directory.
(
# Create alto directory.
mkdir alto
# Switch to alto directory.
cd alto
# Link all OCR results.
ln -s ../kraken/*.xml .
# Overwrite links by manual transcriptions.
ln -sf ../gt/*.xml .
# Change names of ALTO links to fit the image names.
for i in $(ls *.xml | sort -n | sed s/_.*//); do i1=$(expr $i + 1); mv -v ${i}_*.xml $(printf %08d $i1).xml; done
)
```

Go to presentation at http://resolver.staatsbibliothek-berlin.de/SBB00018A0E00010000 and look in the [bibliographic data](https://digital.staatsbibliothek-berlin.de/werkansicht?PPN=PPN813172837&view=overview-info) for the link to the [METS file](https://content.staatsbibliothek-berlin.de/dc/PPN813172837.mets.xml). Download the METS file.