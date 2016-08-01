In order to run both libraries together, copy <code>tools/OPT_caffe.cpp</code> or <code>tools/OPT_caffe_with_validation.cpp</code>, depending on which <code>solver.cpp</code> you have choosen, to your Caffe folder, open it and follow the next steps:

* Include wanted LibOPT-plus headers. (Note that for every optimization technique you must include <code>common.h</code>). In our example, we wanted to work with PSO, so we have included <code>common.h</code> and <code>pso.h</code>.

* Our main function is <code>train_opt</code>. It is responsible for running Caffe with an optimization technique. In this function, you need to set which optimization technique is going to be used and its corresponding model file. As we are using PSO, we used the <b>\_PSO\_</b> directive, <code>pso_model.txt</code> as its model file and <code>runPSO</code> as our optimization function.

* If you are using <code>OPT_caffe_with_validation</code> you also need to set a new prototxt for testing phase. In function <code>EvaluateBestNetwork</code>, input the correct prototxt, containing the paths for the full train data (train + validation) and the testing data. 

  <code>caffe::ReadSolverParamsFromTextFileOrDie("include_prototxt_path_here", &solver_param);</code>

  Remember that the initial protoxt, the one that will be loaded with the running shell script, needs to be the one containing the train data path for training step and the validation data path for testing step.

* Finally, compile Caffe again, choose the suitable amount of agents, iterations and optimization paramaters values for your needs in the correspoding model file and you are ready to go. Run the desired shell script, sit down and watch your network's performance boost!