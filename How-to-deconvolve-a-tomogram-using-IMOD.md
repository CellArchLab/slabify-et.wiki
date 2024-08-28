A quick way to obtain a denoised tomogram is to deconvolve it using the _ad hoc_ Wiener filter defined in the [Warp paper](https://doi.org/10.1038/s41592-019-0580-y). This filter is now implemented in several software packages, among which [IMOD](https://bio3d.colorado.edu/imod/) through the [mtffilter](https://bio3d.colorado.edu/imod/doc/man/mtffilter.html) command (since version 4.12.x).

Here is an example of how to deconvolve a tomogram using `mtffilter`:

```bash
mtffilter tomo.rec tomo_deconv.rec -deconv 1.0 -snr 1.0 -defocus 2.0 -pixel 0.784
```

![image](https://github.com/user-attachments/assets/a0b4a792-4fa1-4dbc-b03e-33133829507e)
