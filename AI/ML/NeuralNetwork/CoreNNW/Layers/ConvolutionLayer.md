О работе сверточного слоя:
[![Watch the video](https://img.youtube.com/vi/mJcBtb-iq_k/maxresdefault.jpg)](https://youtu.be/mJcBtb-iq_k) 


_Пространство имен:_ 
### AI.ML.NeuralNetwork.CoreNNW.Layers
Имя класса:
### ConvolutionLayer
Описание класса:
  Сверточный слой НС  


## Конструкторы:   
   
   
   
* _public ConvolutionLayer(Shape inputShape, FilterStruct filterStruct, IActivation func, Random rnd)_;       
Описание:  Сверточный слой    
Параметры:      
Имя параметра: inputShape   
Описание параметра: Входная размерность   
Имя параметра: filterStruct   
Описание параметра: Структура фильтров   
Имя параметра: func   
Описание параметра: Функция активации   
Имя параметра: rnd   
Описание параметра: Генератор случайных чисел   
   
   
   
* _public ConvolutionLayer(FilterStruct filterStruct, IActivation func)_;       
Описание:  Сверточный слой    
Параметры:      
Имя параметра: filterStruct   
Описание параметра: Структура фильтров   
Имя параметра: func   
Описание параметра: Функция активации   
   
   
   
* public ConvolutionLayer(IActivation func, int count, int h=3, int w=3);       
Описание:  Сверточный слой    
Параметры:      
Имя параметра: func   
Описание параметра: Функция активации   
Имя параметра: count   
Описание параметра: Число фильтров   
Имя параметра: h   
Описание параметра: Высота фильтра   
Имя параметра: w   
Описание параметра: Ширина фильтра


## Методы:   
   
   
   
* _public void GeneratorW(Random random, double addDenumInSqrt = 0)_;       
Описание:  Настройка инициализатора рандома    
Параметры:      
Имя параметра: random   
Описание параметра: Гспч   
Имя параметра: addDenumInSqrt   
Описание параметра: Добавление значение в подкоренное выражение в знаменатель   
   
   
   
* _public NNValue Activate(NNValue input, IGraph g)_;       
Описание:  Прямой проход сети    
Параметры:      
Имя параметра: input   
Описание параметра: Вход   
Имя параметра: g   
Описание параметра: Граф автодифференцирования   
   
   
   
* _public void Generate(Shape inpShape, Random random)_;       
Описание:  Генерация слоя НС    
Параметры:      
Имя параметра: shape   
Имя параметра: random   
   
  
   
   
   
* _public string ToString()_;       
Описание:  Описание слоя    
   
   
   
* _public List<NNValue> GetParameters()_;       
Описание:  Получение тренируемых параметров    
   
   
   
* _public byte[] LayerToBts()_;        
Описание:  Сохранение сверточного слоя в массив байт  
    Формат:     
            
            Число фильтров int16, 2 байта   
            Высота фильтра 2 байта  
            Ширина фильтра int16, 2 байта  
            Глубина фильтра 2 байта  
              
            Высота входа 2 байта   
            Ширина входа 2 байта   
            
            Паддинг Х 2 байта   
            Паддинг Y 2 байта   
            
            Страйд X 2 байта  
            Страйд Y 2 байта  
            Биас(смещение)  
            Массив фильтров  
   
   
* _public static ConvolutionLayer LayerFromBts(byte[] byteArray, IActivation nonlinearity = null)_;       
Описание:  Восстановление слоя из массива байт    
Параметры:      
Имя параметра: byteArray   
Описание параметра: Массив байт   
Имя параметра: nonlinearity   
Описание параметра: Нелинейная активация  
Формат:     
            
            Число фильтров int16, 2 байта   
            Высота фильтра 2 байта  
            Ширина фильтра int16, 2 байта  
            Глубина фильтра 2 байта  
              
            Высота входа 2 байта   
            Ширина входа 2 байта   
            
            Паддинг Х 2 байта   
            Паддинг Y 2 байта   
            
            Страйд X 2 байта  
            Страйд Y 2 байта  
            Биас(смещение)  
            Массив фильтров 


## Свойства:   

  * _public int StrideX_;  
  Описание:  Шаг по оси X    

  * _public int StrideY_;  
  Описание:  Шаг по оси Y    

  * _public int PaddingX_;  
  Описание:  Pad по X    

  * _public int PaddingY_;  
  Описание:  Pad по Y    

  * _public bool IsSame_;     
  Описание:  Сохраняется ли размерность входа    

  * _public int TrainableParameters_;     
  Описание:  Число обучаемых параметров    

  * _public double Numerator_;    
  Описание:  Числитель инициализатора    

  * _public double AddDenInSqrt_;   
  Описание:  Добавление значения в знаменатель под корень при инициализации весов    

  * _public IActivation Function_;   
  Описание:  Функция активации    

  * _public NNValue Bias_;   
  Описание:  Веса смещения    

  * _public NNValue[] Filters_;   
  Описание:  Тензоры фильтров    

  * _public Shape InputShape_;   
  Описание:  Входная размерность    

  * _public Shape OutputShape_;   
  Описание:  Выходная размерность    

  * _public string TypeLayer_;   
  Описание:  Тип слоя    

  * _public string TypeNonLin_;   
  Описание:  Тип активации 


## Поля:   

  * _public FilterStruct fs_;   
  Описание:  Структура фильтров 