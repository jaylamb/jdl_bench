[![Resume preview](resume.png)](resume.pdf)

# Resume
My resume.

## Usage
The main document file, `resume.tex` contains all of the high-level document
information (packages used, margin information) and includes for other sections
of the document. All other included files are located within the `section`
directory.

The following packages are required to generate the document:

* texlive
* texlive-latex-extra
* texlive-fonts-extra

Build the .pdf using the following command:

`pdflatex resume.tex`

## Helper Sections

### Defines

The `defines.tex` file contains definitions used throughout the document. These
include:

* Header type (single or double column) 
* Entry spacing
* Bullet styling
* Colors used
* Header information (name, phone number, email address, LinkedIn information,
 GitHub information)

### Commands

The `commands.tex` file contains each of the custom commands used to produce and
format sections of the document.

## Document Sections
The document contains three document sections:

* Education
* Experience
* Skills

Each of these sections exist within their own `.tex` file, located within the
`section` directory.

## Credits

Inspiration for this document is
[here](https://www.overleaf.com/latex/templates/software-engineering-resume/mcvwcrmddsyw)

Original template from [here](https://github.com/sb2nov/resume).

Template text from [here](https://resumake.io/).
