***Here is some guide to help you create you presentation with my template :3***

## How to change title of the presentation
At 
```latex
\title[Ocean Beamer Theme]{\huge Ocean Beamer Theme}
```
change `Ocean Beamer Theme` to your new title.

**Note:** the `[Ocean Beamer Theme]` will be displayed in the header of the slide. And the `{\huge Ocean Beamer Theme}` will be displayed at the title slide (first slide).

## How to change the author name
At
```latex
\author[ngntrgduc]{\large Nguyen Trung Duc}
```
change `ngntrgduc, Nguyen Trung Duc` to your new author name.

**Note:** the `[ngntrgduc]` will be displayed in the footer of the slide. And the `{\large Nguyen Trung Duc}` will be displayed at the title slide (first slide).

## How to change the institute name 
At
```latex
\institute[HCMUS]{
  \inst{}
  \large VNUHCM - University of Science \\Faculty of Mathematics and Computer Science\\
}
```
change `HCMUS, \large VNUHCM - University of Science \\Faculty of Mathematics and Computer Science\\` to your new institute name.

**Note:** the `[HCMUS]` will be displayed in the footer of the slide (next to the author name). And the `\large VNUHCM - University of Science \\Faculty of Mathematics and Computer Science\\` will be displayed at the title slide (first slide).

## How to hide date
At 
```latex
\date{\today}
```
change it to 
```latex
\date{}
```

## How to change color of header and footer
At 
```latex
\definecolor{MyCyan1}{RGB}{0, 170, 170}
\definecolor{MyCyan2}{RGB}{0, 221, 221}
\definecolor{MyCyan3}{RGB}{68, 255, 255}
```
change to the color you want in RGB