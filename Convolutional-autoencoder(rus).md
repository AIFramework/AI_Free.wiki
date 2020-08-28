### Сверточный автокодировщик

[![Watch the video](https://i9.ytimg.com/vi/yyFNo86jMXo/mqdefault.jpg?time=1590765988056&sqp=CMzSxPYF&rs=AOn4CLCm_PDjWvzKcbvMpP5ThHkkx61hvQ)](https://youtu.be/yyFNo86jMXo) 

**Автокодировщик** - это тип искусственной нейронной сети, используемый для отображения входа на выход, наиболее распространенной задачей для автокодировщика является сжатие данных с минимальными потерями информации. Автокодировщики относятся к методам обучения без учителя.  
Число его выходов равно числу входов, и чаще всего, но не обязательно, он имеет симметричную архитектуру с центральным слоем, размерность которого в разы меньше входной. Во время обучения автокодировщик пытается повторить вход на своем выходе из-за чего вся архитектура учится эффективно сжимать данные, чтобы они могли пройти почти без потерь через скрытый слой.  
Общая структура автокодировщика представлена на рис. 1.  

<img width="500" alt="Автокодировщик" src="https://github.com/AIFramework/AI_Free/blob/master/Docs/img/NNW_Ar/CNNAe/encoder.png">  
  
Рис. 1. Автокодировщик

**Сверточные автокодирощики** относятся к глубоким автокодировщикам, которые имеют ряд преимуществ:  
  * С ростом числа слоев могут экспоненциально снижаться вычислительные затраты на аппроксимацию некоторых функций.
  * С ростом числа слоев может экспоненциально уменьшаться необходимый объем обучающих данных, необходимых для качественной аппроксимации некоторых функций.
  * Экспериментально подтверждено, что глубокие автокодировщики дают лучшее сжатие по сравнению с неглубокими или линейными автоэнкодерами. [1]  
  
Структура сверточного атокодировщика представлена на рис. 2.

<img width="800" alt="Сверточный автокодировщик" src="https://github.com/AIFramework/AI_Free/blob/master/Docs/img/NNW_Ar/CNNAe/convAutoEn.png">  

Рис. 2. Сверточный автокодировщик.

Код на AI Framework реализующий данную архитектуру, вход и выход 64х64.
---
   
#### Загрузка данных из папки img
```c#
        // Загрузка данных
        public static Matrix[] DataLoad(string folderPath = "img")
        {
            string[] paths = Directory.GetFiles(folderPath);
            var data = new Matrix[paths.Length];

            for (int i = 0; i < paths.Length; i++)
            {
                data[i] = (new Bitmap(paths[i]).ToMatrix(64, 64));
            }

            return data;
        }
```

#### Создание нейронной сети

```c#
        // Создание нейронной сети
        public static NNW GetNNW64x64()
        {
            NNW cnn = new NNW();

            // Энкодер
            cnn.AddNewLayer(new Shape(64, 64, 1), new ConvolutionLayer(new ReLU(0.01), 4) { IsSame = true });
            cnn.AddNewLayer(new MaxPooling());
            cnn.AddNewLayer(new ConvolutionLayer(new ReLU(0.01), 8) { IsSame = true });
            cnn.AddNewLayer(new MaxPooling());

            cnn.AddNewLayer(new ConvolutionLayer(new ReLU(0.01), 16) { IsSame = true });

            // Декодер
            cnn.AddNewLayer(new Upsampling2dBicibic());
            cnn.AddNewLayer(new ConvolutionLayer(new ReLU(0.01), 8) { IsSame = true });
            cnn.AddNewLayer(new Upsampling2dBicibic());
            cnn.AddNewLayer(new ConvolutionLayer(new LinearUnit(), 1) { IsSame = true });

            return cnn;
        }
```

#### Обучение автокодировщика 50 эпох, метод: онлайн, оптимизатор Adam
```c#        
        // Обучение
        public static void Tr(NNW nnw, int epoch = 50)
        {
            var data = DataLoad(); // Загрузка данных 
            DataSetNoReccurent noReccurent = new DataSetNoReccurent(data, data, new LossMeanSqrSqrt()); // Датасет
            GraphCPU graph = new GraphCPU(false);
            Trainer trainer = new Trainer(graph, TrainType.Online, new Adam());
            trainer.Train(epoch, 0.001, nnw, noReccurent);
        }
```

#### Прямой проход сети(формирование выхода)

```c#
        public static Matrix Forward(Matrix matrix, NNW nnw)
        {
            Matrix outp = nnw.Activate(new NNValue(matrix), new GraphCPU(false)).ToMatrix();
            return outp;
        }
```
----


Лог обучения приведен на рис. 3, а результат работы на рис 4.

<img width="400" alt="Лог" src="https://github.com/AIFramework/AI_Free/blob/master/Docs/img/NNW_Ar/CNNAe/log.png?raw=true">  

Рис. 3. Лог обучения автокодировщика

<img width="400" alt="Результат" src="https://github.com/AIFramework/AI_Free/blob/master/Docs/img/NNW_Ar/CNNAe/result.png?raw=true"> 

Рис. 4. Результат работы

 

### Литература:  
1. Autoencoder / https://en.wikipedia.org/wiki/Autoencoder  

### Изображения (источники):  
Рис. 1 - https://commons.wikimedia.org/wiki/File:Autoencoder_schema.png  
Рис. 2 - https://commons.wikimedia.org/wiki/File:Autoencoder_structure.png

### Лицо

Лицо было сгенерировано с помощью Gan сети на этом [сайте](https://www.thispersondoesnotexist.com/).  
Если его обновлять, то можно нагенерить очень много лиц :) 