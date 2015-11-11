This page illustrates some print samples on an Elgin i9 thermal mini-printer.

## Text Sizes

The following snippet:

```python
for w, h in ((0, 0), (1, 1), (2, 2), (3, 3), (4, 4), (5, 5), (6, 6), (7, 7),):
    printer.set_text_size(w, h)
    printer.text('Abcde')
printer.set_text_size(0, 0)
printer.text('Normal text again!')
```

Should print the following:

![Elgin i9 text sizes sample](https://dl.dropboxusercontent.com/u/1277967/github/pyescpos/wiki/elgin-i9_set-text-size.png)

## Barcode Code128 A

The following snippet will render 2D barcode Code128 A (**note** this is a *raw* `GS k` barcode example, a standard ESC/POS barcode support that is not directly related with any particular implementation):

```python
commands = gs_k_barcode(CODE128, '{A0123456789012345678912',
        barcode_height=96,
        barcode_width=barcode.BARCODE_NORMAL_WIDTH,
        barcode_hri=barcode.BARCODE_HRI_BOTTOM)

for cmd in commands:
    printer.device.write(cmd)
```

![Elgin i9 barcode Code128 A](https://dl.dropboxusercontent.com/u/1277967/github/pyescpos/wiki/elgin-i9_code128-a.png)

## Sandbox Print Sample

The following print sample was create with [this script](https://gist.github.com/danielgoncalves/086460533247379f2f07):

![Elgin i9 sandbox print sample](https://dl.dropboxusercontent.com/u/1277967/github/pyescpos/wiki/elgin-i9_sandbox-result.png)