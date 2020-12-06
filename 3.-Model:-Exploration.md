The problem that we are trying to solve is to get the depth, the planes and the bounding boxes for objects in the scene.  
For all three of these problems, we need the output image to be the same size as the input image. 
Therefore all three features need an Encoder-Decoder type of architecture.    

The three repositories we have chosen (MiDas, Yolo3, PlaneRcnn) follow this architecture. 
The problem then is how best to merge these models into a common one.   
Things to consider:   
 - Which encoder to use among the three as the backbone    
 - What should be the connecting layers between chosen encoder and the remaining two decoders   
 - How to load the various weights   
 - Transforms/augmentation strategy for each model  
 - Different loss functions to consider 
 - Are there any common computation/layers between these three models    
 - Any further optimizations  


