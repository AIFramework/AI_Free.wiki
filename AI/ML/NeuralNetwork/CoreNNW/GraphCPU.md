_Пространство имен:_ 
### AI.ML.NeuralNetwork.CoreNNW
Имя класса:
### GraphCPU
Описание класса:
  Граф автодифференцирования для ЦП  


## Конструкторы:   
   
   
   
* GraphCPU(System.Boolean applyBackprop)       
Описание:  Граф автодифференцирования для ЦП    
Параметр:      
Имя параметра: applyBackprop   
Описание параметра: Выполняется ли обратный проход


## Методы:   
   
   
   
* #ctor()       
Описание:  Граф автодифференцирования для ЦП    
   
   
   
* Backward()       
Описание:  Обратный проход    
   
   
   
* Restart(System.Boolean isBacward)       
Описание:  Перезапуск графа    
Параметр:      
Имя параметра: isBacward   
Описание параметра: Включен ли обратный проход   
   
   
   
* Copyist(AI.ML.NeuralNetwork.CoreNNW.NNValue value, System.Int32 count)       
Описание:  Копирование тензора    
Параметры:      
Имя параметра: value   
Описание параметра: Тензор   
Имя параметра: count   
Описание параметра: Число копий   
   
   
   
* ScalarProduct(AI.ML.NeuralNetwork.CoreNNW.NNValue m1, AI.ML.NeuralNetwork.CoreNNW.NNValue m2)       
Описание:  Скалярное произведение    
Параметры:      
Имя параметра: m1   
Описание параметра: Первый вектор   
Имя параметра: m2   
Описание параметра: Второй Вектор   
   
   
   
* AddCicleBuff(AI.ML.NeuralNetwork.CoreNNW.NNValue old, AI.ML.NeuralNetwork.CoreNNW.NNValue inp, System.Int32 len)       
Описание:  Добавление значения в циклический буффер    
Параметры:      
Имя параметра: old   
Описание параметра: Старое состояние буффера   
Имя параметра: inp   
Описание параметра: Значение(одно число)   
Имя параметра: len   
Описание параметра: Емкость буффера   
   
   
   
* ConcatinateVectors(AI.ML.NeuralNetwork.CoreNNW.NNValue[] m)       
Описание:  Конкатенация массива векторов    
Параметр:      
Имя параметра: m   
Описание параметра: Массив векторов   
   
   
   
* DeConcatinateOne(AI.ML.NeuralNetwork.CoreNNW.NNValue vector)       
Описание:  Разрезание вектора на вектора по 1 элементу    
Параметр:      
Имя параметра: vector   
Описание параметра: Вектор   
   
   
   
* ConcatinateVectors(AI.ML.NeuralNetwork.CoreNNW.NNValue m1, AI.ML.NeuralNetwork.CoreNNW.NNValue m2)       
Описание:  Конкатенация векторов    
Параметры:      
Имя параметра: m1   
Описание параметра:    
Имя параметра: m2   
Описание параметра:    
   
   
   
* NonLinear(AI.ML.NeuralNetwork.CoreNNW.Activations.IActivation function, AI.ML.NeuralNetwork.CoreNNW.NNValue m)       
Описание:  Вычисление нелинейных функций    
Параметры:      
Имя параметра: function   
Описание параметра: Функция   
Имя параметра: m   
Описание параметра: Аргумент   
   
   
   
* Mul(AI.ML.NeuralNetwork.CoreNNW.NNValue m1, AI.ML.NeuralNetwork.CoreNNW.NNValue m2)       
Описание:  Произведение матриц    
Параметры:      
Имя параметра: m1   
Описание параметра:    
Имя параметра: m2   
Описание параметра:    
   
   
   
* Add(AI.ML.NeuralNetwork.CoreNNW.NNValue m1, AI.ML.NeuralNetwork.CoreNNW.NNValue m2)       
Описание:  Сумма    
Параметры:      
Имя параметра: m1   
Описание параметра:    
Имя параметра: m2   
Описание параметра:    
   
   
   
* Add(AI.ML.NeuralNetwork.CoreNNW.NNValue m1, AI.ML.NeuralNetwork.CoreNNW.NNValue m2, AI.ML.NeuralNetwork.CoreNNW.NNValue m3)       
Описание:  Сумма трех тензоров    
Параметры:      
Имя параметра: m1   
Описание параметра: Первый тензор   
Имя параметра: m2   
Описание параметра: Второй тензор   
Имя параметра: m3   
Описание параметра: Третий тензор   
   
   
   
* OneMinus(AI.ML.NeuralNetwork.CoreNNW.NNValue m)       
Описание:  1-m    
Параметр:      
Имя параметра: m   
Описание параметра: Тензор входа   
   
   
   
* Subtract(AI.ML.NeuralNetwork.CoreNNW.NNValue m1, AI.ML.NeuralNetwork.CoreNNW.NNValue m2)       
Описание:  Вычитание    
Параметры:      
Имя параметра: m1   
Описание параметра: Уменьшаемое   
Имя параметра: m2   
Описание параметра: Вычитаемое   
   
   
   
* MulMatrixByNumber(AI.ML.NeuralNetwork.CoreNNW.NNValue m, System.Double s)       
Описание:  Умножение матрицы на число    
Параметры:      
Имя параметра: m   
Описание параметра: Матрица   
Имя параметра: s   
Описание параметра: Число   
   
   
   
* MulMatrixByNumber(System.Double s, AI.ML.NeuralNetwork.CoreNNW.NNValue m)       
Описание:  Умножение числа на матрицу/тензор    
Параметры:      
Имя параметра: s   
Описание параметра: Число   
Имя параметра: m   
Описание параметра: Матрица/тензор   
   
   
   
* Invers(AI.ML.NeuralNetwork.CoreNNW.NNValue m)       
Описание:  Инверсия -m (Оптимизировать)    
Параметр:      
Имя параметра: m   
Описание параметра:    
   
   
   
* AdamarMul(AI.ML.NeuralNetwork.CoreNNW.NNValue m1, AI.ML.NeuralNetwork.CoreNNW.NNValue m2)       
Описание:  Адамарово(поэлементное произведение)    
Параметры:      
Имя параметра: m1   
Описание параметра:    
Имя параметра: m2   
Описание параметра:    
   
   
   
* Convolution(AI.ML.NeuralNetwork.CoreNNW.NNValue input, AI.ML.NeuralNetwork.CoreNNW.NNValue[] filters, System.Int32 padX, System.Int32 padY, System.Int32 strideX, System.Int32 strideY)       
Описание:  Свертка    
Параметры:      
Имя параметра: input   
Описание параметра: Тензор входа   
Имя параметра: filters   
Описание параметра: Фильтры   
Имя параметра: padX   
Описание параметра: Добавление к x   
Имя параметра: padY   
Описание параметра: Добавление к y   
Имя параметра: strideX   
Описание параметра: Шаг по оси x   
Имя параметра: strideY   
Описание параметра: Шаг по оси y   
   
   
   
* Convolution(AI.ML.NeuralNetwork.CoreNNW.NNValue input, AI.ML.NeuralNetwork.CoreNNW.NNValue[] filters, AI.ML.NeuralNetwork.CoreNNW.NNValue bias, System.Int32 padX, System.Int32 padY, System.Int32 strideX, System.Int32 strideY)       
Описание:  Свертка    
Параметры:      
Имя параметра: input   
Описание параметра: Тензор входа   
Имя параметра: filters   
Описание параметра: Фильтры   
Имя параметра: bias   
Описание параметра: Вектор смещения   
Имя параметра: padX   
Описание параметра: Добавление к x   
Имя параметра: padY   
Описание параметра: Добавление к y   
Имя параметра: strideX   
Описание параметра: Шаг по оси x   
Имя параметра: strideY   
Описание параметра: Шаг по оси y   
   
   
   
* MaxPooling(AI.ML.NeuralNetwork.CoreNNW.NNValue input, System.Int32 h, System.Int32 w)       
Описание:  Макспуллинг    
Параметры:      
Имя параметра: input   
Описание параметра: Тензор входа   
Имя параметра: h   
Описание параметра: Во сколько раз уменьшить высоту   
Имя параметра: w   
Описание параметра: Во сколько раз уменьшить ширину   
   
   
   
* ReShape(AI.ML.NeuralNetwork.CoreNNW.NNValue input, AI.ML.NeuralNetwork.CoreNNW.Shape newShape, System.Single gain)       
Описание:  Преобразование размерности тензора    
Параметры:      
Имя параметра: input   
Описание параметра: Тензор   
Имя параметра: newShape   
Описание параметра: Новая размерность   
Имя параметра: gain   
Описание параметра: Усиление градиента   
   
   
   
* UnPooling(AI.ML.NeuralNetwork.CoreNNW.NNValue inp, System.Int32 h, System.Int32 w)       
Описание:  Анпулинг, увеличивает размерность выхода вставляя нули между соседними значениями    
Параметры:      
Имя параметра: inp   
Описание параметра:    
Имя параметра: h   
Описание параметра:    
Имя параметра: w   
Описание параметра:    
   
   
   
* Upsampling2dUpsampling2dBicibic(AI.ML.NeuralNetwork.CoreNNW.NNValue inp, System.Int32 h, System.Int32 w)       
Описание:  Ансепмплинг, увеличивает размерность входя бикубической интерполяцией    
Параметры:      
Имя параметра: inp   
Описание параметра:    
Имя параметра: h   
Описание параметра:    
Имя параметра: w   
Описание параметра: 


## Свойства:   

  * IsBackward   
  Описание:  Включен ли обратный проход    

  * Backprop   
  Описание:  Элементы обратного прохода 