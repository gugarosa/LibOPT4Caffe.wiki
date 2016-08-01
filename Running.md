In order to run both libraries together, copy <code>tools/OPT_caffe.cpp</code> and <code>tools/OPT_caffe_with_validation.cpp</code> to your Caffe folder, open it and follow the next steps:

* Include wanted LibOPT-plus headers. (Note that for every optimization technique you must include <code>common.h</code>). In our example, we wanted to work with PSO, so we have included <code>common.h</code> and <code>pso.h</code>.

* Our main function is <code>train_opt</code>. It is responsible for running Caffe with an optimization technique. In this function, you need to set which optimization technique is going to be used and its corresponding model file. As we are using PSO, we use the <b>\_PSO\_</b> directive and <code>pso_model.txt</code> as its model file.