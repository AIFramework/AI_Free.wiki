_Пространство имен:_ 
### AI.ML.NeuralNetwork.CoreNNW
Имя класса:
### Saver
Описание класса:
  Класс для сохранения нейросети и компонентов  


## Методы:   
   
   
   
* SaveNNValue(System.String path, AI.ML.NeuralNetwork.CoreNNW.NNValue data)       
Описание:  Сохраниение NNValue (Тензор, основной тип данных НС)    
Параметры:      
Имя параметра: path   
Описание параметра: Путь до файла   
Имя параметра: data   
Описание параметра: Тензор   
   
   
   
* NNValueToBts(AI.ML.NeuralNetwork.CoreNNW.NNValue data)       
Описание:  Сохраниение NNValue в массив байт (Тензор, основной тип данных НС)    
Параметр:      
Имя параметра: data   
Описание параметра: Тензор   
   
   
   
* NNValueToBtsOnlyW(AI.ML.NeuralNetwork.CoreNNW.NNValue data)       
Описание:  Сохраниение NNValue в массив байт, сохраняет только веса сети (Тензор, основной тип данных НС)    
Параметр:      
Имя параметра: data   
Описание параметра: Тензор   
   
   
   
* LoadNNValue(System.String path)       
Описание:  Загрузка NNValue (Тензор, основной тип данных НС)    
Параметр:      
Имя параметра: path   
Описание параметра: Путь до файла   
   
   
   
* NNValueFromBts(System.Byte[] byteArray)       
Описание:  Загрузка NNValue из массива байт (Тензор, основной тип данных НС)    
Параметр:      
Имя параметра: byteArray   
Описание параметра: Массив байт   
   
   
   
* NNValueFromBtsOnlyW(System.Byte[] byteArray)       
Описание:  Загрузка NNValue из массива байт, только веса (Тензор, основной тип данных НС)    
Параметр:      
Имя параметра: byteArray   
Описание параметра: Массив байт   
   
   
   
* LoadNetwork(System.String filePath)       
Описание:  Десериализация нейросети    
Параметр:      
Имя параметра: filePath   
Описание параметра: Путь до файла   
   
   
   
* SaveNetwork(System.String filePath, AI.ML.NeuralNetwork.CoreNNW.Layers.INetwork nnw)       
Описание:  Сохранение нейросети    
Параметры:      
Имя параметра: filePath   
Описание параметра: Путь до файла   
Имя параметра: nnw   
Описание параметра: Нейросеть