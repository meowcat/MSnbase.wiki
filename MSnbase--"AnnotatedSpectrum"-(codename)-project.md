This place collects info and activity for the "AnnotatedSpectrum" concept discussed at de.NBI metaboRlomics Hackathon.


existing code:
* export to MSP (Christoph Ruttkies, Payam Emani, Kristian Peters): https://github.com/korseby/container-msnbase/blob/develop/scripts/mzml-to-msp.r
* import from MSP (Hendrik): https://github.com/korseby/container-msnbase/blob/develop/scripts/msp-to-metfrag.r
* construction of MSnbase: `merge.spectra.group <- function(spectra, eppm, eabs, int.threshold) {`
