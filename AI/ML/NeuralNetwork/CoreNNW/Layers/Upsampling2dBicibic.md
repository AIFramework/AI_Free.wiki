_Пространство имен:_ 
### AI.ML.NeuralNetwork.CoreNNW.Layers
Имя класса:
### Upsampling2dBicibic
Описание класса:
  Upsampling с бикубической интерполяцией  


## Конструкторы:   
   
   
   
* Upsampling2dBicibic(AI.ML.NeuralNetwork.CoreNNW.Shape inputShape, System.Int32 h, System.Int32 w)       
Описание:  Upsampling с бикубической интерполяцией    
Параметры:      
Имя параметра: inputShape   
Описание параметра: Входная размерность   
Имя параметра: h   
Описание параметра: Высота   
Имя параметра: w   
Описание параметра: Ширина   
   
   
   
* Upsampling2dBicibic(System.Int32 h, System.Int32 w)       
Описание:  Upsampling с бикубической интерполяцией    
Параметры:      
Имя параметра: h   
Описание параметра: Высота   
Имя параметра: w   
Описание параметра: Ширина


## Методы:   
   
   
   
* Activate(AI.ML.NeuralNetwork.CoreNNW.NNValue input, AI.ML.NeuralNetwork.CoreNNW.Models.IGraph g)       
Описание:  Прямой проход    
Параметры:      
Имя параметра: input   
Описание параметра: Вход   
Имя параметра: g   
Описание параметра: Граф   
   
   
   
* Generate(AI.ML.NeuralNetwork.CoreNNW.Shape inpShape, System.Random random)       
Описание:  Генерация параметров    
Параметры:      
Имя параметра: inpShape   
Описание параметра: Входная размерность   
Имя параметра: random   
Описание параметра: ГПСЧ   
   
   
   
* ToString()       
Описание:  Описание слоя 


## Свойства:   

  * InputShape   
  Описание:  Размерность входа    

  * OutputShape   
  Описание:  Размерность выхода    

  * TrainableParameters   
  Описание:  Число обучаемых параметров    

  * AddDenInSqrt   
  Описание:  Добавление к знаменателю    

  * Function   
  Описание:  Функция активации 