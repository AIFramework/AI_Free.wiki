_Пространство имен:_ 
### AI.ML.NeuralNetwork.CoreNNW.Layers
Имя класса:
### NNW
Описание класса:
  Класс нейронной сети  


## Конструкторы:   
   
   
   
* NNW(System.Int32 seed)       
Описание:  Класс нейронной сети    
Параметр:      
Имя параметра: seed   
Описание параметра: Сид генератора случ. чисел   
   
   
   
* NNW(System.Collections.Generic.List{AI.ML.NeuralNetwork.CoreNNW.Layers.ILayer} layers)       
Описание:  Класс нейронной сети    
Параметр:      
Имя параметра: layers   
Описание параметра: Список слоев


## Методы:   
   
   
   
* AddNewLayer(AI.ML.NeuralNetwork.CoreNNW.Layers.ILayer layer)       
Описание:  Добавление НОВОГО слоя в НС    
Параметр:      
Имя параметра: layer   
Описание параметра: Слой   
   
   
   
* AddNewLayer(AI.ML.NeuralNetwork.CoreNNW.Shape inpShape, AI.ML.NeuralNetwork.CoreNNW.Layers.ILayer layer)       
Описание:  Добавление НОВОГО слоя в НС    
Параметры:      
Имя параметра: inpShape   
Описание параметра: Размерность тензора входа   
Имя параметра: layer   
Описание параметра: Слой   
   
   
   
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
   
   
   
* ToString()       
Описание:  Описание слоя    
   
   
   
* Save(System.String path)       
Описание:  Сохранение нейросети    
Параметр:      
Имя параметра: path   
Описание параметра: Путь   
   
   
   
* Load(System.String path)       
Описание:  Загрузка нейросети    
Параметр:      
Имя параметра: path   
Описание параметра: Путь


## Свойства:   

  * Layers   
  Описание:  Список слоев сети    

  * InputShape   
  Описание:  Входная размерность    

  * OutputShape   
  Описание:  Выходная размерность    

  * TrainableParameters   
  Описание:  Число обучаемых параметров 