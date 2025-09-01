This Quarto template can be used when writing the cover letter for a paper when submitting to journals.

## Installing

```bash
quarto use template filippogambarota/jletter
```

This will install the extension and create an example qmd file that you can use as a starting place for your letter.

## Images

The template requires two external files: the logo and the signature. The path can be defined using the corresponding `yaml` parameters. By default, two images are included in the template within the `img/` folder.

## Usage

These are the main yaml parameters. In particular the journal name and editor and the university logo and the author signature.

```yaml
---
author: "Filippo Gambarota"
role: "Assistant Professor"
jou-name: "The most beautiful journal ever"
affiliation: "Department of Developmental Psychology and Socialization"
title: "The most beautiful paper ever: A systematic review"
university: "University of Padova"
address: Via Venezia 8, 35131, Padova, Italy
jou-editor: "Prof. Name Surname"
date: last-modified
date-format: long
header-logo: img/logo.pdf
signature: img/signature.png
signature-size: 4em
color: 9B0014
format:
  jletter-pdf: default
---
```

## NEWS

### Version 1.0.0

Initial release