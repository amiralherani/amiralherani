I work on verifying the arithmetic inside AI chips.

Low-precision formats like OCP MX (4, 6 and 8-bit floats that share one scale per block) are cheap to store and awkward to get exactly right in hardware. Most of my time goes into one question: does this dot-product unit return the correctly rounded answer for every input, and can that be proved rather than simulated until somebody gets tired.

Lately:

- Worked out the exact accumulator width for every MX format at block size 32: 14 bits for MXFP4, up to 70 for E5M2, with the inputs that break anything narrower.
- Took an MXFP4 dot-product unit from RTL to a solver-checked proof, end to end, on two independently written implementations.
- Ran the same method on a published open-source MX unit I had no hand in. It found a rounding bug that the maintainers had already fixed upstream, the same way the analysis suggested.
- Measured what better scale selection buys on a real model: 6% less weight error, and no change in perplexity where I expected one. Negative results count.

I care more about results you can re-run than results you have to take on trust.

If you design arithmetic units and want a second pair of eyes on one, write to me: aalhorini@gmail.com
