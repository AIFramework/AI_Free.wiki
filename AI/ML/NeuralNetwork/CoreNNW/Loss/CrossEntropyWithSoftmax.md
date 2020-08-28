_Пространство имен:_ 
### AI.ML.NeuralNetwork.CoreNNW.Loss
Имя класса:
### CrossEntropyWithSoftmax
Описание класса:
  Расчет ошибки для перекрестной энтропии при условии, что выход - Softmax  


## Методы:   
   
   
   
* Backward(AI.ML.NeuralNetwork.CoreNNW.NNValue actualOutput, AI.ML.NeuralNetwork.CoreNNW.NNValue targetOutput)       
Описание:  Обратный проход(взятие производной)    
Параметры:      
Имя параметра: actualOutput   
Описание параметра: Значение выхода (актуальное)   
Имя параметра: targetOutput   
Описание параметра: Целевое значение (идеальное)   
   
   
   
* Measure(AI.ML.NeuralNetwork.CoreNNW.NNValue actualOutput, AI.ML.NeuralNetwork.CoreNNW.NNValue targetOutput)       
Описание:  Значение ошибки    
Параметры:      
Имя параметра: actualOutput   
Описание параметра: Значение выхода (актуальное)   
Имя параметра: targetOutput   
Описание параметра: Целевое значение (идеальное)