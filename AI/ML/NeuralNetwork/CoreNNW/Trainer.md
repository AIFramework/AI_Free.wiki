_Пространство имен:_ 
### AI.ML.NeuralNetwork.CoreNNW
Имя класса:
### Trainer
Описание класса:
  Класс для обучения нейросетей  


## Конструкторы:   
   
   
   
* Trainer(AI.ML.NeuralNetwork.CoreNNW.Models.IGraph graph)       
Описание:  Создание учителя для нейросети    
Параметр:      
Имя параметра: graph   
Описание параметра: Граф автодифференцирования   
   
   
   
* Trainer(AI.ML.NeuralNetwork.CoreNNW.Models.IGraph graph, AI.ML.NeuralNetwork.CoreNNW.TrainType trainType)       
Описание:  Создание учителя для нейросети    
Параметры:      
Имя параметра: graph   
Описание параметра: Граф автодифференцирования   
Имя параметра: trainType   
Описание параметра: Тип обучения   
   
   
   
* Trainer(AI.ML.NeuralNetwork.CoreNNW.Models.IGraph graph, AI.ML.NeuralNetwork.CoreNNW.TrainType trainType, AI.ML.NeuralNetwork.CoreNNW.Train.IOptimizer optimizer)       
Описание:  Создание учителя для нейросети    
Параметры:      
Имя параметра: graph   
Описание параметра: Граф автодифференцирования   
Имя параметра: trainType   
Описание параметра: Тип обучения   
Имя параметра: optimizer   
Описание параметра: Метод обучения


## Методы:   
   
   
   
* Train(System.Int32 trainingEpochs, System.Double learningRate, AI.ML.NeuralNetwork.CoreNNW.Layers.INetwork network, AI.ML.NeuralNetwork.CoreNNW.DataStructs.DataSet data, System.Double minLoss)       
Описание:  Обучение сети    
Параметры:      
Имя параметра: trainingEpochs   
Описание параметра: Число эпох   
Имя параметра: learningRate   
Описание параметра: Скорость обучения   
Имя параметра: network   
Описание параметра: Нейронная сеть   
Имя параметра: data   
Описание параметра: Набор данных(датасет)   
Имя параметра: minLoss   
Описание параметра: Значение ошибки при которой останавливается обучение   
   
   
   
* PassOnline(System.Double double, AI.ML.NeuralNetwork.CoreNNW.Layers.INetwork inetwork, System.Collections.Generic.List{AI.ML.NeuralNetwork.CoreNNW.DataStructs.DataSequence} datasequence}, System.Boolean boolean, AI.ML.NeuralNetwork.CoreNNW.Loss.ILoss iloss)       
Описание:  Онлайн обучение    
Параметры:      
Имя параметра: double   
Имя параметра: inetwork   
Имя параметра: datasequence}   
Имя параметра: boolean   
Имя параметра: iloss   
   
   
   
* PassOffline(System.Double double, AI.ML.NeuralNetwork.CoreNNW.Layers.INetwork inetwork, System.Collections.Generic.List{AI.ML.NeuralNetwork.CoreNNW.DataStructs.DataSequence} datasequence}, System.Boolean boolean, AI.ML.NeuralNetwork.CoreNNW.Loss.ILoss iloss)       
Описание:  Оффлайн обучение    
Параметры:      
Имя параметра: double   
Имя параметра: inetwork   
Имя параметра: datasequence}   
Имя параметра: boolean   
Имя параметра: iloss   
   
   
   
* PassBatch(System.Double learningRate, AI.ML.NeuralNetwork.CoreNNW.Layers.INetwork network, System.Collections.Generic.List{AI.ML.NeuralNetwork.CoreNNW.DataStructs.DataSequence} sequences, System.Boolean isTraining, AI.ML.NeuralNetwork.CoreNNW.Loss.ILoss lossFunction)       
Описание:  Один проход для минипакетного обучения    
Параметры:      
Имя параметра: learningRate   
Описание параметра: Скорость обучения   
Имя параметра: network   
Описание параметра: Нейросеть   
Имя параметра: sequences   
Описание параметра: Датасет   
Имя параметра: isTraining   
Описание параметра: Производится ли обучение   
Имя параметра: lossFunction   
Описание параметра: Функция ошибки   
   
   
   
* UpdateModelParams(AI.ML.NeuralNetwork.CoreNNW.Layers.INetwork network, System.Double learningRate)       
Описание:  Обновление весов    
Параметры:      
Имя параметра: network   
Описание параметра: Сеть   
Имя параметра: learningRate   
Описание параметра: Скорость обучения


## Свойства:   

  * L2Regularization   
  Описание:  Коэффициент L2 регуляризации, если он равен 0 L2 регуляризации нет    

  * L1Regularization   
  Описание:  Коэффициент L1 регуляризации, если он равен 0 L2 регуляризации нет    

  * BatchSize   
  Описание:  Размер мини-пакета    

  * TrainTypeSetting   
  Описание:  Тип обучение, онлайн, офлайн или мини пакетный    

  * TrainOptimizer   
  Описание:  Метод обчения SGD, Adam и т.п.    

  * RandomSeed   
  Описание:  Сид для генератора случайных чисел    

  * Info   
  Описание:  Информация об обучении НС 


## Поля:   

  * GradientClipValue   
  Описание:  Ограничение грандиента, чтобы избежать взрыва градиента, по умолчанию 3 