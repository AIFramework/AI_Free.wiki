_Пространство имен:_ 
### AI.ML.NeuralNetwork.CoreNNW.Layers
Имя класса:
### FeedForwardLayer
Описание класса:
  Полносвязный слой  


## Конструкторы:   
   
   
   
* FeedForwardLayer(System.Int32 inputDimension, System.Int32 outputDimension, AI.ML.NeuralNetwork.CoreNNW.Activations.IActivation f, System.Random rnd)       
Описание:  Полносвязный слой    
Параметры:      
Имя параметра: inputDimension   
Описание параметра: Число входов   
Имя параметра: outputDimension   
Описание параметра: Число выходов   
Имя параметра: f   
Описание параметра: Функция активации   
Имя параметра: rnd   
Описание параметра: Генератор случайных чисел   
   
   
   
* FeedForwardLayer(AI.ML.NeuralNetwork.CoreNNW.Shape inputShape, System.Int32 outputDimension, AI.ML.NeuralNetwork.CoreNNW.Activations.IActivation f, System.Random rnd)       
Описание:  Полносвязный слой    
Параметры:      
Имя параметра: inputShape   
Описание параметра: Входная размерность   
Имя параметра: outputDimension   
Описание параметра: Число выходов   
Имя параметра: f   
Описание параметра: Функция активации   
Имя параметра: rnd   
Описание параметра: Генератор случайных чисел   
   
   
   
* FeedForwardLayer(System.Int32 outputDimension, AI.ML.NeuralNetwork.CoreNNW.Activations.IActivation f)       
Описание:  Полносвязный слой    
Параметры:      
Имя параметра: outputDimension   
Описание параметра: Число выходов   
Имя параметра: f   
Описание параметра: Функция активации


## Методы:   
   
   
   
* Activate(AI.ML.NeuralNetwork.CoreNNW.NNValue input, AI.ML.NeuralNetwork.CoreNNW.Models.IGraph g)       
Описание:  Прямой проход    
Параметры:      
Имя параметра: input   
Описание параметра: Вход   
Имя параметра: g   
Описание параметра: Граф автодифференцирования   
   
   
   
* ResetState()       
Описание:  Сброс состояния    
   
   
   
* GetParameters()       
Описание:  Получение тренируемых параметров    
   
   
   
* Generate(AI.ML.NeuralNetwork.CoreNNW.Shape inpShape, System.Random random)       
Описание:  Генерация весов    
Параметры:      
Имя параметра: inpShape   
Описание параметра: Входная размерность   
Имя параметра: random   
Описание параметра: Генератор случайных чисел   
   
   
   
* ToString()       
Описание:  Описание слоя 


## Свойства:   

  * Function   
  Описание:  Функция активации    

  * AddDenInSqrt   
  Описание:  Добавлнение в знаменатель    

  * TrainableParameters   
  Описание:  Число обучаемых параметров    

  * InputShape   
  Описание:  Входная размерность    

  * OutputShape   
  Описание:  Выходная размерность 


## Поля:   

  * W   
  Описание:  Матрица весов    

  * Bias   
  Описание:  Вектор смещения 