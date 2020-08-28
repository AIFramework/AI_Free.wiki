_Пространство имен:_ 
### AI.ML.NeuralNetwork.CoreNNW.Layers
Имя класса:
### Flatten
Описание класса:
  Слой который преобразует тензор в вектор  


## Конструкторы:   
   
   
   
* Flatten(AI.ML.NeuralNetwork.CoreNNW.Shape inputShape)       
Описание:  Слой который преобразует тензор в вектор    
Параметр:      
Имя параметра: inputShape   
Описание параметра: Входная размерность   
   
   
   
* Flatten(AI.ML.NeuralNetwork.CoreNNW.Shape inputShape, System.Single gain)       
Описание:  Слой который преобразует тензор в вектор    
Параметры:      
Имя параметра: inputShape   
Описание параметра: Входная размерность   
Имя параметра: gain   
Описание параметра: Усиление градиента


## Методы:   
   
   
   
* #ctor()       
Описание:  Слой который преобразует тензор в вектор    
   
   
   
* Activate(AI.ML.NeuralNetwork.CoreNNW.NNValue input, AI.ML.NeuralNetwork.CoreNNW.Models.IGraph g)       
Описание:  Прямой проход    
Параметры:      
Имя параметра: input   
Описание параметра: Вход   
Имя параметра: g   
Описание параметра: Граф автодифференцирования   
   
   
   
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

  * InputShape   
  Описание:  Входная размерность    

  * OutputShape   
  Описание:  Выходная размерность    

  * TrainableParameters   
  Описание:  Число обучаемых параметров    

  * AddDenInSqrt   
  Описание:  Добавлнение в знаменатель    

  * Function   
  Описание:  Функция активации 