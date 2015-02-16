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
- isl 0.14 [git:0698f843](http://repo.or.cz/w/isl.git/snapshot/0698f8436c523ecc742b13a9b3aa337cc2421fa2.tar.gz)
- PolyLib [git:52d9e6d1](http://repo.or.cz/w/polylib.git/snapshot/52d9e6d1bdea35f7c26d11d8a3b23fca81c36874.tar.gz)
- barvinok [git:7853b940](http://repo.or.cz/w/barvinok.git/snapshot/7853b940c81edddf971d10173d4d59b9dc539ead.tar.gz)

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

Build NTL, calling emmake is useless in this case

`$ make`

If everything was configured correctly, NTL will be able to build.  If it does not, make sure a "wizard" is disabled and all setup targets use locations of native GMP and real C compiler.

## Building isl

Building isl is straightforward.  Get the same version that is used for barvinok release, 0.14 (git `0698f8436c523ecc742b13a9b3aa337cc2421fa2`) as of time of writing.  Configure it to build with emscripten, use GMP build option and point it to the directory where you built JavaScript GMP.

`$ emconfigure ./configure --with-gmp=build --with-gmp-builddir=$HOME/build/js-gmp-6.0.0`

`$ emmake make`

## Building PolyLib

Barvinok uses an intermediate version of PolyLib (git `52d9e6d1bdea35f7c26d11d8a3b23fca81c36874`) that does not compile with clang frontend of the emscripten 1.29.  Download this version and patch problematic file as follows.
```diff
diff --git a/applications/testCompressParms.c b/applications/testCompressParms.c
index 41f1a25..45929ca 100644
--- a/applications/testCompressParms.c
+++ b/applications/testCompressParms.c
@@ -45,23 +45,6 @@
 const char *origNames[] =
        {"n", "o", "p", "q", "r", "s", "t", "u", "v", "w", "x", "y", "z"};
 
-int main(int argc, char ** argv) {
-  int isOk = 0;
-  Matrix * A, * B;
-  if (argc>1) {
-    printf("Warning: No arguments taken into account: testing"
-          "remove_parm_eqs().\n");
-  }
-
-  A = Matrix_Read();
-  B = Matrix_Read();
-  TEST( test_Constraints_Remove_parm_eqs(A, B) )
-  TEST( test_Polyhedron_Remove_parm_eqs(A, B) )
-  TEST( test_Constraints_fullDimensionize(A, B, 4) )
-  Matrix_Free(A);
-  Matrix_Free(B);
-  return (1-isOk);
-}
 
 
 /** extracts the equalities involving the parameters only, try to introduce
@@ -416,3 +399,22 @@ int test_Constraints_fullDimensionize(Matrix * A, Matrix * B,
   Enumeration_Free(fullEP);
   return isOk;
 } /* test_Constraints_fullDimensionize */
+
+
+int main(int argc, char ** argv) {
+  int isOk = 0;
+  Matrix * A, * B;
+  if (argc>1) {
+    printf("Warning: No arguments taken into account: testing"
+          "remove_parm_eqs().\n");
+  }
+
+  A = Matrix_Read();
+  B = Matrix_Read();
+  TEST( test_Constraints_Remove_parm_eqs(A, B) )
+  TEST( test_Polyhedron_Remove_parm_eqs(A, B) )
+  TEST( test_Constraints_fullDimensionize(A, B, 4) )
+  Matrix_Free(A);
+  Matrix_Free(B);
+  return (1-isOk);
+}
```

Modify autoconf script so that it does not try to link a binary to the GMP library as a presence check.

```diff
diff --git a/configure.in b/configure.in
index cb9aa0c..75096a5 100644
--- a/configure.in
+++ b/configure.in
@@ -171,7 +171,7 @@ else
        AC_CHECK_HEADER(gmp.h,
                [AC_CHECK_LIB(gmp,main,
                    [poly_cv_gmpfatal="no"],
-                   [poly_cv_gmpfatal="yes"])],
+                   [poly_cv_gmpfatal="no"])],
                [poly_cv_gmpfatal="yes"])
        if test "$poly_cv_gmpfatal" = "yes"; then
                AC_MSG_ERROR([GMP not found])
```

Create configuration script and run it, make sure it points to the location of where the *JavaScript* GMP library was *installed*.

`$ ./autogen.sh`

`$ emconfigure ./configure  --disable-int-lib --disable-longint-lib --disable-longlongint-lib --with-libgmp=$HOME/jsusr --prefix=$HOME/jsusr`

`$ emmake make`

## Building barvinok

Modify the autoconf so that it does not try to link binaries to GMP and NTL.

```diff
diff --git a/configure.ac b/configure.ac
index b917f32..d2cf741 100644
--- a/configure.ac
+++ b/configure.ac
@@ -80,7 +80,7 @@ poly_cv_gmpfatal="no"
 AC_CHECK_HEADER(gmp.h,
        [AC_CHECK_LIB(gmp,main,
            [],
-           [poly_cv_gmpfatal="yes"])],
+           [poly_cv_gmpfatal="no"])],
        [poly_cv_gmpfatal="yes"])
 if test "$poly_cv_gmpfatal" = "yes"; then
        AC_MSG_ERROR([GMP not found])
@@ -224,7 +224,7 @@ AC_EGREP_CPP(yes, [
     ],:,AC_MSG_ERROR(ntl not compiled with gmp support))
 AC_LANG_POP
 
-AC_CHECK_LIB(ntl, main,[],[bv_no_ntl=true])
+#AC_CHECK_LIB(ntl, main,[],[bv_no_ntl=true])
 if test "$bv_no_ntl" = "true"; then
     AC_MSG_ERROR(Need ntl)
 fi
```

Configure and build barvinok, make sure ntl and gmp options point to where the JavaScript versions of the respective libraries were *installed*.

`$ emconfigure ./configure --with-ntl=$HOME/jsusr --without-zsolve --with-isl=build --with-isl-builddir=$HOME/build/js-isl --with-gmp-prefix=$HOME/jsusr --with-polylib=build --with-polylib-builddir=$HOME/build/polylib`

`emmake make`

## Linking iscc
By default emscripten does not generate code but concatenates LLVM bytecode for modules.  Therefore, a generated "binary" iscc is not compilable by itself.  Create a symlink to tell emscripten it deals with byte code and link it against all required libraries.  Pay attention to the fact that isl and polylib were not installed locally and use their build directories.

`$ ln -s iscc.o iscc.bc`

`$ em++ -O2 iscc.bc ~/build/isl/.libs/libisl.a ~/build/polylib/.libs/libpolylibgmp.a ~/jsusr/lib/libntl.a ~/jsusr/lib/libgmp.a -o iscc.html`

iscc is now compiled.