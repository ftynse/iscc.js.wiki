# Online version
Current version is available at <https://www.lri.fr/~zinenko/iscc>

Sources for this version may be [downloaded](https://www.lri.fr/~zinenko/iscc.tar.gz).  The frontend uses Ajax so it must be put on a webserver to run properly.

# Building iscc to Javascript

## Software requirements
- [Emscripten](http://kripken.github.io/emscripten-site/docs/getting_started/downloads.html)
- x86 32bit (virtual) machine with Linux environment; checked on Debian 7.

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
NTL uses its very own build system that generates a makefile from a Perl script.  To build the library, it first builds some binaries producing output for the next build stages.  And these libraries make use of GMP.  Thus you have to build the same exact version of GMP with identical configuration.

```shell
$ # create a second, clean directory for GMP. assume it is called gmp-bin-build
$ cd gmp-bin-build
$ ./configure --prefix=$HOME/usr --disable-assembly --build=none --host=none
$ # apply the same patch to the config file as for emscripten build (see above)
$ patch -p1 < emscripten.patch
$ make
$ make install
```

Once GMP built and installed at a local directory, call NTL configuration script and enable GMP.  `GMP_LIP` in the option is not an error, it stands for "long integer package" rather than "library".  Do not set up GMP prefix in the configuration script since it will be different for building native programs and for building JavaScript library.

`$ ./configure NTL_GMP_LIP=on`

Modify the generated `makefile` to disable profiling and use different compilers and paths for binaries (stages 1 to 4) and the library (target ntl.a).  Modify variables so that they point to emscripten compiler and GMP compiled to JavaScript, replace these variables with actual paths and gcc/clang compiler invocation whenever they are used in `setup*` make targets.

```diff
--- makefile	2015-02-12 16:28:52.264633893 +0100
+++ mk	2015-02-12 16:28:50.627815658 +0100
@@ -7,7 +7,7 @@
 ###############################################################
 
 
-CC=gcc
+CC=emcc
 # A C or C++ compiler, e. g., gcc, cc, xlc.
 # There are a few components written in C which may be compiled
 # under C++, but C compilers tend to generate slightly better code.
@@ -15,7 +15,7 @@
 # compatible code.
 
 
-CXX=g++
+CXX=em++
 # A C++ compiler, e.g., g++, CC, xlC
 
 
@@ -68,7 +68,7 @@
 LIBTOOL=libtool
 # libtool command
 
-DEF_PREFIX=/usr/local
+DEF_PREFIX=/home/koric/jsusr
 
 PREFIX=$(DEF_PREFIX)
 LIBDIR=$(PREFIX)/lib
@@ -92,17 +92,17 @@
 ###############################################################
 
 
-GMP_PREFIX=$(DEF_PREFIX)
+GMP_PREFIX=/home/koric/usr
 
-GMP_INCDIR=$(GMP_PREFIX)/include
+GMP_INCDIR=/home/koric/build/js-gmp-6.0.0
 # directory containing gmp.h if using GMP 
 
-GMP_LIBDIR=$(GMP_PREFIX)/lib
+GMP_LIBDIR=/home/koric/build/js-gmp-6.0.0/.libs
 # directory containing libgmp.a if using GMP 
 
-GMP_OPT_INCDIR=# -I$(GMP_INCDIR) # GMPI
-GMP_OPT_LIBDIR=# -L$(GMP_LIBDIR) # GMPL
-GMP_OPT_LIB=# -lgmp # GMP
+GMP_OPT_INCDIR=-I$(GMP_INCDIR) # GMPI
+GMP_OPT_LIBDIR=-L$(GMP_LIBDIR) # GMPL
+GMP_OPT_LIB=-lgmp # GMP
 # uncomment these if using GMP
 
 
@@ -138,7 +138,7 @@
 ###############################################################
 
 
-WIZARD=on
+WIZARD=off
 # Set to off if you want to bypass the wizard; otherwise, set to on.
 
 
@@ -339,15 +339,15 @@
 # setup1 generates the file ../incluse/NTL/mach_desc.h
 
 setup1:
-	$(COMPILE) MakeDescAux.c
-	$(LINK) -o MakeDesc MakeDesc.c MakeDescAux.o $(LDLIBS)
+	gcc $(NTL_INCLUDE) $(CPPFLAGS) $(CFLAGS) -c MakeDescAux.c
+	gcc $(NTL_INCLUDE) $(CPPFLAGS) $(CFLAGS) $(LDFLAGS) -o MakeDesc MakeDesc.c MakeDescAux.o $(LDLIBS)
 	./MakeDesc
 	mv mach_desc.h ../include/NTL/mach_desc.h
 
 # setup2 generates the file GetTime.c
 
 setup2:
-	sh MakeGetTime "$(LINK)" "$(LDLIBS)"
+	sh MakeGetTime "gcc $(NTL_INCLUDE) $(CPPFLAGS) $(CFLAGS) $(LDFLAGS)" "$(LDLIBS)"
 
 # setup3 generates the files lip_gmp_aux_impl.h and ../include/NTL/gmp_aux.h
 # The file lip_gmp_aux_impl.h is included when lip.c when NTL_GMP_HACK is set.
@@ -356,9 +356,9 @@
 # When these flags are not set, empty files are produced.
 
 setup3:
-	$(LINK) $(GMP_OPT_INCDIR) -o gen_lip_gmp_aux gen_lip_gmp_aux.c $(GMP_OPT_LIBDIR) $(GMP_OPT_LIB) $(LDLIBS)
+	gcc $(NTL_INCLUDE) $(CPPFLAGS) $(CFLAGS) $(LDFLAGS) -I/home/koric/usr/include -o gen_lip_gmp_aux gen_lip_gmp_aux.c -L/home/koric/usr/lib $(GMP_OPT_LIB) $(LDLIBS)
 	./gen_lip_gmp_aux > lip_gmp_aux_impl.h
-	$(LINK) $(GMP_OPT_INCDIR) -o gen_gmp_aux gen_gmp_aux.c $(GMP_OPT_LIBDIR) $(GMP_OPT_LIB) $(LDLIBS)
+	gcc $(NTL_INCLUDE) $(CPPFLAGS) $(CFLAGS) $(LDFLAGS) -I/home/koric/usr/include -o gen_gmp_aux gen_gmp_aux.c -L/home/koric/usr/lib $(GMP_OPT_LIB) $(LDLIBS)
 	./gen_gmp_aux > ../include/NTL/gmp_aux.h
 
 # setup4 runs the wizard

```

Build NTL

`$ make`

If everything was configured correctly, NTL will be able to build.  If it does not, make sure a "wizard" is disabled and all setup targets use locations of native GMP and real C compiler.

## Building isl

## Building PolyLib

## Building barvinok

## Linking iscc