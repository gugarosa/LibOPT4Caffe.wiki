LibOPT4Caffe aims at optimizing any type of Caffe's parameters. For while, our source code only implements the optimization on the following parameters: 

* base learning rate;
* momentum;
* weight decay;
* convolution layer #1 number of outputs;
* convolution layer #2 number of outputs.

However, no worries, it is easy to implement any kind of parameter to optimize. Be sure to also adjust the corresponding model file when doing so.

In <code>EvaluateNetwork</code>, check for the **/* Initializing network prototxt main architecture with agent values */** snippet. Inside it, just add the corresponding layer type that you want to include and its parameters. As already written, our code is optimizing the <code>num_output</code> parameter in the convolution layers.

Also, do the same thing for function <code>EvaluateBestNetwork</code>. Be aware that the best parameters are included in the SearchSpace structure, therefore, it is needed to adjust the variable that is receiving this value (i.e. s->g).