## The R-sequences

If you don't already know about the low discrepancy quasirandom sequences discovered by Dr. Martin Roberts (the R-sequences), I invite you to read his article first. (Visible here on the Internet Archive) [extremelearning.com.au/unreasonable-effectiveness-of-quasirandom-sequences](https://web.archive.org/web/20251224181229/https://extremelearning.com.au/unreasonable-effectiveness-of-quasirandom-sequences/)

The R-sequences are very cool, they display incredible properties and are easy to generate, and fast !<br>
They are often computed using floating point like this:

```
double r_phi(int dim)
{
	double x = 2.0;
	for (int i = 0; i < 30; i++)
		x = pow(x+1.0, 1.0/(dim+1));
	return x;
}

void r_alpha_f32(float *alpha, int dim)
{
	double phi = r_phi(dim);
	for (int i = 0; i < dim; i++)
		alpha[i] = pow(1.0/phi, 1+i);
}
```
```
// float r2 iteration test
{
	float alpha[2];
	r_alpha_f32(alpha, 2);

	for (int i = 0; i < 2000; i++) {

		float z[2];
		z[0] = alpha[0]*(1+i);
		z[1] = alpha[1]*(1+i);

		float yf = z[0] - floor(z[0]);
		float xf = z[1] - floor(z[1]);
		int y = yf*image_height;
		int x = xf*image_width;

		write_pixel(y, x);
	}
}
```
![](https://github.com/anael-seghezzi/Maratis-Tiny-C-library/blob/master/tests/r-sequences/r_f32_1.png)<br>

## Float precision loss

The problem with floating point is that you need to perform multiplications to keep a reasonable precision. Even though, floats will progressively deteriorate at high iteration count. It is basically useless after 500 000 iterations.

Iteration 200000 to 202000:<br>
![](https://github.com/anael-seghezzi/Maratis-Tiny-C-library/blob/master/tests/r-sequences/r_f32_2.png)<br>

Iteration 500000 to 502000:<br>
![](https://github.com/anael-seghezzi/Maratis-Tiny-C-library/blob/master/tests/r-sequences/r_f32_3.png)<br>

You can use double instead of float to dramatically improve precision, but it may still have non-uniform precision issues.
There are also other smarter ways to improve precision:
[www.martysmods.com/a-better-r2-sequence](https://www.martysmods.com/a-better-r2-sequence/)

## Fixed point

Thanks to unsigned integers wrapping around we can use the full 32 bits of an uint32_t.<br>
We can iterate with additions at constant precision. For the full 32 bit range, or 4 294 967 296 iterations.<br>
A simple way to do it:

**Edit:** let's not forget rounding to odd https://marc-b-reynolds.github.io/distribution/2020/01/24/Rank1Pre.html

```
void r_alpha_u32(uint32_t *alpha, int dim)
{
	double phi = r_phi(dim);
	for (int i = 0; i < dim; i++) {
		uint32_t a = ((double)UINT32_MAX + 1.0) * pow(1.0/phi, 1+i);
		if (!(a&1)) a++; // round to odd
		alpha[i] = a;
	}
}
```
```
// 32 bit unsigned integer r2 iteration test
{
	uint32_t alpha[2];
	r_alpha_u32(alpha, 2);

	uint32_t z[2] = {0}; // note that this can be initialised with random seeds

	for (int i = 0; i < 2000; i++) {

		z[0] += alpha[0];
		z[1] += alpha[1];

		int y = ((uint64_t)z[0]*image_height)>>32;
		int x = ((uint64_t)z[1]*image_width)>>32;

		write_pixel(y, x);
	}
}
```