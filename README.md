![Verifying the arithmetic inside AI chips](banner.png)

From Rock to Chip to Mind. I'm an independent researcher in AI software, AI hardware and semiconductors. A large part of my work is verifying the arithmetic inside AI chips.

Low-precision formats like OCP MX (4, 6 and 8-bit floats that share one scale per block) are cheap to store and awkward to get exactly right in hardware. Most of my time goes into one question: does this dot-product unit return the correctly rounded answer for every input, and can that be proved rather than simulated until somebody gets tired.

Lately:

- Worked out the exact accumulator width for every MX format at block size 32: 14 bits for MXFP4, up to 70 for E5M2, with the inputs that break anything narrower. The table and the script are in [mx-dot-product-widths](https://github.com/amiralherani/mx-dot-product-widths).
- Took an MXFP4 dot-product unit from RTL to a solver-checked proof, end to end, on two independently written implementations.
- Ran the same method on a published open-source MX unit I had no hand in. It found a rounding bug that the maintainers had already fixed upstream, the same way the analysis suggested.
- Measured what better scale selection buys on a real model: 6% less weight error, and no change in perplexity where I expected one. Negative results count. Code and raw results are in [mxfp4-scale-gpt2](https://github.com/amiralherani/mxfp4-scale-gpt2).

I care more about results you can re-run than results you have to take on trust.

If you design arithmetic units and want a second pair of eyes on one, write to me: aalherani@gmail.com
