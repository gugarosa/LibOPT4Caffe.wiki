In order to work with LibOPT4Caffe, it is necessary to have both libraries installed (LibOPT-plus and Caffe).

Regarding the installation of the mentioned libraries, please visit:

LibOPT-plus: https://github.com/jppbsi/LibOPT-plus/wiki/Installation

Caffe: http://caffe.berkeleyvision.org/installation.html

After installing both libraries, there is still the need to follow the next steps:

* In order to work with C and C++ together, you need to define some directives on LibOPT-plus header files. For instance, if you are going to use PSO algorithm, you need to include the following directives on <code>common.h</code> and <code>pso.h</code>:

  <code>\#ifdef __cplusplus
extern "C" {
\#endif</code> - Before the header includes.

  <code>\#ifdef __cplusplus
}
\#endif</code> - After the header functions.

* Configure Caffe's <code>Makefile.config</code> in order to include LibOPT-plus paths:

  (Line 90) INCLUDE_DIRS := $(PYTHON_INCLUDE) /usr/local/include <b>put_liboptplus_include_path_here</b>

  (Line 91) LIBRARY_DIRS := $(PYTHON_LIB) /usr/local/lib /usr/lib <b>put_liboptplus_lib_path_here</b>

* Configure Caffe's <code>Makefile</code> in order to include LibOPT-plus library:

  (Line 181) LIBRARIES += glog gflags protobuf boost_system boost_filesystem <b>opt-plus</b> m hdf5_hl hdf5


Finally, compile LibOPT-plus and then compile Caffe. You are ready to go!