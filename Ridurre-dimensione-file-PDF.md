[Rlferimento 1](http://jorge.fbarr.net/2012/11/29/reducing-pdf-file-size-in-linux/)
[Riferimento 2](http://ghostscript.com/doc/current)

If you have Ghostscript installed, run the following command to reduce the file-size of your PDF:

    gs -dNOPAUSE -dBATCH -sDEVICE=pdfwrite -dCompatibilityLevel=1.4 -dPDFSETTINGS=/screen -sOutputFile=new_file.pdf original_file.pdf

Now you have a few options here under `-dPDFSettings`:

- `/screen` selects low-resolution output, and the lowest file-size.
- `/ebook` selects medium-resolution output, with a medium file-size.
- `/printer` and /prepress are both the high-resolution options, which is mainly used for printing PDFs. As you might have guessed, this option gives you the biggest file-size (yes, even bigger than your mother).

[Riferimento opzioni](http://ghostscript.com/doc/current/Ps2pdf.htm)