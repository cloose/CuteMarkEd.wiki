#**Math Support**
-------------------
CuteMarkEd uses [MathJax] for its ability to enter formula. Formulas are written as they are in [LaTeX].

To enable math support in CuteMarkEd tick "Math Support" from the "Extras" menu bar.

For simple formulas such as ![x^2](https://latex.codecogs.com/png.latex?x^2) can be typed as x^2 without any delimiters. For more complicated formulas such as ![{complicated formula}](https://latex.codecogs.com/png.latex?%5Cinline%20y%3Da%5Csum_%7Bk%3D1%7D%5E%7B%5Cinfty%7D%5Cfrac%7B1%7D%7Bk%5E%7B2%7D%7D) requires delimiters.

The two types of formulas are displayed and inline.

<p align="center">This is a displayed formula; it is large and centered</p>

<p align="center"><img src="https://latex.codecogs.com/svg.latex?y%3Da%5Csum_%7Bk%3D1%7D%5E%7B%5Cinfty%7D%5Cfrac%7B1%7D%7Bk%5E%7B2%7D%7D" alt="{complicated formula}"></p>

While this formula here ![{complicated formula}](https://latex.codecogs.com/png.latex?%5Cinline%20y%3Da%5Csum_%7Bk%3D1%7D%5E%7B%5Cinfty%7D%5Cfrac%7B1%7D%7Bk%5E%7B2%7D%7D) is an inline formula; it is small and inline with the text.

The displayed delimiters are $$ and $$ while the inline delimiters are \\\\( and  \\\\). Displayed delimiters need to be on a paragraph all by themselves while inline formulas can be placed within paragraphs. For example ...

```
...

$$y=a\sum_{k=1}^{\infty}\frac{1}{k^{2}}$$

...
```

produces

<p align="center"><img src="https://latex.codecogs.com/svg.latex?y%3Da%5Csum_%7Bk%3D1%7D%5E%7B%5Cinfty%7D%5Cfrac%7B1%7D%7Bk%5E%7B2%7D%7D" alt="{complicated formula}"></p>

while

``This formula here \\(y=a\sum_{k=1}^{\infty}\frac{1}{k^{2}}\\) is a test.``

produces

This formula here ![{complicated formula}](https://latex.codecogs.com/png.latex?%5Cinline%20y%3Da%5Csum_%7Bk%3D1%7D%5E%7B%5Cinfty%7D%5Cfrac%7B1%7D%7Bk%5E%7B2%7D%7D) is a test.

[WYSIWYG] programs such as [Lyx] can be used, and indeed was by me when creating these examples. In this case the latex output can be copied and pasted from Lyx to CuteMarkEd finally adding the delimiters manually. 


[MathJax]: http://docs.mathjax.org/en/latest/start.html "Docs » Getting Started"
[LaTeX]: http://www.latex-project.org/ "LaTeX – A document preparation system"
[WYSIWYG]: http://en.wikipedia.org/wiki/Wysiwyg "What you see is what you get" 
[Lyx]: http://www.lyx.org/ "LyX – The Document Processor"


