***Here is some guide to help you create you presentation with ocean beamer theme***🐧

## Change title of the presentation
At 
```latex
\title[Ocean Beamer Theme]{\huge Ocean Beamer Theme}
```
change `Ocean Beamer Theme` to your new title.

**Note:** the `[Ocean Beamer Theme]` will be displayed in the header of the slide. And the `{\huge Ocean Beamer Theme}` will be displayed at the title slide (first slide).

## Change the author name
At
```latex
\author[ngntrgduc]{\large Nguyen Trung Duc}
```
change `ngntrgduc, Nguyen Trung Duc` to your new author name.

**Note:** the `[ngntrgduc]` will be displayed in the footer of the slide. And the `{\large Nguyen Trung Duc}` will be displayed at the title slide (first slide).

## Change the institute name 
At
```latex
\institute[HCMUS]{
  \inst{}
  \large VNUHCM - University of Science \\Faculty of Mathematics and Computer Science\\
}
```
change `HCMUS, \large VNUHCM - University of Science \\Faculty of Mathematics and Computer Science\\` to your new institute name.

**Note:** the `[HCMUS]` will be displayed in the footer of the slide (next to the author name). And the `\large VNUHCM - University of Science \\Faculty of Mathematics and Computer Science\\` will be displayed at the title slide (first slide).

## Hide date
At 
```latex
\date{\today}
```
change it to 
```latex
\date{}
```

## Add/Change footer
```latex
% Add Author Name, Short Title, Date, and Pages to Footline
\makeatletter
\setbeamertemplate{footline}
{
\leavevmode%
\hbox{%
    \begin{beamercolorbox}[wd=.5\paperwidth,ht=2.25ex,dp=1ex,center]{section in head/foot}%
        \usebeamerfont{author in head/foot}\insertshortauthor~~\beamer@ifempty{\insertshortinstitute}{}{(\insertshortinstitute)} \hspace*{10em}
    \end{beamercolorbox}%
  
    \begin{beamercolorbox}[wd=.5\paperwidth,ht=2.25ex,dp=1ex,right]{section in head/foot}%
        \usebeamerfont{date in head/foot}\insertshortdate{}\hspace*{2em}
        \insertframenumber{} / \inserttotalframenumber\hspace*{2ex}
    \end{beamercolorbox}}%
\vskip0pt%
}
\makeatother
```

```latex
% Minimal footer, with Author, Pages
\makeatletter
\setbeamertemplate{footline}
{
\leavevmode%
\hbox{%
    \begin{beamercolorbox}[wd=\paperwidth,ht=2.25ex,dp=1ex,leftskip=.3cm,rightskip=.3cm]{section in head/foot}%
        \usebeamerfont{author in head/foot}\insertshortauthor~~\beamer@ifempty{\insertshortinstitute}{}{(\insertshortinstitute)}
        \hfill
        \insertframenumber{} / \inserttotalframenumber
    \end{beamercolorbox}}%
}
\makeatother
```

## Show subsection (hide others) at begin sections in table of contents
Add this to the `AtBeginSection` setup
```tex
\tableofcontents[
    currentsection,   
    sections=1-4, % sections=5-8,
    sectionstyle=show/show,
    subsectionstyle=show/shaded/hide
]
```

## Change enumerate bullet style
```tex
% Enumerate bullets style
\setbeamertemplate{enumerate item}{
  \usebeamercolor{item projected}
  \raisebox{1pt}{\colorbox{ocean}{\color{white}\footnotesize\insertenumlabel}}
}
\setbeamertemplate{enumerate subitem}{
  \usebeamercolor{item projected}
  \raisebox{0.75pt}{\colorbox{ocean}{\color{white}\scriptsize\insertenumlabel.\insertsubenumlabel}}
}
\setbeamertemplate{enumerate subsubitem}{
  \usebeamercolor{item projected}
  \raisebox{0.5pt}{\colorbox{ocean}{\color{white}\scriptsize\insertenumlabel.\insertsubenumlabel.\insertsubsubenumlabel}}
}
```

## Insert logo
```tex
% At the bottom right :
\titlegraphic{
    \begin{tikzpicture}[overlay,remember picture]
        \node[left=0cm] at (current page.-30){
            \includegraphics[height=2cm]{logo.png}
        };
    \end{tikzpicture}
}

% Or at center :
\titlegraphic{
  \includegraphics[height=2.5cm]{logo.png}
}
```

## 2 columns table of contents
```tex
\frametitle{Table of Contents}
    \begin{columns}[T]
        \begin{column}{.5\textwidth}
            \tableofcontents[subsectionstyle=hide, sections={1-4}]
        \end{column}
        \begin{column}{.5\textwidth}
            \tableofcontents[subsectionstyle=hide, sections={5-8}]
        \end{column}
    \end{columns}
```

## Hide table of contents (with section) every section (2 column table of contents)
```tex
\AtBeginSection[]{
    \begin{frame}<beamer>
        \frametitle{Table of Contents}
        \begin{columns}[T]
            \begin{column}{.5\textwidth}
                \tableofcontents[currentsection, subsectionstyle=hide, sections=1-4]
            \end{column}
            \begin{column}{.5\textwidth}
                \tableofcontents[currentsection, subsectionstyle=hide, sections=5-8]
            \end{column}
        \end{columns}
        % \tableofcontents[currentsection, subsectionstyle=hide]
    \end{frame}
}
```