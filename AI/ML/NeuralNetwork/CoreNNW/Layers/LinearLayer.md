_Пространство имен:_ 
### AI.ML.NeuralNetwork.CoreNNW.Layers
Имя класса:
### LinearLayer
Описание класса:
  Линейный слой  


## Конструкторы:   
   
   
   
* LinearLayer(System.Int32 int32, System.Int32 int32, System.Double double, System.Random random)       
Описание:  Линейный слой    
Параметры:      
Имя параметра: int32   
Имя параметра: int32   
Имя параметра: double   
Имя параметра: random   
   
   
   
* LinearLayer(AI.ML.NeuralNetwork.CoreNNW.Shape shape, System.Int32 int32, System.Double double, System.Random random)       
Описание:  Линейный слой    
Параметры:      
Имя параметра: shape   
Имя параметра: int32   
Имя параметра: double   
Имя параметра: random   
   
   
   
* LinearLayer(System.Int32 int32)       
Описание:  Линейный слой    
Параметр:      
Имя параметра: int32


## Методы:   
   
   
   
* Activate(AI.ML.NeuralNetwork.CoreNNW.NNValue input, AI.ML.NeuralNetwork.CoreNNW.Models.IGraph g)       
Описание:  Прямой проход    
Параметры:      
Имя параметра: input   
Описание параметра: Вход   
Имя параметра: g   
Описание параметра: Граф автодифференцирования   
   
   
   
* ResetState()       
Описание:  Сброс состояния(нужно для рекуррентных)    
   
   
   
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

  * TrainableParameters   
  Описание:  Число обучаемых параметров    

  * InputShape   
  Описание:  Входная размерность    

  * OutputShape   
  Описание:  Выходная размерность    

  * AddDenInSqrt   
  Описание:  Добавлнение в знаменатель    

  * Function   
  Описание:  Функция активации 