# ediarum.ANTIQUITY.data-model
TEI ODD-based data model for digital scholarly editions (texts from antiquity, late antiquity and the Byzantine period)

This repository contains the ODD specification of the ediarum.ANTIQUITY data model.

- the ODD file "ediarum.ANTIQUITY.odd". It defines permitted elements and attributes, attribute values, and additional constraints. The RELAX NG schema is generated from this ODD file.

The *dist* directory contains::
* the Relax NG file "ediarum.ANTIQUITY.rng", which can be used to validate TEI-XML documents.
* the compiled ODD file "ediarum.ANTIQUITY_compiled.xml", which serves as the basis for project-specific customizations and extensions of ediarum.ANTIQUITY using ODD chaining.

References

* [ediarum.ANTIQUITY - Editionsrichtlinien.](https://www.ediarum.org/docs/ediarum.ANTIQUITY.data-model/index.html)
* [ediarum.ANTIQUITY - oXygen-Framework](https://github.com/ediarum/ediarum.ANTIQUITY.edit)


Version: 1.0.0.

© 2026 by Berlin-Brandenburg Academy of Sciences and Humanities

Part of ediarum (https://www.ediarum.org, ediarum@bbaw.de)

Developed by TELOTA (https://www.bbaw.de/telota, telota@bbaw.de), a DH working group of the Berlin-Brandenburg Academey of Sciences and Humanities.

ediarum Core Team:

- Martin Fechner
- Lou Klappenbach
- Jan Wierzoch

Developers of ediarum.ANTIQUITY.data-model:

- Annette von Stockhausen
- Nadine Arndt
- Martina Gödel

Contributors:
- Martin Fechner
- Nikolaos Agiotis
- Martin Müller

Developers of ediarum.ANTIQUITY.edit:
- Johannes Ioannu
- Steven Sobkowski
- Lena-Luise Stahn

Cite this software
If you use this data model, please cite it, please cite it using the metadata in the file CITATION.CFF (for more information about CFF see https://citation-file-format.github.io/).