# Online version
Current version is available at <https://www.lri.fr/~zinenko/iscc>

Sources for this version may be [downloaded](https://www.lri.fr/~zinenko/iscc.tar.gz).  The frontend uses Ajax so it must be put on a webserver to run properly.

# Building iscc to Javascript

## Software requirements
- [Emscripten](http://kripken.github.io/emscripten-site/docs/getting_started/downloads.html)
- x86 32bit (virtual) machine

## Library requirements
- [GMP 6.0.0a](https://gmplib.org/download/gmp/gmp-6.0.0a.tar.bz2)
- [NTL 5.5.2](http://www.shoup.net/ntl/ntl-5.5.2.tar.gz)

## Building GMP
For an unknown reason, gmp library built on a x86_64 machine loops indefinitely in multiple `mpz_*` functions.  It is mandatory to compile everything in a 32bit (virtual) machine.

Run configure

`$ emconfigure ./configure --disable-assembly --build=none --host=none --prefix=$HOME/jsusr`

Edit config.h to be compatible with Emscripten by applying the following patch.

```diff
--- config.h	2015-02-06 14:26:46.351107080 +0100
+++ ../js-gmp-6.0.0/config.h	2015-02-12 11:03:35.162970253 +0100
@@ -354,7 +354,7 @@
 #define HAVE_NL_TYPES_H 1
 
 /* Define to 1 if you have the `obstack_vprintf' function. */
-#define HAVE_OBSTACK_VPRINTF 1
+//#define HAVE_OBSTACK_VPRINTF 1
 
 /* Define to 1 if you have the `popen' function. */
 #define HAVE_POPEN 1
@@ -373,7 +373,7 @@
 #define HAVE_PTRDIFF_T 1
 
 /* Define to 1 if the system has the type `quad_t'. */
-#define HAVE_QUAD_T 1
+//#define HAVE_QUAD_T 1
 
 /* Define to 1 if you have the `raise' function. */
 #define HAVE_RAISE 1
```

Run make

`$ emmake make`

Install the library for future use

`$ make install`

## Building NTL

## Building isl

## Building PolyLib

## Building barvinok

## Linking iscc