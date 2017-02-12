In order to work with LibOPT4Caffe, it is necessary to have both libraries installed (LibOPT-plus and Caffe).

Regarding the installation of the mentioned libraries, please visit:

LibOPT-plus: https://github.com/jppbsi/LibOPT-plus/wiki/Installation

Caffe: http://caffe.berkeleyvision.org/installation.html

After installing both libraries, there is still the need to follow the next steps:

* In order to work with C and C++ together, you need to define some directives on LibOPT-plus header files. For instance, if you are going to use PSO algorithm, you need to include the following directives on <code>opt.h</code> and <code>pso.h</code>:

  <code>\#ifdef __cplusplus
extern "C" {
\#endif</code> - Before the header includes.

  <code>\#ifdef __cplusplus
}
\#endif</code> - After the header functions.

* Configure Caffe's <code>Makefile.config</code> in order to include LibOPT-plus paths:

  (Line 90) INCLUDE_DIRS := $(PYTHON_INCLUDE) /usr/local/include <b>put_liboptplus_include_path_here</b>

  (Line 91) LIBRARY_DIRS := $(PYTHON_LIB) /usr/local/lib /usr/lib <b>put_liboptplus_lib_path_here</b>

* Configure Caffe's <code>Makefile</code> in order to include -fpermissive flag:

  (Line 42) COMMON_FLAGS += -DCAFFE_VERSION=$(DYNAMIC_VERSION_MAJOR).$(DYNAMIC_VERSION_MINOR).$(DYNAMIC_VERSION_REVISION) <b>-fpermissive</b>

* Configure Caffe's <code>Makefile</code> in order to include LibOPT-plus library:

  (Line 181) LIBRARIES += glog gflags protobuf boost_system boost_filesystem <b>opt-plus</b> m hdf5_hl hdf5

* Now, choose between minimizing the loss from the training set or minimizing the loss from the validation set. If you want to only use train and test sets, replace <code>src/caffe/solver.cpp</code> into your Caffe's folder. If you want to use train, validation and test sets, replace <code>solver.cpp</code> with <code>src/caffe/solver_with_validation.cpp</code> into your Caffe's folder.


Finally, compile LibOPT-plus and then compile Caffe. You are ready to go!

OBS: Note that NVCC will only compile without <b>-fpermissive</b> flag.